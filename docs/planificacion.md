# Planificación del curso

Clase los **miércoles, 3 horas** (63 horas en todo el curso). Todo el código, en Java (JDK 21 o superior).

## Resultados de aprendizaje por tema

| Tema | Resultado de aprendizaje (RA) | Peso | Evaluación |
|---|---|---|---|
| 1. Programación multiproceso | **RA1.** Desarrolla aplicaciones compuestas por varios procesos reconociendo y aplicando principios de programación paralela. | 10 % | 1.ª |
| 2. Programación multihilo | **RA2.** Desarrolla aplicaciones compuestas por varios hilos de ejecución analizando y aplicando librerías específicas del lenguaje de programación. | 35 % | 1.ª |
| 3. Comunicaciones en red | **RA3.** Programa mecanismos de comunicación en red empleando sockets y analizando el escenario de ejecución. | 20 % | 2.ª |
| 4. Generación de servicios en red | **RA4.** Desarrolla aplicaciones que ofrecen servicios en red, utilizando librerías de clases y aplicando criterios de eficiencia y disponibilidad. | 20 % | 2.ª |
| 5. Técnicas de programación segura | **RA5.** Protege las aplicaciones y los datos definiendo y aplicando criterios de seguridad en el acceso, almacenamiento y transmisión de la información. | 15 % | 2.ª |

!!! note "El Tema 3 adelanta parte del RA4"
    Los apartados 7 y 8 del Tema 3 (HTTP, servicios REST y Spring Boot) ya trabajan criterios del RA4: protocolos estándar, librerías para servicios en red, desarrollar y probar un servicio, y probarlo con un cliente. El Tema 4 los amplía.

## 1.ª evaluación · Temas 1 y 2 (RA1 y RA2)

| Fecha | Tema | Contenido |
|---|---|---|
<!-- si-visible: temas/tema-1/practica.md -->
| 14 oct | Tema 1 | Bloque 6: flujos (leer, redirigir, enviar datos), esperar con límite y terminar procesos, `ProcessHandle`, comunicación entre procesos, `startPipeline`. Presentación de la práctica. |
<!-- fin -->
<!-- si-oculto: temas/tema-1/practica.md -->
| 14 oct | Tema 1 | Bloque 6: flujos (leer, redirigir, enviar datos), esperar con límite y terminar procesos, `ProcessHandle`, comunicación entre procesos, `startPipeline`. |
<!-- fin -->
<!-- si-visible: temas/tema-1/practica.md -->
| 21 oct | Tema 1 | Práctica evaluable en clase y prueba corta del tema. |
<!-- fin -->
<!-- si-oculto: temas/tema-1/practica.md -->
| 21 oct | Tema 1 | Repaso, boletín de ejercicios y prueba corta del tema. |
<!-- fin -->
| 28 oct | Tema 2 | Hilos: proceso frente a hilo, `Thread` y `Runnable`, estados, `start`, `join`, `sleep` e `interrupt`, hilos demonio. |
| 4 nov | Tema 2 | Práctica guiada: gestor de descargas. Condición de carrera, sección crítica, `synchronized` y clases atómicas. |
| 11 nov | — | Sin clase (huelga). |
| 18 nov | Tema 2 | [Taller práctico](temas/tema-2/taller.md): condición de carrera, `synchronized` y clases atómicas. |
| 25 nov | Tema 2 | `Lock`, productor-consumidor con `BlockingQueue` e interbloqueo. Comienzo del [taller 2](temas/tema-2/taller-2.md) y del [boletín 2](temas/tema-2/boletin-2.md). |
| 2 dic | Temas 1 y 2 | Clase de repaso (2 h). Primera hora: Tema 2, patrones clave y trabajo en el boletín 2. Segunda hora: Tema 1, planificación y `ProcessBuilder`. Material: [repaso para la prueba](repaso/index.md). |
| 9 dic | — | Prueba de la 1.ª evaluación: Temas 1 y 2. La parte práctica cuenta como práctica evaluable del Tema 2. **Entrega del boletín 2 completo antes de la prueba.** |

!!! info "Qué entró en la prueba de la 1.ª evaluación"
    - **Tema 1** completo.
    - **Tema 2**, apartados 1 a 4 y 6 a 11: hilos, condición de carrera, `synchronized`, clases atómicas, `Lock`, productor-consumidor e interbloqueo.
    - El apartado 5 (ejecutores e hilos virtuales) **no entra**: se verá en la 2.ª evaluación con el Tema 3.

## 2.ª evaluación · Temas 3, 4 y 5 (RA3, RA4 y RA5)

| Fecha | Tema | Contenido |
|---|---|---|
| 16 dic | Tema 3 | Comienzo del Tema 3: [protocolos, capas y puertos](temas/tema-3/01-protocolos.md), [comunicación entre aplicaciones](temas/tema-3/02-cliente-servidor.md) y [direcciones IP en Java](temas/tema-3/03-direcciones-ip.md). |
| 13 ene | Tema 3 | [Sockets TCP](temas/tema-3/04-sockets-tcp.md): servidor de eco, diseño de un protocolo y servidor iterativo. Arranque del [servidor multihilo](temas/tema-3/05-servidor-multihilo.md). [Boletín](temas/tema-3/boletin.md): A1 y A2. |
| 20 ene | Tema 3 | Hilos virtuales y `Semaphore` en el servidor. [UDP](temas/tema-3/06-udp.md). [HTTP y `HttpClient`](temas/tema-3/07-http.md). Boletín: B1, B2, C1, C2 y D1. |
| 27 ene | Tema 3 | API REST con el JDK y con [Spring Boot](temas/tema-3/08-spring-boot.md); [despliegue](temas/tema-3/09-despliegue.md) (lectura). Boletín: D2. [Ejercicios tipo examen](temas/tema-3/ejercicios-examen.md). |
| Por definir | — | **Prueba del Tema 3** (RA3). Fecha por definir, después del 27 de enero. |
| 3 y 10 feb | Tema 4 | Comienzo del Tema 4: generación de servicios en red. |
| 16 feb – 14 may | — | Formación en empresa (FFEOE): sin clase. |
| Desde el 19 may | Temas 4 y 5 | Final del Tema 4 y Tema 5: técnicas de programación segura. |

!!! info "Fechas"
    Las fechas de enero son orientativas. La fecha de la prueba del Tema 3 está por definir. Lo que va después de enero se concretará más adelante.

!!! tip "Para preparar la prueba del Tema 3"
    Haz el [boletín](temas/tema-3/boletin.md) y los [ejercicios tipo examen](temas/tema-3/ejercicios-examen.md). Estos últimos son más largos y sin pasos, como los de la prueba.
