# Ejercicios fundamentales de repaso · Temas 1 y 2

Dos ejercicios largos para preparar la prueba: uno de **procesos** y otro de **hilos**. Cada uno junta casi todo lo que hemos visto en su tema, por partes.

!!! info "Cómo trabajarlos"
    - Haz las partes **en orden**: cada una se apoya en la anterior.
    - Cada parte tiene una **salida de ejemplo**. Los números que dependen del azar o del ordenador (PID, tiempos, orden de las líneas) cambiarán en tu ejecución; lo demás debe coincidir.
    - Ejecuta cada programa **varias veces**: un programa concurrente que sale bien una vez no está bien.

## Ejercicio 1 · Procesos: la liga de fútbol

La liga calcula la clasificación de cada equipo en un **proceso hijo**. El programa de la liga (el padre) lanza los hijos, recoge sus resultados y controla que ninguno se quede colgado.

Vas a escribir tres programas: `Equipo` y `PartidoLento` (los hijos) y `Liga` (el padre).

### Parte A · El hijo `Equipo`

`Equipo` recibe por argumentos el **nombre del equipo** y sus **resultados**. Cada resultado se escribe `golesPropios-golesRival`:

```text
java Equipo Cadiz 2-1 0-0 1-3 2-2
```

1. Calcula los **puntos** (victoria 3, empate 1, derrota 0), los **goles a favor** y los **goles en contra**, y escríbelos en la **salida estándar**:
    ```text
    Cadiz 5 puntos, 5 goles a favor, 6 en contra
    ```
    Pista: `"2-1".split("-")` devuelve `{"2", "1"}`.
2. Si algún resultado está mal escrito (`3:1`, `x-1`…), escribe en la **salida de errores** `Betis: resultado no valido '3:1'` y termina con código **1**.
3. Si no recibe al menos el equipo y un resultado, escribe en la salida de errores cómo se usa y termina con código **2**.

Pruébalo desde la terminal con los tres casos y comprueba el código de salida con `echo $?` (Linux y macOS) o `echo %errorlevel%` (Windows).

**Preguntas de la parte A**

1. ¿Para qué sirve el **código de salida**? ¿Qué significa, por convenio, el código 0?
2. ¿Por qué el error va a la salida de errores y el resultado a la salida estándar?

### Parte B · La liga calcula tres equipos a la vez

`Liga` tiene estos datos (el primer elemento de cada fila es el equipo):

```java
String[][] equipos = {
    {"Cadiz", "2-1", "0-0", "1-3", "2-2"},
    {"Betis", "1-0", "3:1", "2-2"},
    {"Sevilla", "3-0", "1-1", "2-0"}
};
```

1. Lanza **los tres** hijos **a la vez** y guarda los `Process` en un array. Para montar el comando de cada uno, usa una lista:
    ```java
    List<String> comando = new ArrayList<>(List.of("java", "-cp", cp, "Equipo"));
    for (String dato : equipos[i]) {
        comando.add(dato);
    }
    hijos[i] = new ProcessBuilder(comando).start();
    ```
    `cp` sale de `System.getProperty("java.class.path")`.
2. Cuando estén los tres lanzados, recorre el array y de cada hijo lee su resultado con `inputReader()`, su error con `errorReader()` y espera a que termine con `waitFor()`.
3. Si el código es 0, muestra el resultado; si no, muestra el código y el error.
4. Mide con `System.nanoTime()` cuánto tarda toda la parte B.

Salida de ejemplo:

```text
Cadiz 5 puntos, 5 goles a favor, 6 en contra
Error (código 1): Betis: resultado no valido '3:1'
Sevilla 7 puntos, 6 goles a favor, 1 en contra
Tiempo: 213 ms
```

**Preguntas de la parte B**

1. ¿Por qué el comando va **troceado** (cada argumento en una cadena) y no en una sola cadena?
2. ¿Por qué hay que leer la salida del hijo **antes** de `waitFor()`?
3. Cambia el programa para que espere a cada hijo **justo después** de lanzarlo. ¿Tarda más o menos? ¿Por qué?

### Parte C · Un partido que no responde

1. Crea `PartidoLento`: escribe `Partido: conectando con el estadio...`, duerme **10 segundos** y escribe `Partido: datos recibidos`.
2. Desde la liga, lánzalo con `inheritIO()` y espéralo **como mucho 3 segundos** con `waitFor(3, TimeUnit.SECONDS)`.
3. Si no ha terminado, termínalo con `destroy()`, espera a que muera y muestra si sigue vivo con `isAlive()`.

```text
Partido: conectando con el estadio...
El servidor del partido no responde: lo termino
¿Sigue vivo? false
```

**Preguntas de la parte C**

1. ¿Qué devuelve `waitFor(3, TimeUnit.SECONDS)`? ¿Y `waitFor()` sin argumentos?
2. ¿Qué hace `inheritIO()`? ¿Por qué aquí no hace falta `inputReader()`?

### Parte D · El PID del padre y del hijo

1. Lanza `Equipo` para `Xerez` con los resultados `4-0` y `1-2`, con `inheritIO()`.
2. Muestra el PID de la liga (`ProcessHandle.current().pid()`) y el del hijo (`hijo.pid()`).
3. Espera a que termine y muestra su código de salida.

```text
Liga: mi PID es 194 y el del hijo es 288
Xerez 3 puntos, 5 goles a favor, 2 en contra
El hijo ha terminado con código 0
```

### Parte E · Teoría

1. En la parte B, el ordenador tiene 2 núcleos y hay 3 hijos más el padre. ¿Se ejecutan todos en **paralelo**? ¿Son **concurrentes**?
2. Mientras el padre está en `waitFor()`, ¿en qué estado está? ¿Usa la CPU?
3. Cuatro procesos llegan a la cola de listos: Cádiz (llega en 0, ráfaga 4 ms), Betis (en 1, 6 ms), Sevilla (en 2, 2 ms) y Xerez (en 3, 1 ms). Dibuja el diagrama de Gantt con **SJF no expropiativo** y con **Round Robin de quantum 2 ms**, y calcula la espera media de cada uno.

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
    **Parte A**

    ```java
    public class Equipo {
        public static void main(String[] args) {
            // A.3 Sin resultados: código 2
            if (args.length < 2) {
                System.err.println("Uso: java Equipo <equipo> <resultado1> <resultado2> ...");
                System.exit(2);
            }
            String equipo = args[0];
            int puntos = 0;
            int aFavor = 0;
            int enContra = 0;

            for (int i = 1; i < args.length; i++) {
                String[] partes = args[i].split("-");          // "3-1" -> {"3", "1"}
                try {
                    if (partes.length != 2) {
                        throw new NumberFormatException();
                    }
                    int mios = Integer.parseInt(partes[0]);
                    int suyos = Integer.parseInt(partes[1]);
                    aFavor += mios;
                    enContra += suyos;
                    if (mios > suyos) {
                        puntos += 3;                            // victoria
                    } else if (mios == suyos) {
                        puntos += 1;                            // empate
                    }
                } catch (NumberFormatException e) {
                    // A.2 Resultado mal escrito: aviso por la salida de errores y código 1
                    System.err.println(equipo + ": resultado no valido '" + args[i] + "'");
                    System.exit(1);
                }
            }
            // A.1 El resultado, por la salida estándar
            System.out.println(equipo + " " + puntos + " puntos, " + aFavor + " goles a favor, " + enContra + " en contra");
        }
    }
    ```

    **1.** Para que el padre sepa si el hijo ha ido bien sin tener que leer nada. Por convenio, **0** significa que todo ha ido bien y cualquier otro número, un error.

    **2.** Así el padre puede tratarlos por separado: lee el resultado con `inputReader()` y el error con `errorReader()`, sin mezclarlos.

    **Partes B, C y D**

    ```java
    public class PartidoLento {
        public static void main(String[] args) throws InterruptedException {
            System.out.println("Partido: conectando con el estadio...");
            Thread.sleep(10_000);
            System.out.println("Partido: datos recibidos");
        }
    }
    ```

    ```java
    import java.io.BufferedReader;
    import java.io.IOException;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.concurrent.TimeUnit;

    public class Liga {
        static String cp = System.getProperty("java.class.path");

        public static void main(String[] args) throws IOException, InterruptedException {
            parteB();
            parteC();
            parteD();
        }

        // ---------- Parte B: tres equipos a la vez ----------
        static void parteB() throws IOException, InterruptedException {
            String[][] equipos = {
                {"Cadiz", "2-1", "0-0", "1-3", "2-2"},
                {"Betis", "1-0", "3:1", "2-2"},
                {"Sevilla", "3-0", "1-1", "2-0"}
            };
            long inicio = System.nanoTime();

            // B.1 Lanzar los tres a la vez
            Process[] hijos = new Process[equipos.length];
            for (int i = 0; i < equipos.length; i++) {
                List<String> comando = new ArrayList<>(List.of("java", "-cp", cp, "Equipo"));
                for (String dato : equipos[i]) {
                    comando.add(dato);                              // el equipo y sus resultados
                }
                hijos[i] = new ProcessBuilder(comando).start();
            }

            // B.2 y B.3 Recoger el resultado de cada uno
            for (int i = 0; i < hijos.length; i++) {
                String resultado;
                try (BufferedReader r = hijos[i].inputReader()) {
                    resultado = r.readLine();
                }
                String error;
                try (BufferedReader r = hijos[i].errorReader()) {
                    error = r.readLine();
                }
                int codigo = hijos[i].waitFor();                    // después de leer
                if (codigo == 0) {
                    System.out.println(resultado);
                } else {
                    System.out.println("Error (código " + codigo + "): " + error);
                }
            }

            // B.4
            System.out.println("Tiempo: " + (System.nanoTime() - inicio) / 1_000_000 + " ms");
        }

        // ---------- Parte C: un partido que no responde ----------
        static void parteC() throws IOException, InterruptedException {
            Process lento = new ProcessBuilder("java", "-cp", cp, "PartidoLento").inheritIO().start();
            boolean terminado = lento.waitFor(3, TimeUnit.SECONDS);
            if (terminado) {
                System.out.println("El partido terminó con código " + lento.exitValue());
            } else {
                System.out.println("El servidor del partido no responde: lo termino");
                lento.destroy();
                lento.waitFor();
                System.out.println("¿Sigue vivo? " + lento.isAlive());
            }
        }

        // ---------- Parte D: ver la salida del hijo en la consola ----------
        static void parteD() throws IOException, InterruptedException {
            Process hijo = new ProcessBuilder("java", "-cp", cp, "Equipo", "Xerez", "4-0", "1-2")
                    .inheritIO()
                    .start();
            System.out.println("Liga: mi PID es " + ProcessHandle.current().pid()
                    + " y el del hijo es " + hijo.pid());
            int codigo = hijo.waitFor();
            System.out.println("El hijo ha terminado con código " + codigo);
        }
    }
    ```

    **Preguntas de la parte B**

    **1.** Porque Java busca un programa con el nombre exacto del primer elemento. Con una sola cadena buscaría un programa llamado `java -cp . Equipo Cadiz…`, que no existe.

    **2.** Porque la tubería entre padre e hijo tiene un tamaño limitado. Si el hijo escribe mucho y nadie lee, se bloquea; si a la vez el padre está en `waitFor()`, ninguno avanza.

    **3.** Tarda más: cada hijo empieza cuando ha terminado el anterior, así que los tiempos se suman. Lanzándolos todos a la vez, trabajan de forma concurrente.

    **Preguntas de la parte C**

    **1.** `waitFor(3, TimeUnit.SECONDS)` devuelve un `boolean`: `true` si el hijo terminó a tiempo y `false` si no. `waitFor()` espera lo que haga falta y devuelve el **código de salida**.

    **2.** Hace que el hijo use la misma consola que el padre: lo que escribe sale directamente en pantalla. No hay que leerlo porque no pasa por el padre.

    **Parte E**

    **1.** En **paralelo** solo pueden ejecutarse 2 a la vez, uno por núcleo. Pero todos son **concurrentes**: el sistema los va turnando y todos avanzan.

    **2.** Está **bloqueado** (en espera): no usa la CPU hasta que el hijo termina. Entonces pasa a **listo**.

    **3.** **SJF no expropiativo:** Cádiz 0–4, Xerez 4–5, Sevilla 5–7, Betis 7–13. Esperas: Cádiz 0, Betis 6, Sevilla 3, Xerez 1. **Media: 2,5 ms.**

    **Round Robin (q = 2):** Cádiz 0–2, Betis 2–4, Sevilla 4–6, Cádiz 6–8, Xerez 8–9, Betis 9–13. Esperas: Cádiz 4, Betis 6, Sevilla 2, Xerez 5. **Media: 4,25 ms.**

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
