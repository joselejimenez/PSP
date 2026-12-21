# Boletín del Tema 3: soluciones

Soluciones del [boletín](boletin.md). Todas están probadas con JDK 21.

## A1. El servidor de la hora

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class ServidorHora {
    public static void main(String[] args) throws IOException {
        DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss");
        try (ServerSocket servidor = new ServerSocket(5100)) {
            System.out.println("Servidor de hora en el puerto 5100");
            while (true) {
                try (Socket cliente = servidor.accept();
                     PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {
                    salida.println(LocalDateTime.now().format(formato));
                    System.out.println("Hora enviada a " + cliente.getInetAddress().getHostAddress());
                }
            }
        }
    }
}
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.Socket;

public class ClienteHora {
    public static void main(String[] args) throws IOException {
        try (Socket socket = new Socket("localhost", 5100);
             BufferedReader entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()))) {
            System.out.println("El servidor dice que son las " + entrada.readLine());
        }
    }
}
```

Sin el servidor, el cliente lanza `java.net.ConnectException: Connection refused`: no hay nadie escuchando en el puerto 5100.

## A2 y B1. Adivina el número

La partida va en su propia clase, así sirve para el servidor iterativo (`new Partida(cliente).run()`) y para el multihilo:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;
import java.util.concurrent.ThreadLocalRandom;

// Una partida de «adivina el número» con un cliente
public class Partida implements Runnable {
    private final Socket cliente;

    public Partida(Socket cliente) {
        this.cliente = cliente;
    }

    @Override
    public void run() {
        int secreto = ThreadLocalRandom.current().nextInt(1, 101);
        int intentos = 0;
        try (cliente;
             BufferedReader entrada = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
             PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {
            salida.println("PIENSO UN NUMERO DEL 1 AL 100");
            String linea;
            while ((linea = entrada.readLine()) != null) {
                int n;
                try {
                    n = Integer.parseInt(linea.trim());
                } catch (NumberFormatException e) {
                    salida.println("ERROR no es un numero");
                    continue;
                }
                intentos++;
                if (n < secreto) {
                    salida.println("MAYOR");
                } else if (n > secreto) {
                    salida.println("MENOR");
                } else {
                    salida.println("ACIERTO " + intentos);
                    ServidorAdivina.ganadas.incrementAndGet();
                    break;
                }
            }
        } catch (IOException e) {
            System.out.println("Partida cortada");
        }
    }
}
```

```java
import java.io.IOException;
import java.net.ServerSocket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

// B2 (iterativo) y B3 (multihilo): aquí, la versión multihilo con hilos virtuales
public class ServidorAdivina {
    static final AtomicInteger ganadas = new AtomicInteger();

    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(5200);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Adivina el número en el puerto 5200");
            while (true) {
                ejecutor.submit(new Partida(servidor.accept()));
            }
        }
    }
}
```

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;

// Un jugador que juega solo: búsqueda binaria
public class JugadorAdivina {
    public static void main(String[] args) throws IOException {
        String nombre = args.length > 0 ? args[0] : "Jugador";
        int puerto = args.length > 1 ? Integer.parseInt(args[1]) : 5200;
        try (Socket socket = new Socket("localhost", puerto);
             BufferedReader entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter salida = new PrintWriter(socket.getOutputStream(), true)) {
            String saludo = entrada.readLine();
            if (!saludo.startsWith("PIENSO")) {
                System.out.println(nombre + ": " + saludo);
                return;
            }
            int min = 1, max = 100;
            while (true) {
                int prueba = (min + max) / 2;
                salida.println(prueba);
                String r = entrada.readLine();
                if (r.equals("MAYOR")) min = prueba + 1;
                else if (r.equals("MENOR")) max = prueba - 1;
                else {
                    System.out.println(nombre + ": era el " + prueba + " -> " + r);
                    break;
                }
            }
        }
    }
}
```

```java
// Lanza 5 jugadores a la vez contra el puerto indicado
public class CincoJugadores {
    public static void main(String[] args) throws InterruptedException {
        String puerto = args.length > 0 ? args[0] : "5300";
        Thread[] hilos = new Thread[5];
        for (int i = 0; i < 5; i++) {
            String nombre = "Jugador-" + (i + 1);
            hilos[i] = new Thread(() -> {
                try {
                    JugadorAdivina.main(new String[]{nombre, puerto});
                } catch (Exception e) {
                    System.out.println(nombre + ": " + e.getMessage());
                }
            });
            hilos[i].start();
        }
        for (Thread h : hilos) h.join();
    }
}
```

El contador de ganadas es un `AtomicInteger` porque lo incrementan varios hilos a la vez: con un `int` se perderían cuentas.

## B2. La sala de juego

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;

// B4: como mucho 3 partidas a la vez
public class ServidorSala {
    static final Semaphore mesas = new Semaphore(3);

    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(5300);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Sala de juego (3 mesas) en el puerto 5300");
            while (true) {
                Socket cliente = servidor.accept();
                ejecutor.submit(() -> {
                    if (mesas.tryAcquire()) {
                        try {
                            new Partida(cliente).run();
                        } finally {
                            mesas.release();
                        }
                    } else {
                        try (cliente; PrintWriter out = new PrintWriter(cliente.getOutputStream(), true)) {
                            out.println("LLENO prueba mas tarde");
                        } catch (IOException e) {
                            // nada
                        }
                    }
                });
            }
        }
    }
}
```

1. `tryAcquire()`, porque el enunciado pide **avisar** si está lleno, no esperar. Con `acquire()` el cuarto jugador esperaría a que se quedara una mesa libre.
2. En un `finally`, para que la mesa se libere aunque la partida termine con una excepción.
3. Juegan 3 y 2 reciben `LLENO`… casi siempre. Si una partida termina antes de que llegue el último jugador, ese jugador sí encuentra mesa: depende de la velocidad.

## C1. Contador de palabras

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;

// B5: responde cuántas palabras tiene cada texto que recibe
public class ContadorUdp {
    public static void main(String[] args) throws IOException {
        try (DatagramSocket socket = new DatagramSocket(7100)) {
            byte[] buffer = new byte[1024];
            while (true) {
                DatagramPacket p = new DatagramPacket(buffer, buffer.length);
                socket.receive(p);
                String texto = new String(p.getData(), 0, p.getLength()).trim();
                int palabras = texto.isEmpty() ? 0 : texto.split("\\s+").length;
                byte[] r = String.valueOf(palabras).getBytes();
                socket.send(new DatagramPacket(r, r.length, p.getAddress(), p.getPort()));
            }
        }
    }
}
```

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

public class ClienteContadorUdp {
    public static void main(String[] args) throws IOException {
        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(2000);
            for (String t : new String[]{"hola", "programacion de servicios y procesos", ""}) {
                byte[] d = t.getBytes();
                socket.send(new DatagramPacket(d, d.length, InetAddress.getLoopbackAddress(), 7100));
                DatagramPacket r = new DatagramPacket(new byte[100], 100);
                socket.receive(r);
                System.out.println("\"" + t + "\" -> " + new String(r.getData(), 0, r.getLength()) + " palabras");
            }
        }
    }
}
```

## C2. El dado que pierde mensajes

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.net.SocketTimeoutException;

public class ClienteDado {
    public static void main(String[] args) throws IOException {
        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(500);
            for (int tirada = 1; tirada <= 5; tirada++) {
                String resultado = null;
                int intento = 0;
                while (resultado == null && intento < 3) {
                    intento++;
                    byte[] d = "TIRA".getBytes();
                    socket.send(new DatagramPacket(d, d.length, InetAddress.getLoopbackAddress(), 7200));
                    DatagramPacket r = new DatagramPacket(new byte[100], 100);
                    try {
                        socket.receive(r);
                        resultado = new String(r.getData(), 0, r.getLength());
                    } catch (SocketTimeoutException e) {
                        System.out.println("  tirada " + tirada + ": sin respuesta (intento " + intento + ")");
                    }
                }
                System.out.println("Tirada " + tirada + ": " + (resultado == null ? "PERDIDA tras 3 intentos" : resultado));
            }
        }
    }
}
```

## D1. ¿Cuántas tareas hay?

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

// B7: consulta la API de tareas y cuenta cuántas hay
public class ContarTareas {
    public static void main(String[] args) throws IOException, InterruptedException {
        HttpClient cliente = HttpClient.newHttpClient();
        HttpRequest peticion = HttpRequest.newBuilder(URI.create("http://localhost:8080/tareas")).GET().build();
        HttpResponse<String> r = cliente.send(peticion, HttpResponse.BodyHandlers.ofString());
        System.out.println("Código: " + r.statusCode());
        int tareas = r.body().split("\"id\"").length - 1;          // cuántas veces aparece "id"
        System.out.println("Hay " + tareas + " tareas");
    }
}
```

## D2. Cambiar una tarea

En `atender` del servidor de tareas se añade esta rama, antes de la del `DELETE`:

```java
} else if (metodo.equals("PUT") && partes.length == 3) {
    Integer id = numero(partes[2]);
    String texto = new String(ex.getRequestBody().readAllBytes(), StandardCharsets.UTF_8).trim();
    if (id == null || !tareas.containsKey(id)) {
        responder(ex, 404, "{\"error\":\"no existe\"}");
    } else if (texto.isEmpty()) {
        responder(ex, 400, "{\"error\":\"el texto está vacío\"}");
    } else {
        tareas.put(id, texto);                           // reemplaza el texto
        responder(ex, 200, tareaJson(id, texto));
    }
```

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class ProbarPut {
    public static void main(String[] args) throws IOException, InterruptedException {
        HttpClient cliente = HttpClient.newHttpClient();
        for (String id : new String[]{"2", "99"}) {
            HttpRequest put = HttpRequest.newBuilder(URI.create("http://localhost:8080/tareas/" + id))
                    .PUT(HttpRequest.BodyPublishers.ofString("Hacer el boletín 3"))
                    .build();
            HttpResponse<String> r = cliente.send(put, HttpResponse.BodyHandlers.ofString());
            System.out.println("PUT /tareas/" + id + " -> " + r.statusCode() + " " + r.body());
        }
    }
}
```
