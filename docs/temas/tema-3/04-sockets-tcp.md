# 4. Sockets TCP: cliente y servidor

## 4.1 ¿Qué es un socket?

Un **socket** es el **extremo de una conexión** entre dos programas. Es como un enchufe: cada programa tiene el suyo y, una vez conectados, lo que uno escribe en su socket, el otro lo lee del suyo.

Un socket se identifica por una **IP** y un **puerto**. Para hablar con un servidor necesitas saber las dos cosas: `localhost:5000`, `192.168.1.10:8080`…

Con **TCP** el socket funciona como un **flujo continuo** de datos, fiable y en orden, igual que los flujos de los ficheros y de los procesos del Tema 1. Por eso se leen y escriben con las mismas clases: `BufferedReader` y `PrintWriter`.

| Clase | Quién la usa | Para qué |
|---|---|---|
| `ServerSocket` | El **servidor** | Escuchar en un puerto y aceptar clientes con `accept()` |
| `Socket` | Los **dos** | La conexión ya establecida: `getInputStream()` y `getOutputStream()` |

## 4.2 El ciclo de vida de una conexión

```text
          SERVIDOR                                   CLIENTE
  new ServerSocket(5000)       (escucha)
  accept()  ··· espera ···                  new Socket("localhost", 5000)
            ◀───────────── conexión TCP ─────────────▶
  lee la petición          ◀── "hola" ──           escribe
  escribe la respuesta     ── "ECO: hola" ──▶      lee
  close()                                          close()
```

1. El **servidor** crea un `ServerSocket` en un puerto y llama a `accept()`, que **se bloquea** hasta que llega un cliente.
2. El **cliente** crea un `Socket` con la IP y el puerto del servidor: en ese momento se establece la conexión.
3. `accept()` devuelve un `Socket` en el servidor: ya hay un socket en cada extremo.
4. Los dos **leen y escriben** por sus flujos, siguiendo un **protocolo**: quién habla primero, qué se dice y cuándo se termina.
5. Los dos **cierran**. Con `try-with-resources` se cierra todo solo, en orden inverso.

## 4.3 El servidor de eco

El ejemplo más sencillo: el servidor devuelve todo lo que recibe, hasta que el cliente dice `FIN`.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;

public class EcoServidor {
    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(5000)) {            // 1. escuchar en el puerto 5000
            System.out.println("Servidor de eco escuchando en el puerto 5000...");
            try (Socket cliente = servidor.accept();                       // 2. esperar a un cliente
                 BufferedReader entrada = new BufferedReader(
                         new java.io.InputStreamReader(cliente.getInputStream()));
                 PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {

                System.out.println("Cliente conectado desde " + cliente.getInetAddress().getHostAddress()
                        + ":" + cliente.getPort());
                String linea;
                while ((linea = entrada.readLine()) != null) {             // 3. leer lo que envía
                    System.out.println("Recibido: " + linea);
                    if (linea.equals("FIN")) {
                        salida.println("Adiós");
                        break;
                    }
                    salida.println("ECO: " + linea);                       // 4. responder
                }
            }
            System.out.println("Cliente desconectado. Servidor cerrado.");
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

public class EcoCliente {
    public static void main(String[] args) throws IOException {
        try (Socket socket = new Socket("localhost", 5000);              // 1. conectar
             BufferedReader entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter salida = new PrintWriter(socket.getOutputStream(), true)) {

            String[] mensajes = {"hola", "¿qué tal?", "FIN"};
            for (String m : mensajes) {
                salida.println(m);                                          // 2. enviar
                System.out.println("Respuesta: " + entrada.readLine());    // 3. leer la respuesta
            }
        }                                                                   // 4. se cierra solo
    }
}
```

Arranca **primero el servidor** y, después, el cliente, en otra terminal o con otra configuración de ejecución en VS Code.

=== "Salida del servidor"

    ```text
    Servidor de eco escuchando en el puerto 5000...
    Cliente conectado desde 127.0.0.1:55942
    Recibido: hola
    Recibido: ¿qué tal?
    Recibido: FIN
    Cliente desconectado. Servidor cerrado.
    ```

=== "Salida del cliente"

    ```text
    Respuesta: ECO: hola
    Respuesta: ECO: ¿qué tal?
    Respuesta: Adiós
    ```

Fíjate en el **puerto del cliente**, 55942: es un **puerto efímero** que el sistema le da al cliente, como vimos en el apartado 1.

!!! warning "Tres detalles que dan muchos problemas"
    - **`println`, no `print`**: el otro lado lee con `readLine()`, que espera un salto de línea. Sin él, se queda esperando para siempre.
    - **`new PrintWriter(..., true)`**: el `true` hace que cada `println` se envíe al momento (*autoflush*). Sin él, el mensaje se queda en un búfer y no sale.
    - **`readLine()` devuelve `null`** cuando el otro lado cierra la conexión. Por eso el bucle es `while ((linea = entrada.readLine()) != null)`.

!!! tip "Errores típicos al probar"
    - `Connection refused`: el servidor no está arrancado, o está en otro puerto.
    - `Address already in use` (`BindException`): ya hay otro programa escuchando en ese puerto; normalmente, **tu propio servidor de la vez anterior**, que sigue abierto. Páralo.

## 4.4 Diseñar un protocolo

Con sockets, **tú decides** cómo son los mensajes. Eso es el **protocolo**, y hay que diseñarlo **antes** de programar. Hay que decidir:

1. **Quién habla primero.** Por ejemplo, el servidor saluda con `BIENVENIDO`.
2. **Qué órdenes hay y su formato.** Una orden por línea, con las palabras separadas por espacios: `SUMA 3 4`.
3. **Qué responde el servidor.** `OK` y el resultado, o `ERROR` y el motivo. Así el cliente sabe siempre si ha ido bien.
4. **Cómo se termina.** El cliente envía `ADIOS` y el servidor responde `ADIOS` y cierra.

Este es el protocolo de una **calculadora**:

| El cliente envía | El servidor responde |
|---|---|
| (al conectar) | `BIENVENIDO` |
| `SUMA a b` | `OK` y la suma |
| `MULT a b` | `OK` y el producto |
| `MAYUS texto` | `OK` y el texto en mayúsculas |
| `HORA` | `OK` y la hora del servidor |
| `STATS` | `OK` y cuántas peticiones ha atendido |
| algo que no entiende | `ERROR orden desconocida` o `ERROR formato incorrecto` |
| `ADIOS` | `ADIOS`, y cierra |

Las reglas del protocolo van en una clase aparte, `Protocolo`. Así el mismo protocolo sirve para el servidor de este apartado y para el multihilo del siguiente:

```java
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.concurrent.atomic.AtomicInteger;

// Las reglas del protocolo de la calculadora: recibe una orden y devuelve la respuesta
public class Protocolo {
    // Dato COMPARTIDO por todos los hilos del servidor: hay que protegerlo
    static final AtomicInteger peticiones = new AtomicInteger();

    public static String responder(String orden) {
        int n = peticiones.incrementAndGet();
        String[] partes = orden.trim().split(" ");
        try {
            switch (partes[0].toUpperCase()) {
                case "SUMA":
                    return "OK " + (Integer.parseInt(partes[1]) + Integer.parseInt(partes[2]));
                case "MULT":
                    return "OK " + (Integer.parseInt(partes[1]) * Integer.parseInt(partes[2]));
                case "MAYUS":
                    return "OK " + orden.trim().substring(6).toUpperCase();
                case "STATS":
                    return "OK peticiones atendidas: " + n;
                case "HORA":
                    return "OK " + LocalTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss"));
                default:
                    return "ERROR orden desconocida";
            }
        } catch (NumberFormatException | ArrayIndexOutOfBoundsException | StringIndexOutOfBoundsException e) {
            return "ERROR formato incorrecto";
        }
    }
}
```

La conversación con un cliente va en la clase `Atencion`. El `Thread.sleep(200)` simula que cada orden tarda un poco en procesarse:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;

// La conversación con UN cliente. Cada cliente se atiende en su propio hilo.
public class Atencion implements Runnable {
    private final Socket cliente;

    public Atencion(Socket cliente) {
        this.cliente = cliente;
    }

    @Override
    public void run() {
        String yo = Thread.currentThread().getName();
        if (yo.isEmpty()) {
            yo = "Virtual-" + Thread.currentThread().threadId();   // los hilos virtuales no tienen nombre
        }
        try (cliente;
             BufferedReader entrada = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
             PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {
            System.out.println(yo + " atiende a " + cliente.getPort());
            salida.println("BIENVENIDO");
            String orden;
            while ((orden = entrada.readLine()) != null && !orden.equalsIgnoreCase("ADIOS")) {
                Thread.sleep(200);                                  // simula que la orden tarda en procesarse
                salida.println(Protocolo.responder(orden));
            }
            salida.println("ADIOS");
        } catch (IOException | InterruptedException e) {
            System.out.println(yo + ": se ha cortado la conexión");
        }
        System.out.println(yo + " termina con " + cliente.getPort());
    }
}
```

Y el servidor **iterativo**, que atiende a los clientes **de uno en uno**:

```java
import java.io.IOException;
import java.net.ServerSocket;

// Servidor ITERATIVO: atiende a un cliente entero y, solo después, al siguiente
public class CalculadoraServidor {
    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(6000)) {
            System.out.println("Calculadora (iterativa) escuchando en el puerto 6000");
            while (true) {
                new Atencion(servidor.accept()).run();      // run() en ESTE hilo: los demás esperan
            }
        }
    }
}
```

Un cliente que prueba el protocolo, con órdenes correctas e incorrectas:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;

public class CalculadoraCliente {
    public static void main(String[] args) throws IOException {
        String nombre = args.length > 0 ? args[0] : "Cliente";
        try (Socket socket = new Socket("localhost", 6000);
             BufferedReader entrada = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter salida = new PrintWriter(socket.getOutputStream(), true)) {

            System.out.println(nombre + " <- " + entrada.readLine());          // el saludo
            String[] ordenes = {"SUMA 3 4", "MULT 6 7", "MAYUS hola mundo", "RESTA 1 2", "SUMA tres 4", "ADIOS"};
            for (String o : ordenes) {
                salida.println(o);
                System.out.println(nombre + " -> " + o + "   <- " + entrada.readLine());
            }
        }
    }
}
```

```text
Ana <- BIENVENIDO
Ana -> SUMA 3 4   <- OK 7
Ana -> MULT 6 7   <- OK 42
Ana -> MAYUS hola mundo   <- OK HOLA MUNDO
Ana -> RESTA 1 2   <- ERROR orden desconocida
Ana -> SUMA tres 4   <- ERROR formato incorrecto
Ana -> ADIOS   <- ADIOS
```

## 4.5 El problema del servidor iterativo

`VariosClientes` lanza varios clientes **a la vez** (cada uno en un hilo) y mide cuánto tardan entre todos:

```java
// Lanza varios clientes a la vez para probar un servidor
public class VariosClientes {
    public static void main(String[] args) throws InterruptedException {
        int n = args.length > 0 ? Integer.parseInt(args[0]) : 3;
        Thread[] hilos = new Thread[n];
        long inicio = System.nanoTime();
        for (int i = 0; i < n; i++) {
            String nombre = "Cliente-" + (i + 1);
            hilos[i] = new Thread(() -> {
                try {
                    CalculadoraCliente.main(new String[]{nombre});
                } catch (Exception e) {
                    System.out.println(nombre + ": " + e.getMessage());
                }
            });
            hilos[i].start();
        }
        for (Thread h : hilos) h.join();
        System.out.println("Tiempo total: " + (System.nanoTime() - inicio) / 1_000_000 + " ms");
    }
}
```

Con el servidor iterativo y 3 clientes:

```text
Tiempo total: 3100 ms
```

Cada cliente envía 5 órdenes de 200 ms: 1 segundo por cliente. Como el servidor atiende **de uno en uno**, el tercero espera a los otros dos: 3 segundos. Con 100 clientes serían 100 segundos. Un servidor de verdad no puede funcionar así: lo arreglamos en el [apartado 5](05-servidor-multihilo.md).

## Preguntas de repaso

1. ¿Qué diferencia hay entre `ServerSocket` y `Socket`? ¿Quién usa cada uno?
2. ¿Qué hace `accept()`? ¿Qué devuelve?
3. ¿Por qué hay que arrancar el servidor antes que el cliente? ¿Qué error sale si no?
4. ¿Qué pasa si el cliente envía con `print` en vez de `println`?
5. ¿Qué devuelve `readLine()` cuando el otro extremo cierra la conexión?
6. ¿Qué cuatro cosas hay que decidir al diseñar un protocolo?
7. ¿Por qué un servidor iterativo no sirve cuando hay muchos clientes?
