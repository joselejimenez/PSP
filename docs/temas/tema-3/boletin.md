# Boletín del Tema 3

Ocho ejercicios básicos, dos por bloque: uno sencillo (★) y otro algo más completo (★★). Cada uno practica **una cosa**. Para ejercicios más largos, del estilo del examen, ve a los [ejercicios tipo examen](ejercicios-examen.md).

!!! info "Para probar"
    - Arranca siempre **primero el servidor** y después el cliente.
    - Si sale `Address already in use`, tienes un servidor de antes todavía en marcha: páralo.
    - En VS Code puedes tener dos terminales abiertas a la vez, una para cada programa.

## Bloque A · Sockets TCP

### A1. El servidor de la hora ★

Escribe `ServidorHora`, que escucha en el puerto **5100**. Cada vez que se conecta un cliente, le envía la fecha y hora actuales con el formato `dd/MM/yyyy HH:mm:ss`, cierra la conexión y espera al siguiente.

Escribe `ClienteHora`, que se conecta, lee la línea y la muestra:

```text
El servidor dice que son las 21/12/2026 19:18:08
```

¿Qué pasa si ejecutas el cliente sin el servidor arrancado?

### A2. Adivina el número ★★

El servidor (puerto **5200**) piensa un número del 1 al 100 para cada cliente. El protocolo es:

| Quién | Mensaje |
|---|---|
| Servidor, al conectar | `PIENSO UN NUMERO DEL 1 AL 100` |
| Cliente | un número |
| Servidor | `MAYOR`, `MENOR` o `ACIERTO n` (n = intentos) |
| Servidor, si no es un número | `ERROR no es un numero` |

1. Escribe el servidor, **iterativo** de momento.
2. Escribe un `JugadorAdivina` que juegue **solo**, sin teclado: que acierte en pocos intentos partiendo el intervalo por la mitad (búsqueda binaria).

```text
Jugador: era el 82 -> ACIERTO 6
```

## Bloque B · Servidor multihilo

### B1. Adivina, para todos ★

Convierte el servidor de A2 en **multihilo con hilos virtuales**, sacando la partida a una clase `Partida implements Runnable`. Además, el servidor cuenta las partidas **ganadas por todos los jugadores** en un contador compartido.

Pruébalo con un programa que lance **5 jugadores a la vez**:

```text
Jugador-1: era el 82 -> ACIERTO 6
Jugador-2: era el 10 -> ACIERTO 6
Jugador-4: era el 61 -> ACIERTO 7
Jugador-5: era el 30 -> ACIERTO 7
Jugador-3: era el 94 -> ACIERTO 4
```

¿Qué tipo tiene que tener el contador de partidas ganadas? ¿Por qué?

### B2. La sala de juego ★★

La sala (puerto **5300**) solo tiene **3 mesas**: como mucho 3 partidas a la vez. Si llega un cuarto jugador, el servidor le responde `LLENO prueba mas tarde` y cierra.

1. Usa un `Semaphore`. ¿`acquire()` o `tryAcquire()`? ¿Por qué?
2. ¿Dónde va el `release()`?
3. Lanza 5 jugadores a la vez. ¿Cuántos juegan? ¿Sale siempre igual?

```text
Jugador-3: LLENO prueba mas tarde
Jugador-2: LLENO prueba mas tarde
Jugador-1: era el 18 -> ACIERTO 4
Jugador-5: era el 95 -> ACIERTO 6
Jugador-4: era el 5 -> ACIERTO 7
```

## Bloque C · UDP

### C1. Contador de palabras ★

Un servidor UDP (puerto **7100**) recibe un texto y responde con el número de palabras que tiene. Un cliente envía tres textos y muestra las respuestas:

```text
"hola" -> 1 palabras
"programacion de servicios y procesos" -> 5 palabras
"" -> 0 palabras
```

### C2. El dado que pierde mensajes ★★

Te damos un servidor UDP (puerto **7200**) que, cuando recibe `TIRA`, responde con un número del 1 al 6… pero **pierde a propósito el 40 %** de los mensajes:

??? note "DadoUdp.java (te lo damos)"
    ```java
    import java.io.IOException;
    import java.net.DatagramPacket;
    import java.net.DatagramSocket;
    import java.util.concurrent.ThreadLocalRandom;

    // B6: tira un dado, pero "pierde" a propósito el 40 % de los mensajes
    public class DadoUdp {
        public static void main(String[] args) throws IOException {
            try (DatagramSocket socket = new DatagramSocket(7200)) {
                byte[] buffer = new byte[100];
                while (true) {
                    DatagramPacket p = new DatagramPacket(buffer, buffer.length);
                    socket.receive(p);
                    if (ThreadLocalRandom.current().nextInt(100) < 40) {
                        System.out.println("(se pierde un mensaje)");
                        continue;                                     // no respondemos: simulamos la pérdida
                    }
                    byte[] r = String.valueOf(ThreadLocalRandom.current().nextInt(1, 7)).getBytes();
                    socket.send(new DatagramPacket(r, r.length, p.getAddress(), p.getPort()));
                }
            }
        }
    }
    ```

Escribe un cliente que haga **5 tiradas**. Para cada una, espera la respuesta **como mucho 500 ms** y, si no llega, **reintenta hasta 3 veces**. Si a la tercera no hay respuesta, la tirada se da por perdida.

```text
  tirada 2: sin respuesta (intento 1)
Tirada 1: 4
Tirada 2: 6
  tirada 3: sin respuesta (intento 1)
  tirada 3: sin respuesta (intento 2)
Tirada 3: 1
...
```

## Bloque D · HTTP

Para estos ejercicios usa el servidor de tareas del [apartado 7](07-http.md#73-un-servicio-rest-con-el-jdk).

### D1. ¿Cuántas tareas hay? ★

Con `HttpClient`, haz un `GET` a `http://localhost:8080/tareas`, muestra el código de la respuesta y cuenta cuántas tareas hay (pista: cuenta cuántas veces aparece `"id"` en el cuerpo).

```text
Código: 200
Hay 2 tareas
```

### D2. Cambiar una tarea ★★

Amplía el servidor de tareas con `PUT /tareas/{id}`: el cuerpo es el texto nuevo de la tarea.

- Si la tarea existe, cambia su texto y responde **200** con la tarea.
- Si no existe, **404**. Si el texto está vacío, **400**.

Pruébalo con un cliente que cambie la tarea 2 y luego intente cambiar la 99:

```text
PUT /tareas/2 -> 200 {"id":2,"texto":"Hacer el boletín 3"}
PUT /tareas/99 -> 404 {"error":"no existe"}
```

<!-- si-visible: temas/tema-3/boletin-soluciones.md -->
!!! success "Soluciones"
    Las soluciones están en [Boletín del Tema 3: soluciones](boletin-soluciones.md).
<!-- fin -->
