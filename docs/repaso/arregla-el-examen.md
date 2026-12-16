# Práctica guiada: arregla el examen

Vamos a rehacer la parte práctica del examen del 9 de diciembre, pero de otra forma: **no empiezas de cero**. Te damos el examen ya resuelto… y **roto**. Tiene los errores que más se vieron en las entregas. Tu trabajo es de detective: ejecutar, observar qué falla, entender por qué y arreglarlo.

!!! tip "Antes de empezar"
    Si no tienes clara la lógica del examen, lee primero la [guía de resolución del examen](guia-examen.md): explica paso a paso qué había que hacer y por qué.

!!! success "Descarga el código"
    **[Descarga aquí todos los ficheros (arregla-el-examen.zip)](descargas/arregla-el-examen.zip)**. Descomprímelo y abre la carpeta `arregla-el-examen` en VS Code: dentro tienes `ejercicio1` y `ejercicio2`, cada uno con sus ficheros. Ejecuta `PrepararAsignaturas` y `Apuntes` desde la misma carpeta: en VS Code, la carpeta que tengas abierta. `Apuntes` muestra al empezar cuál es.

    También puedes copiar cada fichero desde los desplegables de cada ejercicio, con el botón de copiar de la esquina.

!!! info "Cómo trabajar"
    - Los ficheros no llevan `package`: si los pones dentro de una carpeta de paquete, añade tú la línea `package`.
    - Sigue los pasos **en orden**. En cada uno: ejecuta, mira el **síntoma**, intenta explicarlo y arréglalo. Si te atascas, abre la **pista**.
    - Cambia **solo** lo que haga falta para arreglar cada error. No reescribas el programa entero.
    - Ejecuta varias veces después de cada arreglo: con hilos, que salga bien una vez no basta.
    - Si aprobaste el examen, ayuda a un compañero sin tocar su teclado, o ve directamente a los **retos** del final.

## Ejercicio 1 · Procesos: mis apuntes

Recuerda el enunciado: el programa `Apuntes` muestra la carpeta de trabajo y el contenido de `asignaturas`; revisa **a la vez** todas las asignaturas (al día con 2 o más `.pdf`, atrasada con menos, error si la carpeta no existe); a la vez hace una copia de seguridad que tarda 8 segundos; cuando acaba la revisión, le da **2 segundos más como máximo** y, si no ha terminado, la cancela y comprueba que ha muerto. Todos los procesos se lanzan **antes** de leer ninguno.

### Paso 0 · Prepara el terreno

1. Copia `PrepararAsignaturas.java` y ejecútalo **una vez**. Crea la carpeta `asignaturas` con `psp` (2 `.pdf`), `ad` (1 `.pdf`) y `di` (3 `.pdf`). `eie` no existe a propósito.
2. Copia `Apuntes.java`, la versión rota.

??? note "PrepararAsignaturas.java"
    ```java
    import java.io.IOException;
    import java.nio.file.Files;
    import java.nio.file.Path;

    // Crea la carpeta asignaturas con los apuntes de prueba. Ejecútalo una vez.
    public class PrepararAsignaturas {
        public static void main(String[] args) throws IOException {
            crear("psp", "tema1.pdf", "tema2.pdf", "ideas.txt");
            crear("ad", "tema1.pdf", "notas.txt", "esquema.txt");
            crear("di", "tema1.pdf", "tema2.pdf", "tema3.pdf");
            // eie no se crea a propósito: es la asignatura que da error
            System.out.println("Carpeta asignaturas creada en " + Path.of("asignaturas").toAbsolutePath());
        }

        static void crear(String asignatura, String... ficheros) throws IOException {
            Path carpeta = Path.of("asignaturas", asignatura);
            Files.createDirectories(carpeta);
            for (String f : ficheros) {
                Path p = carpeta.resolve(f);
                if (!Files.exists(p)) {
                    Files.writeString(p, "apuntes de " + asignatura);
                }
            }
        }
    }
    ```

??? note "Apuntes.java (versión rota)"
    ```java
    import java.io.BufferedReader;
    import java.io.IOException;
    import java.util.ArrayList;
    import java.util.List;

    public class Apuntes {
        static final String[] ASIGNATURAS = {"psp", "ad", "di", "eie"};
        static final boolean WINDOWS = System.getProperty("os.name").toLowerCase().contains("win");

        // ----- Métodos de la plantilla (no hace falta tocarlos) -----

        // Comando que lista una carpeta: dir /b en Windows, ls en Linux y macOS
        static List<String> listar(String carpeta) {
            List<String> comando = new ArrayList<>();
            if (WINDOWS) {
                comando.addAll(List.of("cmd", "/c", "dir", "/b", carpeta.replace("/", "\\")));
            } else {
                comando.addAll(List.of("ls", carpeta));
            }
            return comando;
        }

        // Comando que duerme unos segundos
        static List<String> dormir(int segundos) {
            if (WINDOWS) {
                return List.of("powershell", "-Command", "Start-Sleep " + segundos);
            }
            return List.of("sleep", String.valueOf(segundos));
        }

        // ----- El programa -----

        public static void main(String[] args) throws IOException, InterruptedException {
            long inicio = System.nanoTime();

            // 1. Carpeta de trabajo y contenido de asignaturas
            System.out.println("Carpeta de trabajo: " + System.getProperty("user.dir"));
            Process lista = new ProcessBuilder(listar("asignaturas")).start();
            System.out.println("(código " + lista.waitFor() + ")");

            // 2. Lanzar una revisión por asignatura
            Process[] revisiones = new Process[ASIGNATURAS.length];
            for (int i = 0; i < ASIGNATURAS.length; i++) {
                revisiones[i] = new ProcessBuilder(listar("asignaturas/" + ASIGNATURAS[i])).start();
            }

            // 3. Recoger cada revisión
            int alDia = 0, atrasadas = 0, errores = 0;
            for (int i = 0; i < revisiones.length; i++) {
                int pdfs = 0;
                try (BufferedReader br = revisiones[i].inputReader()) {
                    String linea;
                    while ((linea = br.readLine()) != null) {
                        pdfs++;
                    }
                }
                String error;
                try (BufferedReader br = revisiones[i].inputReader()) {
                    error = br.readLine();
                }
                int codigo = revisiones[i].waitFor();
                if (codigo != 0) {
                    System.out.println(ASIGNATURAS[i] + ": ERROR (código " + codigo + ") " + error);
                    errores++;
                } else if (pdfs >= 2) {
                    System.out.println(ASIGNATURAS[i] + ": al día (" + pdfs + " .pdf)");
                    alDia++;
                } else {
                    System.out.println(ASIGNATURAS[i] + ": atrasada (" + pdfs + " .pdf)");
                    atrasadas++;
                }
            }

            // 4. La copia de seguridad
            Process copia = new ProcessBuilder(dormir(8)).start();
            System.out.println("PID del programa: " + ProcessHandle.current().pid() + " · PID de la copia: " + copia.pid());
            copia.waitFor();
            if (copia.isAlive()) {
                copia.destroy();
                System.out.println("La copia tarda demasiado: la cancelo. ¿Sigue viva? " + copia.isAlive());
            } else {
                System.out.println("La copia ha terminado con código " + copia.exitValue());
            }

            long ms = (System.nanoTime() - inicio) / 1_000_000;
            System.out.println("Al día: " + alDia + " · Atrasadas: " + atrasadas + " · Errores: " + errores + " · Tiempo: " + ms + " ms");
        }
    }
    ```

La salida a la que tienes que llegar (los PID y el tiempo cambian):

```text
Carpeta de trabajo: /home/alumno/practica
ad
di
psp
(código 0)
PID del programa: 5120 · PID de la copia: 5131
psp: al día (2 .pdf)
ad: atrasada (1 .pdf)
di: al día (3 .pdf)
eie: ERROR (código 2) ls: cannot access 'asignaturas/eie': No such file or directory
La copia tarda demasiado: la cancelo. ¿Sigue viva? false
Al día: 2 · Atrasadas: 1 · Errores: 1 · Tiempo: 2126 ms
```

### Paso 1 · `Stream closed`

**Ejecuta.** El programa revienta enseguida:

```text
Exception in thread "main" java.io.IOException: Stream closed
	at java.base/java.io.BufferedReader.readLine(...)
	at Apuntes.main(Apuntes.java:...)
```

**Piensa:** ¿en qué línea falla? ¿Qué flujo del hijo se está leyendo ahí? ¿Por qué ese flujo ya está cerrado?

??? tip "Pista"
    Un hijo tiene **dos** flujos de salida: la salida estándar (`inputReader()`) y la de errores (`errorReader()`). El mensaje de error del `ls` o del `dir` va por la de errores. Mira con qué método se lee el error: si lees dos veces el mismo flujo, la segunda vez ya está cerrado por el primer `try`.

### Paso 2 · ¿Dónde está el listado?

**Ejecuta.** Ya no revienta, pero entre «Carpeta de trabajo» y «(código 0)» no aparece el contenido de `asignaturas`.

**Piensa:** el enunciado pide mostrarlo «tal como lo muestra el sistema». ¿A dónde va la salida del hijo si nadie la lee?

??? tip "Pista"
    Sin nada más, la salida del hijo va por una tubería hacia el padre, y el padre no la lee. Para que el hijo escriba **directamente en tu consola** hay un método de `ProcessBuilder` que ya usamos en el tema.

### Paso 3 · `ad` está al día… pero solo tiene un PDF

**Mira la salida:** `ad: al día (3 .pdf)`. Pero `ad` tiene `tema1.pdf`, `notas.txt` y `esquema.txt`.

**Piensa:** ¿qué está contando el bucle?

??? tip "Pista"
    Cuenta **todas** las líneas que escribe el `ls` o el `dir`, una por fichero. Solo hay que contar las que terminan en `.pdf` (en minúsculas o mayúsculas).

### Paso 4 · Tarda 8 segundos

**Mide:** el resumen dice `Tiempo: 8…` y nunca aparece «La copia tarda demasiado».

**Piensa, con el enunciado delante:**

1. ¿Cuándo se lanza la copia: antes o después de revisar las asignaturas? ¿Qué dice el requisito?
2. ¿Cuánto tiempo espera el programa a la copia? ¿Cuánto debería esperar como máximo?
3. Después de un `waitFor()` sin límite, ¿puede estar viva la copia? ¿Se llega a ejecutar alguna vez el `destroy()`?

??? tip "Pista"
    - La copia se lanza **antes del bucle que lee las revisiones**, junto con ellas, y es ahí donde se muestran los PID.
    - `waitFor()` espera lo que haga falta. Para esperar como mucho 2 segundos: `waitFor(2, TimeUnit.SECONDS)`, que devuelve `true` si terminó a tiempo y `false` si no.

### Paso 5 · «¿Sigue viva? true»

Si al arreglar el paso 4 has dejado el `destroy()` y justo después el `isAlive()`, puede salir `¿Sigue viva? true`.

**Piensa:** ¿`destroy()` espera a que el proceso muera?

??? tip "Pista"
    `destroy()` solo **pide** al proceso que termine y vuelve al momento. Hay que esperar a que muera (con `waitFor`, mejor con un límite) y, si no hace caso, usar `destroyForcibly()`. Además, el programa no puede terminar dejando ningún hijo vivo.

### Paso 6 · Comprueba

Compara tu salida con la del paso 0, línea a línea. Comprueba también los tres requisitos:

- [ ] Todos los procesos (revisiones y copia) se lanzan antes de leer ninguno.
- [ ] Funciona en Windows, Linux y macOS (solo usa los métodos `listar` y `dormir`).
- [ ] No queda ningún hijo vivo al terminar.

## Ejercicio 2 · Hilos: el supermercado

Recuerda el enunciado: 3 camiones descargan 15 cajas cada uno (numeradas de forma única y seguida desde 1) en un almacén donde caben 6; 3 reponedores las sacan, rechazan las de más de `PESO_MAXIMO` y colocan las demás. Para colocarlas hay que subirlas: por el **montacargas** (uno a la vez, 30 ms), o por la **escalera** (50 ms) si llevan más de `ESPERA_MAXIMA_MS` esperando. Una **pantalla**, que no es demonio, muestra cada 100 ms el almacén y el estado de cada reponedor, y al final se apaga de forma ordenada.

### Paso 0 · Copia los ficheros

`Caja.java` es la de la plantilla: **no la toques**. Le hemos añadido una comprobación: cuenta las cajas que se crean con un número repetido.

??? note "Caja.java (no la modifiques)"
    ```java
    // Clase de la plantilla: NO la modifiques.
    public class Caja {
        private static final boolean[] creadas = new boolean[1000];
        private static int repetidas = 0;

        private final int numero;

        public Caja(int numero) {
            this.numero = numero;
            registrar(numero);
        }

        public int getNumero() { return numero; }

        // Peso en kg: entre 1 y 30
        public int getPeso() { return 1 + (numero * 7) % 30; }

        // Una de cada tres cajas es de productos refrigerados
        public boolean isRefrigerada() { return numero % 3 == 0; }

        // Comprobación: cuenta las cajas que se crean con un número ya usado
        private static synchronized void registrar(int numero) {
            if (numero > 0 && numero < creadas.length) {
                if (creadas[numero]) {
                    repetidas++;
                }
                creadas[numero] = true;
            }
        }

        public static synchronized int getRepetidas() { return repetidas; }

        @Override
        public String toString() { return "Caja-" + numero; }
    }
    ```

??? note "Pantalla.java"
    ```java
    public class Pantalla implements Runnable {
        private final Thread[] reponedores;

        public Pantalla(Thread[] reponedores) {
            this.reponedores = reponedores;
        }

        @Override
        public void run() {
            try {
                while (true) {
                    StringBuilder sb = new StringBuilder("[Pantalla] almacén: " + Supermercado.almacen.size());
                    for (Thread r : reponedores) {
                        sb.append(" · ").append(r.getName()).append(": ").append(r.getState());
                    }
                    System.out.println(sb);
                    Thread.sleep(100);
                }
            } catch (InterruptedException e) {
                System.out.println("[Pantalla] apagada");
            }
        }
    }
    ```

??? note "Supermercado.java (versión rota)"
    ```java
    import java.util.concurrent.ArrayBlockingQueue;
    import java.util.concurrent.BlockingQueue;
    import java.util.concurrent.TimeUnit;
    import java.util.concurrent.atomic.AtomicInteger;
    import java.util.concurrent.locks.ReentrantLock;

    public class Supermercado {
        static final int PESO_MAXIMO = 25;
        static final int ESPERA_MAXIMA_MS = 60;
        static final Caja FIN = new Caja(-1);                       // aviso de fin

        static final BlockingQueue<Caja> almacen = new ArrayBlockingQueue<>(6);
        static final AtomicInteger siguiente = new AtomicInteger(1);
        static final AtomicInteger descargadas = new AtomicInteger();
        static final AtomicInteger colocadas = new AtomicInteger();
        static final AtomicInteger rechazadas = new AtomicInteger();
        static final AtomicInteger kgColocados = new AtomicInteger();

        static final ReentrantLock montacargas = new ReentrantLock();
        static final AtomicInteger porMontacargas = new AtomicInteger();
        static final AtomicInteger porEscalera = new AtomicInteger();

        // ----- Apartado 1: camiones (productores) -----
        static void descargar() {
            try {
                for (int i = 0; i < 15; i++) {
                    Caja caja = new Caja(siguiente.get());
                    siguiente.incrementAndGet();
                    almacen.put(caja);                                   
                    descargadas.incrementAndGet();
                    Thread.sleep(20);
                }
            } catch (InterruptedException e) {
                return;
            }
        }

        // ----- Apartado 1: reponedores (consumidores) -----
        static void reponer() {
            try {
                while (true) {
                    Caja caja = almacen.poll();
                    if (caja == FIN) {
                        break;
                    }
                    if (caja.getPeso() > PESO_MAXIMO) {
                        rechazadas.incrementAndGet();
                    } else {
                        subir(caja);                                     
                        Thread.sleep(caja.isRefrigerada() ? 20 : 40);
                        colocadas.incrementAndGet();
                        kgColocados.addAndGet(caja.getPeso());
                    }
                }
            } catch (InterruptedException e) {
                return;
            }
        }

        // ----- Apartado 2: el montacargas -----
        static void subir(Caja caja) throws InterruptedException {
            if (montacargas.tryLock(ESPERA_MAXIMA_MS, TimeUnit.MILLISECONDS)) {
                Thread.sleep(30);
                porMontacargas.incrementAndGet();
                if (caja.isRefrigerada()) {
                    return;                                              // las refrigeradas, rápido a su sitio
                }
                montacargas.unlock();
            } else {
                Thread.sleep(50);                                        
                porEscalera.incrementAndGet();
            }
        }

        public static void main(String[] args) throws InterruptedException {
            Thread[] camiones = new Thread[3];
            Thread[] reponedores = new Thread[3];
            for (int i = 0; i < 3; i++) {
                camiones[i] = new Thread(Supermercado::descargar, "Camion-" + (i + 1));
                reponedores[i] = new Thread(Supermercado::reponer, "Reponedor-" + (i + 1));
            }

            // ----- Apartado 3: la pantalla -----
            Thread pantalla = new Thread(new Pantalla(reponedores), "Pantalla");
            pantalla.setDaemon(true);
            pantalla.start();

            for (Thread c : camiones) c.start();
            for (Thread r : reponedores) r.start();

            for (Thread c : camiones) c.join();
            almacen.put(FIN);                                            // aviso de fin
            for (Thread r : reponedores) r.join();

            System.out.println("Descargadas " + descargadas.get() + " · Colocadas " + colocadas.get()
                    + " · Rechazadas " + rechazadas.get() + " · Kg colocados " + kgColocados.get());
            System.out.println("Cuadra: " + (descargadas.get() == colocadas.get() + rechazadas.get() ? "sí" : "no"));
            System.out.println("Por montacargas: " + porMontacargas.get() + " · Por escalera: " + porEscalera.get());
            System.out.println("Cajas repetidas: " + Caja.getRepetidas());
        }
    }
    ```

La salida a la que tienes que llegar (las líneas de la pantalla, y X e Y, cambian en cada ejecución):

```text
[Pantalla] almacén: 0 · Reponedor-1: RUNNABLE · Reponedor-2: WAITING · Reponedor-3: WAITING
[Pantalla] almacén: 3 · Reponedor-1: TIMED_WAITING · Reponedor-2: WAITING · Reponedor-3: TIMED_WAITING
...
[Pantalla] apagada
Descargadas 45 · Colocadas 38 · Rechazadas 7 · Kg colocados 494
Cuadra: sí
Por montacargas: 37 · Por escalera: 1
Cajas repetidas: 0
```

### Paso 1 · `NullPointerException`

**Ejecuta.** Salen errores como este:

```text
Exception in thread "Reponedor-3" java.lang.NullPointerException:
Cannot invoke "Caja.getPeso()" because "<local0>" is null
	at Supermercado.reponer(Supermercado.java:46)
```

**Piensa:** ¿de dónde sale una caja `null`? ¿Qué hace el método con el que el reponedor saca la caja cuando el almacén está **vacío**?

??? tip "Pista"
    `poll()` **no espera**: si la cola está vacía, devuelve `null`. El método de `BlockingQueue` que espera a que haya algo es otro.

### Paso 2 · No termina

**Ejecuta.** Ya no hay errores, pero el programa **no acaba**: tienes que pararlo a mano. Fíjate en la pantalla: ¿en qué estado se quedan los reponedores?

**Piensa:** ¿cuántos reponedores hay? ¿Cuántos avisos de fin se meten en el almacén? ¿Qué le pasa al reponedor que no recibe ninguno?

??? tip "Pista"
    Cada reponedor sale del bucle cuando recibe **su** `FIN`. Con un solo `FIN`, uno termina y los otros dos se quedan esperando en `take()` para siempre (`WAITING`). Hace falta **un `FIN` por reponedor**, y los pone el `main` cuando han terminado **todos** los camiones.

### Paso 3 · Cajas repetidas

**Ejecuta 3 o 4 veces.** Mira las dos últimas líneas: a veces `Cajas repetidas` no es 0 y `Kg colocados` no es 494.

**Piensa:** ¿cómo se calcula el número de cada caja? ¿Qué puede pasar si dos camiones lo hacen exactamente a la vez?

??? tip "Pista"
    `siguiente.get()` y `siguiente.incrementAndGet()` son **dos** operaciones: entre una y otra, otro camión puede leer el mismo número. Las clases atómicas tienen un método que **lee y suma en un solo paso**.

### Paso 4 · Casi todo por la escalera

**Ejecuta varias veces.** Mira `Por montacargas: X · Por escalera: Y`. Con un montacargas que tarda solo 30 ms, casi todas deberían subir por él, pero la mitad suben por la escalera.

**Piensa:** cuando un reponedor sube una caja **refrigerada**, ¿quién suelta el montacargas? ¿Qué les pasa a los demás reponedores después?

??? tip "Pista"
    Con `return` se sale del método **sin llegar al `unlock()`**: el montacargas se queda cogido para siempre y los demás, tras esperar `ESPERA_MAXIMA_MS`, suben por la escalera. Recuerda la regla de oro de `Lock`: el `unlock()` va **siempre en un `finally`**.

### Paso 5 · La pantalla no se apaga

**Ejecuta.** Termina, pero nunca sale `[Pantalla] apagada`.

**Piensa:** ¿qué hace la JVM con un hilo demonio cuando terminan los demás? ¿Se ejecuta su `catch`? ¿Qué dice el enunciado de la pantalla?

??? tip "Pista"
    La JVM corta los hilos demonio **sin interrumpirlos**, así que nunca salta la `InterruptedException`. Quita el `setDaemon(true)` y, antes del resumen, avisa a la pantalla con `interrupt()` y espérala con `join()`.

### Paso 6 · Comprueba

Ejecuta **cinco veces** y comprueba en todas:

- [ ] Termina solo.
- [ ] `Descargadas 45 · Colocadas 38 · Rechazadas 7 · Kg colocados 494` y `Cuadra: sí`.
- [ ] `Cajas repetidas: 0`.
- [ ] Casi todas las cajas suben por el montacargas, y X + Y = 38.
- [ ] Sale `[Pantalla] apagada` **antes** del resumen.

## Retos (para quien aprobó o termina antes)

1. **¿Por qué 37 y 1?** Cambia `ESPERA_MAXIMA_MS` a 10 y luego a 100. Explica qué pasa con X e Y y por qué.
2. **Los camiones en la pantalla.** Añade a la pantalla el estado de los tres camiones. ¿En qué estado está un camión cuando el almacén está lleno?
3. **Cada reponedor, lo suyo.** Cuenta cuántas cajas coloca cada reponedor con un `int[] porReponedor` y muéstralo en el resumen. ¿Hace falta sincronizar ese array? ¿Por qué?
4. **Apuntes al día, en paralelo de verdad.** En el ejercicio 1, mide el tiempo si esperas a cada revisión justo después de lanzarla, en vez de lanzarlas todas antes. ¿Se nota? ¿Por qué con la copia de seguridad sí se nota tanto?

## Soluciones

Ábrelas solo cuando hayas terminado, para comparar.

??? success "Ejercicio 1 · Mis apuntes"
    | Paso | Síntoma | Error | Arreglo |
    |---|---|---|---|
    | 1 | `Stream closed` | El error se lee con `inputReader()` en vez de `errorReader()` | Leer el error con `errorReader()` |
    | 2 | No se ve el listado | Falta `inheritIO()` | `new ProcessBuilder(listar("asignaturas")).inheritIO().start()` |
    | 3 | `ad` sale al día con un solo PDF | Cuenta todas las líneas, no solo los `.pdf` | Contar solo las que terminan en `.pdf` |
    | 4 | Tarda 8 segundos | La copia se lanza al final y se espera sin límite | Lanzarla antes de leer las revisiones y esperar con `waitFor(2, TimeUnit.SECONDS)` |
    | 5 | `¿Sigue viva? true` | `destroy()` sin esperar a que muera | `waitFor` después de `destroy()` y, si no basta, `destroyForcibly()` |

    El programa arreglado:

    ```java
    import java.io.BufferedReader;
    import java.io.IOException;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.concurrent.TimeUnit;

    public class Apuntes {
        static final String[] ASIGNATURAS = {"psp", "ad", "di", "eie"};
        static final boolean WINDOWS = System.getProperty("os.name").toLowerCase().contains("win");

        // ----- Métodos de la plantilla (no hace falta tocarlos) -----

        // Comando que lista una carpeta: dir /b en Windows, ls en Linux y macOS
        static List<String> listar(String carpeta) {
            List<String> comando = new ArrayList<>();
            if (WINDOWS) {
                comando.addAll(List.of("cmd", "/c", "dir", "/b", carpeta.replace("/", "\\")));
            } else {
                comando.addAll(List.of("ls", carpeta));
            }
            return comando;
        }

        // Comando que duerme unos segundos
        static List<String> dormir(int segundos) {
            if (WINDOWS) {
                return List.of("powershell", "-Command", "Start-Sleep " + segundos);
            }
            return List.of("sleep", String.valueOf(segundos));
        }

        // ----- El programa -----

        public static void main(String[] args) throws IOException, InterruptedException {
            long inicio = System.nanoTime();

            // 1. Carpeta de trabajo y contenido de asignaturas, tal como lo muestra el sistema
            System.out.println("Carpeta de trabajo: " + System.getProperty("user.dir"));
            Process lista = new ProcessBuilder(listar("asignaturas")).inheritIO().start();
            System.out.println("(código " + lista.waitFor() + ")");

            // 2. Lanzar TODO antes de leer nada: la copia y una revisión por asignatura
            Process copia = new ProcessBuilder(dormir(8)).start();
            System.out.println("PID del programa: " + ProcessHandle.current().pid() + " · PID de la copia: " + copia.pid());

            Process[] revisiones = new Process[ASIGNATURAS.length];
            for (int i = 0; i < ASIGNATURAS.length; i++) {
                revisiones[i] = new ProcessBuilder(listar("asignaturas/" + ASIGNATURAS[i])).start();
            }

            // 3. Recoger cada revisión
            int alDia = 0, atrasadas = 0, errores = 0;
            for (int i = 0; i < revisiones.length; i++) {
                int pdfs = 0;
                try (BufferedReader br = revisiones[i].inputReader()) {
                    String linea;
                    while ((linea = br.readLine()) != null) {
                        if (linea.toLowerCase().endsWith(".pdf")) {
                            pdfs++;
                        }
                    }
                }
                String error;
                try (BufferedReader br = revisiones[i].errorReader()) {
                    error = br.readLine();
                }
                int codigo = revisiones[i].waitFor();
                if (codigo != 0) {
                    System.out.println(ASIGNATURAS[i] + ": ERROR (código " + codigo + ") " + error);
                    errores++;
                } else if (pdfs >= 2) {
                    System.out.println(ASIGNATURAS[i] + ": al día (" + pdfs + " .pdf)");
                    alDia++;
                } else {
                    System.out.println(ASIGNATURAS[i] + ": atrasada (" + pdfs + " .pdf)");
                    atrasadas++;
                }
            }

            // 4. La copia: 2 segundos más como máximo
            if (copia.waitFor(2, TimeUnit.SECONDS)) {
                System.out.println("La copia ha terminado con código " + copia.exitValue());
            } else {
                copia.destroy();
                if (!copia.waitFor(2, TimeUnit.SECONDS)) {
                    copia.destroyForcibly();
                    copia.waitFor();
                }
                System.out.println("La copia tarda demasiado: la cancelo. ¿Sigue viva? " + copia.isAlive());
            }

            long ms = (System.nanoTime() - inicio) / 1_000_000;
            System.out.println("Al día: " + alDia + " · Atrasadas: " + atrasadas + " · Errores: " + errores + " · Tiempo: " + ms + " ms");
        }
    }
    ```

??? success "Ejercicio 2 · El supermercado"
    | Paso | Síntoma | Error | Arreglo |
    |---|---|---|---|
    | 1 | `NullPointerException` | `poll()` en vez de `take()` | `take()`, que espera si el almacén está vacío |
    | 2 | No termina | Un solo `FIN` para tres reponedores | Un `FIN` por reponedor, después de los `join()` de los camiones |
    | 3 | `Cajas repetidas` mayor que 0 | `get()` e `incrementAndGet()` por separado | `getAndIncrement()` |
    | 4 | Casi todas las cajas suben por la escalera | `return` sin `unlock()` | `unlock()` en un `finally` |
    | 5 | Nunca sale «[Pantalla] apagada» | La pantalla es un hilo demonio | Sin demonio; `interrupt()` y `join()` antes del resumen |

    El programa arreglado (`Pantalla.java` y `Caja.java` no cambian):

    ```java
    import java.util.concurrent.ArrayBlockingQueue;
    import java.util.concurrent.BlockingQueue;
    import java.util.concurrent.TimeUnit;
    import java.util.concurrent.atomic.AtomicInteger;
    import java.util.concurrent.locks.ReentrantLock;

    public class Supermercado {
        static final int PESO_MAXIMO = 25;
        static final int ESPERA_MAXIMA_MS = 60;
        static final Caja FIN = new Caja(-1);                       // aviso de fin

        static final BlockingQueue<Caja> almacen = new ArrayBlockingQueue<>(6);
        static final AtomicInteger siguiente = new AtomicInteger(1);
        static final AtomicInteger descargadas = new AtomicInteger();
        static final AtomicInteger colocadas = new AtomicInteger();
        static final AtomicInteger rechazadas = new AtomicInteger();
        static final AtomicInteger kgColocados = new AtomicInteger();

        static final ReentrantLock montacargas = new ReentrantLock();
        static final AtomicInteger porMontacargas = new AtomicInteger();
        static final AtomicInteger porEscalera = new AtomicInteger();

        // ----- Apartado 1: camiones (productores) -----
        static void descargar() {
            try {
                for (int i = 0; i < 15; i++) {
                    Caja caja = new Caja(siguiente.getAndIncrement());   // número único en un solo paso
                    almacen.put(caja);                                   // espera si el almacén está lleno
                    descargadas.incrementAndGet();
                    Thread.sleep(20);
                }
            } catch (InterruptedException e) {
                return;
            }
        }

        // ----- Apartado 1: reponedores (consumidores) -----
        static void reponer() {
            try {
                while (true) {
                    Caja caja = almacen.take();                          // espera si está vacío
                    if (caja == FIN) {
                        break;
                    }
                    if (caja.getPeso() > PESO_MAXIMO) {
                        rechazadas.incrementAndGet();
                    } else {
                        subir(caja);                                     // apartado 2
                        Thread.sleep(caja.isRefrigerada() ? 20 : 40);
                        colocadas.incrementAndGet();
                        kgColocados.addAndGet(caja.getPeso());
                    }
                }
            } catch (InterruptedException e) {
                return;
            }
        }

        // ----- Apartado 2: el montacargas -----
        static void subir(Caja caja) throws InterruptedException {
            if (montacargas.tryLock(ESPERA_MAXIMA_MS, TimeUnit.MILLISECONDS)) {
                try {
                    Thread.sleep(30);
                    porMontacargas.incrementAndGet();
                } finally {
                    montacargas.unlock();                                // SIEMPRE en el finally
                }
            } else {
                Thread.sleep(50);                                        // por la escalera
                porEscalera.incrementAndGet();
            }
        }

        public static void main(String[] args) throws InterruptedException {
            Thread[] camiones = new Thread[3];
            Thread[] reponedores = new Thread[3];
            for (int i = 0; i < 3; i++) {
                camiones[i] = new Thread(Supermercado::descargar, "Camion-" + (i + 1));
                reponedores[i] = new Thread(Supermercado::reponer, "Reponedor-" + (i + 1));
            }

            // ----- Apartado 3: la pantalla (no es demonio) -----
            Thread pantalla = new Thread(new Pantalla(reponedores), "Pantalla");
            pantalla.start();

            for (Thread c : camiones) c.start();
            for (Thread r : reponedores) r.start();

            for (Thread c : camiones) c.join();                          // los camiones han terminado...
            for (int i = 0; i < 3; i++) {
                almacen.put(FIN);                                        // ...un FIN por reponedor
            }
            for (Thread r : reponedores) r.join();

            pantalla.interrupt();                                        // apagar la pantalla
            pantalla.join();

            System.out.println("Descargadas " + descargadas.get() + " · Colocadas " + colocadas.get()
                    + " · Rechazadas " + rechazadas.get() + " · Kg colocados " + kgColocados.get());
            System.out.println("Cuadra: " + (descargadas.get() == colocadas.get() + rechazadas.get() ? "sí" : "no"));
            System.out.println("Por montacargas: " + porMontacargas.get() + " · Por escalera: " + porEscalera.get());
            System.out.println("Cajas repetidas: " + Caja.getRepetidas());
        }
    }
    ```

    **Retos.** (1) Con 10 ms muchas más cajas suben por la escalera; con 100 ms siempre da tiempo a que se libere el montacargas, que tarda 30 ms. (2) Un camión con el almacén lleno está en `WAITING`, dentro de `put()`. (3) No hace falta sincronizar `porReponedor`: cada reponedor solo escribe en su posición. (4) Con `ls`/`dir` apenas se nota; con la copia de 8 segundos, sí.
