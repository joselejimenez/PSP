# Repaso para la prueba · Temas 1 y 2

Material para preparar la prueba del **9 de diciembre**: preguntas rápidas de teoría, un resumen de cada tema con los ejercicios tipo que pueden caer, y ejercicios para hacer por tu cuenta.

!!! info "Qué entra en la prueba"
    - **Tema 1** completo: conceptos, estados, planificación de la CPU y procesos en Java con `ProcessBuilder`.
    - **Tema 2**, apartados 1 a 4 y 6 a 11: hilos, condición de carrera, `synchronized`, clases atómicas, `Lock`, productor-consumidor e interbloqueo. El apartado 5 (hilos virtuales) no entra.
    - La **parte práctica** de la prueba cuenta como práctica evaluable del Tema 2.

!!! tip "Cómo usar esta página"
    - En cada tema: **preguntas rápidas** (respuestas plegadas), un **resumen** con los patrones que hay que saber y **ejercicios por tu cuenta** (solución plegada: ábrela solo cuando lo hayas intentado).
    - Después, sigue practicando con los boletines: [boletín del Tema 1](../temas/tema-1/boletin.md), [boletín del Tema 2](../temas/tema-2/boletin.md) y [boletín 2](../temas/tema-2/boletin-2.md).
    - Para practicar con algo más largo: los [ejercicios fundamentales de repaso](ejercicios-fundamentales.md), uno de procesos y otro de hilos.

## Tema 1 · Procesos

### 1.1 Preguntas rápidas

Contesta en una o dos frases. Las respuestas están plegadas.

1. ¿Qué diferencia hay entre un **programa** y un **proceso**?
2. ¿Qué diferencia hay entre programación **concurrente** y **paralela**? ¿Se puede tener concurrencia con un solo núcleo?
3. Un proceso está **en ejecución** y pide leer un fichero. ¿A qué estado pasa? Cuando el disco termina, ¿vuelve directamente a ejecución?
4. ¿Por qué hay que leer la salida del hijo **antes** de llamar a `waitFor()`?
5. Al construir `new ProcessBuilder("ping -c 3 localhost")`, ¿qué falla?

??? success "Respuestas"
    1. Un **programa** es el fichero con las instrucciones, guardado en disco. Un **proceso** es ese programa **en ejecución**, con su memoria, su PID y su estado. Un mismo programa puede dar lugar a varios procesos.
    2. **Concurrente**: varias tareas avanzan a la vez, aunque se turnen en el mismo núcleo. **Paralela**: se ejecutan realmente al mismo tiempo, en núcleos distintos. Sí: con un núcleo hay concurrencia (el sistema reparte turnos), pero no paralelismo.
    3. Pasa a **bloqueado** (en espera). Cuando el disco termina, pasa a **listo**, no a ejecución: tiene que esperar a que el planificador le vuelva a dar la CPU.
    4. Porque la tubería entre los dos tiene un tamaño limitado. Si el hijo escribe mucho y nadie lee, se queda bloqueado esperando; si a la vez el padre está en `waitFor()`, ninguno avanza nunca.
    5. Java busca un programa que se llame literalmente «ping -c 3 localhost». El comando va **troceado**: `new ProcessBuilder("ping", "-c", "3", "localhost")`.

### 1.2 Resumen del tema

**Conceptos**

| Concepto | Qué es |
|---|---|
| Programa | El fichero con las instrucciones, guardado en disco. No hace nada hasta que se ejecuta. |
| Proceso | Un programa **en ejecución**: tiene su PID, su memoria y su estado. Un mismo programa puede dar lugar a varios procesos. |
| Servicio | Un proceso que funciona en segundo plano, sin interfaz, esperando peticiones (un servidor web, la impresora). |
| Hilo | Una línea de ejecución **dentro** de un proceso. Los hilos de un proceso comparten su memoria. |
| Concurrente | Varias tareas avanzan a la vez, aunque se turnen en el mismo núcleo. |
| Paralela | Varias tareas se ejecutan **realmente** al mismo tiempo, en núcleos distintos. |
| Distribuida | Las tareas se reparten entre **varios ordenadores** conectados por red. |
| Estados | Nuevo → **listo** → **en ejecución** → (si espera algo) **bloqueado** → listo… → terminado. |
| Padre e hijo | El proceso que lanza a otro es su padre. Cada uno tiene su propia memoria: solo se comunican por la entrada y salida estándar, ficheros o el código de salida. |

**Lo que hay que saber de Java**

| Para… | Se usa |
|---|---|
| Preparar el comando, **troceado** | `new ProcessBuilder("ping", "-c", "3", "localhost")` |
| Arrancar el hijo | `Process p = pb.start();` |
| Que su salida salga en mi consola | `pb.inheritIO()` |
| Leer lo que escribe | `p.inputReader()` (salida) y `p.errorReader()` (errores) |
| Mandarle datos | `p.outputWriter()`, y **cerrarlo** al terminar |
| Llevar su entrada o su salida a un fichero | `pb.redirectInput(...)`, `pb.redirectOutput(...)` |
| Esperar a que termine | `p.waitFor()` → devuelve el **código de salida** (0 = bien) |
| Esperar como mucho un tiempo | `p.waitFor(3, TimeUnit.SECONDS)` → devuelve `true` o `false` |
| Terminarlo | `p.destroy()` y, si no basta, `p.destroyForcibly()` |
| Saber si sigue vivo, y su PID | `p.isAlive()`, `p.pid()` |
| Mi PID y el de mi padre | `ProcessHandle.current().pid()`, `ProcessHandle.current().parent()` |
| Saber el sistema operativo | `System.getProperty("os.name")` |
| Lanzar otra clase Java mía | `"java", "-cp", System.getProperty("java.class.path"), "Clase"` |

!!! warning "Los tres errores más típicos"
    - Escribir el comando en **una sola cadena**: `new ProcessBuilder("ping -c 3 localhost")` busca un programa que se llame así entero.
    - Llamar a `waitFor()` **antes** de leer la salida: si el hijo escribe mucho, los dos se quedan bloqueados.
    - Lanzar varios hijos y esperar a cada uno **nada más lanzarlo**: así no trabajan a la vez.

### 1.3 Ejercicios tipo de examen

Estos son los tipos de ejercicio de procesos que hemos trabajado en el tema. En la prueba puede caer cualquiera de ellos, o una mezcla. Para cada uno tienes qué suelen pedir, el esqueleto de la solución y dónde practicarlo.

#### Tipo 1 · Lanzar un comando del sistema

**Suelen pedir:** ejecutar un comando (`ping`, `ls`/`dir`, `ipconfig`…) que funcione en Windows y en Linux, ver su salida y decir si ha ido bien.

```java
String so = System.getProperty("os.name").toLowerCase();
ProcessBuilder pb = so.contains("win")
        ? new ProcessBuilder("ping", "-n", "3", "localhost")
        : new ProcessBuilder("ping", "-c", "3", "localhost");
pb.inheritIO();                              // la salida del hijo, en mi consola
Process p = pb.start();
int codigo = p.waitFor();
System.out.println("Código de salida: " + codigo);
```

**Practica con:** apartado 5 del tema y ejercicio 6 del boletín (lanzador con cronómetro).

#### Tipo 2 · Leer la salida del hijo y usarla

**Suelen pedir:** lanzar un comando y **procesar** lo que escribe: contar líneas, buscar una palabra, quedarse con un dato.

```java
Process p = new ProcessBuilder("ls", "-l").start();
int lineas = 0;
try (BufferedReader br = p.inputReader()) {
    String linea;
    while ((linea = br.readLine()) != null) {    // null = el hijo ha terminado de escribir
        lineas++;
    }
}
int codigo = p.waitFor();                        // SIEMPRE después de leer
```

**Practica con:** apartado 6.2 del tema y partes B y C del [ejercicio de procesos](ejercicios-fundamentales.md).

#### Tipo 3 · Un padre y un hijo Java

**Suelen pedir:** dos programas. El hijo recibe datos por **argumentos**, calcula algo, escribe el resultado y termina con un **código de salida** (0 si todo va bien, otro número si hay error). El padre lo lanza, lee el resultado y actúa según el código. Es el caso del cocinero y el pinche.

```java
// Hijo
public class Doble {
    public static void main(String[] args) {
        try {
            int n = Integer.parseInt(args[0]);
            System.out.println(n * 2);            // el resultado, por la salida estándar
        } catch (NumberFormatException e) {
            System.err.println("No es un número"); // el error, por la salida de errores
            System.exit(1);
        }
    }
}
```

```java
// Padre
String cp = System.getProperty("java.class.path");
Process hijo = new ProcessBuilder("java", "-cp", cp, "Doble", "21").start();
String resultado;
try (BufferedReader br = hijo.inputReader()) {
    resultado = br.readLine();
}
int codigo = hijo.waitFor();
System.out.println(codigo == 0 ? "Resultado: " + resultado : "Error, código " + codigo);
```

!!! tip "Si tus clases están en un paquete"
    El nombre del hijo tiene que ser el **completo**, con el paquete: `"tema1.Doble"`, no `"Doble"`. Y no ejecutes el padre con `java Padre.java`: compila antes las dos clases (en VS Code, botón Run).

**Practica con:** apartado 5 (el cocinero y el pinche), ejercicio 7 del boletín (calculadora) y R1 de esta página.

#### Tipo 4 · Varios hijos a la vez

**Suelen pedir:** lanzar N procesos que trabajen a la vez y, al final, juntar sus resultados (sumarlos, mostrarlos, comparar tiempos).

```java
Process[] hijos = new Process[3];
for (int i = 0; i < 3; i++) {
    hijos[i] = new ProcessBuilder(/* comando del hijo i */).start();   // primero lanzar todos...
}
for (int i = 0; i < 3; i++) {
    // ...después leer la salida de cada uno y hacer su waitFor()
}
```

**Practica con:** ejercicios 5 (un padre y tres hijos) y 9 (π con dardos) del boletín, R1 de esta página y parte D del [ejercicio de procesos](ejercicios-fundamentales.md).

#### Tipo 5 · Esperar con límite y terminar

**Suelen pedir:** que el padre no se quede colgado si el hijo tarda demasiado.

```java
if (p.waitFor(3, TimeUnit.SECONDS)) {
    System.out.println("Terminó con código " + p.exitValue());
} else {
    p.destroy();                                  // le pide que termine
    if (!p.waitFor(2, TimeUnit.SECONDS)) {
        p.destroyForcibly();                      // si no hace caso, a la fuerza
    }
}
```

**Practica con:** apartado 6 del tema, ejercicio 10 del boletín (el vigilante) y R2 de esta página.

#### Tipo 6 · Mandar datos al hijo y redirecciones

**Suelen pedir:** que el padre le **escriba** datos al hijo por su entrada estándar, o conectar su entrada y su salida con ficheros.

```java
// Mandar datos: escribir y CERRAR (si no, el hijo espera más datos para siempre)
try (BufferedWriter w = p.outputWriter()) {
    w.write("hola");
    w.newLine();
}

// Redirecciones: los datos van de fichero a fichero sin pasar por el padre
ProcessBuilder pb = new ProcessBuilder("sort");
pb.redirectInput(new File("entrada.txt"));
pb.redirectOutput(new File("salida.txt"));
```

**Practica con:** apartado 6 del tema y ejercicio 8 del boletín (filtro de mayúsculas).

### 1.4 Por tu cuenta

#### R1 · Tres tablas de multiplicar a la vez ★★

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

??? success "Solución de R1"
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

#### R2 · El vigilante ★★★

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

??? success "Solución de R2"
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

### 2.2 Resumen del tema

**Conceptos**

| Concepto | Qué es |
|---|---|
| Hilo | Una línea de ejecución dentro de un proceso. Los hilos de un proceso **comparten su memoria** (objetos y campos `static`); cada uno tiene su propia **pila** (variables locales). |
| Estados de un hilo | `NEW` (creado) → `RUNNABLE` (en marcha) → `BLOCKED` / `WAITING` / `TIMED_WAITING` (esperando un cerrojo, un `join` o un `sleep`) → `TERMINATED`. |
| Hilo demonio | Un hilo de apoyo: la JVM termina aunque siga vivo. |
| Condición de carrera | Varios hilos usan el mismo dato a la vez y el resultado depende de quién llegue antes. `cuenta++` son tres pasos: leer, sumar y escribir. |
| Sección crítica | El trozo de código que toca el dato compartido. Solo debe ejecutarlo **un hilo a la vez** (exclusión mutua). |
| Cerrojo | Lo que garantiza la exclusión mutua. Todos los hilos tienen que usar **el mismo**. |
| Productor-consumidor | Unos hilos **producen** datos y otros los **consumen**, a través de una **cola compartida de tamaño limitado**. Si la cola está llena, el productor espera; si está vacía, espera el consumidor. |
| Aviso de fin | Como los consumidores no saben cuántos datos llegarán, al terminar se mete en la cola un valor especial (`"FIN"`). Lo pone quien sabe que **todos** los productores han acabado (el `main`, tras sus `join()`), y se pone **uno por consumidor**. |
| Interbloqueo | Dos o más hilos se esperan entre sí **para siempre**: cada uno tiene un cerrojo y espera el que tiene el otro. El programa se queda colgado sin dar error. |
| Condiciones del interbloqueo | Solo ocurre si se cumplen las cuatro a la vez: **exclusión mutua** (el recurso es de uno en uno), **retener y esperar** (tengo uno y espero otro), **no expropiación** (nadie me lo quita) y **espera circular** (A espera a B y B espera a A). |
| Cómo evitarlo | Romper una condición. Lo más sencillo: que **todos** los hilos cojan los cerrojos **en el mismo orden**. Otra opción: pedir el segundo con `tryLock()` y, si no se consigue, soltar el primero y reintentar. |
| Inanición | Un hilo nunca consigue el recurso porque siempre se lo llevan otros. Los demás sí avanzan. |

**Lo que hay que saber de Java**

| Para… | Se usa |
|---|---|
| Crear un hilo | `new Thread(() -> { ... })` o `new Thread(runnable, "nombre")` |
| Arrancarlo | `hilo.start()` (no `run()`: eso no crea ningún hilo) |
| Esperar a que termine | `hilo.join()` o, con límite, `hilo.join(2000)` |
| Dormir | `Thread.sleep(ms)` (lanza `InterruptedException`) |
| Pedirle que pare | `hilo.interrupt()` |
| Hilo demonio | `hilo.setDaemon(true)`, **antes** de `start()` |
| Nombre y estado | `Thread.currentThread().getName()`, `hilo.getState()`, `hilo.isAlive()` |
| Proteger una sección crítica | `synchronized (cerrojo) { ... }` o un método `synchronized` |
| Un contador seguro, sin cerrojos | `AtomicInteger`: `incrementAndGet()`, `addAndGet(n)`, `get()` |
| Cerrojo a mano | `ReentrantLock`: `lock()` + `try` + `unlock()` en el `finally` |
| No esperar si está ocupado | `tryLock()`, o con límite `tryLock(1, TimeUnit.SECONDS)` |
| Respetar el orden de llegada | `new ReentrantLock(true)` |
| Cola entre productores y consumidores | `new ArrayBlockingQueue<>(n)`: `put()` espera si está llena, `take()` espera si está vacía |
| Detectar un interbloqueo sin colgarse | Hilos demonio + `join(2000)` + `isAlive()`; el estado sale `BLOCKED` (con `synchronized`) o `WAITING` (con `lock()`) |

!!! warning "Los errores más típicos"
    - Llamar a `run()` en lugar de `start()`: no hay concurrencia.
    - Imprimir el resultado sin hacer antes `join()` de los hilos.
    - Que cada hilo tenga **su propio** cerrojo: no se excluyen entre sí.
    - Proteger solo la resta y no la comprobación (`if (saldo >= cantidad)`): hay que proteger las dos juntas.
    - Poner el `unlock()` fuera del `finally`.
    - Mandar un solo `"FIN"` cuando hay varios consumidores.
    - Coger dos cerrojos en orden distinto en cada hilo.

### 2.3 Ejercicios tipo de examen

Estos son los tipos de ejercicio de hilos que hemos trabajado en el tema. En la prueba puede caer cualquiera de ellos, o una mezcla. Para cada uno tienes qué suelen pedir, el esqueleto de la solución y dónde practicarlo.

#### Tipo 1 · Lanzar varios hilos y esperarlos

**Suelen pedir:** repartir un trabajo entre varios hilos (descargas, corredores, cálculos), con nombre, y mostrar algo cuando **todos** han terminado.

```java
Thread[] hilos = new Thread[4];
for (int i = 0; i < 4; i++) {
    int id = i + 1;                                   // copia para usarla en la lambda
    hilos[i] = new Thread(() -> {
        // trabajo del hilo id
    }, "Hilo-" + id);
    hilos[i].start();                                 // primero arrancar todos...
}
for (Thread h : hilos) {
    h.join();                                         // ...y después esperarlos
}
System.out.println("Todos han terminado");
```

**Practica con:** apartados 2 a 4, la [práctica guiada](../temas/tema-2/practica-guiada.md) y los primeros ejercicios del [boletín](../temas/tema-2/boletin.md).

#### Tipo 2 · Predecir la salida

**Suelen pedir:** un trozo de código y preguntar qué imprime y por qué: `start()` frente a `run()`, estados con `getState()`, qué pasa sin `join()`, hilos demonio, `interrupt()`.

```java
Thread h = new Thread(() -> System.out.println("hola"));
System.out.println(h.getState());   // NEW
h.start();
h.join();
System.out.println(h.getState());   // TERMINATED
```

**Practica con:** apartados 3 y 4 y R3 de esta página.

#### Tipo 3 · Detectar y arreglar una condición de carrera

**Suelen pedir:** varios hilos que suman en un contador o modifican un saldo. Explicar por qué el resultado sale mal y arreglarlo **de dos formas**.

```java
// Forma 1: synchronized, con UN cerrojo para todos
static final Object cerrojo = new Object();

synchronized (cerrojo) {
    total += 5;
}

// Forma 2: AtomicInteger (solo para una variable)
static final AtomicInteger total = new AtomicInteger();

total.addAndGet(5);
```

Si hay que **comprobar y luego modificar** (`if (aforo > 0) aforo--;`), las dos cosas van **juntas** dentro del `synchronized`: ahí `AtomicInteger` no basta.

**Practica con:** apartados 6 a 8, el [taller práctico](../temas/tema-2/taller.md) y la parte 1 del [ejercicio de hilos](ejercicios-fundamentales.md).

#### Tipo 4 · Lock y tryLock

**Suelen pedir:** un recurso compartido (una sala, un cajero, una fotocopiadora) donde el hilo **no quiere esperar**, o solo quiere esperar un tiempo.

```java
static final ReentrantLock cerrojo = new ReentrantLock();

if (cerrojo.tryLock(1, TimeUnit.SECONDS)) {          // o tryLock() para no esperar nada
    try {
        // usar el recurso
    } finally {
        cerrojo.unlock();                            // SIEMPRE en el finally
    }
} else {
    // no lo ha conseguido: se va
}
```

**Practica con:** apartado 9 y su [ejercicio autoguiado](../temas/tema-2/09-lock.md#ejercicio-autoguiado-el-cajero-con-lock), y el bloque A del [boletín 2](../temas/tema-2/boletin-2.md).

#### Tipo 5 · Productor-consumidor

**Suelen pedir:** unos hilos que generan cosas (pedidos, documentos, lecturas) y otros que las procesan, con una cola de tamaño limitado. Los consumidores no saben cuántas llegarán.

```java
BlockingQueue<String> cola = new ArrayBlockingQueue<>(3);

// Productor
cola.put(dato);                                      // espera si la cola está llena

// Consumidor
while (true) {
    String d = cola.take();                          // espera si la cola está vacía
    if (d.equals("FIN")) {
        break;
    }
    // procesar d
}

// main: cuando han terminado TODOS los productores (después de sus join)
cola.put("FIN");                                     // un "FIN" por cada consumidor
```

**Practica con:** apartado 10 y su [ejercicio autoguiado](../temas/tema-2/10-productor-consumidor.md#ejercicio-autoguiado-la-impresora-compartida), el bloque B del [boletín 2](../temas/tema-2/boletin-2.md) y R4 de esta página.

#### Tipo 6 · Detectar y arreglar un interbloqueo

**Suelen pedir:** un código con dos hilos y dos cerrojos que se queda colgado. Explicar quién tiene qué y quién espera a quién, y arreglarlo.

```java
// Detectarlo sin que el programa se quede colgado
hilo1.setDaemon(true);
hilo2.setDaemon(true);
hilo1.start();
hilo2.start();
hilo1.join(2000);
hilo2.join(2000);
if (hilo1.isAlive() && hilo2.isAlive()) {
    System.out.println("¡Interbloqueo! " + hilo1.getState() + " " + hilo2.getState());
}

// Arreglarlo: TODOS los hilos cogen los cerrojos en el mismo orden
synchronized (a) {
    synchronized (b) {
        // ...
    }
}
```

La otra solución es pedir el segundo cerrojo con `tryLock()` y, si no se consigue, soltar el primero y volver a intentarlo.

**Practica con:** apartado 11 y su [ejercicio autoguiado](../temas/tema-2/11-interbloqueo.md#ejercicio-autoguiado-los-dos-robots), el bloque C del [boletín 2](../temas/tema-2/boletin-2.md) y R5 de esta página.

### 2.4 Por tu cuenta

#### R3 · Predice la salida ★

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

??? success "Solución de R3"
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

#### R4 · La hamburguesería ★★

Dos cocineros preparan **4 hamburguesas cada uno** (tardan 100 ms en cada una) y las dejan en un mostrador donde caben **3**. Un repartidor las va cogiendo y tarda **150 ms** en entregar cada una.

1. El mostrador es una `ArrayBlockingQueue<String>` de capacidad 3. Los pedidos se llaman `"Cocinero1-hamburguesa1"`…
2. Los dos cocineros comparten el mismo `Runnable`; usa `Thread.currentThread().getName()` para el nombre.
3. El repartidor no sabe cuántas hamburguesas llegarán: usa el aviso `"FIN"`. ¿Quién lo pone y cuándo?
4. Cuenta las entregas con un `AtomicInteger` e imprime al final `Pedidos repartidos: 8 (esperados 8)`.
5. Si hubiera **dos** repartidores, ¿qué cambiaría?

??? success "Solución de R4"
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

#### R5 · La impresora y el escáner ★★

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

??? success "Solución de R5"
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
