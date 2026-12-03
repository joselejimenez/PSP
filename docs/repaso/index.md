# Repaso para la prueba · Temas 1 y 2

Material para preparar la prueba del **9 de diciembre**: preguntas rápidas de teoría, ejercicios resueltos para la pizarra y ejercicios para hacer por tu cuenta de los dos temas. Son el tipo de ejercicio que puede salir en la prueba.

!!! info "Qué entra en la prueba"
    - **Tema 1** completo: conceptos, estados, planificación de la CPU y procesos en Java con `ProcessBuilder`.
    - **Tema 2**, apartados 1 a 4 y 6 a 11: hilos, condición de carrera, `synchronized`, clases atómicas, `Lock`, productor-consumidor e interbloqueo. El apartado 5 (hilos virtuales) no entra.
    - La **parte práctica** de la prueba cuenta como práctica evaluable del Tema 2.

!!! tip "Cómo usar esta página"
    - En cada tema: **preguntas rápidas** (respuestas plegadas), **ejercicios en la pizarra** (resueltos) y **ejercicios por tu cuenta** (solución plegada: ábrela solo cuando lo hayas intentado).
    - Después, sigue practicando con los boletines: [boletín del Tema 1](../temas/tema-1/boletin.md), [boletín del Tema 2](../temas/tema-2/boletin.md) y [boletín 2](../temas/tema-2/boletin-2.md).
    - Para practicar con algo más largo: los [ejercicios fundamentales de repaso](ejercicios-fundamentales.md), uno de procesos y otro de hilos.

## Tema 1 · Procesos

### 1.1 Preguntas rápidas

Contesta en una o dos frases. Las respuestas están plegadas.

1. ¿Qué diferencia hay entre un **programa** y un **proceso**?
2. ¿Qué diferencia hay entre programación **concurrente** y **paralela**? ¿Se puede tener concurrencia con un solo núcleo?
3. Un proceso está **en ejecución** y pide leer un fichero. ¿A qué estado pasa? Cuando el disco termina, ¿vuelve directamente a ejecución?
4. ¿Qué significa que un algoritmo de planificación sea **expropiativo**? Pon un ejemplo de uno que lo sea y otro que no.
5. ¿Por qué hay que leer la salida del hijo **antes** de llamar a `waitFor()`?
6. Al construir `new ProcessBuilder("ping -c 3 localhost")`, ¿qué falla?

??? success "Respuestas"
    1. Un **programa** es el fichero con las instrucciones, guardado en disco. Un **proceso** es ese programa **en ejecución**, con su memoria, su PID y su estado. Un mismo programa puede dar lugar a varios procesos.
    2. **Concurrente**: varias tareas avanzan a la vez, aunque se turnen en el mismo núcleo. **Paralela**: se ejecutan realmente al mismo tiempo, en núcleos distintos. Sí: con un núcleo hay concurrencia (el sistema reparte turnos), pero no paralelismo.
    3. Pasa a **bloqueado** (en espera). Cuando el disco termina, pasa a **listo**, no a ejecución: tiene que esperar a que el planificador le vuelva a dar la CPU.
    4. Que el sistema puede **quitarle la CPU** a un proceso antes de que termine. Expropiativos: Round Robin, SRTF. No expropiativos: FCFS, SJF.
    5. Porque la tubería entre los dos tiene un tamaño limitado. Si el hijo escribe mucho y nadie lee, se queda bloqueado esperando; si a la vez el padre está en `waitFor()`, ninguno avanza nunca.
    6. Java busca un programa que se llame literalmente «ping -c 3 localhost». El comando va **troceado**: `new ProcessBuilder("ping", "-c", "3", "localhost")`.

### 1.2 En la pizarra

#### P1 · Planificación con llegadas

| Proceso | Llegada | Ráfaga |
|---|---|---|
| P1 | 0 ms | 5 ms |
| P2 | 1 ms | 3 ms |
| P3 | 2 ms | 1 ms |
| P4 | 4 ms | 2 ms |

Dibuja el diagrama de Gantt con **FCFS**, **SJF no expropiativo** y **Round Robin con quantum de 2 ms**, y calcula el tiempo de retorno y de espera de cada proceso.

Las dos fórmulas que hay que saber:

- **Retorno** = instante en que termina − instante en que llega.
- **Espera** = retorno − ráfaga (el tiempo que ha pasado en la cola sin usar la CPU).

**FCFS**

Se atienden por orden de llegada, cada uno hasta que termina.

<div class="gantt">
<div class="g-fila"><span class="g-etq">CPU</span><div class="g-pista">
<div class="g-barra c1" style="left:0.000%;width:45.455%">P1</div>
<div class="g-barra c2" style="left:45.455%;width:27.273%">P2</div>
<div class="g-barra c3" style="left:72.727%;width:9.091%">P3</div>
<div class="g-barra c4" style="left:81.818%;width:18.182%">P4</div>
</div></div>
<div class="g-eje"><span style="left:0.000%">0</span><span style="left:45.455%">5</span><span style="left:72.727%">8</span><span style="left:81.818%">9</span><span style="left:100.000%">11</span></div>
</div>

| Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
|---|---|---|---|
| P1 | 5 | 5 | 0 |
| P2 | 8 | 7 | 4 |
| P3 | 9 | 7 | 6 |
| P4 | 11 | 7 | 5 |
| **Media** | | **6,5 ms** | **3,75 ms** |

**SJF no expropiativo**

Cuando la CPU queda libre, entra el que **menos ráfaga** tenga **de los que ya han llegado**. En el instante 0 solo ha llegado P1, así que entra él aunque sea el más largo. En el 5 ya están todos: va primero P3 (1), luego P4 (2) y por último P2 (3).

<div class="gantt">
<div class="g-fila"><span class="g-etq">CPU</span><div class="g-pista">
<div class="g-barra c1" style="left:0.000%;width:45.455%">P1</div>
<div class="g-barra c3" style="left:45.455%;width:9.091%">P3</div>
<div class="g-barra c4" style="left:54.545%;width:18.182%">P4</div>
<div class="g-barra c2" style="left:72.727%;width:27.273%">P2</div>
</div></div>
<div class="g-eje"><span style="left:0.000%">0</span><span style="left:45.455%">5</span><span style="left:54.545%">6</span><span style="left:72.727%">8</span><span style="left:100.000%">11</span></div>
</div>

| Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
|---|---|---|---|
| P1 | 5 | 5 | 0 |
| P2 | 11 | 10 | 7 |
| P3 | 6 | 4 | 3 |
| P4 | 8 | 4 | 2 |
| **Media** | | **5,75 ms** | **3 ms** |

**Round Robin, quantum 2 ms**

Cada proceso usa la CPU **como mucho 2 ms** y, si no ha terminado, vuelve al final de la cola. Si alguien llega justo cuando otro agota el quantum, el que llega entra antes en la cola.

| Instante | Qué pasa | Cola después |
|---|---|---|
| 0 | Entra P1 | — |
| 2 | P1 agota su quantum (le quedan 3). Han llegado P2 y P3, que entran antes que P1 | P2, P3, P1 |
| 4 | P2 agota su quantum (le queda 1). Llega P4, que entra antes que P2 | P3, P1, P4, P2 |
| 5 | P3 termina (solo necesitaba 1 ms) | P1, P4, P2 |
| 7 | P1 agota su quantum (le queda 1) | P4, P2, P1 |
| 9 | P4 termina | P2, P1 |
| 10 | P2 termina | P1 |
| 11 | P1 termina | — |

<div class="gantt">
<div class="g-fila"><span class="g-etq">CPU</span><div class="g-pista">
<div class="g-barra c1" style="left:0.000%;width:18.182%">P1</div>
<div class="g-barra c2" style="left:18.182%;width:18.182%">P2</div>
<div class="g-barra c3" style="left:36.364%;width:9.091%">P3</div>
<div class="g-barra c1" style="left:45.455%;width:18.182%">P1</div>
<div class="g-barra c4" style="left:63.636%;width:18.182%">P4</div>
<div class="g-barra c2" style="left:81.818%;width:9.091%">P2</div>
<div class="g-barra c1" style="left:90.909%;width:9.091%">P1</div>
</div></div>
<div class="g-eje"><span style="left:0.000%">0</span><span style="left:18.182%">2</span><span style="left:36.364%">4</span><span style="left:45.455%">5</span><span style="left:63.636%">7</span><span style="left:81.818%">9</span><span style="left:90.909%">10</span><span style="left:100.000%">11</span></div>
</div>

| Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
|---|---|---|---|
| P1 | 11 | 11 | 6 |
| P2 | 10 | 9 | 6 |
| P3 | 5 | 3 | 2 |
| P4 | 9 | 5 | 3 |
| **Media** | | **7 ms** | **4,25 ms** |

**Conclusión:** SJF da la menor espera media, pero al proceso largo (P2) le toca esperar más. Round Robin es el más equitativo: P3 termina en el instante 5 en vez del 9 de FCFS, a cambio de más cambios de contexto.

#### P2 · El patrón de `ProcessBuilder`

Casi todos los ejercicios de procesos siguen los mismos cuatro pasos. El hijo calcula el cuadrado de un número y el padre recoge el resultado:

```java
public class Cuadrado {
    public static void main(String[] args) {
        try {
            int n = Integer.parseInt(args[0]);
            System.out.println(n * n);                  // el resultado va a la salida estándar
            System.exit(0);
        } catch (NumberFormatException e) {
            System.err.println("'" + args[0] + "' no vale: tiene que ser un entero");   // el error, a la salida de errores
            System.exit(1);
        }
    }
}
```

```java
import java.io.BufferedReader;
import java.io.IOException;

public class PadreCuadrado {
    public static void main(String[] args) throws IOException, InterruptedException {
        String cp = System.getProperty("java.class.path");

        // 1. Preparar el comando troceado y arrancar el hijo
        ProcessBuilder pb = new ProcessBuilder("java", "-cp", cp, "Cuadrado", "7");
        Process hijo = pb.start();

        // 2. Leer lo que escribe el hijo (ANTES de waitFor)
        String resultado;
        try (BufferedReader br = hijo.inputReader()) {
            resultado = br.readLine();
        }

        // 3. Esperar a que termine y recoger el código de salida
        int codigo = hijo.waitFor();

        // 4. Usar el resultado
        if (codigo == 0) {
            System.out.println("El hijo " + hijo.pid() + " dice que 7 al cuadrado es " + resultado);
        } else {
            System.out.println("El hijo ha fallado con código " + codigo);
        }
    }
}
```

```text
El hijo 261 dice que 7 al cuadrado es 49
```

| Paso | Qué se hace | Con qué |
|---|---|---|
| 1 | Preparar el comando **troceado** y arrancar el hijo | `new ProcessBuilder(...)`, `start()` |
| 2 | Leer lo que escribe el hijo | `inputReader()` (salida) y `errorReader()` (errores) |
| 3 | Esperar a que termine | `waitFor()`, que devuelve el código de salida |
| 4 | Usar el resultado | 0 = todo bien; otro número = error |

!!! tip "Para no olvidarlo"
    - El hijo **devuelve datos** escribiéndolos con `println`, y **avisa de si ha ido bien** con `System.exit(código)`.
    - `"java", "-cp", cp, "Clase"` lanza otra clase Java nuestra; `cp` sale de `System.getProperty("java.class.path")`.
    - Si solo quieres ver la salida del hijo en tu consola, sin leerla, usa `inheritIO()`.

### 1.3 Por tu cuenta

#### R1 · Planificación ★★

| Proceso | Llegada | Ráfaga |
|---|---|---|
| P1 | 0 ms | 4 ms |
| P2 | 1 ms | 5 ms |
| P3 | 2 ms | 2 ms |
| P4 | 3 ms | 1 ms |

1. Dibuja el Gantt con FCFS, SJF no expropiativo y Round Robin (quantum 2 ms).
2. Calcula el retorno y la espera de cada proceso y las medias.
3. ¿Qué algoritmo da menor espera media? ¿A qué proceso perjudica?

??? success "Solución de R1"
    **FCFS**

    <div class="gantt">
    <div class="g-fila"><span class="g-etq">CPU</span><div class="g-pista">
    <div class="g-barra c1" style="left:0.000%;width:33.333%">P1</div>
    <div class="g-barra c2" style="left:33.333%;width:41.667%">P2</div>
    <div class="g-barra c3" style="left:75.000%;width:16.667%">P3</div>
    <div class="g-barra c4" style="left:91.667%;width:8.333%">P4</div>
    </div></div>
    <div class="g-eje"><span style="left:0.000%">0</span><span style="left:33.333%">4</span><span style="left:75.000%">9</span><span style="left:91.667%">11</span><span style="left:100.000%">12</span></div>
    </div>

    | Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
    |---|---|---|---|
    | P1 | 4 | 4 | 0 |
    | P2 | 9 | 8 | 3 |
    | P3 | 11 | 9 | 7 |
    | P4 | 12 | 9 | 8 |
    | **Media** | | **7,5 ms** | **4,5 ms** |

    **SJF no expropiativo.** En el instante 4 termina P1 y ya han llegado los demás: entra P4 (1), luego P3 (2) y por último P2 (5).

    <div class="gantt">
    <div class="g-fila"><span class="g-etq">CPU</span><div class="g-pista">
    <div class="g-barra c1" style="left:0.000%;width:33.333%">P1</div>
    <div class="g-barra c4" style="left:33.333%;width:8.333%">P4</div>
    <div class="g-barra c3" style="left:41.667%;width:16.667%">P3</div>
    <div class="g-barra c2" style="left:58.333%;width:41.667%">P2</div>
    </div></div>
    <div class="g-eje"><span style="left:0.000%">0</span><span style="left:33.333%">4</span><span style="left:41.667%">5</span><span style="left:58.333%">7</span><span style="left:100.000%">12</span></div>
    </div>

    | Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
    |---|---|---|---|
    | P1 | 4 | 4 | 0 |
    | P2 | 12 | 11 | 6 |
    | P3 | 7 | 5 | 3 |
    | P4 | 5 | 2 | 1 |
    | **Media** | | **5,5 ms** | **2,5 ms** |

    **Round Robin, quantum 2.** En el instante 2, P1 agota su quantum y la cola queda P2, P3, P1. En el 4, P2 agota el suyo; P4 ya había llegado (en el 3), así que la cola queda P3, P1, P4, P2. P3 termina en el 6, P1 en el 8, P4 en el 9 y P2, ya solo, en el 12.

    <div class="gantt">
    <div class="g-fila"><span class="g-etq">CPU</span><div class="g-pista">
    <div class="g-barra c1" style="left:0.000%;width:16.667%">P1</div>
    <div class="g-barra c2" style="left:16.667%;width:16.667%">P2</div>
    <div class="g-barra c3" style="left:33.333%;width:16.667%">P3</div>
    <div class="g-barra c1" style="left:50.000%;width:16.667%">P1</div>
    <div class="g-barra c4" style="left:66.667%;width:8.333%">P4</div>
    <div class="g-barra c2" style="left:75.000%;width:25.000%">P2</div>
    </div></div>
    <div class="g-eje"><span style="left:0.000%">0</span><span style="left:16.667%">2</span><span style="left:33.333%">4</span><span style="left:50.000%">6</span><span style="left:66.667%">8</span><span style="left:75.000%">9</span><span style="left:100.000%">12</span></div>
    </div>

    | Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
    |---|---|---|---|
    | P1 | 8 | 8 | 4 |
    | P2 | 12 | 11 | 6 |
    | P3 | 6 | 4 | 2 |
    | P4 | 9 | 6 | 5 |
    | **Media** | | **7,25 ms** | **4,25 ms** |

    **3.** SJF, con 2,5 ms de espera media. Perjudica a P2, el más largo: es el último en terminar y espera 6 ms.

#### R2 · Tres tablas de multiplicar a la vez ★★

1. Crea `Tabla`: recibe un número por argumento y escribe su tabla de multiplicar del 1 al 10 (`3 x 1 = 3`…). Si el argumento no es un número, escribe el motivo en la **salida de errores** y termina con código **1**.
2. Crea `PadreTablas`: lanza **a la vez** tres hijos con los argumentos `3`, `7` y `hola`. Primero arranca los tres y después recoge los resultados.
3. De cada hijo muestra cuántas líneas ha escrito y la última, o, si ha fallado, el código de salida y el mensaje de error.

Salida esperada:

```text
Tabla del 3: 10 líneas, la última es «3 x 10 = 30»
Tabla del 7: 10 líneas, la última es «7 x 10 = 70»
Tabla del hola: error (código 1): 'hola' no vale: tiene que ser un entero
```

4. ¿Por qué se guardan los `Process` en un array en lugar de esperar a cada hijo nada más arrancarlo?

??? success "Solución de R2"
    ```java
    public class Tabla {
        public static void main(String[] args) {
            int n;
            try {
                n = Integer.parseInt(args[0]);
            } catch (NumberFormatException e) {
                System.err.println("'" + args[0] + "' no vale: tiene que ser un entero");
                System.exit(1);
                return;
            }
            for (int i = 1; i <= 10; i++) {
                System.out.println(n + " x " + i + " = " + (n * i));
            }
        }
    }
    ```

    ```java
    import java.io.BufferedReader;
    import java.io.IOException;

    public class PadreTablas {
        public static void main(String[] args) throws IOException, InterruptedException {
            String cp = System.getProperty("java.class.path");
            String[] numeros = {"3", "7", "hola"};
            Process[] hijos = new Process[numeros.length];

            // 1. Lanzar los tres hijos a la vez, sin esperar entre uno y otro
            for (int i = 0; i < numeros.length; i++) {
                hijos[i] = new ProcessBuilder("java", "-cp", cp, "Tabla", numeros[i]).start();
            }

            // 2. Recoger los resultados de cada uno
            for (int i = 0; i < hijos.length; i++) {
                int lineas = 0;
                String ultima = "";
                try (BufferedReader br = hijos[i].inputReader()) {
                    String linea;
                    while ((linea = br.readLine()) != null) {
                        lineas++;
                        ultima = linea;
                    }
                }
                String error = "";
                try (BufferedReader br = hijos[i].errorReader()) {
                    String linea = br.readLine();
                    if (linea != null) {
                        error = linea;
                    }
                }
                int codigo = hijos[i].waitFor();

                if (codigo == 0) {
                    System.out.println("Tabla del " + numeros[i] + ": " + lineas + " líneas, la última es «" + ultima + "»");
                } else {
                    System.out.println("Tabla del " + numeros[i] + ": error (código " + codigo + "): " + error);
                }
            }
        }
    }
    ```

    **4.** Si esperases a cada hijo justo después de arrancarlo, se ejecutarían uno detrás de otro. Guardándolos en un array, los tres trabajan a la vez y el padre los recoge después.

#### R3 · El vigilante ★★★

1. Crea `Dormilon`: recibe un número de segundos, escribe «Me duermo N s», duerme ese tiempo y escribe «Me despierto».
2. Crea `Vigilante` con un método `vigilar(int segundos)` que lance un `Dormilon` con `inheritIO()` y lo espere **como mucho 2 segundos** con `waitFor(2, TimeUnit.SECONDS)`.
    - Si termina a tiempo, muestra su código de salida con `exitValue()`.
    - Si no, lo termina con `destroy()`, espera a que muera y comprueba con `isAlive()` que ya no está vivo.
3. En el `main`, llama a `vigilar(1)` y a `vigilar(5)`.

Salida esperada:

```text
Me duermo 1 s
Me despierto
Vigilante: terminó a tiempo con código 0
Me duermo 5 s
Vigilante: tarda demasiado, lo termino
Vigilante: ¿sigue vivo? false
```

4. ¿Qué devuelve `waitFor(2, TimeUnit.SECONDS)`? ¿En qué se diferencia de `waitFor()` sin argumentos?

??? success "Solución de R3"
    ```java
    public class Dormilon {
        public static void main(String[] args) throws InterruptedException {
            int segundos = Integer.parseInt(args[0]);
            System.out.println("Me duermo " + segundos + " s");
            Thread.sleep(segundos * 1000L);
            System.out.println("Me despierto");
        }
    }
    ```

    ```java
    import java.io.IOException;
    import java.util.concurrent.TimeUnit;

    public class Vigilante {
        static void vigilar(int segundos) throws IOException, InterruptedException {
            String cp = System.getProperty("java.class.path");
            Process hijo = new ProcessBuilder("java", "-cp", cp, "Dormilon", String.valueOf(segundos))
                    .inheritIO()                                // la salida del hijo sale en nuestra consola
                    .start();

            boolean terminado = hijo.waitFor(2, TimeUnit.SECONDS);   // espero como mucho 2 segundos
            if (terminado) {
                System.out.println("Vigilante: terminó a tiempo con código " + hijo.exitValue());
            } else {
                System.out.println("Vigilante: tarda demasiado, lo termino");
                hijo.destroy();
                hijo.waitFor();                                 // esperar a que muera de verdad
                System.out.println("Vigilante: ¿sigue vivo? " + hijo.isAlive());
            }
        }

        public static void main(String[] args) throws IOException, InterruptedException {
            vigilar(1);
            vigilar(5);
        }
    }
    ```

    **4.** `waitFor(2, TimeUnit.SECONDS)` devuelve un `boolean`: `true` si el hijo terminó dentro del tiempo y `false` si no. `waitFor()` sin argumentos espera lo que haga falta y devuelve el **código de salida**. Por eso, con límite, el código se pide aparte con `exitValue()`.

## Tema 2 · Hilos

### 2.1 Preguntas rápidas

1. ¿Qué comparten los hilos de un mismo proceso y qué tiene cada uno para él solo?
2. ¿Qué diferencia hay entre llamar a `start()` y a `run()`?
3. ¿Para qué sirve `join()`? ¿Qué pasa si el `main` imprime un resultado sin hacer `join()` de los hilos?
4. ¿Qué es una **condición de carrera**? ¿Por qué `cuenta++` no es seguro con varios hilos?
5. ¿Qué es una **sección crítica**? ¿Qué pasa si cada hilo usa un cerrojo distinto en su `synchronized`?
6. ¿Cuándo usarías un `AtomicInteger` en lugar de `synchronized`?
7. ¿Por qué el `unlock()` de un `ReentrantLock` va siempre en un `finally`? ¿Qué aporta `tryLock()`?
8. En un productor-consumidor con `BlockingQueue`, ¿qué hacen `put()` y `take()` cuando la cola está llena o vacía? ¿Cuántos avisos `"FIN"` hacen falta con tres consumidores?
9. ¿Qué es un **interbloqueo**? ¿Cuál es la forma más sencilla de evitarlo?

??? success "Respuestas"
    1. Comparten la memoria del proceso: los objetos, los campos `static` y los ficheros abiertos. Cada hilo tiene su propia **pila** (variables locales y parámetros) y su contador de programa.
    2. `start()` crea un hilo nuevo, que ejecuta `run()` a la vez que el resto. Llamar a `run()` directamente lo ejecuta en el **mismo** hilo, como un método normal: no hay concurrencia.
    3. `join()` hace que el hilo que lo llama espere a que el otro termine. Sin `join()`, el `main` puede imprimir antes de que los hilos hayan acabado y mostrar un resultado incompleto.
    4. Ocurre cuando varios hilos usan el mismo dato a la vez y el resultado depende de quién llegue antes. `cuenta++` son tres pasos (leer, sumar, escribir): dos hilos pueden leer el mismo valor y se pierde una suma.
    5. Es el trozo de código que toca el dato compartido y que solo debe ejecutar un hilo a la vez. Si cada hilo usa un cerrojo distinto, no se excluyen entre sí y la condición de carrera sigue.
    6. Cuando lo único que hay que proteger es **una variable** con una operación sencilla (sumar, incrementar). Si hay que hacer varias cosas juntas (comprobar y luego restar, tocar dos variables), hace falta `synchronized`.
    7. Porque si salta una excepción entre `lock()` y `unlock()`, el cerrojo se quedaría cogido para siempre; el `finally` se ejecuta siempre. `tryLock()` permite **no esperar** (o esperar con un límite) si el cerrojo está ocupado, cosa que `synchronized` no sabe hacer.
    8. `put()` espera si la cola está llena y `take()` espera si está vacía. Hacen falta **tres** `"FIN"`, uno por consumidor, y los pone quien sabe que todos los productores han terminado (normalmente el `main`, tras sus `join()`).
    9. Dos o más hilos se esperan entre sí para siempre: cada uno tiene un cerrojo y espera el que tiene el otro. Se evita cogiendo los cerrojos **siempre en el mismo orden**.

### 2.2 En la pizarra

#### P3 · Condición de carrera y sus dos soluciones

Cuatro taquillas venden 10 000 entradas cada una a 5 € y suman en el mismo `total`:

```java
public class Recaudacion {
    static int total = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread[] taquillas = new Thread[4];
        for (int i = 0; i < 4; i++) {
            taquillas[i] = new Thread(() -> {
                for (int j = 0; j < 10_000; j++) {
                    total += 5;                         // cada entrada cuesta 5 €
                }
            });
            taquillas[i].start();
        }
        for (Thread t : taquillas) {
            t.join();
        }
        System.out.println("Recaudado: " + total + " € (esperado 200000 €)");
    }
}
```

```text
Recaudado: 169740 € (esperado 200000 €)
```

Sale menos de lo esperado, y distinto en cada ejecución: `total += 5` es leer, sumar y escribir, y dos taquillas pueden leer el mismo valor.

=== "Solución 1: synchronized"

    ```java
    public class RecaudacionSync {
        static int total = 0;
        static final Object cerrojo = new Object();

        public static void main(String[] args) throws InterruptedException {
            Thread[] taquillas = new Thread[4];
            for (int i = 0; i < 4; i++) {
                taquillas[i] = new Thread(() -> {
                    for (int j = 0; j < 10_000; j++) {
                        synchronized (cerrojo) {            // un solo cerrojo para las cuatro taquillas
                            total += 5;
                        }
                    }
                });
                taquillas[i].start();
            }
            for (Thread t : taquillas) {
                t.join();
            }
            System.out.println("Recaudado: " + total + " € (esperado 200000 €)");
        }
    }
    ```

=== "Solución 2: AtomicInteger"

    ```java
    import java.util.concurrent.atomic.AtomicInteger;

    public class RecaudacionAtomica {
        static final AtomicInteger total = new AtomicInteger();

        public static void main(String[] args) throws InterruptedException {
            Thread[] taquillas = new Thread[4];
            for (int i = 0; i < 4; i++) {
                taquillas[i] = new Thread(() -> {
                    for (int j = 0; j < 10_000; j++) {
                        total.addAndGet(5);                 // sumar 5 en un solo paso
                    }
                });
                taquillas[i].start();
            }
            for (Thread t : taquillas) {
                t.join();
            }
            System.out.println("Recaudado: " + total.get() + " € (esperado 200000 €)");
        }
    }
    ```

```text
Recaudado: 200000 € (esperado 200000 €)
```

#### P4 · La chuleta de patrones

Si en la prueba te piden… escribe esto:

**Lanzar varios hilos y esperarlos**

```java
Thread[] hilos = new Thread[4];
for (int i = 0; i < 4; i++) {
    hilos[i] = new Thread(() -> { /* trabajo */ });
    hilos[i].start();                   // primero arrancar todos...
}
for (Thread h : hilos) {
    h.join();                           // ...y después esperarlos
}
```

**Proteger una sección crítica**

```java
static final Object cerrojo = new Object();       // UNO para todos los hilos

synchronized (cerrojo) {
    // comprobar y modificar el dato compartido
}
```

**Lock y tryLock**

```java
static final ReentrantLock cerrojo = new ReentrantLock();

cerrojo.lock();                         // o: if (cerrojo.tryLock()) { ... } else { ... }
try {
    // sección crítica
} finally {
    cerrojo.unlock();                   // SIEMPRE en el finally
}
```

**Productor-consumidor**

```java
BlockingQueue<String> cola = new ArrayBlockingQueue<>(3);

// productor                            // consumidor
cola.put(dato);                         while (true) {
                                            String d = cola.take();
                                            if (d.equals("FIN")) break;
                                            // procesar d
                                        }

// main: después de hacer join() de los productores
cola.put("FIN");                        // un FIN por cada consumidor
```

**Evitar el interbloqueo**

```java
// TODOS los hilos cogen los cerrojos en el mismo orden: primero a, después b
synchronized (a) {
    synchronized (b) {
        ...
    }
}
```

### 2.3 Por tu cuenta

#### R4 · Predice la salida ★

Sin ejecutarlo, escribe qué imprime este programa. Después compruébalo.

```java
public class Predice {
    public static void main(String[] args) throws InterruptedException {
        Thread h = new Thread(() -> {
            System.out.println("B: soy " + Thread.currentThread().getName());
        }, "Ayudante");
        System.out.println("A: " + h.getState());
        h.run();
        System.out.println("C: " + h.getState());
        h.start();
        h.join();
        System.out.println("D: " + h.getState());
    }
}
```

??? success "Solución de R4"
    ```text
    A: NEW
    B: soy main
    C: NEW
    B: soy Ayudante
    D: TERMINATED
    ```

    - **A:** el hilo está creado pero no arrancado: `NEW`.
    - **B (primera vez):** `h.run()` no crea ningún hilo: el código se ejecuta en el `main`, así que el nombre es `main`.
    - **C:** como `run()` no arranca el hilo, sigue en `NEW`.
    - **B (segunda vez):** `start()` sí crea el hilo, que se llama `Ayudante`.
    - **D:** después del `join()`, el hilo ha terminado: `TERMINATED`.

#### R5 · La hamburguesería ★★

Dos cocineros preparan **4 hamburguesas cada uno** (tardan 100 ms en cada una) y las dejan en un mostrador donde caben **3**. Un repartidor las va cogiendo y tarda **150 ms** en entregar cada una.

1. El mostrador es una `ArrayBlockingQueue<String>` de capacidad 3. Los pedidos se llaman `"Cocinero1-hamburguesa1"`…
2. Los dos cocineros comparten el mismo `Runnable`; usa `Thread.currentThread().getName()` para el nombre.
3. El repartidor no sabe cuántas hamburguesas llegarán: usa el aviso `"FIN"`. ¿Quién lo pone y cuándo?
4. Cuenta las entregas con un `AtomicInteger` e imprime al final `Pedidos repartidos: 8 (esperados 8)`.
5. Si hubiera **dos** repartidores, ¿qué cambiaría?

??? success "Solución de R5"
    ```java
    import java.util.concurrent.ArrayBlockingQueue;
    import java.util.concurrent.BlockingQueue;
    import java.util.concurrent.atomic.AtomicInteger;

    public class Hamburgueseria {
        public static void main(String[] args) throws InterruptedException {
            BlockingQueue<String> mostrador = new ArrayBlockingQueue<>(3);   // caben 3 pedidos
            AtomicInteger repartidos = new AtomicInteger();

            Runnable cocinar = () -> {
                String yo = Thread.currentThread().getName();
                try {
                    for (int i = 1; i <= 4; i++) {
                        Thread.sleep(100);
                        String pedido = yo + "-hamburguesa" + i;
                        mostrador.put(pedido);
                        System.out.println(yo + " deja " + pedido);
                    }
                } catch (InterruptedException e) {
                    return;
                }
            };
            Thread cocinero1 = new Thread(cocinar, "Cocinero1");
            Thread cocinero2 = new Thread(cocinar, "Cocinero2");

            Thread repartidor = new Thread(() -> {
                try {
                    while (true) {
                        String pedido = mostrador.take();
                        if (pedido.equals("FIN")) {
                            break;
                        }
                        Thread.sleep(150);
                        repartidos.incrementAndGet();
                        System.out.println("    Repartidor entrega " + pedido);
                    }
                } catch (InterruptedException e) {
                    return;
                }
            });

            cocinero1.start();
            cocinero2.start();
            repartidor.start();
            cocinero1.join();
            cocinero2.join();
            mostrador.put("FIN");                           // los dos cocineros han terminado
            repartidor.join();
            System.out.println("Pedidos repartidos: " + repartidos.get() + " (esperados 8)");
        }
    }
    ```

    **3.** Lo pone el `main`, después de hacer `join()` de los dos cocineros. Ningún cocinero puede ponerlo, porque no sabe si el otro ha terminado.

    **5.** Habría que poner **dos** `"FIN"`, uno por repartidor. Con uno solo, el segundo repartidor se quedaría esperando en `take()` para siempre.

#### R6 · La impresora y el escáner ★★

Para fotocopiar hacen falta la impresora y el escáner. Ana coge primero la impresora y Luis primero el escáner:

```java
public class Oficina {
    static final Object impresora = new Object();
    static final Object escaner = new Object();

    static void pausa(int ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            // nada
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread ana = new Thread(() -> {
            synchronized (impresora) {
                System.out.println("Ana tiene la impresora");
                pausa(100);
                synchronized (escaner) {
                    System.out.println("Ana fotocopia");
                }
            }
        });
        Thread luis = new Thread(() -> {
            synchronized (escaner) {
                System.out.println("Luis tiene el escáner");
                pausa(100);
                synchronized (impresora) {
                    System.out.println("Luis fotocopia");
                }
            }
        });
        ana.setDaemon(true);
        luis.setDaemon(true);
        ana.start();
        luis.start();
        ana.join(2000);
        luis.join(2000);
        System.out.println(ana.isAlive() ? "Se han quedado colgados" : "Los dos han fotocopiado");
    }
}
```

1. Ejecútalo. ¿Qué pasa? Explica paso a paso quién tiene qué y quién espera a quién.
2. ¿Por qué se usan `setDaemon(true)` y `join(2000)`?
3. Arréglalo para que no pueda haber interbloqueo.

??? success "Solución de R6"
    **1.** Se quedan colgados: Ana coge la impresora y Luis el escáner; después Ana espera el escáner (lo tiene Luis) y Luis espera la impresora (la tiene Ana). Ninguno suelta lo suyo, así que esperan para siempre.

    ```text
    Luis tiene el escáner
    Ana tiene la impresora
    Se han quedado colgados
    ```

    **2.** Para que el programa pueda terminar y avisar: el `main` espera como mucho 2 segundos y, como los hilos son demonio, la JVM puede acabar aunque sigan bloqueados.

    **3.** Que los dos cojan los cerrojos en el mismo orden, primero la impresora:

    ```java
    public class OficinaArreglada {
        static final Object impresora = new Object();
        static final Object escaner = new Object();

        static void pausa(int ms) {
            try {
                Thread.sleep(ms);
            } catch (InterruptedException e) {
                // nada
            }
        }

        public static void main(String[] args) throws InterruptedException {
            Thread ana = new Thread(() -> {
                synchronized (impresora) {
                    System.out.println("Ana tiene la impresora");
                    pausa(100);
                    synchronized (escaner) {
                        System.out.println("Ana fotocopia");
                    }
                }
            });
            Thread luis = new Thread(() -> {
                synchronized (impresora) {                  // Luis también coge primero la impresora
                    System.out.println("Luis tiene la impresora");
                    pausa(100);
                    synchronized (escaner) {
                        System.out.println("Luis fotocopia");
                    }
                }
            });
            ana.setDaemon(true);
            luis.setDaemon(true);
            ana.start();
            luis.start();
            ana.join(2000);
            luis.join(2000);
            System.out.println(ana.isAlive() ? "Se han quedado colgados" : "Los dos han fotocopiado");
        }
    }
    ```
