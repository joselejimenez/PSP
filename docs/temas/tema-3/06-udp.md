# 6. Sockets UDP

## 6.1 TCP frente a UDP en Java

Con **UDP** no hay conexión: cada mensaje es un **datagrama** independiente, que puede llegar, no llegar o llegar desordenado. Por eso el código cambia bastante:

| | TCP | UDP |
|---|---|---|
| Clases | `ServerSocket` y `Socket` | `DatagramSocket` (los dos lados) y `DatagramPacket` (cada mensaje) |
| Conexión | `accept()` y `new Socket(...)` | No hay: cada datagrama lleva la dirección de destino |
| Datos | Flujo de texto: `readLine()` y `println()` | Paquetes de **bytes**: `receive()` y `send()` |
| Si se pierde algo | TCP lo reenvía solo | Se pierde: lo tiene que gestionar tu programa |
| Saber quién envía | El `Socket` ya es de ese cliente | Cada paquete trae su IP y su puerto: `getAddress()` y `getPort()` |

## 6.2 Eco en mayúsculas por UDP

**Servidor:** espera datagramas en el puerto 7000 y responde a quien se los envió con el texto en mayúsculas.

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;

public class EcoUdpServidor {
    public static void main(String[] args) throws IOException {
        try (DatagramSocket socket = new DatagramSocket(7000)) {          // escuchar en el puerto 7000
            System.out.println("Servidor UDP en el puerto 7000");
            byte[] buffer = new byte[1024];
            while (true) {
                DatagramPacket recibido = new DatagramPacket(buffer, buffer.length);
                socket.receive(recibido);                                  // espera un datagrama
                String texto = new String(recibido.getData(), 0, recibido.getLength());
                System.out.println("De " + recibido.getAddress().getHostAddress() + ":" + recibido.getPort()
                        + " -> " + texto);

                byte[] respuesta = texto.toUpperCase().getBytes();
                DatagramPacket envio = new DatagramPacket(respuesta, respuesta.length,
                        recibido.getAddress(), recibido.getPort());        // a quien me lo mandó
                socket.send(envio);
            }
        }
    }
}
```

Los pasos clave:

1. `new DatagramSocket(7000)`: escuchar en el puerto 7000.
2. Un `DatagramPacket` vacío con un **búfer** donde se copiará lo que llegue.
3. `socket.receive(paquete)`: **se bloquea** hasta que llega un datagrama.
4. Convertir los bytes a texto con `new String(datos, 0, longitud)`. Hay que usar `getLength()`: el búfer es de 1024 bytes, pero el mensaje puede ser más corto.
5. Responder con otro `DatagramPacket` dirigido a `getAddress()` y `getPort()` **del paquete recibido**.

**Cliente:** envía dos textos y espera cada respuesta **como mucho 2 segundos**.

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.net.SocketTimeoutException;

public class EcoUdpCliente {
    public static void main(String[] args) throws IOException {
        int puerto = args.length > 0 ? Integer.parseInt(args[0]) : 7000;
        try (DatagramSocket socket = new DatagramSocket()) {               // puerto libre cualquiera
            socket.setSoTimeout(2000);                                     // esperar respuesta como mucho 2 s
            InetAddress servidor = InetAddress.getByName("localhost");

            for (String texto : new String[]{"hola", "udp es rapido"}) {
                byte[] datos = texto.getBytes();
                socket.send(new DatagramPacket(datos, datos.length, servidor, puerto));

                byte[] buffer = new byte[1024];
                DatagramPacket respuesta = new DatagramPacket(buffer, buffer.length);
                try {
                    socket.receive(respuesta);
                    System.out.println("Respuesta: " + new String(respuesta.getData(), 0, respuesta.getLength()));
                } catch (SocketTimeoutException e) {
                    System.out.println("Sin respuesta en 2 s: el datagrama (o la respuesta) se ha perdido");
                }
            }
        }
    }
}
```

```text
Respuesta: HOLA
Respuesta: UDP ES RAPIDO
```

Y si el servidor no está arrancado (o se pierde el datagrama):

```text
Sin respuesta en 2 s: el datagrama (o la respuesta) se ha perdido
Sin respuesta en 2 s: el datagrama (o la respuesta) se ha perdido
```

!!! warning "Sin `setSoTimeout`, el cliente se cuelga"
    Si el datagrama se pierde, `receive()` espera **para siempre**. Con UDP, el cliente **siempre** pone un límite con `setSoTimeout(ms)` y captura `SocketTimeoutException`. Si hace falta, reintenta.

## 6.3 ¿Cuándo UDP?

| Usa UDP cuando… | Ejemplos |
|---|---|
| Los mensajes son pequeños y sueltos | DNS, sensores que envían una lectura cada segundo |
| Importa más la rapidez que perder algún dato | Juegos online, videollamadas, streaming en directo |
| Un dato viejo ya no sirve | La posición de un jugador: si se pierde, llegará otra enseguida |

Si necesitas que llegue **todo** y **en orden** (una transferencia bancaria, un fichero, un chat), usa TCP.

## Preguntas de repaso

1. ¿Qué clases se usan para UDP? ¿Hay `ServerSocket`?
2. ¿Cómo sabe el servidor UDP a quién tiene que responder?
3. ¿Por qué se usa `getLength()` al convertir el datagrama en texto?
4. ¿Qué pasa en un cliente UDP sin `setSoTimeout` si se pierde la respuesta?
5. Pon un ejemplo de aplicación donde usarías UDP y otro donde usarías TCP, y explica por qué.
