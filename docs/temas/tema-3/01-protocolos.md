# 1. Protocolos, capas y puertos

## 1.1 ¿Qué es un protocolo?

Cuando dos personas hablan por teléfono siguen unas normas sin pensarlo: quien llama saluda, el otro responde, se habla por turnos y al final se despiden. Si cada uno siguiera normas distintas, no se entenderían.

Con los ordenadores pasa lo mismo. Un **protocolo** es el conjunto de normas que definen cómo se comunican dos sistemas en red: **cómo se envían, se reciben y se comprueban los datos** para que los dos extremos se entiendan.

Un protocolo define:

- **El lenguaje**: cómo es cada mensaje (sus campos y qué significa cada uno).
- **Cómo se identifica** cada sistema (por ejemplo, con una dirección IP).
- **La sincronización**: quién habla primero, cuándo se responde.
- **Qué hacer si algo falla**: cómo se detectan y se recuperan los errores.

Para navegar por una web no se usa un solo protocolo, sino **muchos a la vez**, cada uno encargado de una parte del trabajo. Por eso se organizan en **capas**.

## 1.2 El modelo OSI: siete capas

El **modelo OSI** (*Open Systems Interconnection*) se creó para que equipos de fabricantes distintos pudieran comunicarse. Divide la comunicación en **7 capas**. Cada capa se ocupa de una parte del trabajo y se apoya en la de debajo.

| Capa | Nombre | Qué hace | Ejemplos |
|---|---|---|---|
| 7 | Aplicación | Los servicios que usan los programas | HTTP, HTTPS, FTP, DNS |
| 6 | Presentación | Cómo se codifican, comprimen o cifran los datos | JSON, TLS |
| 5 | Sesión | Abrir y mantener una conversación | Inicio de un WebSocket |
| 4 | Transporte | Que los datos lleguen bien y al programa correcto | **TCP, UDP** |
| 3 | Red | Encontrar el camino hasta el destino | **IP**, ICMP (`ping`) |
| 2 | Enlace | Enviar entre dos equipos vecinos | Ethernet, Wi-Fi |
| 1 | Física | Transmitir los bits | Cables, ondas de radio |

Cada capa trabaja con su propia unidad de datos: la física con **bits**, la de enlace con **tramas**, la de red con **paquetes** y la de transporte con **segmentos**. Los ordenadores tienen todas las capas; los routers y los switches, solo las de abajo.

### Un ejemplo de principio a fin

Una app de móvil pide la lista de notas a un servidor hecho con Spring Boot:

```text
La app envía  GET /api/notas
  Capa 7  HTTP    → la petición: "dame las notas"
  Capa 4  TCP     → mantiene la conexión y se asegura de que todo llegue
  Capa 3  IP      → lleva el paquete hasta la IP del servidor
  Capa 2  Wi-Fi   → envía la trama al router
  Capa 1  Física  → la señal de radio
```

En el servidor se hace el camino al revés, de la capa 1 a la 7, hasta que Spring Boot recibe la petición.

!!! tip "En este módulo trabajamos en las capas 4 y 7"
    Con **sockets** programaremos en la capa de **transporte** (TCP y UDP). Con **HTTP** y Spring Boot, en la de **aplicación**. Las capas de abajo las hace el sistema operativo por nosotros.

## 1.3 El modelo TCP/IP

El modelo OSI es la referencia teórica. Internet funciona con un modelo más simple, el **TCP/IP**, que junta algunas capas:

| TCP/IP | Equivale en OSI a… | Protocolos |
|---|---|---|
| Aplicación | 7, 6 y 5 | HTTP, HTTPS, DNS, FTP, SMTP |
| Transporte | 4 | TCP, UDP |
| Internet | 3 | IP |
| Acceso a la red | 2 y 1 | Ethernet, Wi-Fi |

## 1.4 Los protocolos que más vamos a usar

### TCP y UDP: la capa de transporte

| | **TCP** | **UDP** |
|---|---|---|
| Conexión | Primero se establece una conexión | Sin conexión: se envía y ya |
| ¿Llegan todos los datos? | Sí: lo que se pierde se reenvía | No se garantiza |
| ¿Llegan en orden? | Sí | No se garantiza |
| Velocidad | Algo más lento | Más rápido |
| Se parece a… | Una **llamada de teléfono**: hasta que el otro no descuelga no se habla, y si no le oyes, te lo repite | Una **carta**: la echas al buzón y no sabes si llega ni en qué orden |
| Se usa en | Webs, APIs REST, correo, transferencia de ficheros | Videollamadas, juegos online, streaming, DNS |

En una videollamada se usa UDP porque es mejor perder un trozo de imagen que esperar a que se reenvíe y que todo vaya con retraso.

### Otros protocolos

- **IP** (capa de red): da a cada equipo una **dirección** y lleva los paquetes hasta su destino.
- **HTTP / HTTPS** (aplicación, sobre TCP): peticiones y respuestas entre un cliente y un servidor web. Por ejemplo, una app que pide `GET https://miapi.com/api/productos`.
- **WebSocket** (aplicación, sobre TCP): mantiene la conexión abierta y los dos lados pueden enviar mensajes cuando quieran. Por ejemplo, un chat en tiempo real.
- **DNS** (aplicación, sobre UDP): traduce nombres como `www.google.com` a direcciones IP. Usa UDP porque los mensajes son muy pequeños.

!!! note "Protocolos seguros: la S del final"
    Muchos protocolos tienen una versión segura que cifra los datos con **TLS**. Se reconocen porque terminan en **S**: HTTP → **HTTPS**, FTP → **FTPS**. La versión segura usa otro puerto.

## 1.5 Los puertos

Una dirección IP identifica un **equipo**. Pero en un mismo equipo puede haber a la vez un servidor web, un servidor de correo y tu programa Java. ¿A cuál va cada mensaje?

Para eso están los **puertos**: un número entre **0 y 65535** que identifica **un servicio concreto dentro de un equipo**. La IP es la dirección del edificio; el puerto, el número del piso.

**IP + puerto** identifican de forma única a un proceso en la red. Se escriben separados por dos puntos: `192.168.1.10:8080`.

| Tipo | Rango | Para qué | Ejemplos |
|---|---|---|---|
| Conocidos | 0 – 1023 | Reservados para protocolos estándar | 80 HTTP, 443 HTTPS, 22 SSH, 21 FTP, 25 SMTP, 53 DNS |
| Registrados | 1024 – 49151 | Aplicaciones habituales | 8080 (Spring Boot por defecto), 3306 (MySQL), 5432 (PostgreSQL) |
| Efímeros | 49152 – 65535 | Los coge el sistema, de forma temporal, para el lado del cliente | 52300 |

Cuando tu navegador se conecta a un servidor Spring Boot, la conexión va **desde un puerto efímero de tu equipo** (por ejemplo, el 52300) **hasta el puerto 8080 del servidor**.

!!! tip "Pruébalo en tu equipo"
    - `netstat -an` (Windows, Linux y macOS) muestra las conexiones abiertas con sus IP y puertos.
    - Abre una web en el navegador y vuelve a ejecutarlo: verás conexiones nuevas al puerto **443**.

## Preguntas de repaso

1. ¿Qué es un protocolo? Pon un ejemplo de la vida real que no sea de informática.
2. ¿En qué capa del modelo OSI está TCP? ¿Y HTTP? ¿Y la dirección IP?
3. ¿Por qué una videollamada usa UDP y una web usa TCP?
4. ¿Qué identifica una dirección IP? ¿Y un puerto? ¿Por qué hacen falta los dos?
5. ¿En qué puerto escucha normalmente un servidor HTTPS? ¿Y una aplicación Spring Boot?
6. ¿Qué tienen en común HTTPS y FTPS?
