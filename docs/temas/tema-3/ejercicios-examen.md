# Ejercicios tipo examen

Estos ejercicios son **como los del examen**: más largos y **sin pasos**. El enunciado dice **qué** tiene que hacer el programa y **qué debe salir**, pero no **cómo**. Parte del trabajo es tuyo: decidir el planteamiento.

!!! tip "Cómo atacarlos"
    1. **Lee el enunciado entero dos veces.** Subraya los verbos («atiende», «limita», «si no responde en…») y los números (puertos, tiempos, cantidades).
    2. **Haz un esquema** antes de escribir código: ¿qué programas hay?, ¿quién es cliente y quién servidor?, ¿TCP o UDP?, ¿qué hilos hay y qué datos comparten?
    3. **Diseña el protocolo** si no te lo dan: qué mensajes, en qué formato y qué responde el servidor.
    4. **Hazlo por partes** y prueba cada una antes de seguir.
    5. Al final, **repasa el enunciado** frase a frase y comprueba que tu programa hace cada cosa.

    Si te atascas en el planteamiento, cada ejercicio tiene una pista plegada. Úsala solo después de haberlo intentado.

## E1 · El banco de la clase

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

Los saldos y las transferencias cambian en cada ejecución; el total, **nunca**.

??? tip "Pista para el planteamiento"
    - Un hilo por cliente (con hilos virtuales).
    - Cada cuenta, un objeto con su saldo. ¿Qué cerrojo protege cada operación?
    - Una transferencia toca **dos** cuentas: dos cerrojos. Repasa el interbloqueo del Tema 2: ¿en qué orden se cogen?

## E2 · La estación meteorológica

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

## E3 · El monitor de servicios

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

## E4 · El acortador de URLs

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
