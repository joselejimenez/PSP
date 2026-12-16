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

!!! info "Lo que viene después"
    Sockets TCP (cliente y servidor), servidor multihilo, UDP y servicios web con HTTP.
