# 2. Comunicación entre aplicaciones

## 2.1 Tres formas de comunicar dos programas

Dos aplicaciones pueden estar en el mismo ordenador o en ordenadores distintos y, aun así, hablar entre ellas a través de la red. Hoy en día hay tres formas principales de hacerlo:

| | **Sockets** | **API REST** | **GraphQL** |
|---|---|---|---|
| Qué es | Un canal directo entre dos programas | Peticiones HTTP a direcciones (URL) con datos en JSON | Peticiones HTTP en las que el cliente dice exactamente qué datos quiere |
| Por debajo | TCP o UDP | HTTP | HTTP |
| Modelo | Conexión abierta: los dos pueden hablar cuando quieran | Petición → respuesta | Petición → respuesta |
| Formato | El que tú decidas (texto, bytes, JSON…) | Normalmente JSON | JSON |
| Dificultad | Alta: lo controlas todo tú | Media | Media-alta |
| Se usa para | Chats, juegos, sensores, streaming | La mayoría de apps web y móviles (altas, bajas, consultas) | Apps con datos complejos o que cambian mucho |

### ¿Cuándo se usa cada una?

| Situación | Lo ideal | Por qué |
|---|---|---|
| Gestión de productos, usuarios, pedidos… | REST | Sencillo, estándar y fácil de mantener |
| Un panel con muchos datos que cambian | GraphQL | Se pide solo lo que hace falta |
| Chat, videojuego, sensores en tiempo real | Sockets o WebSocket | Comunicación directa e instantánea |
| Una app con datos guardados **y** mensajes en vivo | REST + WebSocket | REST para los datos; WebSocket para los avisos en tiempo real |

Una app de mensajería, por ejemplo, combina las dos cosas: usa **REST** para registrarse, iniciar sesión y cargar el historial, y **WebSocket** para que los mensajes nuevos lleguen al instante.

### WebSocket frente a socket TCP

Un **WebSocket** es un socket TCP con un protocolo propio pensado para navegadores:

| | Socket TCP | WebSocket |
|---|---|---|
| Nivel | Bajo (transporte) | Aplicación |
| Qué se envía | Bytes sueltos | Mensajes con estructura |
| ¿Hay que inventar un protocolo? | Sí: tú decides cómo son los mensajes | No: WebSocket ya lo define |
| ¿Se puede usar desde un navegador? | No | Sí |
| ¿Bidireccional? | Sí | Sí |

## 2.2 La arquitectura cliente-servidor

Casi todo en internet sigue el modelo **cliente-servidor**:

- El **servidor** está siempre encendido **esperando peticiones**. Cuando llega una, recibe los datos, la procesa (por ejemplo, consulta una base de datos) y devuelve una respuesta.
- El **cliente** toma la iniciativa: **envía una petición** al servidor y **espera la respuesta**.

```text
   Cliente                         Servidor
  (navegador, app)              (siempre escuchando)
      │   ── petición ──────────▶     │
      │                               │  procesa
      │   ◀────────── respuesta ──    │
```

Lo usan tanto los **sockets** como **REST** y **GraphQL**. La diferencia es el formato: REST usa HTTP, con sus métodos y sus respuestas; con sockets envías bytes y tú decides cómo son los mensajes.

### El servidor tiene que ser multihilo

Un servidor no atiende a un solo cliente: le llegan peticiones de muchos a la vez. Si atendiera de uno en uno, cada cliente tendría que esperar a que terminasen todos los anteriores.

Por eso **los servidores son multihilo**: crean **un hilo por cada petición** que reciben y, cuando la terminan, ese hilo acaba. Es justo lo que aprendiste en el Tema 2, y lo programaremos cuando lleguemos a los sockets.

```text
                 ┌── hilo 1 ── atiende al cliente A
  Servidor ──────┼── hilo 2 ── atiende al cliente B
  (escuchando)   └── hilo 3 ── atiende al cliente C
```

### La alternativa: P2P

En el modelo **P2P** (*peer to peer*, «de igual a igual») no hay servidor: todos los equipos se conectan directamente entre sí y cada uno hace **a la vez de cliente y de servidor**. La ventaja es que no depende de un equipo central: si uno se cae, el resto sigue funcionando. Es lo que usa, por ejemplo, BitTorrent.

| | Cliente-servidor | P2P |
|---|---|---|
| Papeles | Cliente y servidor, diferentes | Todos iguales |
| Si el servidor se cae… | Nadie puede usar el servicio | El resto sigue funcionando |
| Control de los datos | Centralizado en el servidor | Repartido entre todos |
| Ejemplos | Webs, apps, correo | BitTorrent, algunas videollamadas |

## Preguntas de repaso

1. ¿Qué diferencia hay entre comunicar dos programas con sockets y con una API REST?
2. Una app de un banco permite consultar el saldo y avisa al momento cuando llega una transferencia. ¿Qué tecnologías usarías para cada cosa?
3. ¿Quién toma la iniciativa en el modelo cliente-servidor? ¿Qué hace el servidor mientras no le llega nada?
4. ¿Por qué un servidor tiene que ser multihilo? ¿Qué le pasaría a los clientes si no lo fuera?
5. ¿Qué ventaja tiene el modelo P2P frente al cliente-servidor? ¿Y qué inconveniente?
