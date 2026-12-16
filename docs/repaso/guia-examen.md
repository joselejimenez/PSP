# Guía de resolución del examen práctico

Esta guía explica **cómo se piensa y se resuelve** la parte práctica del examen del 9 de diciembre, paso a paso. No es solo la solución: en cada paso tienes **qué hay que hacer**, **por qué** y **el trozo de código** que lo resuelve. Léela con el enunciado al lado.

!!! tip "Cómo usarla"
    - Léela antes de hacer la [práctica guiada: arregla el examen](arregla-el-examen.md). Así entenderás por qué falla cada cosa.
    - Cada paso se apoya en el anterior. Al final de cada ejercicio tienes el programa completo.

## Antes de escribir código: leer el enunciado

Un enunciado de examen siempre esconde una lista de tareas. Lo primero es **subrayar los verbos y los números**, porque cada uno es algo que tu programa tiene que hacer:

- «muestra en qué carpeta está trabajando» → una línea de código.
- «revisa **a la vez** todas las asignaturas» → varios procesos **lanzados juntos**.
- «le da **2 segundos más como máximo**» → `waitFor` con límite.
- «se lanzan **antes de empezar a leer** ninguno» → primero todos los `start()`, después todas las lecturas.

Haz esa lista en un papel antes de empezar. Al terminar, repásala: cada línea de la lista tiene que estar en tu código.

## Ejercicio 1 · Procesos: mis apuntes

### La idea

El programa no mira los ficheros él mismo: **le pide al sistema operativo** que los liste, lanzando `ls` (Linux y macOS) o `dir` (Windows) como **procesos hijos**. Después **lee lo que escriben** esos hijos y decide.

La plantilla ya te da dos métodos que devuelven el comando correcto para cada sistema:

| Método | Qué comando devuelve |
|---|---|
| `listar("asignaturas/psp")` | `ls asignaturas/psp` o `cmd /c dir /b asignaturas\psp` |
| `dormir(8)` | `sleep 8` o `powershell -Command Start-Sleep 8` |

Así que nunca escribes el comando a mano: siempre `new ProcessBuilder(listar(...))` o `new ProcessBuilder(dormir(...))`.

### Paso 1 · Carpeta de trabajo y contenido de `asignaturas`

**Qué pide:** mostrar la carpeta desde la que se ejecuta y el contenido de `asignaturas` «tal como lo muestra el sistema», con su código de salida.

**Cómo se piensa:** «tal como lo muestra el sistema» significa que **no** lo lees tú: dejas que el hijo escriba directamente en tu consola. Eso es `inheritIO()`.

```java
long inicio = System.nanoTime();                     // para el tiempo total del final

System.out.println("Carpeta de trabajo: " + System.getProperty("user.dir"));
Process lista = new ProcessBuilder(listar("asignaturas")).inheritIO().start();
System.out.println("(código " + lista.waitFor() + ")");
```

`waitFor()` aquí está bien: es un comando rápido y queremos que termine de mostrar el listado antes de seguir.

### Paso 2 · Lanzar todos los procesos a la vez

**Qué pide:** revisar las asignaturas **a la vez** y, **al mismo tiempo**, la copia de seguridad. Y todos los procesos se lanzan **antes de leer ninguno**.

**Cómo se piensa:** si lanzas uno y esperas a que termine antes de lanzar el siguiente, no van «a la vez». Hay que hacer `start()` de todos, guardar los `Process` en un array y, **después**, leerlos uno por uno.

```java
// La copia de seguridad: se lanza la primera, junto con las revisiones
Process copia = new ProcessBuilder(dormir(8)).start();
System.out.println("PID del programa: " + ProcessHandle.current().pid()
        + " · PID de la copia: " + copia.pid());

// Una revisión por asignatura, todas lanzadas ya
Process[] revisiones = new Process[ASIGNATURAS.length];
for (int i = 0; i < ASIGNATURAS.length; i++) {
    revisiones[i] = new ProcessBuilder(listar("asignaturas/" + ASIGNATURAS[i])).start();
}
```

Ahora mismo hay 5 procesos hijos trabajando a la vez: la copia y 4 revisiones.

### Paso 3 · Leer cada revisión

**Qué pide:** de cada asignatura, contar sus `.pdf`. Con 2 o más, «al día»; con menos, «atrasada». Si la carpeta no existe, el error del sistema y su código.

**Cómo se piensa:** el hijo `ls`/`dir` escribe **un fichero por línea** en su salida estándar. Si la carpeta no existe, escribe un mensaje en su **salida de errores** y termina con un código **distinto de 0**. Así que, de cada hijo:

1. Leer su salida (`inputReader()`) y contar las líneas que **terminan en `.pdf`**.
2. Leer su salida de errores (`errorReader()`) por si hubo error.
3. **Después de leer**, `waitFor()` para tener el código de salida.
4. Decidir: código distinto de 0 → error; si no, al día o atrasada.

```java
int alDia = 0, atrasadas = 0, errores = 0;
for (int i = 0; i < revisiones.length; i++) {
    int pdfs = 0;
    try (BufferedReader br = revisiones[i].inputReader()) {         // 1. salida
        String linea;
        while ((linea = br.readLine()) != null) {
            if (linea.toLowerCase().endsWith(".pdf")) {
                pdfs++;
            }
        }
    }
    String error;
    try (BufferedReader br = revisiones[i].errorReader()) {         // 2. errores
        error = br.readLine();
    }
    int codigo = revisiones[i].waitFor();                           // 3. después de leer

    if (codigo != 0) {                                              // 4. decidir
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
```

!!! warning "Por qué se lee antes de `waitFor()`"
    La salida del hijo pasa por una tubería de tamaño limitado. Si el hijo escribe mucho y nadie lee, se queda esperando a que se vacíe; si a la vez el padre está en `waitFor()`, ninguno avanza nunca. Leer primero y esperar después evita ese bloqueo.

### Paso 4 · La copia: 2 segundos más como máximo

**Qué pide:** cuando termina la revisión, dar a la copia **2 segundos más como máximo**. Si sigue sin terminar, cancelarla y **comprobar que ha muerto**.

**Cómo se piensa:** la revisión tarda unos milisegundos y la copia, 8 segundos: así que nunca va a terminar a tiempo, y hay que cancelarla. Tres piezas:

- `waitFor(2, TimeUnit.SECONDS)` espera **como mucho** 2 segundos y devuelve `true` si terminó, `false` si no.
- `destroy()` **pide** al proceso que termine, pero no espera: hay que esperar después.
- Si no hace caso, `destroyForcibly()` lo termina a la fuerza.

```java
if (copia.waitFor(2, TimeUnit.SECONDS)) {
    System.out.println("La copia ha terminado con código " + copia.exitValue());
} else {
    copia.destroy();                                   // pedirle que termine
    if (!copia.waitFor(2, TimeUnit.SECONDS)) {         // esperar a que muera
        copia.destroyForcibly();                       // si no hace caso, a la fuerza
        copia.waitFor();
    }
    System.out.println("La copia tarda demasiado: la cancelo. ¿Sigue viva? " + copia.isAlive());
}
```

Con esto también se cumple el requisito de que **no quede ningún hijo vivo** al terminar.

### Paso 5 · El resumen

```java
long ms = (System.nanoTime() - inicio) / 1_000_000;
System.out.println("Al día: " + alDia + " · Atrasadas: " + atrasadas
        + " · Errores: " + errores + " · Tiempo: " + ms + " ms");
```

El tiempo tiene que salir **unos 2 segundos**: lo que tarda la revisión más los 2 segundos que le damos a la copia. Si te sale 8, es que estás esperando a la copia entera (paso 4) o que no la lanzaste a la vez que las revisiones (paso 2).

??? example "El programa completo"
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

### Lista de comprobación

- [ ] Muestro la carpeta de trabajo y el listado con `inheritIO()`.
- [ ] Lanzo la copia y las 4 revisiones **antes** de leer ninguna.
- [ ] Cuento solo los `.pdf` y leo el error con `errorReader()`.
- [ ] Leo la salida **antes** de `waitFor()`.
- [ ] Espero la copia como mucho 2 segundos, la cancelo y compruebo que ha muerto.
- [ ] El tiempo total sale unos 2 segundos.
- [ ] Solo uso `listar()` y `dormir()` para los comandos: funciona en cualquier sistema.

## Ejercicio 2 · Hilos: el supermercado

### La idea

Es un **productor-consumidor** de libro, con dos añadidos:

```text
 Camion-1 ─┐                            ┌─ Reponedor-1 ─┐
 Camion-2 ─┼──▶  ALMACÉN (caben 6)  ──▶ ├─ Reponedor-2 ─┼──▶ montacargas (1 a la vez)
 Camion-3 ─┘    ArrayBlockingQueue      └─ Reponedor-3 ─┘     o escalera
  productores                              consumidores

 Pantalla: cada 100 ms muestra el almacén y el estado de cada reponedor
```

| Pieza del enunciado | Herramienta del Tema 2 |
|---|---|
| Almacén donde caben 6; si está lleno, el camión espera | `ArrayBlockingQueue<Caja>(6)` con `put()` y `take()` |
| Cajas numeradas de forma única y seguida entre todos los camiones | `AtomicInteger` con `getAndIncrement()` |
| Contar descargadas, colocadas, rechazadas, kg | `AtomicInteger` |
| El programa termina solo, sin reponedores esperando | Aviso de fin: **un `FIN` por reponedor** |
| Un montacargas que solo usa un reponedor a la vez, con espera máxima | `ReentrantLock` con `tryLock(tiempo)` |
| Pantalla que no es demonio y se apaga de forma ordenada | `interrupt()` + `join()` |

### Apartado 1 · Paso 1: los datos compartidos

Todo lo que comparten los hilos va como campos `static` de la clase. Nada de `int` normales para contar: varios hilos suman a la vez, así que **atómicos**.

```java
static final int PESO_MAXIMO = 25;
static final Caja FIN = new Caja(-1);                         // aviso de fin

static final BlockingQueue<Caja> almacen = new ArrayBlockingQueue<>(6);
static final AtomicInteger siguiente = new AtomicInteger(1);  // número de la próxima caja
static final AtomicInteger descargadas = new AtomicInteger();
static final AtomicInteger colocadas = new AtomicInteger();
static final AtomicInteger rechazadas = new AtomicInteger();
static final AtomicInteger kgColocados = new AtomicInteger();
```

### Apartado 1 · Paso 2: los camiones (productores)

**Qué pide:** cada camión descarga 15 cajas, una cada 20 ms, con números únicos y seguidos entre los tres; si el almacén está lleno, espera.

**Cómo se piensa:**

- **Número único:** si haces `siguiente.get()` y luego `siguiente.incrementAndGet()`, entre las dos líneas otro camión puede leer el mismo número. `getAndIncrement()` lee y suma **en un solo paso**.
- **Esperar si está lleno:** eso lo hace solo `put()`.

```java
static void descargar() {
    try {
        for (int i = 0; i < 15; i++) {
            Caja caja = new Caja(siguiente.getAndIncrement());   // número único, en un paso
            almacen.put(caja);                                   // espera si está lleno
            descargadas.incrementAndGet();
            Thread.sleep(20);
        }
    } catch (InterruptedException e) {
        return;
    }
}
```

### Apartado 1 · Paso 3: los reponedores (consumidores)

**Qué pide:** sacar cajas del almacén; las de más de `PESO_MAXIMO` se rechazan; las demás se colocan, 40 ms, o 20 ms si son refrigeradas.

**Cómo se piensa:**

- Un reponedor no sabe cuántas cajas llegarán, así que trabaja en un `while (true)` y sale cuando recibe el **aviso de fin**.
- `take()` espera si el almacén está vacío. (`poll()` no espera: devuelve `null` y el programa revienta.)

```java
static void reponer() {
    try {
        while (true) {
            Caja caja = almacen.take();                      // espera si está vacío
            if (caja == FIN) {
                break;                                       // ya no hay más cajas
            }
            if (caja.getPeso() > PESO_MAXIMO) {
                rechazadas.incrementAndGet();
            } else {
                Thread.sleep(caja.isRefrigerada() ? 20 : 40);
                colocadas.incrementAndGet();
                kgColocados.addAndGet(caja.getPeso());
            }
        }
    } catch (InterruptedException e) {
        return;
    }
}
```

### Apartado 1 · Paso 4: el `main` y el final ordenado

**Qué pide:** que el programa termine solo, sin perder cajas y sin reponedores esperando para siempre.

**Cómo se piensa:** ¿quién sabe que ya no llegan más cajas? Solo el `main`, cuando han terminado **los tres** camiones (después de sus `join()`). Entonces mete **un `FIN` por reponedor**: cada uno se lleva el suyo y sale. Como `FIN` entra en la cola **detrás** de todas las cajas, ninguna se pierde.

```java
public static void main(String[] args) throws InterruptedException {
    Thread[] camiones = new Thread[3];
    Thread[] reponedores = new Thread[3];
    for (int i = 0; i < 3; i++) {
        camiones[i] = new Thread(Supermercado::descargar, "Camion-" + (i + 1));
        reponedores[i] = new Thread(Supermercado::reponer, "Reponedor-" + (i + 1));
    }
    for (Thread c : camiones) c.start();
    for (Thread r : reponedores) r.start();

    for (Thread c : camiones) c.join();          // los camiones han terminado...
    for (int i = 0; i < 3; i++) {
        almacen.put(FIN);                        // ...un FIN por cada reponedor
    }
    for (Thread r : reponedores) r.join();

    System.out.println("Descargadas " + descargadas.get() + " · Colocadas " + colocadas.get()
            + " · Rechazadas " + rechazadas.get() + " · Kg colocados " + kgColocados.get());
    System.out.println("Cuadra: " + (descargadas.get() == colocadas.get() + rechazadas.get() ? "sí" : "no"));
}
```

Con esto, el apartado 1 debe dar **siempre** `Descargadas 45 · Colocadas 38 · Rechazadas 7 · Kg colocados 494` y `Cuadra: sí`.

### Apartado 2 · El montacargas

**Qué pide:** antes de colocar una caja hay que subirla. El montacargas solo lo usa **un reponedor a la vez** (30 ms). Si un reponedor lleva más de `ESPERA_MAXIMA_MS` esperándolo, sube por la escalera (50 ms). Contar cuántas van por cada sitio.

**Cómo se piensa:**

- «Uno a la vez» → un cerrojo.
- «Si espera más de X, hace otra cosa» → `synchronized` no sirve, porque espera sin límite. Hace falta `ReentrantLock` con **`tryLock(tiempo)`**.
- Si lo consigue, el `unlock()` va **siempre en un `finally`**: si te lo saltas (un `return`, una excepción), el montacargas se queda cogido para siempre.

```java
static final int ESPERA_MAXIMA_MS = 60;
static final ReentrantLock montacargas = new ReentrantLock();
static final AtomicInteger porMontacargas = new AtomicInteger();
static final AtomicInteger porEscalera = new AtomicInteger();

static void subir(Caja caja) throws InterruptedException {
    if (montacargas.tryLock(ESPERA_MAXIMA_MS, TimeUnit.MILLISECONDS)) {
        try {
            Thread.sleep(30);                        // sube en el montacargas
            porMontacargas.incrementAndGet();
        } finally {
            montacargas.unlock();                    // SIEMPRE se suelta
        }
    } else {
        Thread.sleep(50);                            // por la escalera
        porEscalera.incrementAndGet();
    }
}
```

En el reponedor, se llama a `subir(caja)` justo antes de colocarla (antes del `Thread.sleep` de colocar). Y en el resumen se añade:

```java
System.out.println("Por montacargas: " + porMontacargas.get() + " · Por escalera: " + porEscalera.get());
```

X + Y tiene que ser igual a las colocadas (38). Los valores cambian de una ejecución a otra.

### Apartado 3 · La pantalla

**Qué pide:** cada 100 ms, mostrar cuántas cajas hay en el almacén y el estado de cada reponedor. **No puede ser demonio.** Al terminar, se apaga de forma ordenada: «[Pantalla] apagada» y, **después**, el resumen.

**Cómo se piensa:**

- Es un hilo con un bucle infinito que imprime y duerme.
- Para pararlo, el `main` le hace `interrupt()`: como casi siempre está dentro de `sleep()`, salta una `InterruptedException`, y ahí es donde imprime «apagada».
- Para que «apagada» salga **antes** del resumen, el `main` hace `join()` de la pantalla antes de imprimirlo.
- Si fuera demonio, la JVM la cortaría al terminar sin interrumpirla, y nunca saldría «apagada».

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

Y en el `main`:

```java
Thread pantalla = new Thread(new Pantalla(reponedores), "Pantalla");   // sin setDaemon
pantalla.start();
// ... camiones, reponedores, FIN, joins ...
pantalla.interrupt();          // avisar a la pantalla
pantalla.join();               // esperar a que diga "apagada"
// ... y ahora el resumen
```

??? question "¿Qué estados salen en la pantalla y por qué?"
    - `WAITING`: el reponedor está en `take()` esperando cajas (almacén vacío), o en `lock()`.
    - `TIMED_WAITING`: está en un `sleep()` (colocando o subiendo por la escalera) o en `tryLock(tiempo)`.
    - `RUNNABLE`: está ejecutando código en ese instante.
    - `TERMINATED`: ya recibió su `FIN` y ha terminado.

??? example "El programa completo"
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

    `Pantalla.java` es la del apartado 3 y `Caja.java` la de la plantilla, sin cambios.

### Lista de comprobación

- [ ] Números de caja con `getAndIncrement()`; contadores atómicos.
- [ ] `put()` en los camiones y `take()` en los reponedores.
- [ ] El `main` pone **un `FIN` por reponedor**, después de los `join()` de los camiones.
- [ ] `Descargadas 45 · Colocadas 38 · Rechazadas 7 · Kg colocados 494` y `Cuadra: sí`, **siempre**.
- [ ] Montacargas con `tryLock(ESPERA_MAXIMA_MS, …)` y `unlock()` en un `finally`; X + Y = 38.
- [ ] Pantalla sin demonio, con `interrupt()` y `join()`; «[Pantalla] apagada» sale **antes** del resumen.
- [ ] El programa termina solo.
