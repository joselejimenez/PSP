# Repaso del Tema 1 para la prueba

Una hora de repaso de procesos: preguntas rápidas de teoría, dos ejercicios en la pizarra (planificación y `ProcessBuilder`) y tres para hacer por tu cuenta. Son el tipo de ejercicio que puede salir en la prueba.

!!! info "Cómo usar esta página"
    - **Parte 1** (10 min): preguntas rápidas en voz alta.
    - **Parte 2** (25 min): dos ejercicios resueltos en la pizarra.
    - **Parte 3** (25 min): tres ejercicios por tu cuenta. Cada uno tiene la solución plegada: ábrela solo cuando lo hayas intentado.

## Parte 1 · Preguntas rápidas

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

## Parte 2 · En la pizarra

### P1 · Planificación con llegadas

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

#### FCFS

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

#### SJF no expropiativo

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

#### Round Robin, quantum 2 ms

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

### P2 · El patrón de `ProcessBuilder`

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

## Parte 3 · Por tu cuenta

### R1 · Planificación ★★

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

### R2 · Tres tablas de multiplicar a la vez ★★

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

### R3 · El vigilante ★★★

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
