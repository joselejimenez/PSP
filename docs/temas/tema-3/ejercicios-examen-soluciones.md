# Ejercicios tipo examen: soluciones

Soluciones de los [ejercicios tipo examen](ejercicios-examen.md), probadas con JDK 21. Cada una empieza por **el planteamiento**: es lo más importante.

## Bloque A · Sockets TCP

### E1 · El servidor de ficheros

**Planteamiento.**

- Servidor TCP iterativo (lo permite el enunciado) y un método `atender` con el bucle de órdenes.
- **Protocolo:** `LISTA`, `DESCARGA nombre`, `SUBE nombre n` seguido de n líneas, `ADIOS`.
- **¿Cuántas líneas?** Quien envía un fichero dice primero cuántas líneas van: el servidor responde `OK 3` y después las 3 líneas; el cliente envía `SUBE apuntes.txt 2` y después las 2. Así el otro sabe cuántas veces llamar a `readLine()`.
- Al subir, las n líneas se leen **siempre**, aunque luego haya error. Si no, se quedarían en el socket y se tomarían como órdenes.
- **Seguridad:** un nombre con `/`, `\` o `..` se rechaza antes de tocar el disco.

```java
import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.file.*;
import java.util.List;
import java.util.stream.Stream;

// Servidor de ficheros de texto: LISTA, DESCARGA, SUBE y ADIOS. Atiende a un cliente detrás de otro.
public class ServidorFicheros {
    static final Path CARPETA = Path.of("compartida");

    public static void main(String[] args) throws IOException {
        Files.createDirectories(CARPETA);
        try (ServerSocket servidor = new ServerSocket(6300)) {
            System.out.println("Servidor de ficheros en el puerto 6300, carpeta " + CARPETA.toAbsolutePath());
            while (true) {
                try (Socket cliente = servidor.accept();
                     BufferedReader entrada = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
                     PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {
                    atender(entrada, salida);
                } catch (IOException e) {
                    System.out.println("Cliente desconectado: " + e.getMessage());
                }
            }
        }
    }

    static void atender(BufferedReader entrada, PrintWriter salida) throws IOException {
        salida.println("OK servidor de ficheros");
        String linea;
        while ((linea = entrada.readLine()) != null) {
            String[] p = linea.trim().split(" ");
            String orden = p[0].toUpperCase();
            if (orden.equals("ADIOS")) {
                salida.println("OK adios");
                return;
            } else if (orden.equals("LISTA") && p.length == 1) {
                List<Path> ficheros;
                try (Stream<Path> s = Files.list(CARPETA)) {
                    ficheros = s.filter(Files::isRegularFile).sorted().toList();
                }
                salida.println("OK " + ficheros.size());
                for (Path f : ficheros) salida.println(f.getFileName() + " " + Files.size(f));
            } else if (orden.equals("DESCARGA") && p.length == 2) {
                if (!nombreValido(p[1])) { salida.println("ERROR nombre no permitido"); continue; }
                Path f = CARPETA.resolve(p[1]);
                if (!Files.isRegularFile(f)) { salida.println("ERROR no existe"); continue; }
                List<String> lineas = Files.readAllLines(f);
                salida.println("OK " + lineas.size());               // primero cuántas líneas vienen
                for (String l : lineas) salida.println(l);
            } else if (orden.equals("SUBE") && p.length == 3) {
                int n;
                try { n = Integer.parseInt(p[2]); } catch (NumberFormatException e) { n = -1; }
                if (n < 0) { salida.println("ERROR formato incorrecto"); continue; }
                // las n líneas se leen SIEMPRE, aunque luego haya error: si no, se tomarían como órdenes
                StringBuilder contenido = new StringBuilder();
                for (int i = 0; i < n; i++) {
                    String l = entrada.readLine();
                    if (l == null) return;
                    contenido.append(l).append('\n');
                }
                if (!nombreValido(p[1])) { salida.println("ERROR nombre no permitido"); continue; }
                Path f = CARPETA.resolve(p[1]);
                if (Files.exists(f)) { salida.println("ERROR ya existe"); continue; }
                Files.writeString(f, contenido.toString());
                salida.println("OK guardado " + n + " lineas");
            } else {
                salida.println("ERROR orden desconocida");
            }
        }
    }

    // Nada de rutas: ni barras ni "..", para que no se pueda salir de la carpeta
    static boolean nombreValido(String nombre) {
        return !nombre.isBlank() && !nombre.contains("/") && !nombre.contains("\\") && !nombre.contains("..");
    }
}
```

```java
import java.io.*;
import java.net.Socket;
import java.nio.file.*;
import java.util.ArrayList;
import java.util.List;

// Prueba el servidor de ficheros: lista, descarga, sube y comprueba los errores
public class ClienteFicheros {
    static BufferedReader entrada;
    static PrintWriter salida;

    public static void main(String[] args) throws IOException {
        try (Socket socket = new Socket("localhost", 6300)) {
            entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            salida = new PrintWriter(socket.getOutputStream(), true);
            System.out.println("Servidor: " + entrada.readLine());

            System.out.println("Ficheros del servidor:");
            for (String f : pedirVarias("LISTA")) System.out.println("  " + f);

            List<String> notas = pedirVarias("DESCARGA notas.txt");
            Files.createDirectories(Path.of("descargas"));
            Files.write(Path.of("descargas", "notas.txt"), notas);
            System.out.println("Descargado notas.txt: " + notas.size() + " lineas en descargas/");

            String nombre = "apuntes.txt";           // la segunda vez que lo ejecutes dirá "ya existe"
            List<String> apuntes = List.of("TCP: fiable y en orden", "UDP: rapido, se puede perder");
            salida.println("SUBE " + nombre + " " + apuntes.size());
            for (String l : apuntes) salida.println(l);
            System.out.println("SUBE " + nombre + " -> " + entrada.readLine());

            System.out.println("DESCARGA no-esta.txt -> " + pedir("DESCARGA no-esta.txt"));
            System.out.println("DESCARGA ../secreto.txt -> " + pedir("DESCARGA ../secreto.txt"));
            salida.println("SUBE notas.txt 1");
            salida.println("esto no se debe guardar");
            System.out.println("SUBE notas.txt -> " + entrada.readLine());
            System.out.println("BORRA notas.txt -> " + pedir("BORRA notas.txt"));
            System.out.println("ADIOS -> " + pedir("ADIOS"));
        }
    }

    static String pedir(String orden) throws IOException {
        salida.println(orden);
        return entrada.readLine();
    }

    // Para las respuestas "OK n" seguidas de n líneas
    static List<String> pedirVarias(String orden) throws IOException {
        String cabecera = pedir(orden);
        List<String> lineas = new ArrayList<>();
        if (!cabecera.startsWith("OK ")) {
            System.out.println(orden + " -> " + cabecera);
            return lineas;
        }
        int n = Integer.parseInt(cabecera.substring(3));
        for (int i = 0; i < n; i++) lineas.add(entrada.readLine());
        return lineas;
    }
}
```

### E2 · El examen con tiempo

**Planteamiento.**

- Servidor TCP iterativo; para cada alumno, un bucle con las 5 preguntas.
- **Tiempo:** `socket.setSoTimeout(ms)`. Si se acaba, `readLine()` lanza `SocketTimeoutException`; se captura, se responde `TIEMPO` y se sigue: la conexión no se cierra.
- **La trampa:** la respuesta tardía de la pregunta 3 se queda en el socket y se leería como respuesta a la 4. Solución en el **protocolo**: el alumno contesta `RESPUESTA n texto` y el servidor descarta las que no son de la pregunta actual.
- Al descartar una y volver a leer, solo puede esperar **lo que le queda** a esa pregunta: se calcula un instante límite y antes de cada `readLine()` se pone `setSoTimeout(límite - ahora)`.

```java
import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.SocketTimeoutException;

// Servidor de preguntas: 5 preguntas, 3 segundos para cada una. Atiende a un alumno detrás de otro.
public class ServidorQuiz {
    static final String[][] PREGUNTAS = {
            {"¿Qué protocolo de transporte usa HTTP?", "TCP"},
            {"¿Qué clase espera conexiones en el servidor?", "ServerSocket"},
            {"¿Qué método del servidor espera a un cliente?", "accept"},
            {"¿Qué clase envía datagramas?", "DatagramSocket"},
            {"¿Qué código HTTP significa 'no existe'?", "404"}};
    static final int SEGUNDOS = 3;

    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(6400)) {
            System.out.println("Servidor de preguntas en el puerto 6400");
            while (true) {
                try (Socket alumno = servidor.accept()) {
                    examinar(alumno);
                } catch (IOException e) {
                    System.out.println("Alumno desconectado: " + e.getMessage());
                }
            }
        }
    }

    static final String FIN = "\u0000fin";

    // Espera "RESPUESTA n texto" de la pregunta n. Descarta las respuestas tardías de preguntas anteriores.
    // Devuelve el texto, null si se acaba el tiempo, o FIN si el alumno cierra la conexión.
    static String esperarRespuesta(Socket alumno, BufferedReader entrada, int n) throws IOException {
        long limite = System.currentTimeMillis() + SEGUNDOS * 1000;
        while (true) {
            long queda = limite - System.currentTimeMillis();
            if (queda <= 0) return null;
            alumno.setSoTimeout((int) queda);                // solo el tiempo que le queda a ESTA pregunta
            String linea;
            try {
                linea = entrada.readLine();
            } catch (SocketTimeoutException e) {
                return null;
            }
            if (linea == null) return FIN;
            String[] p = linea.split(" ", 3);                // RESPUESTA, número, texto
            if (p.length == 3 && p[0].equals("RESPUESTA") && p[1].equals(String.valueOf(n))) return p[2];
            System.out.println("Descartada: " + linea);      // tardía o mal formada
        }
    }

    static void examinar(Socket alumno) throws IOException {
        BufferedReader entrada = new BufferedReader(new InputStreamReader(alumno.getInputStream()));
        PrintWriter salida = new PrintWriter(alumno.getOutputStream(), true);
        salida.println("BIENVENIDO " + PREGUNTAS.length + " preguntas, " + SEGUNDOS + " s para cada una");
        int aciertos = 0;
        for (int i = 0; i < PREGUNTAS.length; i++) {
            salida.println("PREGUNTA " + (i + 1) + " " + PREGUNTAS[i][0]);   // el alumno contesta RESPUESTA n texto
            String respuesta = esperarRespuesta(alumno, entrada, i + 1);
            if (respuesta == null) {
                salida.println("TIEMPO la respuesta era " + PREGUNTAS[i][1]);
                continue;                                    // la conexión sigue abierta: siguiente pregunta
            }
            if (respuesta.equals(FIN)) return;               // el alumno se ha ido
            if (respuesta.trim().equalsIgnoreCase(PREGUNTAS[i][1])) {
                aciertos++;
                salida.println("BIEN");
            } else {
                salida.println("MAL la respuesta era " + PREGUNTAS[i][1]);
            }
        }
        salida.println("NOTA " + aciertos + "/" + PREGUNTAS.length);
        System.out.println("Examen terminado: " + aciertos + "/" + PREGUNTAS.length);
    }
}
```

```java
import java.io.*;
import java.net.Socket;

// Un alumno automático: sus respuestas están en un array. null = se queda callado en esa pregunta.
public class AlumnoQuiz {
    public static void main(String[] args) throws Exception {
        String[] respuestas = {"tcp", "Socket", null, " DatagramSocket ", "404"};
        try (Socket socket = new Socket("localhost", 6400);
             BufferedReader entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter salida = new PrintWriter(socket.getOutputStream(), true)) {
            System.out.println(entrada.readLine());
            for (int i = 0; i < respuestas.length; i++) {
                String r = respuestas[i];
                System.out.println(entrada.readLine());                 // PREGUNTA ...
                if (r == null) {
                    System.out.println("  (me quedo pensando...)");
                    Thread.sleep(4000);                                  // más de los 3 s
                    salida.println("RESPUESTA " + (i + 1) + " accept");  // llega tarde: no debe contar para la 4
                } else {
                    System.out.println("  > " + r);
                    salida.println("RESPUESTA " + (i + 1) + " " + r);
                }
                System.out.println(entrada.readLine());                 // BIEN / MAL / TIEMPO
            }
            System.out.println(entrada.readLine());                     // NOTA
        }
    }
}
```

## Bloque B · Servidor multihilo

### E3 · El banco de la clase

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

### E4 · La sala de chat

**Planteamiento.**

- Servidor TCP con un hilo virtual por cliente.
- **Dato compartido:** un mapa nombre → `PrintWriter` de cada cliente. Lo leen y cambian todos los hilos, así que se usa siempre dentro de `synchronized (sala)`. Un `TreeMap` deja los nombres en orden alfabético para `/quien`.
- **Nombre:** comprobar que está libre y apuntarlo van en el **mismo** `synchronized`. Si fueran por separado, dos usuarios podrían comprobar a la vez, ver que está libre y quedarse los dos con él (condición de carrera).
- **Salir:** quitar de la sala y avisar va en el `finally`, así se hace igual con `/salir` que si se corta la conexión.
- **Cliente:** dos hilos. Uno escucha al servidor y muestra lo que llega; el principal lee el teclado y envía. El que escucha es demonio para que no impida terminar.

```java
import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

// Sala de chat: cada mensaje le llega a todos los demás. Un hilo virtual por cliente.
public class ServidorChat {
    // nombre -> canal para escribirle. Compartido por todos los hilos: siempre dentro de synchronized (sala)
    static final Map<String, PrintWriter> sala = new TreeMap<>();

    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(6500);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Sala de chat en el puerto 6500");
            while (true) {
                Socket cliente = servidor.accept();
                ejecutor.submit(() -> atender(cliente));
            }
        }
    }

    static void atender(Socket cliente) {
        String nombre = null;
        try (cliente;
             BufferedReader entrada = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
             PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {

            // 1. Pedir un nombre válido y libre (comprobar y apuntar, todo junto)
            while (nombre == null) {
                salida.println("NOMBRE?");
                String propuesto = entrada.readLine();
                if (propuesto == null) return;
                propuesto = propuesto.trim();
                if (propuesto.isEmpty() || propuesto.contains(" ") || propuesto.startsWith("/")) {
                    salida.println("ERROR nombre no valido");
                    continue;
                }
                synchronized (sala) {
                    if (sala.containsKey(propuesto)) {
                        salida.println("ERROR nombre ocupado");
                    } else {
                        sala.put(propuesto, salida);
                        nombre = propuesto;
                    }
                }
            }
            salida.println("BIENVENIDO " + nombre);
            aTodos("* " + nombre + " entra en la sala", nombre);

            // 2. Mensajes y órdenes
            String linea;
            while ((linea = entrada.readLine()) != null) {
                if (linea.equals("/salir")) {
                    salida.println("ADIOS");
                    break;
                } else if (linea.equals("/quien")) {
                    synchronized (sala) {
                        salida.println("EN LA SALA: " + String.join(", ", sala.keySet()));
                    }
                } else if (linea.startsWith("/privado ")) {
                    String[] p = linea.split(" ", 3);
                    if (p.length < 3) { salida.println("ERROR formato: /privado nombre texto"); continue; }
                    synchronized (sala) {
                        PrintWriter destino = sala.get(p[1]);
                        if (destino == null) salida.println("ERROR " + p[1] + " no esta en la sala");
                        else destino.println("(privado de " + nombre + ") " + p[2]);
                    }
                } else if (linea.startsWith("/")) {
                    salida.println("ERROR orden desconocida");
                } else if (!linea.isBlank()) {
                    aTodos("[" + nombre + "] " + linea, nombre);
                }
            }
        } catch (IOException e) {
            // se ha cortado la conexión: se trata igual que /salir
        } finally {
            if (nombre != null) {                         // haya salido bien o mal, sale de la sala
                synchronized (sala) { sala.remove(nombre); }
                aTodos("* " + nombre + " sale de la sala", nombre);
            }
        }
    }

    // A todos menos a quien lo envía
    static void aTodos(String mensaje, String menos) {
        synchronized (sala) {
            for (Map.Entry<String, PrintWriter> e : sala.entrySet()) {
                if (!e.getKey().equals(menos)) e.getValue().println(mensaje);
            }
        }
    }
}
```

```java
import java.io.*;
import java.net.Socket;
import java.util.Scanner;

// Cliente de chat de verdad: un hilo escucha al servidor y el principal lee el teclado.
public class ClienteChat {
    public static void main(String[] args) throws IOException {
        try (Socket socket = new Socket("localhost", 6500);
             BufferedReader entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter salida = new PrintWriter(socket.getOutputStream(), true)) {

            Thread oyente = new Thread(() -> {              // muestra lo que llega, cuando llegue
                try {
                    String linea;
                    while ((linea = entrada.readLine()) != null) System.out.println(linea);
                } catch (IOException e) {
                    // socket cerrado
                }
                System.out.println("(conexión cerrada)");
            });
            oyente.setDaemon(true);                         // que no impida terminar el programa
            oyente.start();

            Scanner teclado = new Scanner(System.in);
            while (teclado.hasNextLine()) {
                String linea = teclado.nextLine();
                salida.println(linea);
                if (linea.equals("/salir")) break;
            }
        }
    }
}
```

??? note "PruebaChat.java (los tres usuarios automáticos)"
    ```java
    import java.io.*;
    import java.net.Socket;
    import java.util.List;

    // Tres usuarios automáticos. Cada uno guarda lo que recibe y al final se muestra todo.
    public class PruebaChat {
        record Bot(String nombre, List<String> envia) {}

        public static void main(String[] args) throws Exception {
            List<Bot> bots = List.of(
                    new Bot("ana", List.of("hola a todos", "/privado luis ¿has hecho el E3?", "/quien")),
                    new Bot("luis", List.of("luis", "hola ana", "/privado pepe ¿estás?")),
                    new Bot("marta", List.of("buenas", "/borrar", "/salir")));
            Thread[] hilos = new Thread[bots.size()];
            StringBuilder[] recibido = new StringBuilder[bots.size()];
            for (int i = 0; i < bots.size(); i++) {
                Bot b = bots.get(i);
                StringBuilder r = recibido[i] = new StringBuilder();
                long espera = i * 300L;                                    // entran uno detrás de otro
                hilos[i] = new Thread(() -> conversar(b, r, espera));
                hilos[i].start();
            }
            for (Thread h : hilos) h.join();
            for (int i = 0; i < bots.size(); i++) System.out.println("--- Lo que ha visto " + bots.get(i).nombre() + ":\n" + recibido[i]);
        }

        static void conversar(Bot b, StringBuilder r, long espera) {
            try {
                Thread.sleep(espera);
                try (Socket s = new Socket("localhost", 6500);
                     BufferedReader entrada = new BufferedReader(new InputStreamReader(s.getInputStream()));
                     PrintWriter salida = new PrintWriter(s.getOutputStream(), true)) {
                    Thread oyente = new Thread(() -> {
                        try {
                            String l;
                            while ((l = entrada.readLine()) != null) synchronized (r) { r.append("  ").append(l).append('\n'); }
                        } catch (IOException e) { /* cerrado */ }
                    });
                    oyente.start();
                    salida.println(b.nombre().equals("luis") ? "ana" : b.nombre());   // luis prueba primero un nombre ocupado y luego el suyo
                    for (String m : b.envia()) {
                        Thread.sleep(1000);
                        salida.println(m);
                    }
                    Thread.sleep(1500);
                    if (!b.envia().contains("/salir")) salida.println("/salir");
                    oyente.join(2000);
                }
            } catch (Exception e) {
                synchronized (r) { r.append("  ERROR ").append(e).append('\n'); }
            }
        }
    }
    ```

## Bloque C · UDP

### E5 · La estación meteorológica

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

### E6 · El ping

**Planteamiento.**

- Cliente UDP con un bucle de 10 pings. Para cada uno: enviar, apuntar la hora y esperar.
- **La trampa:** la respuesta tardía `PONG 5` llega mientras se espera el ping 6. Si no se mira el número, el 6 se daría por recibido con un tiempo falso. Se compara con `"PONG " + n` y lo demás se descarta.
- Al descartar y volver a esperar, el tiempo de espera es **lo que queda** hasta el límite (inicio + 500 ms), no otros 500 ms. Es la misma idea que en el E2.
- Estadísticas: contador de recibidos, suma, mínimo y máximo. No hay hilos: no hace falta sincronizar nada.

```java
import java.io.IOException;
import java.net.*;

// 10 pings numerados, 500 ms de espera para cada uno. Las respuestas tardías se descartan.
public class Ping {
    public static void main(String[] args) throws IOException {
        final int TOTAL = 10, ESPERA = 500;
        int recibidos = 0;
        long minimo = Long.MAX_VALUE, maximo = 0, suma = 0;
        InetAddress servidor = InetAddress.getByName("localhost");
        try (DatagramSocket socket = new DatagramSocket()) {
            for (int n = 1; n <= TOTAL; n++) {
                byte[] datos = ("PING " + n).getBytes();
                long inicio = System.currentTimeMillis();
                socket.send(new DatagramPacket(datos, datos.length, servidor, 7400));

                long tiempo = esperarPong(socket, n, inicio + ESPERA);
                if (tiempo < 0) {
                    System.out.println("PING " + n + ": perdido");
                } else {
                    long ms = tiempo - inicio;
                    System.out.println("PING " + n + ": " + ms + " ms");
                    recibidos++;
                    suma += ms;
                    minimo = Math.min(minimo, ms);
                    maximo = Math.max(maximo, ms);
                }
            }
        }
        int perdidos = TOTAL - recibidos;
        System.out.println("Enviados " + TOTAL + " · recibidos " + recibidos + " · perdidos " + perdidos
                + " (" + perdidos * 100 / TOTAL + " %)");
        if (recibidos > 0)
            System.out.println("Tiempo: mínimo " + minimo + " ms · medio " + suma / recibidos + " ms · máximo " + maximo + " ms");
    }

    // Espera el PONG del ping n hasta el instante límite. Devuelve cuándo llegó, o -1 si no llegó a tiempo.
    static long esperarPong(DatagramSocket socket, int n, long limite) throws IOException {
        while (true) {
            long queda = limite - System.currentTimeMillis();
            if (queda <= 0) return -1;
            socket.setSoTimeout((int) queda);                // solo lo que le queda a ESTE ping
            byte[] buffer = new byte[100];
            DatagramPacket p = new DatagramPacket(buffer, buffer.length);
            try {
                socket.receive(p);
            } catch (SocketTimeoutException e) {
                return -1;
            }
            String respuesta = new String(p.getData(), 0, p.getLength());
            if (respuesta.equals("PONG " + n)) return System.currentTimeMillis();
            System.out.println("  descartada respuesta tardía: " + respuesta);   // es de un ping anterior
        }
    }
}
```

## Bloque D · HTTP

### E7 · El monitor de servicios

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

### E8 · El acortador de URLs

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
