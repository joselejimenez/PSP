# Tema 3. Comunicaciones en red

!!! abstract "Resultado de aprendizaje"
    **RA3.** Programa mecanismos de comunicación en red empleando sockets y analizando el escenario de ejecución.

## ¿De qué trata este tema?

En el Tema 1 comunicaste **procesos** de un mismo ordenador y en el Tema 2 coordinaste **hilos** dentro de un mismo programa. En este tema los programas se comunican **a través de la red**: uno puede estar en tu portátil y el otro en un servidor al otro lado del mundo. Aprenderás:

- **Cómo viajan los datos por la red**: protocolos, capas, direcciones IP y puertos.
- **Cómo se organizan las aplicaciones en red**: cliente y servidor.
- **Cómo programarlo en Java**: primero las direcciones y las interfaces de red, después los sockets y, al final, servicios web con HTTP.

Todo lo que aprendiste de hilos lo vas a volver a usar: un servidor tiene que atender a muchos clientes **a la vez**.

## Apartados

| Apartado | Qué aprenderás |
|---|---|
| [1. Protocolos, capas y puertos](01-protocolos.md) | Qué es un protocolo, los modelos OSI y TCP/IP, TCP frente a UDP, y para qué sirven los puertos. |
| [2. Comunicación entre aplicaciones](02-cliente-servidor.md) | Sockets, REST y WebSocket; la arquitectura cliente-servidor y la P2P. |
| [3. Direcciones IP e interfaces de red en Java](03-direcciones-ip.md) | `InetAddress` y `NetworkInterface`: tu IP, la de cualquier dominio y las tarjetas de red de tu equipo. |
| [4. Sockets TCP: cliente y servidor](04-sockets-tcp.md) | `ServerSocket` y `Socket`, el servidor de eco y cómo diseñar un protocolo. |
| [5. Servidor multihilo, hilos virtuales y semáforos](05-servidor-multihilo.md) | Un hilo por cliente, hilos virtuales, datos compartidos y `Semaphore` para limitar clientes. |
| [6. Sockets UDP](06-udp.md) | `DatagramSocket` y `DatagramPacket`, tiempos de espera y cuándo usar UDP. |
| [7. HTTP: clientes y servicios REST](07-http.md) | Métodos y códigos HTTP, `URI`, una API REST con el JDK y `HttpClient`. |
| [8. Servicios REST con Spring Boot](08-spring-boot.md) | La misma API con Spring Boot: controlador, servicio, repositorio, DTO y errores. |
| [9. Desplegar el servicio](09-despliegue.md) | GitHub, Docker y Render, y qué hacer cuando algo no funciona. |

## Ejercicios

| Página | Qué hay |
|---|---|
| [Boletín](boletin.md) | Ocho ejercicios básicos, dos por bloque: sockets TCP, servidor multihilo, UDP y HTTP. |
| [Ejercicios tipo examen](ejercicios-examen.md) | Ocho ejercicios largos, dos por bloque, sin pasos, como los del examen: tú decides el planteamiento. |
