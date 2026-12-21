# Ejercicios tipo examen: soluciones

Soluciones de los [ejercicios tipo examen](ejercicios-examen.md), probadas con JDK 21. Cada una empieza por **el planteamiento**: es lo más importante.

## E1 · El banco de la clase

**Planteamiento.**

- Servidor TCP multihilo con hilos virtuales: un hilo por cliente.
- **Protocolo:** `SALDO <cuenta>`, `INGRESA <cuenta> <n>`, `RETIRA <cuenta> <n>`, `TRANSFIERE <origen> <destino> <n>`, `TOTAL`, `ADIOS`. Respuestas `OK …` o `ERROR <motivo>`.
- Cada cuenta es un objeto y **su propio cerrojo**: así dos clientes que tocan cuentas distintas no se esperan.
- `RETIRA` comprueba y resta **dentro del mismo `synchronized`**: si no, dos retiradas a la vez podrían dejar la cuenta en negativo.
- `TRANSFIERE` necesita **dos cerrojos**. Para que no haya **interbloqueo** (A→B y B→A a la vez), se cogen **siempre en el mismo orden**: alfabético.
- El mapa de cuentas no cambia después de arrancar, así que se puede leer sin cerrojo.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ServidorBanco {
    // Cada cuenta es un objeto: su propio cerrojo
    static class Cuenta {
        final String titular;
        int saldo;
        Cuenta(String titular, int saldo) { this.titular = titular; this.saldo = saldo; }
    }

    static final Map<String, Cuenta> cuentas = new TreeMap<>();   // no cambia tras arrancar: solo se lee

    public static void main(String[] args) throws IOException {
        for (String t : new String[]{"ANA", "LUIS", "MARTA", "PEPE"}) {
            cuentas.put(t, new Cuenta(t, 1000));
        }
        try (ServerSocket servidor = new ServerSocket(6100);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Banco escuchando en el puerto 6100");
            while (true) {
                Socket cliente = servidor.accept();
                ejecutor.submit(() -> atender(cliente));
            }
        }
    }

    static void atender(Socket cliente) {
        try (cliente;
             BufferedReader in = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
             PrintWriter out = new PrintWriter(cliente.getOutputStream(), true)) {
            out.println("BANCO LISTO");
            String linea;
            while ((linea = in.readLine()) != null) {
                if (linea.equalsIgnoreCase("ADIOS")) {
                    out.println("ADIOS");
                    break;
                }
                out.println(procesar(linea));
            }
        } catch (IOException e) {
            // el cliente se ha ido
        }
    }

    static String procesar(String linea) {
        String[] p = linea.trim().toUpperCase().split("\\s+");
        try {
            switch (p[0]) {
                case "SALDO": {
                    Cuenta c = buscar(p[1]);
                    synchronized (c) { return "OK " + c.saldo; }
                }
                case "INGRESA": {
                    Cuenta c = buscar(p[1]);
                    int n = cantidad(p[2]);
                    synchronized (c) { c.saldo += n; return "OK " + c.saldo; }
                }
                case "RETIRA": {
                    Cuenta c = buscar(p[1]);
                    int n = cantidad(p[2]);
                    synchronized (c) {                       // comprobar y restar, juntos
                        if (c.saldo < n) return "ERROR saldo insuficiente";
                        c.saldo -= n;
                        return "OK " + c.saldo;
                    }
                }
                case "TRANSFIERE":
                    return transferir(buscar(p[1]), buscar(p[2]), cantidad(p[3]));
                case "TOTAL": {
                    int total = 0;
                    for (Cuenta c : cuentas.values()) {      // en orden alfabético, como las transferencias
                        synchronized (c) { total += c.saldo; }
                    }
                    return "OK " + total;
                }
                default:
                    return "ERROR orden desconocida";
            }
        } catch (IllegalArgumentException | ArrayIndexOutOfBoundsException e) {
            return "ERROR " + (e.getMessage() == null ? "formato incorrecto" : e.getMessage());
        }
    }

    // Dos cerrojos: SIEMPRE en el mismo orden (alfabético) para que no haya interbloqueo
    static String transferir(Cuenta origen, Cuenta destino, int n) {
        if (origen == destino) return "ERROR misma cuenta";
        Cuenta primera = origen.titular.compareTo(destino.titular) < 0 ? origen : destino;
        Cuenta segunda = (primera == origen) ? destino : origen;
        synchronized (primera) {
            synchronized (segunda) {
                if (origen.saldo < n) return "ERROR saldo insuficiente";
                origen.saldo -= n;
                destino.saldo += n;
                return "OK";
            }
        }
    }

    static Cuenta buscar(String titular) {
        Cuenta c = cuentas.get(titular);
        if (c == null) throw new IllegalArgumentException("cuenta desconocida");
        return c;
    }

    static int cantidad(String s) {
        int n;
        try {
            n = Integer.parseInt(s);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("cantidad no valida");
        }
        if (n <= 0) throw new IllegalArgumentException("cantidad no valida");
        return n;
    }
}
```

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.atomic.AtomicInteger;

// 10 clientes a la vez, 100 transferencias aleatorias cada uno
public class PruebaBanco {
    static final String[] TITULARES = {"ANA", "LUIS", "MARTA", "PEPE"};
    static final AtomicInteger hechas = new AtomicInteger();
    static final AtomicInteger rechazadas = new AtomicInteger();

    public static void main(String[] args) throws Exception {
        Thread[] clientes = new Thread[10];
        for (int i = 0; i < 10; i++) {
            clientes[i] = new Thread(PruebaBanco::cliente);
            clientes[i].start();
        }
        for (Thread c : clientes) c.join();

        try (Socket s = new Socket("localhost", 6100);
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream()));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true)) {
            in.readLine();
            for (String t : TITULARES) {
                out.println("SALDO " + t);
                System.out.println(t + ": " + in.readLine());
            }
            out.println("TOTAL");
            System.out.println("Total: " + in.readLine() + " (debe ser 4000)");
            out.println("TRANSFIERE ANA ANA 5");
            System.out.println("Prueba de error: " + in.readLine());
            out.println("RETIRA LUIS mucho");
            System.out.println("Prueba de error: " + in.readLine());
            out.println("ADIOS");
            in.readLine();
        }
        System.out.println("Transferencias hechas: " + hechas + " · rechazadas por saldo: " + rechazadas);
    }

    static void cliente() {
        try (Socket s = new Socket("localhost", 6100);
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream()));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true)) {
            in.readLine();
            ThreadLocalRandom r = ThreadLocalRandom.current();
            for (int k = 0; k < 100; k++) {
                String a = TITULARES[r.nextInt(4)], b;
                do { b = TITULARES[r.nextInt(4)]; } while (b.equals(a));
                out.println("TRANSFIERE " + a + " " + b + " " + r.nextInt(1, 300));
                if (in.readLine().startsWith("OK")) hechas.incrementAndGet(); else rechazadas.incrementAndGet();
            }
            out.println("ADIOS");
            in.readLine();
        } catch (Exception e) {
            System.out.println("Cliente: " + e);
        }
    }
}
```

## E2 · La estación meteorológica

**Planteamiento.**

- Las lecturas: pequeñas, muchas y no importa perder alguna → **UDP**. Las consultas: no pueden perderse → **TCP**.
- La central hace dos cosas a la vez: un **hilo** recibe UDP en un bucle y el hilo principal hace de servidor TCP multihilo (un hilo virtual por consulta).
- Las estadísticas las **escribe** el hilo UDP y las **leen** los hilos TCP: el mapa se usa siempre dentro de `synchronized (datos)`.
- Una lectura mal formada lanza una excepción al separarla o convertirla: se captura y se descarta.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

// Recibe lecturas por UDP (puerto 7300) y atiende consultas por TCP (puerto 6200)
public class Central {
    static class Estadistica {
        int lecturas;
        double suma;
        double maximo = Double.NEGATIVE_INFINITY;
    }

    static final Map<String, Estadistica> datos = new TreeMap<>();   // compartido: se protege con synchronized (datos)

    public static void main(String[] args) throws IOException {
        Thread receptor = new Thread(Central::recibirUdp, "Receptor-UDP");
        receptor.setDaemon(true);
        receptor.start();

        try (ServerSocket servidor = new ServerSocket(6200);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Central: UDP 7300 (lecturas) · TCP 6200 (consultas)");
            while (true) {
                Socket cliente = servidor.accept();
                ejecutor.submit(() -> atender(cliente));
            }
        }
    }

    static void recibirUdp() {
        try (DatagramSocket socket = new DatagramSocket(7300)) {
            byte[] buffer = new byte[256];
            while (true) {
                DatagramPacket p = new DatagramPacket(buffer, buffer.length);
                socket.receive(p);
                String[] partes = new String(p.getData(), 0, p.getLength()).trim().split(";");
                try {
                    String sensor = partes[0];
                    double valor = Double.parseDouble(partes[1]);
                    synchronized (datos) {
                        Estadistica e = datos.get(sensor);
                        if (e == null) {                         // primera lectura de este sensor
                            e = new Estadistica();
                            datos.put(sensor, e);
                        }
                        e.lecturas++;
                        e.suma += valor;
                        e.maximo = Math.max(e.maximo, valor);
                    }
                } catch (RuntimeException e) {
                    System.out.println("Lectura mal formada, se descarta");
                }
            }
        } catch (IOException e) {
            System.out.println("Receptor UDP: " + e.getMessage());
        }
    }

    static void atender(Socket cliente) {
        try (cliente;
             BufferedReader in = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
             PrintWriter out = new PrintWriter(cliente.getOutputStream(), true)) {
            String linea;
            while ((linea = in.readLine()) != null && !linea.equalsIgnoreCase("ADIOS")) {
                out.println(consultar(linea.trim().split("\\s+")));
            }
            out.println("ADIOS");
        } catch (IOException e) {
            // cliente desconectado
        }
    }

    static String consultar(String[] p) {
        synchronized (datos) {
            switch (p[0].toUpperCase()) {
                case "MEDIA":
                case "MAX": {
                    if (p.length < 2 || !datos.containsKey(p[1])) return "ERROR sensor desconocido";
                    Estadistica e = datos.get(p[1]);
                    double v = p[0].equalsIgnoreCase("MEDIA") ? e.suma / e.lecturas : e.maximo;
                    return String.format(java.util.Locale.ROOT, "OK %.2f", v);
                }
                case "RESUMEN": {
                    StringBuilder sb = new StringBuilder("OK");
                    for (Map.Entry<String, Estadistica> en : datos.entrySet()) {
                        Estadistica e = en.getValue();
                        sb.append(String.format(java.util.Locale.ROOT, " %s:%d/%.2f/%.2f",
                                en.getKey(), e.lecturas, e.suma / e.lecturas, e.maximo));
                    }
                    return sb.toString();
                }
                default:
                    return "ERROR orden desconocida";
            }
        }
    }
}
```

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

// 3 sensores (hilos) que envían 20 lecturas cada uno por UDP, una cada 50 ms
public class Sensores {
    public static void main(String[] args) throws Exception {
        Thread[] sensores = new Thread[3];
        for (int i = 0; i < 3; i++) {
            int id = i + 1;
            sensores[i] = new Thread(() -> {
                try (DatagramSocket socket = new DatagramSocket()) {
                    for (int k = 0; k < 20; k++) {
                        double valor = 20 + id + (k % 5);          // valores conocidos para poder comprobar
                        byte[] d = ("SENSOR-" + id + ";" + valor).getBytes();
                        socket.send(new DatagramPacket(d, d.length, InetAddress.getLoopbackAddress(), 7300));
                        Thread.sleep(50);
                    }
                } catch (Exception e) {
                    System.out.println("Sensor " + id + ": " + e);
                }
            });
            sensores[i].start();
        }
        for (Thread s : sensores) s.join();
        System.out.println("Sensores: 60 lecturas enviadas");
    }
}
```

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;

public class ConsultaCentral {
    public static void main(String[] args) throws Exception {
        try (Socket s = new Socket("localhost", 6200);
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream()));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true)) {
            for (String c : new String[]{"MEDIA SENSOR-1", "MAX SENSOR-3", "MEDIA SENSOR-9", "RESUMEN", "ADIOS"}) {
                out.println(c);
                System.out.println(c + " -> " + in.readLine());
            }
        }
    }
}
```

## E3 · El monitor de servicios

**Planteamiento.**

- «A la vez»: **un hilo virtual por dirección**, con un ejecutor. El `try` del ejecutor espera a que terminen todas, así que el tiempo total es el de la más lenta (como mucho 1 s).
- Límite de 1 s: `.timeout(Duration.ofSeconds(1))` en la petición y `connectTimeout` en el cliente.
- Clasificación: un código 2xx es OK; cualquier otro código es ERROR (no es una excepción); `HttpTimeoutException` es TIMEOUT; `ConnectException` es CAÍDO.
- Los contadores los suman varios hilos: `AtomicInteger`.

```java
import java.net.ConnectException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.http.HttpTimeoutException;
import java.time.Duration;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

// Comprueba varios servicios a la vez, con 1 s de límite cada uno
public class Monitor {
    static final String[] URLS = {
        "http://localhost:8090/rapido", "http://localhost:8090/medio", "http://localhost:8090/lento",
        "http://localhost:8090/error", "http://localhost:8090/noexiste", "http://localhost:8091/caido"
    };
    static final HttpClient cliente = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build();
    static final AtomicInteger ok = new AtomicInteger(), errores = new AtomicInteger(),
            lentos = new AtomicInteger(), caidos = new AtomicInteger();

    public static void main(String[] args) {
        long inicio = System.nanoTime();
        try (ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (String url : URLS) {
                ejecutor.submit(() -> comprobar(url));
            }
        }                                                   // close() espera a que terminen todas
        long ms = (System.nanoTime() - inicio) / 1_000_000;
        System.out.println("OK: " + ok + " · Error: " + errores + " · Timeout: " + lentos
                + " · Caídos: " + caidos + " · Tiempo total: " + ms + " ms");
    }

    static void comprobar(String url) {
        long t0 = System.nanoTime();
        HttpRequest peticion = HttpRequest.newBuilder(URI.create(url)).timeout(Duration.ofSeconds(1)).GET().build();
        String estado;
        try {
            int codigo = cliente.send(peticion, HttpResponse.BodyHandlers.discarding()).statusCode();
            if (codigo >= 200 && codigo < 300) { estado = "OK " + codigo; ok.incrementAndGet(); }
            else { estado = "ERROR " + codigo; errores.incrementAndGet(); }
        } catch (HttpTimeoutException e) {
            estado = "TIMEOUT"; lentos.incrementAndGet();
        } catch (ConnectException e) {
            estado = "CAÍDO"; caidos.incrementAndGet();
        } catch (Exception e) {
            estado = "CAÍDO (" + e.getClass().getSimpleName() + ")"; caidos.incrementAndGet();
        }
        System.out.printf("%-32s %-10s %5d ms%n", url, estado, (System.nanoTime() - t0) / 1_000_000);
    }
}
```

## E4 · El acortador de URLs

**Planteamiento.**

- `HttpServer` del JDK con un hilo virtual por petición. Un solo contexto `/` y se decide por el método y la ruta.
- Datos compartidos: el mapa código → URL y el mapa código → visitas. Se leen y escriben dentro de `synchronized (urls)`.
- El contador de visitas de cada código es un `AtomicInteger`: con 100 visitas a la vez no se pierde ninguna.
- La redirección es un `302` con la cabecera `Location` y sin cuerpo.
- En el cliente, `followRedirects(HttpClient.Redirect.NEVER)` para ver el 302 en vez de seguirlo.

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

// Acortador de URLs (puerto 8095)
//   POST /acortar  (cuerpo: la URL)  -> 201 {"codigo":"c1"}  ·  400 si no empieza por http
//   GET  /{codigo}                   -> 302 con Location: la URL  ·  404 si no existe
//   GET  /stats                      -> 200 {"c1":3,"c2":0}
public class Acortador {
    // Compartidos por todos los hilos: se usan siempre dentro de synchronized (urls)
    static final Map<String, String> urls = new TreeMap<>();
    static final Map<String, AtomicInteger> visitas = new TreeMap<>();
    static final AtomicInteger siguiente = new AtomicInteger(1);

    public static void main(String[] args) throws IOException {
        HttpServer s = HttpServer.create(new InetSocketAddress(8095), 0);
        s.createContext("/", Acortador::atender);
        s.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        s.start();
        System.out.println("Acortador en http://localhost:8095");
    }

    static void atender(HttpExchange ex) throws IOException {
        String metodo = ex.getRequestMethod();
        String ruta = ex.getRequestURI().getPath();
        if (metodo.equals("POST") && ruta.equals("/acortar")) {
            String url = new String(ex.getRequestBody().readAllBytes(), StandardCharsets.UTF_8).trim();
            if (!url.startsWith("http://") && !url.startsWith("https://")) {
                responder(ex, 400, "{\"error\":\"la URL debe empezar por http:// o https://\"}");
                return;
            }
            String codigo = "c" + siguiente.getAndIncrement();
            synchronized (urls) {
                urls.put(codigo, url);
                visitas.put(codigo, new AtomicInteger());
            }
            responder(ex, 201, "{\"codigo\":\"" + codigo + "\"}");
        } else if (metodo.equals("GET") && ruta.equals("/stats")) {
            StringBuilder sb = new StringBuilder("{");
            synchronized (urls) {
                for (Map.Entry<String, AtomicInteger> e : visitas.entrySet()) {
                    if (sb.length() > 1) sb.append(",");
                    sb.append("\"").append(e.getKey()).append("\":").append(e.getValue().get());
                }
            }
            responder(ex, 200, sb.append("}").toString());
        } else if (metodo.equals("GET")) {
            String codigo = ruta.substring(1);
            String destino;
            AtomicInteger contador;
            synchronized (urls) {
                destino = urls.get(codigo);
                contador = visitas.get(codigo);
            }
            if (destino == null) {
                responder(ex, 404, "{\"error\":\"codigo desconocido\"}");
            } else {
                contador.incrementAndGet();                       // muchos hilos a la vez: atómico
                ex.getResponseHeaders().set("Location", destino);
                ex.sendResponseHeaders(302, -1);
                ex.close();
            }
        } else {
            responder(ex, 405, "{\"error\":\"metodo no permitido\"}");
        }
    }

    static void responder(HttpExchange ex, int codigo, String cuerpo) throws IOException {
        byte[] b = cuerpo.getBytes(StandardCharsets.UTF_8);
        ex.getResponseHeaders().set("Content-Type", "application/json");
        ex.sendResponseHeaders(codigo, b.length);
        try (OutputStream os = ex.getResponseBody()) { os.write(b); }
    }
}
```

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class PruebaAcortador {
    static final HttpClient cliente = HttpClient.newBuilder()
            .followRedirects(HttpClient.Redirect.NEVER)       // queremos VER el 302, no seguirlo
            .build();
    static final String BASE = "http://localhost:8095";

    public static void main(String[] args) throws Exception {
        for (String url : new String[]{"https://www.iesrafaelalberti.es", "https://github.com", "ftp://algo"}) {
            HttpResponse<String> r = cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/acortar"))
                    .POST(HttpRequest.BodyPublishers.ofString(url)).build(), HttpResponse.BodyHandlers.ofString());
            System.out.println("POST " + url + " -> " + r.statusCode() + " " + r.body());
        }
        HttpResponse<String> r = cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/c2")).build(),
                HttpResponse.BodyHandlers.ofString());
        System.out.println("GET /c2 -> " + r.statusCode() + " Location: " + r.headers().firstValue("Location").orElse("-"));
        r = cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/zz")).build(), HttpResponse.BodyHandlers.ofString());
        System.out.println("GET /zz -> " + r.statusCode());

        try (ExecutorService ej = Executors.newVirtualThreadPerTaskExecutor()) {    // 100 visitas a la vez
            for (int i = 0; i < 100; i++) {
                ej.submit(() -> cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/c1")).build(),
                        HttpResponse.BodyHandlers.discarding()));
            }
        }
        r = cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/stats")).build(), HttpResponse.BodyHandlers.ofString());
        System.out.println("GET /stats -> " + r.body() + "   (c1 debe tener 100)");
    }
}
```
