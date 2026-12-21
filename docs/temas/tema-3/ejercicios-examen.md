# Ejercicios tipo examen

Ocho ejercicios, **dos por bloque**. Son **como los del examen**: más largos y **sin pasos**. El enunciado dice **qué** tiene que hacer el programa y **qué debe salir**, pero no **cómo**. Parte del trabajo es tuyo: decidir el planteamiento.

!!! tip "Cómo atacarlos"
    1. **Lee el enunciado entero dos veces.** Subraya los verbos («atiende», «limita», «si no responde en…») y los números (puertos, tiempos, cantidades).
    2. **Haz un esquema** antes de escribir código: ¿qué programas hay?, ¿quién es cliente y quién servidor?, ¿TCP o UDP?, ¿qué hilos hay y qué datos comparten?
    3. **Diseña el protocolo** si no te lo dan: qué mensajes, en qué formato y qué responde el servidor.
    4. **Hazlo por partes** y prueba cada una antes de seguir.
    5. Al final, **repasa el enunciado** frase a frase y comprueba que tu programa hace cada cosa.

    Si te atascas en el planteamiento, cada ejercicio tiene una pista plegada. Úsala solo después de haberlo intentado.

## Bloque A · Sockets TCP

### E1 · El servidor de ficheros

Programa un **servidor TCP** (puerto **6300**) que comparta los ficheros de texto de una carpeta llamada `compartida`, y un **cliente** que lo pruebe. El servidor puede atender a un cliente detrás de otro.

**El cliente tiene que poder:**

- Pedir la **lista** de ficheros, con el tamaño de cada uno en bytes.
- **Descargar** un fichero y guardarlo en su carpeta `descargas`.
- **Subir** un fichero de varias líneas, que el servidor guarda en `compartida`.
- Despedirse.

**Requisitos:**

- El protocolo lo diseñas tú: de texto, una orden por línea, y cada respuesta empieza por `OK` o por `ERROR` y el motivo. Piensa bien cómo sabe el que recibe **cuántas líneas** le van a llegar, tanto al descargar como al subir.
- Si el fichero no existe, o al subir ya existe uno con ese nombre, es un error; la conexión sigue.
- **Nadie puede leer ni escribir fuera de `compartida`**: un nombre como `../secreto.txt` se rechaza.
- Una orden desconocida es un error, y la conexión sigue.

**Prueba:** con una carpeta `compartida` que tenga `notas.txt` (3 líneas) y `leeme.txt`, el cliente lista, descarga `notas.txt`, sube `apuntes.txt` con 2 líneas y comprueba los errores:

```text
Servidor: OK servidor de ficheros
Ficheros del servidor:
  leeme.txt 15
  notas.txt 26
Descargado notas.txt: 3 lineas en descargas/
SUBE apuntes.txt -> OK guardado 2 lineas
DESCARGA no-esta.txt -> ERROR no existe
DESCARGA ../secreto.txt -> ERROR nombre no permitido
SUBE notas.txt -> ERROR ya existe
BORRA notas.txt -> ERROR orden desconocida
ADIOS -> OK adios
```

??? tip "Pista para el planteamiento"
    - `readLine()` no sabe cuándo termina un fichero. ¿Qué podría enviar el servidor **antes** de las líneas para que el cliente sepa cuántas leer? ¿Y el cliente al subir?
    - Si al subir hay un error (ya existe), ¿qué pasa con las líneas del fichero que el cliente ya ha enviado? Si no las lees, el servidor las tomará como órdenes.
    - Para leer y escribir ficheros: `Files.readAllLines`, `Files.writeString`, `Files.exists`, `Files.list`, `Files.size`.

### E2 · El examen con tiempo

Programa un **servidor TCP** (puerto **6400**) que haga un examen de **5 preguntas** a quien se conecte, y un **alumno automático** que lo pruebe. El servidor puede atender a un alumno detrás de otro.

**Requisitos:**

- Al conectar, el servidor saluda e indica cuántas preguntas hay y el tiempo de cada una.
- Envía las preguntas **de una en una**. Para cada una, el alumno tiene **3 segundos**.
    - Si acierta, `BIEN`. Si falla, `MAL` y la respuesta correcta. No importan mayúsculas ni espacios de más.
    - Si no contesta en 3 segundos, `TIEMPO` y la respuesta correcta, y pasa a la siguiente. **La conexión no se cierra.**
- Una respuesta que llega **tarde** no puede contar para la pregunta siguiente.
- Al final, la nota: `NOTA aciertos/5`.

Las preguntas y sus respuestas van escritas en el código del servidor:

```java
static final String[][] PREGUNTAS = {
        {"¿Qué protocolo de transporte usa HTTP?", "TCP"},
        {"¿Qué clase espera conexiones en el servidor?", "ServerSocket"},
        {"¿Qué método del servidor espera a un cliente?", "accept"},
        {"¿Qué clase envía datagramas?", "DatagramSocket"},
        {"¿Qué código HTTP significa 'no existe'?", "404"}};
```

**Prueba:** el alumno contesta `tcp`, `Socket`, se queda **4 segundos** callado en la tercera y luego envía `accept` (tarde), contesta `" DatagramSocket "` (con espacios) y `404`:

```text
BIENVENIDO 5 preguntas, 3 s para cada una
PREGUNTA 1 ¿Qué protocolo de transporte usa HTTP?
  > tcp
BIEN
PREGUNTA 2 ¿Qué clase espera conexiones en el servidor?
  > Socket
MAL la respuesta era ServerSocket
PREGUNTA 3 ¿Qué método del servidor espera a un cliente?
  (me quedo pensando...)
TIEMPO la respuesta era accept
PREGUNTA 4 ¿Qué clase envía datagramas?
  >  DatagramSocket 
BIEN
PREGUNTA 5 ¿Qué código HTTP significa 'no existe'?
  > 404
BIEN
NOTA 3/5
```

??? tip "Pista para el planteamiento"
    - `readLine()` se queda esperando para siempre. Un `Socket` también tiene `setSoTimeout`, igual que en UDP: ¿qué lanza `readLine()` cuando se acaba el tiempo?
    - El `accept` que llega tarde se queda en el socket y el servidor lo leería como respuesta a la pregunta 4. ¿Cómo puede saber el servidor **a qué pregunta** corresponde cada respuesta? Piensa en el protocolo.

## Bloque B · Servidor multihilo

### E3 · El banco de la clase

El banco de la clase tiene 4 cuentas: `ANA`, `LUIS`, `MARTA` y `PEPE`, con **1000 €** cada una. Programa un **servidor TCP** (puerto **6100**) que permita a **muchos clientes a la vez** consultar saldos, ingresar, retirar y hacer transferencias entre cuentas, y consultar el dinero total del banco.

**Requisitos:**

- El protocolo lo diseñas tú, pero tiene que ser de texto, una orden por línea, y el servidor debe responder siempre empezando por `OK` o por `ERROR` y el motivo.
- No se puede retirar ni transferir más dinero del que hay en la cuenta. Las cantidades tienen que ser enteros positivos. Una transferencia de una cuenta a sí misma es un error.
- **No se puede crear ni perder dinero**, aunque haya muchos clientes operando a la vez sobre las mismas cuentas.
- El servidor **no puede quedarse bloqueado** nunca, aunque dos clientes transfieran a la vez entre las mismas cuentas en sentidos contrarios.

**Prueba:** escribe un programa que lance **10 clientes a la vez**; cada uno hace **100 transferencias** aleatorias de entre 1 y 299 € entre cuentas distintas. Al terminar, muestra el saldo de cada cuenta y el total, que tiene que ser **siempre 4000**, y comprueba un par de órdenes erróneas.

```text
ANA: OK 12
LUIS: OK 136
MARTA: OK 1000
PEPE: OK 2852
Total: OK 4000 (debe ser 4000)
Prueba de error: ERROR misma cuenta
Prueba de error: ERROR cantidad no valida
Transferencias hechas: 871 · rechazadas por saldo: 129
```

??? tip "Pista para el planteamiento"
    - Un hilo por cliente (con hilos virtuales).
    - Cada cuenta, un objeto con su saldo. ¿Qué cerrojo protege cada operación?
    - Una transferencia toca **dos** cuentas: dos cerrojos. Repasa el interbloqueo del Tema 2: ¿en qué orden se cogen?

### E4 · La sala de chat

Programa una **sala de chat**: un **servidor TCP** (puerto **6500**) y un **cliente** para usarla desde el teclado. Pueden estar **muchos usuarios a la vez** y lo que escribe uno **les llega a todos los demás al momento**.

**Requisitos del servidor:**

- Al conectar, pide un nombre. Si está vacío, tiene espacios o empieza por `/`, o si **ya lo usa otro**, es un error y lo vuelve a pedir. Dos usuarios que piden el mismo nombre a la vez no pueden quedarse los dos con él.
- Cuando alguien entra o sale, los demás reciben un aviso: `* ana entra en la sala`.
- Un mensaje normal les llega a todos los demás así: `[ana] hola a todos`.
- Órdenes:
    - `/quien`: los nombres de los que están en la sala, en orden alfabético.
    - `/privado luis texto`: solo le llega a luis, como `(privado de ana) texto`. Si luis no está, error.
    - `/salir`: responde `ADIOS` y sale.
    - Cualquier otra orden que empiece por `/` es un error.
- Si un cliente se desconecta de golpe (cierra la ventana), **sale de la sala igual** y los demás reciben el aviso.

**Requisitos del cliente:** el usuario escribe por teclado, y los mensajes de los demás **aparecen aunque él no esté escribiendo**.

**Prueba:** escribe un programa con 3 usuarios automáticos que entren uno detrás de otro: `ana`; `luis`, que primero intenta llamarse `ana`; y `marta`. Cada uno envía unos mensajes (incluidos un privado, un privado a alguien que no está, `/quien` y una orden que no existe) y al final se muestra lo que ha visto cada uno:

```text
--- Lo que ha visto ana:
  NOMBRE?
  BIENVENIDO ana
  * marta entra en la sala
  * luis entra en la sala
  [marta] buenas
  [luis] hola ana
  EN LA SALA: ana, luis, marta
  * marta sale de la sala
  ADIOS

--- Lo que ha visto luis:
  NOMBRE?
  ERROR nombre ocupado
  NOMBRE?
  BIENVENIDO luis
  [marta] buenas
  (privado de ana) ¿has hecho el E3?
  ERROR pepe no esta en la sala
  * marta sale de la sala
  * ana sale de la sala
  ADIOS

--- Lo que ha visto marta:
  NOMBRE?
  BIENVENIDO marta
  [ana] hola a todos
  * luis entra en la sala
  [luis] hola ana
  ERROR orden desconocida
  ADIOS
```

El orden exacto puede cambiar un poco entre ejecuciones.

??? tip "Pista para el planteamiento"
    - Para enviar un mensaje a todos, el servidor necesita **el canal de salida de cada cliente**. ¿Dónde los guarda? ¿Qué hilos leen y escriben esa estructura?
    - «Comprobar si el nombre está libre» y «apuntarlo» tienen que ir **juntos**. ¿Por qué?
    - El cliente hace dos cosas a la vez: leer el teclado y mostrar lo que llega. ¿Cuántos hilos necesita?
    - ¿Dónde pones el código de «salir de la sala» para que se ejecute también cuando la conexión se corta?

## Bloque C · UDP

### E5 · La estación meteorológica

Una estación tiene **3 sensores** que envían sus lecturas de temperatura a una **central**. Las lecturas son mensajes pequeños, muchos y seguidos: si se pierde alguna no pasa nada. Además, desde cualquier ordenador se puede **consultar** a la central las estadísticas, y esas consultas no pueden perderse.

**Programa:**

- **La central**, que recibe las lecturas en el puerto **7300** y atiende consultas en el puerto **6200**, las dos cosas **a la vez**. Una lectura llega con el formato `SENSOR-1;23.5`; si llega mal formada, se descarta sin que la central se caiga. Las consultas son:
    - `MEDIA <sensor>` y `MAX <sensor>`: la media o el máximo de ese sensor, con dos decimales, o `ERROR sensor desconocido`.
    - `RESUMEN`: de cada sensor, cuántas lecturas, la media y el máximo.
    - `ADIOS`: termina.
- **Los sensores**: un programa con 3 sensores **simultáneos**; cada uno envía **20 lecturas**, una cada 50 ms. El sensor *i* envía en la lectura *k* el valor `20 + i + (k % 5)`, para poder comprobar el resultado.
- **Una consulta** que, cuando han terminado los sensores, pregunte varias cosas a la central.

```text
MEDIA SENSOR-1 -> OK 23.00
MAX SENSOR-3 -> OK 27.00
MEDIA SENSOR-9 -> ERROR sensor desconocido
RESUMEN -> OK SENSOR-1:20/23.00/25.00 SENSOR-2:20/24.00/26.00 SENSOR-3:20/25.00/27.00
ADIOS -> ADIOS
```

??? tip "Pista para el planteamiento"
    - ¿Qué protocolo de transporte para las lecturas? ¿Y para las consultas? Relee lo que dice el enunciado de cada una.
    - La central hace **dos cosas a la vez**: ¿cuántos hilos necesita como mínimo?
    - Los datos de los sensores los escribe un hilo y los leen otros: ¿qué los protege?

### E6 · El ping

Vamos a programar nuestro propio `ping` sobre UDP. Te damos el servidor (puerto **7400**): responde `PONG n` a cada `PING n`, pero **pierde algunos mensajes** y **retrasa las respuestas** entre 0 y 900 ms. Usa siempre la misma secuencia «aleatoria», así que la salida te debería salir parecida a la de abajo.

??? note "ServidorPing.java (te lo damos)"
    ```java
    import java.io.IOException;
    import java.net.DatagramPacket;
    import java.net.DatagramSocket;
    import java.util.Random;

    // TE LO DAMOS. Responde "PONG n" a cada "PING n"... a veces. Pierde el 20 % y retrasa las respuestas
    // entre 0 y 900 ms, así que alguna llega tarde, cuando el cliente ya ha pasado al siguiente ping.
    public class ServidorPing {
        public static void main(String[] args) throws IOException {
            Random azar = new Random(1);                                  // siempre el mismo "azar"
            try (DatagramSocket socket = new DatagramSocket(7400)) {
                System.out.println("Servidor de ping UDP en el puerto 7400");
                while (true) {
                    byte[] buffer = new byte[100];
                    DatagramPacket p = new DatagramPacket(buffer, buffer.length);
                    socket.receive(p);
                    String mensaje = new String(p.getData(), 0, p.getLength());
                    if (!mensaje.startsWith("PING ")) continue;
                    if (azar.nextInt(100) < 20) continue;                 // perdido
                    int retraso = azar.nextInt(900);
                    byte[] respuesta = ("PONG " + mensaje.substring(5)).getBytes();
                    DatagramPacket r = new DatagramPacket(respuesta, respuesta.length, p.getAddress(), p.getPort());
                    Thread.ofVirtual().start(() -> {                       // responder más tarde sin bloquear al resto
                        try {
                            Thread.sleep(retraso);
                            socket.send(r);
                        } catch (Exception e) {
                            // nada
                        }
                    });
                }
            }
        }
    }
    ```

Escribe `Ping`, que envíe **10 pings** numerados, uno detrás de otro.

**Requisitos:**

- Para cada ping espera la respuesta **como mucho 500 ms**. Si llega, muestra lo que ha tardado; si no, `perdido`, y pasa al siguiente.
- Una respuesta que llega **tarde** (de un ping anterior) se descarta y se avisa. **No puede contar como respuesta del ping actual**, ni hacer que el ping actual espere más de 500 ms en total.
- Al final, las estadísticas: enviados, recibidos, perdidos (y su porcentaje), y los tiempos mínimo, medio y máximo de los recibidos.

```text
PING 1: 407 ms
PING 2: 215 ms
PING 3: 5 ms
PING 4: 407 ms
PING 5: perdido
  descartada respuesta tardía: PONG 5
PING 6: perdido
  descartada respuesta tardía: PONG 6
PING 7: perdido
PING 8: 164 ms
PING 9: 93 ms
PING 10: 98 ms
Enviados 10 · recibidos 7 · perdidos 3 (30 %)
Tiempo: mínimo 5 ms · medio 198 ms · máximo 407 ms
```

Los milisegundos cambian en cada ejecución.

??? tip "Pista para el planteamiento"
    - ¿Qué hace `receive()` si llega `PONG 5` mientras esperas el ping 6? ¿Cómo sabes que no es la tuya?
    - Si descartas una respuesta y vuelves a llamar a `receive()` con `setSoTimeout(500)`, el ping 6 podría esperar casi un segundo. ¿Cuánto tiempo le queda de verdad?
    - Para medir: `System.currentTimeMillis()` antes de enviar y al recibir.

## Bloque D · HTTP

### E7 · El monitor de servicios

Una empresa quiere un programa que compruebe cada pocos segundos si sus servicios web funcionan. Te damos un servidor de pruebas con varios servicios que se comportan de forma distinta:

??? note "ServidorPruebas.java (te lo damos)"
    ```java
    import com.sun.net.httpserver.HttpServer;
    import java.io.IOException;
    import java.net.InetSocketAddress;
    import java.util.concurrent.Executors;

    // Servidor de pruebas para el monitor (puerto 8090)
    public class ServidorPruebas {
        public static void main(String[] args) throws IOException {
            HttpServer s = HttpServer.create(new InetSocketAddress(8090), 0);
            s.createContext("/rapido", ex -> { dormir(100); responder(ex, 200, "ok"); });
            s.createContext("/medio", ex -> { dormir(600); responder(ex, 200, "ok"); });
            s.createContext("/lento", ex -> { dormir(3000); responder(ex, 200, "ok"); });
            s.createContext("/error", ex -> responder(ex, 500, "fallo interno"));
            s.createContext("/", ex -> responder(ex, 404, "no existe"));
            s.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
            s.start();
            System.out.println("Servidor de pruebas en http://localhost:8090");
        }

        static void dormir(int ms) {
            try { Thread.sleep(ms); } catch (InterruptedException e) { /* nada */ }
        }

        static void responder(com.sun.net.httpserver.HttpExchange ex, int codigo, String cuerpo) throws IOException {
            byte[] b = cuerpo.getBytes();
            ex.sendResponseHeaders(codigo, b.length);
            try (var os = ex.getResponseBody()) { os.write(b); }
        }
    }
    ```

Escribe `Monitor`, que compruebe estas 6 direcciones **a la vez**:

```text
http://localhost:8090/rapido     http://localhost:8090/medio     http://localhost:8090/lento
http://localhost:8090/error      http://localhost:8090/noexiste  http://localhost:8091/caido
```

**Requisitos:**

- Ninguna comprobación puede tardar más de **1 segundo**.
- Cada dirección se clasifica como: **OK** (código 2xx), **ERROR** (otro código, que se muestra), **TIMEOUT** (no responde a tiempo) o **CAÍDO** (no hay nadie escuchando).
- De cada una se muestra el resultado y lo que ha tardado.
- Al final, un resumen con cuántas hay de cada tipo y el **tiempo total**, que tiene que ser de **algo más de 1 segundo**, no la suma de todos.

```text
http://localhost:8091/caido      CAÍDO         59 ms
http://localhost:8090/noexiste   ERROR 404    183 ms
http://localhost:8090/error      ERROR 500    183 ms
http://localhost:8090/rapido     OK 200       221 ms
http://localhost:8090/medio      OK 200       794 ms
http://localhost:8090/lento      TIMEOUT     1001 ms
OK: 2 · Error: 2 · Timeout: 1 · Caídos: 1 · Tiempo total: 1030 ms
```

??? tip "Pista para el planteamiento"
    - «A la vez» y «tiempo total de algo más de 1 s»: ¿cuántos hilos? ¿Cómo esperas a que terminen todos?
    - ¿Qué excepción da `HttpClient` cuando no responde a tiempo? ¿Y cuando no hay nadie escuchando? ¿Y un 404, es una excepción?
    - Los contadores del resumen los suman varios hilos.

### E8 · El acortador de URLs

Programa un servicio REST (puerto **8095**) que acorte direcciones web, como bit.ly:

| Petición | Respuesta |
|---|---|
| `POST /acortar` con la URL en el cuerpo | `201` y `{"codigo":"c1"}`. Los códigos son `c1`, `c2`… únicos. Si la URL no empieza por `http://` o `https://`, `400` |
| `GET /c1` | `302` con la cabecera `Location` con la URL original, y cuenta una visita. Si el código no existe, `404` |
| `GET /stats` | `200` y las visitas de cada código, por ejemplo `{"c1":3,"c2":0}` |
| Otro método | `405` |

El servicio tiene que aguantar **muchas visitas a la vez** sin perder ninguna.

**Prueba:** escribe un cliente que acorte dos URLs válidas y una inválida, visite `c2` mostrando el código y la cabecera `Location` (sin seguir la redirección), pida un código que no existe, haga **100 visitas a la vez** a `c1` y muestre las estadísticas:

```text
POST https://www.iesrafaelalberti.es -> 201 {"codigo":"c1"}
POST https://github.com -> 201 {"codigo":"c2"}
POST ftp://algo -> 400 {"error":"la URL debe empezar por http:// o https://"}
GET /c2 -> 302 Location: https://github.com
GET /zz -> 404
GET /stats -> {"c1":100,"c2":1}   (c1 debe tener 100)
```

??? tip "Pista para el planteamiento"
    - Puedes hacerlo con el `HttpServer` del JDK, como el servidor de tareas.
    - Para **ver** el 302 en vez de seguirlo, el `HttpClient` tiene una opción de redirecciones.
    - ¿Qué datos comparten las peticiones? ¿Qué pasa con el contador de visitas si llegan 100 a la vez?

<!-- si-visible: temas/tema-3/ejercicios-examen-soluciones.md -->
!!! success "Soluciones"
    Las soluciones están en [Ejercicios tipo examen: soluciones](ejercicios-examen-soluciones.md).
<!-- fin -->
