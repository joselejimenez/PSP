# 7. HTTP: clientes y servicios REST

## 7.1 HTTP en una página

**HTTP** es el protocolo de la web. Funciona **sobre TCP** (capa 7 sobre la 4) y sigue el modelo **petición → respuesta**: el cliente pide y el servidor responde. Es como el protocolo de la calculadora del apartado 4, pero estándar: todos los navegadores, apps y servidores del mundo lo hablan.

Una **petición** tiene un **método**, una **ruta**, unas **cabeceras** y, a veces, un **cuerpo**:

```text
POST /api/tareas HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"texto":"Repasar UDP"}
```

La **respuesta** tiene un **código de estado**, cabeceras y, normalmente, un cuerpo:

```text
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/tareas/3

{"id":3,"texto":"Repasar UDP"}
```

| Método | Para qué (en una API REST) | Ejemplo |
|---|---|---|
| `GET` | Consultar | `GET /api/tareas`, `GET /api/tareas/3` |
| `POST` | Crear | `POST /api/tareas` |
| `PUT` | Reemplazar | `PUT /api/tareas/3` |
| `DELETE` | Borrar | `DELETE /api/tareas/3` |

| Código | Significa |
|---|---|
| `200 OK` | Todo bien |
| `201 Created` | Se ha creado |
| `204 No Content` | Hecho, sin nada que devolver (típico de `DELETE`) |
| `302 Found` | Redirección: la respuesta dice a dónde ir en la cabecera `Location` |
| `400 Bad Request` | La petición está mal (datos que faltan o no valen) |
| `404 Not Found` | No existe |
| `405 Method Not Allowed` | Ese método no se admite ahí |
| `500 Internal Server Error` | Ha fallado el servidor |

Regla rápida: **2xx** bien, **3xx** redirección, **4xx** culpa del cliente, **5xx** culpa del servidor.

Una **API REST** es un servicio que expone **recursos** (tareas, usuarios, productos) en **rutas** y se manejan con los **métodos HTTP**, normalmente intercambiando **JSON**.

## 7.2 `URI` y `URL`: las partes de una dirección

```java
import java.net.URI;
import java.net.URISyntaxException;

public class PartesUrl {
    public static void main(String[] args) throws URISyntaxException {
        URI uri = new URI("https://www.uca.es:443/estudios/grados?curso=2026#plazos");
        System.out.println("Esquema (protocolo): " + uri.getScheme());
        System.out.println("Host:                " + uri.getHost());
        System.out.println("Puerto:              " + uri.getPort());
        System.out.println("Ruta:                " + uri.getPath());
        System.out.println("Consulta:            " + uri.getQuery());
        System.out.println("Fragmento:           " + uri.getFragment());
    }
}
```

```text
Esquema (protocolo): https
Host:                www.uca.es
Puerto:              443
Ruta:                /estudios/grados
Consulta:            curso=2026
Fragmento:           plazos
```

Una **URI** identifica un recurso; una **URL** además dice **cómo llegar** a él (protocolo, host, puerto). En Java moderno se usa `URI` para construir peticiones: `URI.create("http://localhost:8080/tareas")`.

## 7.3 Un servicio REST con el JDK

Para entender qué pasa por dentro de una API, primero la hacemos **a mano**, con el servidor HTTP que trae el JDK (`com.sun.net.httpserver`), sin ninguna librería. Gestiona una lista de tareas en memoria:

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

// Una API REST mínima con el servidor HTTP que trae el JDK (sin librerías)
//   GET    /tareas        -> lista de tareas (JSON)
//   GET    /tareas/{id}   -> una tarea, o 404
//   POST   /tareas        -> crea una tarea con el texto del cuerpo, 201
//   DELETE /tareas/{id}   -> borra, 204, o 404
public class ServidorTareas {
    static final Map<Integer, String> tareas = new TreeMap<>();
    static final AtomicInteger siguienteId = new AtomicInteger(1);

    public static void main(String[] args) throws IOException {
        tareas.put(siguienteId.getAndIncrement(), "Estudiar sockets");
        tareas.put(siguienteId.getAndIncrement(), "Hacer el boletín");

        HttpServer servidor = HttpServer.create(new InetSocketAddress(8080), 0);
        servidor.createContext("/tareas", ServidorTareas::atender);
        servidor.setExecutor(Executors.newVirtualThreadPerTaskExecutor());   // un hilo virtual por petición
        servidor.start();
        System.out.println("API de tareas en http://localhost:8080/tareas");
    }

    static void atender(HttpExchange ex) throws IOException {
        String metodo = ex.getRequestMethod();
        String ruta = ex.getRequestURI().getPath();                 // /tareas o /tareas/3
        String[] partes = ruta.split("/");
        System.out.println(metodo + " " + ruta);

        synchronized (tareas) {                                      // el mapa es compartido por todos los hilos
            if (metodo.equals("GET") && partes.length == 2) {
                responder(ex, 200, listaJson());
            } else if (metodo.equals("GET") && partes.length == 3) {
                Integer id = numero(partes[2]);
                String t = (id == null) ? null : tareas.get(id);
                if (t == null) responder(ex, 404, "{\"error\":\"no existe\"}");
                else responder(ex, 200, tareaJson(id, t));
            } else if (metodo.equals("POST") && partes.length == 2) {
                String texto = new String(ex.getRequestBody().readAllBytes(), StandardCharsets.UTF_8).trim();
                if (texto.isEmpty()) {
                    responder(ex, 400, "{\"error\":\"el texto está vacío\"}");
                } else {
                    int id = siguienteId.getAndIncrement();
                    tareas.put(id, texto);
                    responder(ex, 201, tareaJson(id, texto));
                }
            } else if (metodo.equals("DELETE") && partes.length == 3) {
                Integer id = numero(partes[2]);
                if (id != null && tareas.remove(id) != null) responder(ex, 204, null);
                else responder(ex, 404, "{\"error\":\"no existe\"}");
            } else {
                responder(ex, 405, "{\"error\":\"método no permitido\"}");
            }
        }
    }

    static Integer numero(String s) {
        try {
            return Integer.parseInt(s);
        } catch (NumberFormatException e) {
            return null;
        }
    }

    static String tareaJson(int id, String texto) {
        return "{\"id\":" + id + ",\"texto\":\"" + texto.replace("\"", "\\\"") + "\"}";
    }

    static String listaJson() {
        StringBuilder sb = new StringBuilder("[");
        for (Map.Entry<Integer, String> e : tareas.entrySet()) {
            if (sb.length() > 1) sb.append(",");
            sb.append(tareaJson(e.getKey(), e.getValue()));
        }
        return sb.append("]").toString();
    }

    static void responder(HttpExchange ex, int codigo, String cuerpo) throws IOException {
        if (cuerpo == null) {
            ex.sendResponseHeaders(codigo, -1);                      // sin cuerpo
        } else {
            byte[] bytes = cuerpo.getBytes(StandardCharsets.UTF_8);
            ex.getResponseHeaders().set("Content-Type", "application/json; charset=utf-8");
            ex.sendResponseHeaders(codigo, bytes.length);
            try (OutputStream os = ex.getResponseBody()) {
                os.write(bytes);
            }
        }
        ex.close();
    }
}
```

Lo importante:

- `createContext("/tareas", ...)` dice qué método atiende las peticiones que empiezan por `/tareas`.
- `setExecutor(Executors.newVirtualThreadPerTaskExecutor())`: **cada petición en un hilo virtual**, como el servidor del apartado 5.
- Por eso el mapa `tareas`, compartido, se usa dentro de `synchronized (tareas)`.
- Cada respuesta lleva **su código** (200, 201, 204, 400, 404, 405) y su cuerpo en JSON.

Pruébalo con el navegador: abre `http://localhost:8080/tareas`.

## 7.4 Un cliente HTTP: `HttpClient`

Desde Java 11, `java.net.http.HttpClient` hace peticiones HTTP sin librerías:

| Pieza | Para qué |
|---|---|
| `HttpClient.newHttpClient()` o `HttpClient.newBuilder()...build()` | El cliente. Se crea una vez y se reutiliza |
| `HttpRequest.newBuilder(URI.create(url))` | Empezar una petición |
| `.GET()`, `.POST(cuerpo)`, `.PUT(cuerpo)`, `.DELETE()` | El método |
| `HttpRequest.BodyPublishers.ofString("...")` | Un cuerpo de texto para `POST` y `PUT` |
| `.header("Content-Type", "application/json")` | Una cabecera |
| `.timeout(Duration.ofSeconds(1))` | Tiempo máximo para la respuesta |
| `cliente.send(peticion, HttpResponse.BodyHandlers.ofString())` | Enviar y esperar la respuesta, con el cuerpo como texto |
| `respuesta.statusCode()`, `respuesta.body()`, `respuesta.headers()` | Leer la respuesta |

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

public class ClienteTareas {
    static final String BASE = "http://localhost:8080/tareas";
    static final HttpClient cliente = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(3))
            .build();

    public static void main(String[] args) throws IOException, InterruptedException {
        // GET: consultar
        mostrar(cliente.send(HttpRequest.newBuilder(URI.create(BASE)).GET().build(),
                HttpResponse.BodyHandlers.ofString()));

        // POST: crear (el cuerpo es el texto de la tarea)
        HttpRequest post = HttpRequest.newBuilder(URI.create(BASE))
                .header("Content-Type", "text/plain; charset=utf-8")
                .POST(HttpRequest.BodyPublishers.ofString("Repasar UDP"))
                .build();
        mostrar(cliente.send(post, HttpResponse.BodyHandlers.ofString()));

        // GET de una que existe y de otra que no
        mostrar(cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/3")).build(), HttpResponse.BodyHandlers.ofString()));
        mostrar(cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/99")).build(), HttpResponse.BodyHandlers.ofString()));

        // DELETE
        mostrar(cliente.send(HttpRequest.newBuilder(URI.create(BASE + "/1")).DELETE().build(), HttpResponse.BodyHandlers.ofString()));
        mostrar(cliente.send(HttpRequest.newBuilder(URI.create(BASE)).GET().build(), HttpResponse.BodyHandlers.ofString()));
    }

    static void mostrar(HttpResponse<String> r) {
        System.out.println(r.request().method() + " " + r.uri().getPath() + " -> " + r.statusCode() + " " + r.body());
    }
}
```

```text
GET /tareas -> 200 [{"id":1,"texto":"Estudiar sockets"},{"id":2,"texto":"Hacer el boletín"}]
POST /tareas -> 201 {"id":3,"texto":"Repasar UDP"}
GET /tareas/3 -> 200 {"id":3,"texto":"Repasar UDP"}
GET /tareas/99 -> 404 {"error":"no existe"}
DELETE /tareas/1 -> 204 
GET /tareas -> 200 [{"id":2,"texto":"Hacer el boletín"},{"id":3,"texto":"Repasar UDP"}]
```

!!! tip "Errores de red al hacer peticiones"
    - `ConnectException`: no hay nadie escuchando en ese puerto (el servidor está caído).
    - `HttpTimeoutException`: el servidor no ha respondido en el tiempo del `.timeout(...)`.
    - Un **404** o un **500** **no** son excepciones: la petición ha llegado y el servidor ha respondido. Se miran con `statusCode()`.

!!! note "Herramientas para probar una API"
    **Postman** (y alternativas como Bruno, Insomnia o el cliente HTTP de IntelliJ) envía peticiones HTTP a mano y muestra la respuesta completa. Trabaja en la **capa 7**: el sistema operativo se encarga de TCP e IP. También vale `curl` desde la terminal: `curl -i http://localhost:8080/tareas`.

## Preguntas de repaso

1. ¿Sobre qué protocolo de transporte funciona HTTP?
2. ¿Qué método usarías para crear una tarea? ¿Y para borrarla?
3. ¿Qué significa un 201? ¿Y un 404? ¿Y un 500? ¿De quién es la culpa en cada caso?
4. En el servidor de tareas, ¿por qué el mapa se usa dentro de `synchronized`?
5. ¿Lanza una excepción `HttpClient` cuando el servidor responde 404? ¿Cuándo lanza una?
