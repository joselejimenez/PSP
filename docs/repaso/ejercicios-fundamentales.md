# Ejercicios fundamentales de repaso · Temas 1 y 2

Dos ejercicios para preparar la prueba: uno de **procesos** y otro de **hilos**. Cada uno repasa, por partes, lo más importante de su tema.

!!! info "Cómo trabajarlos"
    - Haz las partes **en orden**: cada una se apoya en la anterior.
    - Cada parte tiene una **salida de ejemplo**. Los números que dependen del azar o del ordenador (PID, tiempos, orden de las líneas) cambiarán en tu ejecución; lo demás debe coincidir.
    - Ejecuta cada programa **varias veces**: un programa concurrente que sale bien una vez no está bien.

## Ejercicio 1 · Procesos: el explorador de carpetas

Vas a escribir un único programa, `Explorador`, que lanza **comandos del sistema** (listar carpetas, esperar) como **procesos hijos**: los arranca, lee lo que escriben, comprueba si han ido bien y los termina si tardan demasiado.

!!! info "Antes de empezar"
    1. Crea esta carpeta de prueba en la **carpeta desde la que se ejecuta tu programa** (en VS Code, la carpeta raíz del proyecto que tienes abierto):
        ```text
        prueba/
        ├── a.txt
        ├── b.txt
        └── fotos/
            └── c.jpg
        ```
    2. Copia en tu clase este método. Devuelve el comando que lista una carpeta: `dir` en Windows y `ls` en Linux y macOS.
        ```java
        static boolean windows = System.getProperty("os.name").toLowerCase().contains("win");

        static List<String> listar(String carpeta) {
            List<String> comando = new ArrayList<>();
            if (windows) {
                comando.add("cmd");
                comando.add("/c");
                comando.add("dir");
                comando.add("/b");          // solo los nombres
            } else {
                comando.add("ls");
            }
            comando.add(carpeta);
            return comando;
        }
        ```
        Así, `new ProcessBuilder(listar("prueba"))` crea un proceso que lista la carpeta `prueba` en cualquier sistema.

Haz cada parte en un método (`parteA()`, `parteB()`…) y llámalos desde el `main`.

### Parte A · Lanzar un comando

1. Muestra la carpeta de trabajo con `System.getProperty("user.dir")`.
2. Lanza `listar(".")` (la carpeta actual) con `inheritIO()`, para que su salida aparezca en tu consola.
3. Espera a que termine con `waitFor()` y muestra su código de salida.

```text
Carpeta de trabajo: /Users/ana/EntornoJava
bin
prueba
src
El comando ha terminado con código 0
```

**Preguntas**

1. ¿Qué es el **proceso padre** y qué es el **proceso hijo** en esta parte?
2. ¿Qué pasaría si no llamaras a `waitFor()`?

### Parte B · Leer lo que escribe el hijo

1. Lanza `listar("prueba")`, esta vez **sin** `inheritIO()`.
2. Lee su salida línea a línea con `inputReader()`. Muestra cada línea con un guion delante y cuenta cuántas hay.
3. **Después** de leer, espera con `waitFor()` y muestra el total.

```text
  - a.txt
  - b.txt
  - fotos
La carpeta prueba tiene 3 elementos (código 0)
```

**Preguntas**

1. ¿Por qué ahora la salida del hijo no aparece sola en la consola?
2. ¿Por qué se lee la salida **antes** de `waitFor()`?

### Parte C · Cuando el hijo falla

1. Lanza `listar("noexiste")`.
2. Lee su **salida de errores** con `errorReader()` y espera a que termine.
3. Si el código es 0, muestra «Todo bien»; si no, muestra el código y el mensaje de error.

```text
Ha fallado con código 2: ls: cannot access 'noexiste': No such file or directory
```

(El código y el mensaje cambian según el sistema; lo importante es que **no** es 0.)

**Pregunta:** ¿cómo sabe el padre si el hijo ha ido bien o mal sin leer lo que ha escrito?

### Parte D · Varios hijos a la vez

```java
String[] carpetas = {"prueba", "prueba" + File.separator + "fotos", "noexiste"};
```

1. Lanza **los tres** procesos **a la vez**, uno por carpeta, y guárdalos en un array `Process[]`.
2. Cuando estén los tres lanzados, recorre el array y de cada uno cuenta las líneas que escribe y espera a que termine.
3. Muestra cuántos elementos tiene cada carpeta o, si ha fallado, su código.
4. Mide el tiempo total con `System.nanoTime()`.

```text
prueba: 3 elementos
prueba/fotos: 1 elementos
noexiste: error (código 2)
Tiempo: 10 ms
```

**Preguntas**

1. ¿Por qué se guardan los procesos en un array en vez de esperar a cada uno nada más lanzarlo?
2. ¿Para qué sirve `File.separator`?

### Parte E · Un hijo que tarda demasiado

1. Lanza un proceso que espere 10 segundos:
    ```java
    ProcessBuilder pb = windows
            ? new ProcessBuilder("powershell", "-Command", "Start-Sleep 10")
            : new ProcessBuilder("sleep", "10");
    ```
2. Muestra su PID (`p.pid()`) y el tuyo (`ProcessHandle.current().pid()`).
3. Espéralo **como mucho 3 segundos** con `waitFor(3, TimeUnit.SECONDS)`.
4. Si no ha terminado, termínalo con `destroy()`, espera a que muera y comprueba con `isAlive()` que ya no está vivo.

```text
Lanzado el proceso 223 (mi PID es 197)
Tarda demasiado: lo termino
¿Sigue vivo? false
```

**Preguntas**

1. ¿Qué devuelve `waitFor(3, TimeUnit.SECONDS)`? ¿Y `waitFor()` sin nada?
2. Mientras el padre espera en `waitFor()`, ¿en qué **estado** está? ¿Usa la CPU?

### Parte F · Teoría

1. ¿Qué diferencia hay entre un **programa** y un **proceso**? Pon un ejemplo con este ejercicio.
2. En la parte D hay tres hijos y el padre. Si el ordenador tiene 2 núcleos, ¿se ejecutan en **paralelo**? ¿Son **concurrentes**?
3. Cuatro procesos llegan a la cola de listos: P1 (llega en 0, ráfaga 4 ms), P2 (en 1, 6 ms), P3 (en 2, 2 ms) y P4 (en 3, 1 ms). Dibuja el diagrama de Gantt con **SJF no expropiativo** y con **Round Robin de quantum 2 ms**, y calcula la espera media.

## Ejercicio 2 · Hilos: el festival de música

Un festival vende sus entradas por internet, controla el acceso con tornos y vigilantes, tiene un único camerino para los artistas y dos técnicos que comparten el equipo del escenario. Cada parte es un problema distinto de concurrencia.

Puedes hacer una clase por parte (`Parte1`, `Parte2`…) o un solo programa con un método por parte.

### Parte 1 · La venta de entradas: condición de carrera

Quedan **500 entradas** (`static int aforo = 500`). Cuatro taquillas online, cada una un hilo con nombre (`"Taquilla-1"`…), venden entradas **mientras quede aforo**. Vender una entrada es:

```java
if (aforo > 0) {
    Thread.sleep(1);         // el sistema tarda un poco en emitir la entrada
    aforo--;
    // contar la entrada vendida
}
```

1. Cada taquilla cuenta las entradas que **ella** ha vendido en su posición de un `int[] porTaquilla`. Además, lleva un total global de vendidas con un `AtomicInteger`.
2. El `main` arranca las cuatro taquillas, las espera con `join()` y muestra lo que ha vendido cada una, la suma, el total del `AtomicInteger` y el aforo final.
3. **Sin proteger nada**, ejecútalo varias veces. ¿Se venden más entradas de las que hay? ¿Por qué el `AtomicInteger` no lo evita?

    ```text
    Taquilla-1: 127 · Taquilla-2: 125 · Taquilla-3: 126 · Taquilla-4: 125
    Vendidas: 503 · Aforo final: -3
    ```

4. Arréglalo con `synchronized`. Piensa **qué** tiene que ir dentro de la sección crítica y **qué cerrojo** usas.

    ```text
    Vendidas: 500 · Aforo final: 0
    ```

5. ¿Hace falta proteger `porTaquilla[i]++`? ¿Por qué sí o por qué no?

### Parte 2 · El marcador: hilos demonio e interrupciones

Mientras se venden las entradas, un hilo **marcador** muestra cada 20 ms cuántas se llevan vendidas.

1. Crea el marcador con un bucle infinito que imprima `Marcador: N vendidas` y duerma 20 ms.
2. Primera versión: márcalo como **demonio**. Comprueba que el programa termina aunque el marcador tenga un bucle infinito.
3. Segunda versión: sin demonio. Cuando terminen las taquillas, el `main` lo para con `interrupt()`. El marcador, al recibir la interrupción, imprime `Marcador: cierro con N vendidas` y termina. Espéralo con `join()`.
4. Muestra el **estado** del marcador (`getState()`) justo antes de arrancarlo, mientras duerme y después del `join()`.

**Preguntas de la parte 2**

1. ¿Por qué la interrupción llega como una `InterruptedException` dentro de `sleep()`?
2. ¿Qué pasaría en la segunda versión si te olvidaras del `interrupt()`?
3. ¿Qué pasaría si llamaras a `marcador.run()` en lugar de `marcador.start()`?

### Parte 3 · El acceso al recinto: productor-consumidor

Dos tornos (productores) dejan pasar a **10 asistentes cada uno** (`"T1-1"`, `"T1-2"`…, `"T2-1"`…), uno cada 10 ms, a una zona de espera donde solo caben **5 personas**. Tres vigilantes de seguridad (consumidores) revisan a cada asistente, tardando 30 ms con cada uno.

1. La zona de espera es una `ArrayBlockingQueue<String>` de capacidad 5.
2. Los vigilantes no saben cuántos asistentes llegarán: usa el aviso `"FIN"`. ¿Quién lo pone, cuándo y cuántos?
3. Los asistentes cuyo código termina en `7` llevan algo prohibido y son **rechazados**. Cuenta revisados y rechazados con `AtomicInteger`.
4. Al final muestra:

    ```text
    Acceso: revisados 18, rechazados 2
    ```

5. ¿Por qué se usa una `BlockingQueue` y no un `ArrayList` compartido? ¿Qué hace `put()` cuando la zona está llena?

### Parte 4 · El camerino: `Lock` con tiempo límite

Hay un único camerino y **5 artistas** quieren usarlo a la vez. Cada uno lo ocupa **200 ms**. Ningún artista espera más de **500 ms**: si no lo consigue en ese tiempo, se cambia en la furgoneta.

1. El camerino es un `ReentrantLock(true)`. Usa `tryLock(500, TimeUnit.MILLISECONDS)`.
2. Cada artista imprime si entra, si sale o si se va a la furgoneta. Cuenta los dos casos con `AtomicInteger`.
3. **Antes de ejecutar**, calcula cuántos artistas usarán el camerino. Después compruébalo.

    ```text
    Camerino: lo usan 3, se van a la furgoneta 2
    ```

4. ¿Por qué aquí no sirve `synchronized`? ¿Qué aporta el `true` del constructor?

### Parte 5 · El escenario: interbloqueo

Para la prueba de sonido, el técnico de **sonido** coge primero la **mesa de mezclas** y después la **consola de luces**. El técnico de **luces** coge primero la **consola** y después la **mesa**. Entre coger una y otra tardan 100 ms.

1. Programa los dos técnicos con dos cerrojos (`synchronized` o `ReentrantLock`, el que prefieras).
2. Márcalos como demonio, espéralos con `join(2000)` y, si siguen vivos, muestra `¡Interbloqueo!` y el **estado** de cada uno.

    ```text
    Sonido tiene la mesa
    Luces tiene la consola
    ¡Interbloqueo! Sonido: BLOCKED · Luces: BLOCKED
    ```

3. Explica con una tabla de pasos por qué se quedan bloqueados y qué cuatro condiciones del interbloqueo se cumplen.
4. Arréglalo de **dos** formas:
    - cogiendo los cerrojos siempre en el mismo orden;
    - con `tryLock()` sobre el segundo cerrojo: si no lo consigue, suelta el primero, espera un tiempo al azar y lo vuelve a intentar.
5. ¿Por qué con `synchronized` el estado es `BLOCKED` y con `ReentrantLock` es `WAITING`?

### Parte 6 · Teoría

1. ¿Qué comparten las cuatro taquillas de la parte 1 y qué tiene cada una para ella sola?
2. En la parte 1, ¿por qué no basta con que `aforo` sea un `AtomicInteger` para no vender de más?
3. Ordena de más sencilla a más completa las herramientas que has usado (`AtomicInteger`, `synchronized`, `ReentrantLock`) y di cuándo usarías cada una.
4. ¿Qué diferencia hay entre **interbloqueo** e **inanición**? ¿En qué parte del ejercicio se ve algo que la evite?

??? quote "Ejercicio 1"
    ```java
    import java.io.BufferedReader;
    import java.io.File;
    import java.io.IOException;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.concurrent.TimeUnit;

    public class Explorador {
        static boolean windows = System.getProperty("os.name").toLowerCase().contains("win");

        // Devuelve el comando que lista una carpeta, según el sistema
        static List<String> listar(String carpeta) {
            List<String> comando = new ArrayList<>();
            if (windows) {
                comando.add("cmd");
                comando.add("/c");
                comando.add("dir");
                comando.add("/b");                          // solo los nombres
            } else {
                comando.add("ls");
            }
            comando.add(carpeta);
            return comando;
        }

        public static void main(String[] args) throws IOException, InterruptedException {
            parteA();
            parteB();
            parteC();
            parteD();
            parteE();
        }

        // ---------- Parte A: lanzar un comando y ver su salida ----------
        static void parteA() throws IOException, InterruptedException {
            System.out.println("== Parte A");
            System.out.println("Carpeta de trabajo: " + System.getProperty("user.dir"));
            Process p = new ProcessBuilder(listar(".")).inheritIO().start();
            int codigo = p.waitFor();
            System.out.println("El comando ha terminado con código " + codigo);
        }

        // ---------- Parte B: leer la salida ----------
        static void parteB() throws IOException, InterruptedException {
            System.out.println("== Parte B");
            Process p = new ProcessBuilder(listar("prueba")).start();
            int elementos = 0;
            try (BufferedReader br = p.inputReader()) {
                String linea;
                while ((linea = br.readLine()) != null) {
                    System.out.println("  - " + linea);
                    elementos++;
                }
            }
            int codigo = p.waitFor();                       // esperar DESPUÉS de leer
            System.out.println("La carpeta prueba tiene " + elementos + " elementos (código " + codigo + ")");
        }

        // ---------- Parte C: cuando algo falla ----------
        static void parteC() throws IOException, InterruptedException {
            System.out.println("== Parte C");
            Process p = new ProcessBuilder(listar("noexiste")).start();
            String error;
            try (BufferedReader br = p.errorReader()) {
                error = br.readLine();
            }
            int codigo = p.waitFor();
            if (codigo == 0) {
                System.out.println("Todo bien");
            } else {
                System.out.println("Ha fallado con código " + codigo + ": " + error);
            }
        }

        // ---------- Parte D: varios procesos a la vez ----------
        static void parteD() throws IOException, InterruptedException {
            System.out.println("== Parte D");
            String[] carpetas = {"prueba", "prueba" + File.separator + "fotos", "noexiste"};
            long inicio = System.nanoTime();

            // Lanzar los tres a la vez
            Process[] procesos = new Process[carpetas.length];
            for (int i = 0; i < carpetas.length; i++) {
                procesos[i] = new ProcessBuilder(listar(carpetas[i])).start();
            }

            // Recoger el resultado de cada uno
            for (int i = 0; i < procesos.length; i++) {
                int elementos = 0;
                try (BufferedReader br = procesos[i].inputReader()) {
                    while (br.readLine() != null) {
                        elementos++;
                    }
                }
                int codigo = procesos[i].waitFor();
                if (codigo == 0) {
                    System.out.println(carpetas[i] + ": " + elementos + " elementos");
                } else {
                    System.out.println(carpetas[i] + ": error (código " + codigo + ")");
                }
            }
            System.out.println("Tiempo: " + (System.nanoTime() - inicio) / 1_000_000 + " ms");
        }

        // ---------- Parte E: un proceso que tarda demasiado ----------
        static void parteE() throws IOException, InterruptedException {
            System.out.println("== Parte E");
            ProcessBuilder pb = windows
                    ? new ProcessBuilder("powershell", "-Command", "Start-Sleep 10")
                    : new ProcessBuilder("sleep", "10");
            Process p = pb.start();
            System.out.println("Lanzado el proceso " + p.pid() + " (mi PID es " + ProcessHandle.current().pid() + ")");

            boolean terminado = p.waitFor(3, TimeUnit.SECONDS);   // espero como mucho 3 segundos
            if (terminado) {
                System.out.println("Ha terminado a tiempo con código " + p.exitValue());
            } else {
                System.out.println("Tarda demasiado: lo termino");
                p.destroy();
                p.waitFor();
                System.out.println("¿Sigue vivo? " + p.isAlive());
            }
        }
    }
    ```

    **Parte A**

    **1.** El padre es nuestro programa `Explorador`, que se ejecuta en la JVM. El hijo es el comando `ls` (o `dir`), que es otro programa y se ejecuta como un proceso distinto, con su propio PID.

    **2.** El padre seguiría sin esperar: podría mostrar sus siguientes mensajes antes de que el hijo terminase de listar, y no sabría su código de salida.

    **Parte B**

    **1.** Porque sin `inheritIO()` la salida del hijo va por una **tubería** hacia el padre, no a la consola. Solo aparece si el padre la lee y la imprime.

    **2.** Porque la tubería tiene un tamaño limitado. Si el hijo escribe mucho y nadie lee, se queda bloqueado esperando; si a la vez el padre está en `waitFor()`, ninguno avanza nunca.

    **Parte C**

    Por el **código de salida**: por convenio, 0 significa que todo ha ido bien y cualquier otro número, un error.

    **Parte D**

    **1.** Para que los tres trabajen **a la vez**. Si esperases a cada uno nada más lanzarlo, se ejecutarían uno detrás de otro y los tiempos se sumarían.

    **2.** Es el separador de carpetas del sistema: `\` en Windows y `/` en Linux y macOS. Así la ruta funciona en todos.

    **Parte E**

    **1.** `waitFor(3, TimeUnit.SECONDS)` devuelve un `boolean`: `true` si el hijo terminó a tiempo y `false` si no. `waitFor()` espera lo que haga falta y devuelve el **código de salida**.

    **2.** Está **bloqueado** (en espera): no usa la CPU. Cuando el hijo termina, pasa a **listo**.

    **Parte F**

    **1.** El programa es el fichero con las instrucciones, guardado en disco (por ejemplo, `ls`). El proceso es ese programa en ejecución, con su PID y su memoria. En la parte D, el mismo programa `ls` da lugar a **tres procesos** distintos.

    **2.** En **paralelo** solo pueden ejecutarse 2 a la vez, uno por núcleo. Pero todos son **concurrentes**: el sistema los va turnando y todos avanzan.

    **3.** **SJF no expropiativo:** P1 0–4, P4 4–5, P3 5–7, P2 7–13. Esperas: P1 0, P2 6, P3 3, P4 1. **Media: 2,5 ms.**

    **Round Robin (q = 2):** P1 0–2, P2 2–4, P3 4–6, P1 6–8, P4 8–9, P2 9–13. Esperas: P1 4, P2 6, P3 2, P4 5. **Media: 4,25 ms.**

??? quote "Ejercicio 2"
    **Parte 1 · La venta de entradas**

    ```java
    import java.util.concurrent.atomic.AtomicInteger;

    public class Parte1Taquillas {
        static int aforo = 500;
        static final AtomicInteger vendidas = new AtomicInteger();
        static final Object cerrojo = new Object();         // UN cerrojo para las cuatro taquillas

        // Devuelve true si ha podido vender una entrada
        static boolean vender() {
            synchronized (cerrojo) {                        // comprobar Y restar, juntos
                if (aforo > 0) {
                    try {
                        Thread.sleep(1);
                    } catch (InterruptedException e) {
                        return false;
                    }
                    aforo--;
                    vendidas.incrementAndGet();
                    return true;
                }
                return false;
            }
        }

        public static void main(String[] args) throws InterruptedException {
            int[] porTaquilla = new int[4];
            Thread[] taquillas = new Thread[4];
            for (int i = 0; i < 4; i++) {
                int id = i;                                 // cada hilo, su posición
                taquillas[i] = new Thread(() -> {
                    while (vender()) {
                        porTaquilla[id]++;                  // solo lo toca este hilo
                    }
                }, "Taquilla-" + (i + 1));
                taquillas[i].start();
            }
            for (Thread t : taquillas) {
                t.join();
            }
            int suma = 0;
            StringBuilder linea = new StringBuilder();
            for (int i = 0; i < 4; i++) {
                linea.append("Taquilla-").append(i + 1).append(": ").append(porTaquilla[i]).append(i < 3 ? " · " : "");
                suma += porTaquilla[i];
            }
            System.out.println(linea);
            System.out.println("Suma: " + suma + " · Vendidas: " + vendidas.get() + " · Aforo final: " + aforo);
        }
    }
    ```

    ```text
    Taquilla-1: 195 · Taquilla-2: 1 · Taquilla-3: 247 · Taquilla-4: 57
    Suma: 500 · Vendidas: 500 · Aforo final: 0
    ```

    **3.** Sin proteger se venden más de 500: dos taquillas ven `aforo > 0` a la vez cuando queda una entrada y las dos la venden. El `AtomicInteger` cuenta bien, pero no impide vender: el problema está en **comprobar y luego restar**, que son dos pasos.
    **4.** Dentro de la sección crítica va **todo**: la comprobación, la resta y el recuento. Y un solo cerrojo compartido por las cuatro taquillas.
    **5.** No: cada taquilla solo escribe en **su** posición del array, así que no hay dato compartido.

    **Parte 2 · El marcador**

    ```java
    import java.util.concurrent.atomic.AtomicInteger;

    public class Parte2Marcador {
        static int aforo = 500;
        static final AtomicInteger vendidas = new AtomicInteger();
        static final Object cerrojo = new Object();

        static boolean vender() {
            synchronized (cerrojo) {
                if (aforo > 0) {
                    try {
                        Thread.sleep(1);
                    } catch (InterruptedException e) {
                        return false;
                    }
                    aforo--;
                    vendidas.incrementAndGet();
                    return true;
                }
                return false;
            }
        }

        public static void main(String[] args) throws InterruptedException {
            // Segunda versión: sin demonio, se para con interrupt()
            // (primera versión: marcador.setDaemon(true) y no hace falta interrupt ni join)
            Thread marcador = new Thread(() -> {
                try {
                    while (true) {
                        System.out.println("Marcador: " + vendidas.get() + " vendidas");
                        Thread.sleep(20);
                    }
                } catch (InterruptedException e) {
                    System.out.println("Marcador: cierro con " + vendidas.get() + " vendidas");
                }
            }, "Marcador");

            System.out.println("Estado antes de arrancar: " + marcador.getState());
            marcador.start();

            Thread[] taquillas = new Thread[4];
            for (int i = 0; i < 4; i++) {
                taquillas[i] = new Thread(() -> {
                    while (vender()) {
                        // vender hasta que no quede aforo
                    }
                });
                taquillas[i].start();
            }
            Thread.sleep(50);
            System.out.println("Estado mientras duerme: " + marcador.getState());

            for (Thread t : taquillas) {
                t.join();
            }
            marcador.interrupt();                           // avisar al marcador de que pare
            marcador.join();
            System.out.println("Estado después del join: " + marcador.getState());
        }
    }
    ```

    ```text
    Estado antes de arrancar: NEW
    Marcador: 0 vendidas
    Marcador: 24 vendidas
    Estado mientras duerme: TIMED_WAITING
    ...
    Marcador: cierro con 500 vendidas
    Estado después del join: TERMINATED
    ```

    **1.** Porque `interrupt()` solo levanta una marca. Los métodos que esperan, como `sleep()`, comprueban esa marca y, si está levantada, se despiertan lanzando `InterruptedException`.
    **2.** El marcador seguiría para siempre y el programa no terminaría nunca (no es demonio y el `join()` esperaría sin fin).
    **3.** El bucle infinito se ejecutaría en el `main`: el programa se quedaría ahí y nunca llegaría a lanzar las taquillas.

    **Parte 3 · El acceso al recinto**

    ```java
    import java.util.concurrent.ArrayBlockingQueue;
    import java.util.concurrent.BlockingQueue;
    import java.util.concurrent.atomic.AtomicInteger;

    public class Parte3Acceso {
        public static void main(String[] args) throws InterruptedException {
            BlockingQueue<String> zona = new ArrayBlockingQueue<>(5);
            AtomicInteger revisados = new AtomicInteger();
            AtomicInteger rechazados = new AtomicInteger();

            Thread[] tornos = new Thread[2];
            for (int i = 0; i < 2; i++) {
                int id = i + 1;
                tornos[i] = new Thread(() -> {
                    try {
                        for (int j = 1; j <= 10; j++) {
                            zona.put("T" + id + "-" + j);   // espera si la zona está llena
                            Thread.sleep(10);
                        }
                    } catch (InterruptedException e) {
                        return;
                    }
                });
            }

            Thread[] vigilantes = new Thread[3];
            for (int i = 0; i < 3; i++) {
                vigilantes[i] = new Thread(() -> {
                    try {
                        while (true) {
                            String asistente = zona.take(); // espera si la zona está vacía
                            if (asistente.equals("FIN")) {
                                break;
                            }
                            Thread.sleep(30);
                            if (asistente.endsWith("7")) {
                                rechazados.incrementAndGet();
                            } else {
                                revisados.incrementAndGet();
                            }
                        }
                    } catch (InterruptedException e) {
                        return;
                    }
                });
            }

            for (Thread t : tornos) t.start();
            for (Thread v : vigilantes) v.start();
            for (Thread t : tornos) t.join();               // los tornos han terminado...
            for (int i = 0; i < 3; i++) {
                zona.put("FIN");                            // ...un FIN por cada vigilante
            }
            for (Thread v : vigilantes) v.join();
            System.out.println("Acceso: revisados " + revisados.get() + ", rechazados " + rechazados.get());
        }
    }
    ```

    **2.** Lo pone el `main`, **después** de hacer `join()` de los dos tornos, y pone **tres**, uno por vigilante.
    **5.** Un `ArrayList` no es seguro con varios hilos y no espera: habría que sincronizarlo a mano. `put()` **espera** a que haya hueco cuando la zona está llena.

    **Parte 4 · El camerino**

    ```java
    import java.util.concurrent.TimeUnit;
    import java.util.concurrent.atomic.AtomicInteger;
    import java.util.concurrent.locks.ReentrantLock;

    public class Parte4Camerino {
        static final ReentrantLock camerino = new ReentrantLock(true);   // respeta el orden de llegada
        static final AtomicInteger loUsan = new AtomicInteger();
        static final AtomicInteger furgoneta = new AtomicInteger();

        public static void main(String[] args) throws InterruptedException {
            String[] artistas = {"Marea Baja", "Los Levante", "Duna", "La Caleta", "Kiko Vela"};
            Thread[] hilos = new Thread[artistas.length];
            for (int i = 0; i < artistas.length; i++) {
                String nombre = artistas[i];
                hilos[i] = new Thread(() -> {
                    try {
                        if (camerino.tryLock(500, TimeUnit.MILLISECONDS)) {
                            try {
                                System.out.println(nombre + " entra en el camerino");
                                Thread.sleep(200);
                                loUsan.incrementAndGet();
                                System.out.println(nombre + " sale del camerino");
                            } finally {
                                camerino.unlock();
                            }
                        } else {
                            furgoneta.incrementAndGet();
                            System.out.println(nombre + " se cambia en la furgoneta");
                        }
                    } catch (InterruptedException e) {
                        return;
                    }
                });
                hilos[i].start();
            }
            for (Thread h : hilos) {
                h.join();
            }
            System.out.println("Camerino: lo usan " + loUsan.get() + ", se van a la furgoneta " + furgoneta.get());
        }
    }
    ```

    **3.** Caben **3**: el primero entra en 0 y sale en 200; el segundo, en 200; el tercero, en 400. El cuarto tendría que esperar hasta los 600 ms y se cansa a los 500.
    **4.** Con `synchronized` no se puede esperar con un límite: el hilo espera para siempre. El `true` hace que el cerrojo respete el **orden de llegada**.

    **Parte 5 · El escenario**

    ```java
    public class Parte5Escenario {
        static final Object mesa = new Object();
        static final Object consola = new Object();

        static void pausa(int ms) {
            try {
                Thread.sleep(ms);
            } catch (InterruptedException e) {
                // nada
            }
        }

        public static void main(String[] args) throws InterruptedException {
            Thread sonido = new Thread(() -> {
                synchronized (mesa) {
                    System.out.println("Sonido tiene la mesa");
                    pausa(100);
                    synchronized (consola) {
                        System.out.println("Sonido hace la prueba");
                    }
                }
            });
            Thread luces = new Thread(() -> {
                synchronized (consola) {
                    System.out.println("Luces tiene la consola");
                    pausa(100);
                    synchronized (mesa) {
                        System.out.println("Luces hace la prueba");
                    }
                }
            });
            sonido.setDaemon(true);
            luces.setDaemon(true);
            sonido.start();
            luces.start();
            sonido.join(2000);
            luces.join(2000);
            if (sonido.isAlive() && luces.isAlive()) {
                System.out.println("¡Interbloqueo! Sonido: " + sonido.getState() + " · Luces: " + luces.getState());
            } else {
                System.out.println("Los dos han hecho la prueba");
            }
        }
    }
    ```

    ```text
    Sonido tiene la mesa
    Luces tiene la consola
    ¡Interbloqueo! Sonido: BLOCKED · Luces: BLOCKED
    ```

    **3.** Tabla de pasos:

    | Paso | Sonido | Luces |
    |---|---|---|
    | 1 | Coge la mesa | Coge la consola |
    | 2 | Espera la consola (la tiene Luces) | Espera la mesa (la tiene Sonido) |
    | 3 | Sigue esperando | Sigue esperando |

    Se cumplen las cuatro condiciones: exclusión mutua (cada equipo, uno a la vez), retener y esperar (cada uno tiene uno y espera el otro), no expropiación (nadie se lo quita) y espera circular.

    **4.** Primera forma, el mismo orden:

    ```java
    public class Parte5Orden {
        static final Object mesa = new Object();
        static final Object consola = new Object();

        static void pausa(int ms) {
            try {
                Thread.sleep(ms);
            } catch (InterruptedException e) {
                // nada
            }
        }

        public static void main(String[] args) throws InterruptedException {
            Thread sonido = new Thread(() -> {
                synchronized (mesa) {
                    System.out.println("Sonido tiene la mesa");
                    pausa(100);
                    synchronized (consola) {
                        System.out.println("Sonido hace la prueba");
                    }
                }
            });
            Thread luces = new Thread(() -> {
                synchronized (mesa) {                       // también primero la mesa
                    System.out.println("Luces tiene la mesa");
                    pausa(100);
                    synchronized (consola) {
                        System.out.println("Luces hace la prueba");
                    }
                }
            });
            sonido.setDaemon(true);
            luces.setDaemon(true);
            sonido.start();
            luces.start();
            sonido.join(2000);
            luces.join(2000);
            if (sonido.isAlive() && luces.isAlive()) {
                System.out.println("¡Interbloqueo! Sonido: " + sonido.getState() + " · Luces: " + luces.getState());
            } else {
                System.out.println("Los dos han hecho la prueba");
            }
        }
    }
    ```

    Segunda forma, `tryLock()` y reintentar:

    ```java
    import java.util.concurrent.ThreadLocalRandom;
    import java.util.concurrent.locks.ReentrantLock;

    public class Parte5TryLock {
        static final ReentrantLock mesa = new ReentrantLock();
        static final ReentrantLock consola = new ReentrantLock();

        static void pausa(int ms) {
            try {
                Thread.sleep(ms);
            } catch (InterruptedException e) {
                // nada
            }
        }

        // Coge la primera; si no consigue la segunda, suelta la primera y lo reintenta
        static void prueba(String tecnico, ReentrantLock primera, ReentrantLock segunda) {
            int intentos = 0;
            while (true) {
                intentos++;
                primera.lock();
                try {
                    pausa(100);
                    if (segunda.tryLock()) {
                        try {
                            System.out.println(tecnico + " hace la prueba (intento " + intentos + ")");
                            return;
                        } finally {
                            segunda.unlock();
                        }
                    }
                } finally {
                    primera.unlock();
                }
                pausa(ThreadLocalRandom.current().nextInt(50, 200));
            }
        }

        public static void main(String[] args) throws InterruptedException {
            Thread sonido = new Thread(() -> prueba("Sonido", mesa, consola));
            Thread luces = new Thread(() -> prueba("Luces", consola, mesa));   // orden cruzado
            sonido.start();
            luces.start();
            sonido.join();
            luces.join();
            System.out.println("Los dos han hecho la prueba");
        }
    }
    ```

    **5.** `BLOCKED` es el estado de un hilo esperando un cerrojo de `synchronized`. Un hilo parado en `lock()` de un `ReentrantLock` aparece como `WAITING`.

    **Parte 6 · Teoría**

    **1.** Comparten la memoria del proceso: `aforo`, el `AtomicInteger`, el cerrojo y el array. Cada una tiene su propia pila: sus variables locales, como `id`.
    **2.** Porque el problema no es la resta, sino que entre la comprobación (`aforo > 0`) y la resta puede colarse otra taquilla. Hay que hacer las dos cosas juntas.
    **3.** `AtomicInteger` para una sola variable con una operación sencilla; `synchronized` para varias operaciones que van juntas; `ReentrantLock` cuando necesitas no esperar, esperar con límite o respetar el orden de llegada.
    **4.** En el interbloqueo los hilos esperan **para siempre** y ninguno avanza. En la inanición los demás sí avanzan, pero a un hilo nunca le llega el turno. En la parte 4, el `ReentrantLock(true)` evita la inanición porque reparte el cerrojo por orden de llegada.
