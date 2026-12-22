# Ejercicios de repaso y mejora: soluciones

Soluciones de los [ejercicios de repaso y mejora](ejercicios-mejora.md), probadas con JDK 21. Cada una empieza por **el planteamiento**, que es lo más importante, y termina con las respuestas a las preguntas.

## Tema 1 · Procesos

### M1 · El juez automático

**Planteamiento.**

- Se listan los `.java` de `entregas` y se lanzan **todos primero**; después se espera a cada uno. Si se esperara a cada uno justo después de lanzarlo, irían de uno en uno.
- Cada hijo: `redirectInput(entrada.txt)`, y su salida y sus errores **a ficheros** de `informes`.
- **La trampa:** si el padre leyera la salida con `readAllBytes()` mientras el hijo corre, con pepe se quedaría bloqueado para siempre, porque esa lectura no termina hasta que el hijo cierra su salida, y pepe no termina nunca. Con la salida en un fichero, el padre solo hace `waitFor` con límite.
- **Un límite para todos:** se apunta la hora de inicio y a cada `waitFor` se le da lo que **queda** hasta los 5 s. Así el juez entero dura 5 s como mucho.
- Si no termina: `destroyForcibly()` y `waitFor()` para asegurarse de que ha muerto. Al final se comprueba con `isAlive()`.

```java title="Juez.java"
import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.concurrent.TimeUnit;

// Ejecuta todas las entregas A LA VEZ, cada una con entrada.txt, y compara su salida con esperada.txt.
public class Juez {
    static final int LIMITE_MS = 5000;

    public static void main(String[] args) throws Exception {
        File[] ficheros = new File("entregas").listFiles((d, nombre) -> nombre.endsWith(".java"));
        if (ficheros == null || ficheros.length == 0) {
            System.out.println("No hay entregas en la carpeta entregas/");
            return;
        }
        Arrays.sort(ficheros);                                    // en orden alfabético
        Files.createDirectories(Path.of("informes"));
        List<String> esperada = limpiar(Files.readAllLines(Path.of("esperada.txt")));

        // 1. Lanzar todos. La salida va a un fichero: si la leyéramos aquí, un programa
        //    que no termina nos dejaría bloqueados en la lectura para siempre.
        List<Process> procesos = new ArrayList<>();
        List<String> alumnos = new ArrayList<>();
        long inicio = System.currentTimeMillis();
        for (File f : ficheros) {
            String alumno = f.getName().replace(".java", "");
            ProcessBuilder pb = new ProcessBuilder("java", f.getPath());
            pb.redirectInput(new File("entrada.txt"));
            pb.redirectOutput(new File("informes/" + alumno + "-salida.txt"));
            pb.redirectError(new File("informes/" + alumno + "-errores.txt"));
            procesos.add(pb.start());
            alumnos.add(alumno);
        }
        System.out.println("Lanzadas " + procesos.size() + " entregas a la vez");

        // 2. Esperar a cada uno, pero todos con el MISMO límite contado desde el inicio
        int correctos = 0, incorrectos = 0, errores = 0, tiempo = 0;
        for (int i = 0; i < procesos.size(); i++) {
            Process p = procesos.get(i);
            String alumno = alumnos.get(i);
            long queda = Math.max(0, inicio + LIMITE_MS - System.currentTimeMillis());
            boolean termino = p.waitFor(queda, TimeUnit.MILLISECONDS);
            String resultado;
            if (!termino) {
                p.destroyForcibly();
                p.waitFor();                                     // asegurarse de que ha muerto
                resultado = "TIEMPO AGOTADO (más de " + LIMITE_MS / 1000 + " s)";
                tiempo++;
            } else if (p.exitValue() != 0) {
                resultado = "ERROR (código " + p.exitValue() + ", ver informes/" + alumno + "-errores.txt)";
                errores++;
            } else {
                List<String> salida = limpiar(Files.readAllLines(Path.of("informes", alumno + "-salida.txt")));
                if (salida.equals(esperada)) {
                    resultado = "CORRECTO";
                    correctos++;
                } else {
                    resultado = "INCORRECTO (dio " + String.join(" | ", salida) + ")";
                    incorrectos++;
                }
            }
            System.out.printf("%-8s %s%n", alumno, resultado);
        }
        System.out.println("Correctos " + correctos + " · Incorrectos " + incorrectos + " · Errores " + errores
                + " · Tiempo agotado " + tiempo + " · Total " + (System.currentTimeMillis() - inicio) + " ms");
        for (Process p : procesos) {
            if (p.isAlive()) System.out.println("¡Queda un proceso vivo! PID " + p.pid());
        }
    }

    // Sin espacios al principio ni al final y sin líneas vacías
    static List<String> limpiar(List<String> lineas) {
        List<String> r = new ArrayList<>();
        for (String l : lineas) if (!l.isBlank()) r.add(l.trim());
        return r;
    }
}
```

**Respuestas.**

1. **sara** no compila (le falta un `;`): el error lo da el compilador al arrancar, antes de ejecutar nada. **marta** compila, pero falla al ejecutarse: guarda los números en un array de 3 y hay 5, así que lanza `ArrayIndexOutOfBoundsException`. En los dos casos la JVM termina con código 1.
2. Se queda bloqueado en `readAllBytes()`: esa llamada espera al final de la salida del hijo, y pepe no termina ni escribe nada. Nunca llega al `waitFor` con límite.
3. `destroy()` le pide al proceso que termine y le deja cerrar sus cosas. `destroyForcibly()` lo mata sin más. Aquí se usa la forzosa porque es un programa colgado que no vamos a esperar. En el M3 se hace al revés: primero por las buenas.
4. Siempre son **concurrentes**: están en marcha a la vez. Son además **paralelos** si hay núcleos libres para que se ejecuten en el mismo instante. Depende del número de núcleos del equipo.

### M2 · La cadena de procesos

**Planteamiento.**

- `ProcessBuilder.startPipeline(List.of(gen, fil, sum))` conecta la salida de cada uno con la entrada del siguiente. El padre solo lee la salida del **último**.
- La variable de entorno va en el `environment()` del `ProcessBuilder` del filtro: la ven ese hijo y nadie más. Para el caso 2 se **quita** (`remove`), por si el sistema la tuviera.
- `redirectError(Redirect.INHERIT)` en los tres para que sus errores salgan en la consola del padre.
- Se espera a **los tres** y se mira el código de cada uno para saber cuál ha fallado.
- Caso 4: el padre escribe en `getOutputStream()` del filtro y **cierra** el flujo. Cerrarlo es lo que le dice al filtro que no hay más datos.

```java title="Filtro.java"
import java.io.BufferedReader;
import java.io.InputStreamReader;

// java Filtro.java MINIMO -> deja pasar los productos con precio >= MINIMO, con el IVA aplicado.
// El IVA (en %) lo lee de la variable de entorno IVA; si no existe, 21.
public class Filtro {
    public static void main(String[] args) throws Exception {
        int minimo;
        try {
            minimo = Integer.parseInt(args[0]);
        } catch (Exception e) {
            System.err.println("Filtro: el mínimo debe ser un número entero");
            System.exit(2);
            return;
        }
        String textoIva = System.getenv("IVA");
        int iva = (textoIva == null) ? 21 : Integer.parseInt(textoIva);
        BufferedReader entrada = new BufferedReader(new InputStreamReader(System.in));
        String linea;
        while ((linea = entrada.readLine()) != null) {
            String[] p = linea.split(";");
            int precio = Integer.parseInt(p[1]);
            if (precio >= minimo) System.out.println(p[0] + ";" + precio * (100 + iva) / 100);
        }
    }
}
```

```java title="Sumador.java"
import java.io.BufferedReader;
import java.io.InputStreamReader;

// java Sumador.java -> lee "producto;precio" y escribe cuántos productos hay y el total
public class Sumador {
    public static void main(String[] args) throws Exception {
        BufferedReader entrada = new BufferedReader(new InputStreamReader(System.in));
        int productos = 0, total = 0;
        String linea;
        while ((linea = entrada.readLine()) != null) {
            productos++;
            total += Integer.parseInt(linea.split(";")[1]);
        }
        System.out.println("Productos: " + productos + " · Total: " + total + " €");
    }
}
```

```java title="Cadena.java"
import java.io.*;
import java.lang.ProcessBuilder.Redirect;
import java.util.List;

public class Cadena {
    public static void main(String[] args) throws Exception {
        System.out.println("== 1. Cadena completa: Generador | Filtro | Sumador (IVA 10 %)");
        cadena("50", "10");
        System.out.println("== 2. Mismo filtro, IVA por defecto");
        cadena("50", null);
        System.out.println("== 3. Mínimo no válido");
        cadena("abc", "10");
        System.out.println("== 4. El padre le da los datos al filtro");
        padreAlFiltro(List.of("silla;80", "mesa;150", "lampara;20", "estanteria;60"), "60");
    }

    static void cadena(String minimo, String iva) throws Exception {
        ProcessBuilder gen = new ProcessBuilder("java", "Generador.java", "20", "7");
        ProcessBuilder fil = new ProcessBuilder("java", "Filtro.java", minimo);
        ProcessBuilder sum = new ProcessBuilder("java", "Sumador.java");
        if (iva != null) fil.environment().put("IVA", iva);      // solo para el filtro
        else fil.environment().remove("IVA");
        for (ProcessBuilder pb : List.of(gen, fil, sum)) pb.redirectError(Redirect.INHERIT);  // los errores, a la vista

        List<Process> procesos = ProcessBuilder.startPipeline(List.of(gen, fil, sum));
        Process ultimo = procesos.get(2);
        String resultado = new String(ultimo.getInputStream().readAllBytes()).trim();

        String[] nombres = {"Generador", "Filtro", "Sumador"};
        boolean todoBien = true;
        for (int i = 0; i < procesos.size(); i++) {
            int codigo = procesos.get(i).waitFor();
            if (codigo != 0) {
                System.out.println("Falló " + nombres[i] + " con código " + codigo);
                todoBien = false;
            }
        }
        if (todoBien) System.out.println(resultado);
        else System.out.println("No se muestra el resultado: la cadena no ha terminado bien");
    }

    static void padreAlFiltro(List<String> productos, String minimo) throws Exception {
        ProcessBuilder pb = new ProcessBuilder("java", "Filtro.java", minimo);
        pb.environment().put("IVA", "4");
        pb.redirectError(Redirect.INHERIT);
        Process filtro = pb.start();
        try (PrintWriter alHijo = new PrintWriter(new OutputStreamWriter(filtro.getOutputStream()))) {
            for (String p : productos) alHijo.println(p);
        }                                                  // cerrar = "no hay más datos": si no, el hijo espera siempre
        BufferedReader delHijo = new BufferedReader(new InputStreamReader(filtro.getInputStream()));
        String linea;
        while ((linea = delHijo.readLine()) != null) System.out.println("  " + linea);
        System.out.println("Filtro terminó con código " + filtro.waitFor());
    }
}
```

**Respuestas.**

1. El filtro espera más líneas en `readLine()`, porque su entrada sigue abierta. El padre espera a que el filtro escriba o termine. Ninguno avanza. Al cerrar el flujo, el filtro recibe el final de la entrada (`null`) y termina.
2. Cada proceso tiene su propia copia de las variables de entorno. `environment()` cambia solo las del proceso que se va a crear con ese `ProcessBuilder`. El padre no la ve: su entorno no cambia.
3. Normalmente 0. El generador escribe 20 líneas pequeñas, caben en la tubería y termina bien aunque nadie las lea. El sumador lee una entrada vacía y escribe `Productos: 0 · Total: 0 €`. Por eso hay que mirar el código de **cada** proceso, no solo el del último.
4. Un canal por el que lo que escribe un proceso lo lee otro, en orden. Aquí las crea la JVM del padre al llamar a `startPipeline` (en la terminal, las crea el intérprete de órdenes con `|`).

### M3 · El supervisor

**Planteamiento.**

- Un bucle de intentos que termina al llegar a 5 o cuando el servicio acaba con código 0.
- `redirectErrorStream(true)` junta errores y salida, y `redirectOutput(Redirect.appendTo(log))` añade al final del log. El log se borra **una vez**, antes del bucle.
- PID y ejecutable: `p.pid()` y `p.info().command()`, que devuelve un `Optional` (por eso el `orElse("?")`).
- Colgado: `waitFor(2, SECONDS)` devuelve `false`. Entonces `destroy()`, otro `waitFor` de 1 s y, si sigue vivo, `destroyForcibly()`.

```java title="Supervisor.java"
import java.io.File;
import java.lang.ProcessBuilder.Redirect;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;

// Mantiene vivo el servicio: si falla o se cuelga, lo vuelve a lanzar (como mucho 5 veces).
public class Supervisor {
    static final int MAX_INTENTOS = 5;
    static final long LIMITE_MS = 2000;

    public static void main(String[] args) throws Exception {
        File log = new File("servicio.log");
        Files.deleteIfExists(log.toPath());
        System.out.println("Supervisor con PID " + ProcessHandle.current().pid());
        List<String> resumen = new ArrayList<>();
        boolean terminadoBien = false;

        for (int intento = 1; intento <= MAX_INTENTOS && !terminadoBien; intento++) {
            ProcessBuilder pb = new ProcessBuilder("java", "Servicio.java", String.valueOf(intento));
            pb.redirectErrorStream(true);                       // errores y salida, juntos
            pb.redirectOutput(Redirect.appendTo(log));          // y al final del log, sin borrar lo anterior
            long inicio = System.currentTimeMillis();
            Process p = pb.start();
            String orden = p.info().command().orElse("?");
            System.out.println("Intento " + intento + ": PID " + p.pid() + " · " + orden);

            String resultado;
            if (p.waitFor(LIMITE_MS, TimeUnit.MILLISECONDS)) {
                int codigo = p.exitValue();
                terminadoBien = (codigo == 0);
                resultado = terminadoBien ? "terminó bien" : "falló con código " + codigo;
            } else {
                p.destroy();                                    // primero, por las buenas
                if (!p.waitFor(1, TimeUnit.SECONDS)) {
                    p.destroyForcibly();                        // si no, por las malas
                    p.waitFor();
                }
                resultado = "colgado: se ha parado (código " + p.exitValue() + ")";
            }
            long ms = System.currentTimeMillis() - inicio;
            System.out.println("  -> " + resultado + " en " + ms + " ms");
            resumen.add(String.format("%-8d %-8d %-6d %s", intento, p.pid(), ms, resultado));
            if (!terminadoBien && intento < MAX_INTENTOS) Thread.sleep(1000);
        }

        System.out.println(terminadoBien ? "Servicio terminado correctamente" : "Me rindo después de " + MAX_INTENTOS + " intentos");
        System.out.println("Intento  PID      ms     Resultado");
        for (String r : resumen) System.out.println(r);
        List<String> lineas = Files.readAllLines(Path.of("servicio.log"));
        System.out.println("servicio.log tiene " + lineas.size() + " líneas");
    }
}
```

**Respuestas.**

1. Cada intento es un proceso **nuevo**, y el sistema operativo da un PID nuevo a cada proceso que crea.
2. No ha terminado por sí mismo: lo ha terminado el sistema a petición del supervisor. En Linux y macOS, el código es 128 + el número de la señal: 143 = 128 + 15 (SIGTERM, `destroy`) y 137 = 128 + 9 (SIGKILL, `destroyForcibly`).
3. Nuevo (al crearse), listo, en ejecución, y bloqueado mientras duerme en `Thread.sleep`, alternando entre listo, en ejecución y bloqueado. Al pararlo, pasa a terminado.
4. Solo lo del último intento: cada intento lo sobrescribiría.

### M4 · Primos en paralelo

**Planteamiento.**

- Los hijos se lanzan **todos** y después se recoge la salida de cada uno: así trabajan a la vez.
- Reparto en tramos seguidos: con k hijos, cada uno se lleva N/k números seguidos y el último, el resto.
- **El problema:** comprobar un número grande cuesta más que uno pequeño (hay que probar más divisores). El hijo con el último tramo tarda más y los demás le esperan sin hacer nada.
- **Reparto equilibrado:** se parte el rango en bloques de 100 000 números y se reparten por turnos (el hijo 0 se lleva los bloques 0, k, 2k…). Todos reciben números pequeños y grandes.
- Ojo con una idea que parece buena y no lo es: repartir número a número (el hijo 1 los impares, el hijo 2 los pares). Con 2 hijos, uno se queda con todos los impares, que son los que cuestan, y el otro termina enseguida.

```java title="Primos.java"
// java Primos.java DESDE HASTA -> escribe cuántos primos hay en [DESDE, HASTA]
public class Primos {
    public static void main(String[] args) {
        long desde = Long.parseLong(args[0]), hasta = Long.parseLong(args[1]);
        int cuantos = 0;
        for (long n = Math.max(2, desde); n <= hasta; n++) {
            if (esPrimo(n)) cuantos++;
        }
        System.out.println(cuantos);
    }

    static boolean esPrimo(long n) {
        if (n < 4) return n >= 2;
        if (n % 2 == 0) return false;
        for (long d = 3; d * d <= n; d += 2) {
            if (n % d == 0) return false;
        }
        return true;
    }
}
```

```java title="Reparto.java"
import java.util.ArrayList;
import java.util.List;

// Cuenta los primos hasta N repartiendo el trabajo entre K procesos hijo, para K = 1, 2, 4 y 8.
public class Reparto {
    static final long N = 20_000_000;

    public static void main(String[] args) throws Exception {
        System.out.println("Núcleos de este equipo: " + Runtime.getRuntime().availableProcessors());
        System.out.println("Procesos  Primos   Tiempo (ms)  Aceleración");
        long tiempoUno = 0;
        for (int k : new int[]{1, 2, 4, 8}) {
            long inicio = System.currentTimeMillis();
            long primos = contar(k);
            long ms = System.currentTimeMillis() - inicio;
            if (k == 1) tiempoUno = ms;
            System.out.printf("%-9d %-8d %-12d %.2f%n", k, primos, ms, (double) tiempoUno / ms);
        }
    }

    static long contar(int k) throws Exception {
        List<Process> hijos = new ArrayList<>();
        long tramo = N / k;
        for (int i = 0; i < k; i++) {                       // primero se lanzan TODOS...
            long desde = i * tramo + 1;
            long hasta = (i == k - 1) ? N : (i + 1) * tramo;   // el último se lleva el resto
            hijos.add(new ProcessBuilder("java", "Primos.java", String.valueOf(desde), String.valueOf(hasta)).start());
        }
        long total = 0;
        for (Process p : hijos) {                           // ...y después se recogen
            String salida = new String(p.getInputStream().readAllBytes()).trim();
            if (p.waitFor() != 0) throw new IllegalStateException("Un hijo ha fallado");
            total += Long.parseLong(salida);
        }
        return total;
    }
}
```

```java title="PrimosBloques.java"
// java PrimosBloques.java PRIMER_BLOQUE SALTO TAMANO HASTA
// Cuenta los primos de los bloques PRIMER_BLOQUE, PRIMER_BLOQUE+SALTO... Cada bloque son TAMANO números seguidos.
public class PrimosBloques {
    public static void main(String[] args) {
        long primero = Long.parseLong(args[0]), salto = Long.parseLong(args[1]);
        long tamano = Long.parseLong(args[2]), hasta = Long.parseLong(args[3]);
        int cuantos = 0;
        for (long b = primero; b * tamano + 1 <= hasta; b += salto) {
            long desde = b * tamano + 1;
            long fin = Math.min(hasta, (b + 1) * tamano);
            for (long n = desde; n <= fin; n++) {
                if (esPrimo(n)) cuantos++;
            }
        }
        System.out.println(cuantos);
    }

    static boolean esPrimo(long n) {
        if (n < 4) return n >= 2;
        if (n % 2 == 0) return false;
        for (long d = 3; d * d <= n; d += 2) {
            if (n % d == 0) return false;
        }
        return true;
    }
}
```

```java title="RepartoEquilibrado.java"
import java.util.ArrayList;
import java.util.List;

// Igual que Reparto, pero el rango se parte en bloques de 100.000 números y se reparten por turnos:
// el hijo 0 se lleva los bloques 0, K, 2K...; el hijo 1, los bloques 1, K+1... Así todos reciben
// números pequeños y grandes, y tardan parecido.
public class RepartoEquilibrado {
    static final long N = 20_000_000;

    public static void main(String[] args) throws Exception {
        System.out.println("Procesos  Primos   Tiempo (ms)");
        for (int k : new int[]{1, 2, 4}) {
            long inicio = System.currentTimeMillis();
            List<Process> hijos = new ArrayList<>();
            for (int i = 0; i < k; i++) {
                hijos.add(new ProcessBuilder("java", "PrimosBloques.java",
                        String.valueOf(i), String.valueOf(k), "100000", String.valueOf(N)).start());
            }
            long total = 0;
            for (Process p : hijos) {
                total += Long.parseLong(new String(p.getInputStream().readAllBytes()).trim());
                p.waitFor();
            }
            System.out.printf("%-9d %-8d %d%n", k, total, System.currentTimeMillis() - inicio);
        }
    }
}
```

```text
Procesos  Primos   Tiempo (ms)
1         1270607  6863
2         1270607  3874
4         1270607  4740
```

Con 2 núcleos, el reparto equilibrado pasa de 1,37 a 1,77 de aceleración con 2 procesos.

**Respuestas.**

1. El primer hijo tiene números pequeños y termina antes; el segundo tiene los grandes y tarda más. El tiempo total es el del más lento.
2. Solo hay 2 núcleos: como mucho 2 hijos trabajan en el mismo instante y los demás esperan su turno. Además, cada hijo es una JVM nueva que tarda en arrancar y ocupa memoria: con 8, ese coste se nota.
3. Normalmente, tantos como núcleos (o alguno más si el equipo tiene núcleos con dos hilos cada uno). Con más, se reparten los mismos núcleos y solo se añade coste.
4. Paralela (y concurrente): varios procesos en el mismo equipo, a la vez, en varios núcleos. Sería distribuida si los hijos se ejecutaran en **otros equipos** y se comunicaran por la red.
5. Se mide lanzando hijos que no hagan nada (por ejemplo `Primos 1 1`) y viendo cuánto tardan: ese es el coste fijo de cada proceso.

## Tema 2 · Hilos

### M5 · La carrera

**Planteamiento.**

- Cada corredor es un `Runnable`; los hilos se guardan en un array para poder interrumpirlos.
- Datos compartidos: los metros de cada uno (los escribe su corredor y los lee el juez) y la lista de llegada. Todo se toca dentro de `synchronized (llegada)`.
- **Llegar** es comprobar la meta y apuntarse en la lista en el mismo bloque sincronizado. El que llega **tercero** interrumpe a todos los demás.
- Un corredor interrumpido mientras duerme recibe `InterruptedException`. Pero puede que la interrupción le pille **esperando el cerrojo**, no dormido: por eso, al entrar al bloque, comprueba si ya hay 3 en la meta. Sin esa comprobación, alguno podría llegar cuarto.
- El juez es demonio. Los estados de Ana se leen con `getState()`.

```java title="Carrera.java"
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

// 6 corredores. Cuando llegan 3 a la meta, se para a los demás: quedan retirados con los metros que llevaban.
public class Carrera {
    static final int META = 100;
    static final String[] NOMBRES = {"Ana", "Luis", "Marta", "Pepe", "Sara", "Iván"};
    static final int[] metros = new int[NOMBRES.length];            // lo escriben los corredores, lo lee el juez
    static final List<String> llegada = new ArrayList<>();          // orden de llegada
    static final Thread[] corredores = new Thread[NOMBRES.length];

    public static void main(String[] args) throws InterruptedException {
        for (int i = 0; i < NOMBRES.length; i++) {
            corredores[i] = new Thread(new Corredor(i), NOMBRES[i]);
            corredores[i].setPriority(i == 0 ? Thread.MAX_PRIORITY : Thread.NORM_PRIORITY);
        }
        System.out.println("Estado de Ana antes de salir: " + corredores[0].getState());

        Thread juez = new Thread(() -> informar(), "Juez");
        juez.setDaemon(true);                                        // no impide que el programa termine
        juez.start();

        for (Thread t : corredores) t.start();
        Thread.sleep(150);
        System.out.println("Estado de Ana a mitad de carrera: " + corredores[0].getState());

        for (Thread t : corredores) t.join();
        System.out.println("Estado de Ana al final: " + corredores[0].getState());

        System.out.println("PODIO");
        synchronized (llegada) {
            for (int i = 0; i < llegada.size(); i++) System.out.println("  " + (i + 1) + ". " + llegada.get(i));
        }
        System.out.println("RETIRADOS");
        for (int i = 0; i < NOMBRES.length; i++) {
            synchronized (llegada) {
                if (!llegada.contains(NOMBRES[i])) System.out.println("  " + NOMBRES[i] + " con " + metros[i] + " m");
            }
        }
    }

    // Lo que hace el juez: cada 300 ms enseña cómo va la carrera
    static void informar() {
        while (true) {
            StringBuilder sb = new StringBuilder("  [juez]");
            synchronized (llegada) {
                for (int i = 0; i < NOMBRES.length; i++) sb.append(' ').append(NOMBRES[i]).append('=').append(metros[i]);
            }
            System.out.println(sb);
            try {
                Thread.sleep(300);
            } catch (InterruptedException e) {
                return;
            }
        }
    }

    // El que llega tercero llama a esto: interrumpe a todos los que siguen corriendo
    static void pararCarrera() {
        for (Thread t : corredores) {
            if (t != Thread.currentThread()) t.interrupt();
        }
    }

    static class Corredor implements Runnable {
        final int id;
        final Random azar;

        Corredor(int id) {
            this.id = id;
            this.azar = new Random(id * 31 + 5);
        }

        public void run() {
            try {
                while (true) {
                    Thread.sleep(100);
                    synchronized (llegada) {
                        if (llegada.size() >= 3) {                    // la interrupción me pilló esperando el cerrojo,
                            System.out.println(NOMBRES[id] + " se retira con " + metros[id] + " m");   // no dormido
                            return;
                        }
                        metros[id] = Math.min(META, metros[id] + 1 + azar.nextInt(10));
                        if (metros[id] == META) {
                            llegada.add(NOMBRES[id]);
                            System.out.println(NOMBRES[id] + " llega en " + llegada.size() + "ª posición");
                            if (llegada.size() == 3) pararCarrera();
                            return;
                        }
                    }
                }
            } catch (InterruptedException e) {
                System.out.println(NOMBRES[id] + " se retira con " + metros[id] + " m");
            }
        }
    }
}
```

**Respuestas.**

1. No. La prioridad es solo una **sugerencia** al planificador: puede que la tenga en cuenta, o no. Además, aquí los hilos pasan casi todo el tiempo dormidos y lo que decide la carrera es el azar de los metros. Sirve como mucho para que, cuando hay muchos hilos compitiendo por la CPU, uno tenga algo más de preferencia.
2. Porque está dentro de `Thread.sleep(100)`, que es una espera con tiempo. Avanzar cuesta microsegundos; dormir, 100 ms.
3. Los metros y la lista de llegada. Sin protección, por ejemplo: Marta e Iván llegan casi a la vez, los dos leen que la lista tiene 2, los dos se apuntan como terceros y los dos se creen el que tiene que parar la carrera. O el juez lee los metros a medio cambiar.
4. No pasa nada en ese momento: solo se activa su marca de interrumpido. La próxima vez que llame a `sleep` (o a `join` o a `wait`) recibirá la excepción. También se puede comprobar con `isInterrupted()`.
5. El programa no terminaría nunca: el juez tiene un bucle infinito y la JVM espera a todos los hilos que no son demonio.

### M6 · Las visitas de una web

**Planteamiento.**

- `visitas++`, `dentro++` y `dentro--` son **tres pasos** (leer, sumar, escribir): dos hilos se pueden pisar y se pierde una operación.
- «Comprobar el máximo y cambiarlo» es otra operación de varios pasos.
- `synchronized`: en `entra()` **y** en `sale()`, porque los dos tocan `dentro`.
- Atómicas: `visitas` y `dentro` como `AtomicInteger`. El máximo **no** se arregla solo con `AtomicInteger`: hay que comparar y cambiar sin que nadie se cuele.

**Intercalados.**

- **Se pierde una visita:** con `visitas = 7`, el hilo A lee 7 y el hilo B lee 7. A escribe 8 y B escribe 8. Ha habido dos visitas y el contador solo ha subido una.
- **`dentro` acaba distinto de 0:** igual, pero entre un `dentro++` y un `dentro--`. Si se pierde un `dentro--`, acaba en 1 (o más); si se pierde un `dentro++`, acaba en −1.
- **Máximo mayor que 8:** como `dentro` va acumulando errores, puede valer más de lo real (por ejemplo, 16) y el máximo lo apunta.
- **Con los tres campos atómicos, el máximo sigue fallando:** el máximo es 4. A pone `dentro` a 5 y B lo pone a 6. B compara 6 > 4 y escribe 6. Después A compara 5 > 4 (lo leyó antes) y escribe 5. El máximo queda en 5 cuando fue 6. Leer, comparar y escribir son tres pasos aunque cada uno sea atómico.

```java title="VisitasSync.java"
// Arreglo 1: synchronized. entra() y sale() tocan "dentro": los dos tienen que estar sincronizados.
public class VisitasSync {
    static class Estadisticas {
        int visitas = 0, dentro = 0, maximo = 0;

        synchronized void entra() {
            visitas++;
            dentro++;
            if (dentro > maximo) maximo = dentro;    // comprobar y cambiar, sin que nadie se cuele
        }

        synchronized void sale() {
            dentro--;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Estadisticas e = new Estadisticas();
        Thread[] hilos = new Thread[8];
        long inicio = System.currentTimeMillis();
        for (int i = 0; i < hilos.length; i++) {
            hilos[i] = new Thread(() -> {
                for (int v = 0; v < 10_000; v++) {
                    e.entra();
                    e.sale();
                }
            });
            hilos[i].start();
        }
        for (Thread h : hilos) h.join();
        System.out.println("synchronized -> visitas " + e.visitas + " · dentro " + e.dentro + " · máximo " + e.maximo
                + " · " + (System.currentTimeMillis() - inicio) + " ms");
    }
}
```

```java title="VisitasAtomic.java"
import java.util.concurrent.atomic.AtomicInteger;

// Arreglo 2: clases atómicas para los contadores. El máximo NO se arregla solo con AtomicInteger:
// "leer dentro, comparar con el máximo y cambiarlo" son varios pasos, así que ese trozo va en synchronized.
public class VisitasAtomic {
    static class Estadisticas {
        final AtomicInteger visitas = new AtomicInteger();
        final AtomicInteger dentro = new AtomicInteger();
        int maximo = 0;

        void entra() {
            visitas.incrementAndGet();
            int ahora = dentro.incrementAndGet();   // el valor DESPUÉS de mi incremento: ese es el mío
            synchronized (this) {
                if (ahora > maximo) maximo = ahora;
            }
        }

        void sale() {
            dentro.decrementAndGet();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Estadisticas e = new Estadisticas();
        Thread[] hilos = new Thread[8];
        long inicio = System.currentTimeMillis();
        for (int i = 0; i < hilos.length; i++) {
            hilos[i] = new Thread(() -> {
                for (int v = 0; v < 10_000; v++) {
                    e.entra();
                    e.sale();
                }
            });
            hilos[i].start();
        }
        for (Thread h : hilos) h.join();
        int maximo;
        synchronized (e) { maximo = e.maximo; }
        System.out.println("atómicas     -> visitas " + e.visitas.get() + " · dentro " + e.dentro.get() + " · máximo " + maximo
                + " · " + (System.currentTimeMillis() - inicio) + " ms");
    }
}
```

```text
synchronized -> visitas 80000 · dentro 0 · máximo 2 · 31 ms
atómicas     -> visitas 80000 · dentro 0 · máximo 3 · 37 ms
```

Los tiempos son parecidos, pero en la versión atómica el máximo sigue necesitando `synchronized` y la ventaja de las clases atómicas se pierde en parte.

**Respuestas.**

1. `dentro--` se podría intercalar con el `dentro++` de otro hilo: se perdería alguna operación y `dentro` no acabaría en 0. Sincronizar solo un método no protege la variable si otro método la toca sin sincronizar.
2. Porque son tres pasos: leer el valor, sumarle 1 y escribirlo. Otro hilo puede meterse entre cualquiera de ellos.
3. Porque cada hilo entra y sale enseguida, y pocas veces coinciden muchos «dentro» a la vez. Con `synchronized`, además, solo un hilo ejecuta `entra()` o `sale()` en cada momento.

### M7 · El reparto de pedidos

**Planteamiento.**

- Productor-consumidor con `ArrayBlockingQueue` de capacidad 5: `put` espera si está llena y `take` espera si está vacía.
- **Terminar bien:** el `main` espera a las tiendas con `join`. Después mete en la cola **una píldora `FIN` por repartidor**. Como la cola es FIFO, las píldoras van detrás de todos los pedidos: cada repartidor entrega lo pendiente, coge su `FIN` y termina.
- El importe creado lo suman las tres tiendas a la vez: `AtomicInteger`. Los contadores de cada repartidor solo los toca su hilo, y el `main` los lee después del `join`.

```java title="Pedidos.java"
import java.util.Random;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.atomic.AtomicInteger;

// 3 tiendas (productoras) y 2 repartidores (consumidores) con una cola de 5 pedidos como mucho.
public class Pedidos {
    static class Pedido {
        final String codigo;
        final int importe;

        Pedido(String codigo, int importe) {
            this.codigo = codigo;
            this.importe = importe;
        }
    }

    static final Pedido FIN = new Pedido("FIN", 0);                 // "píldora": ya no hay más pedidos
    static final BlockingQueue<Pedido> cola = new ArrayBlockingQueue<>(5);
    static final AtomicInteger importeCreado = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        String[] tiendas = {"T1", "T2", "T3"};
        String[] nombresRep = {"Rosa", "Juan"};
        Thread[] productores = new Thread[tiendas.length];
        Repartidor[] repartidores = new Repartidor[nombresRep.length];
        Thread[] hilosRep = new Thread[nombresRep.length];

        for (int i = 0; i < nombresRep.length; i++) {
            repartidores[i] = new Repartidor();
            hilosRep[i] = new Thread(repartidores[i], nombresRep[i]);
            hilosRep[i].start();
        }
        for (int i = 0; i < tiendas.length; i++) {
            String tienda = tiendas[i];
            int semilla = i;
            productores[i] = new Thread(() -> producir(tienda, semilla), tienda);
            productores[i].start();
        }

        for (Thread t : productores) t.join();                      // 1. las tiendas han terminado
        for (int i = 0; i < hilosRep.length; i++) cola.put(FIN);    // 2. una píldora por repartidor
        for (Thread t : hilosRep) t.join();                         // 3. han repartido todo

        int pedidos = 0, importe = 0;
        for (int i = 0; i < repartidores.length; i++) {
            System.out.println(nombresRep[i] + ": " + repartidores[i].entregados + " pedidos, " + repartidores[i].importe + " €");
            pedidos += repartidores[i].entregados;
            importe += repartidores[i].importe;
        }
        System.out.println("Total repartido: " + pedidos + " pedidos, " + importe + " € (creados: 60 pedidos, "
                + importeCreado.get() + " €)");
    }

    static void producir(String tienda, int semilla) {
        Random azar = new Random(semilla);
        try {
            for (int n = 1; n <= 20; n++) {
                Pedido p = new Pedido(tienda + "-" + n, 5 + azar.nextInt(96));
                cola.put(p);                                         // si está llena, espera
                importeCreado.addAndGet(p.importe);                 // lo suman las 3 tiendas a la vez
                Thread.sleep(5 + azar.nextInt(10));
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static class Repartidor implements Runnable {
        int entregados = 0, importe = 0;                            // solo los toca su propio hilo

        public void run() {
            try {
                while (true) {
                    Pedido p = cola.take();                          // si está vacía, espera
                    if (p == FIN) return;
                    Thread.sleep(20);                                // el viaje
                    entregados++;
                    importe += p.importe;
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }
}
```

**Respuestas.**

1. Por la píldora `FIN`. Mirar si la cola está vacía no vale: puede estar vacía un momento porque las tiendas aún no han dejado el siguiente pedido.
2. Meter 3 píldoras en lugar de 2: una por repartidor. Con el bucle `for` sobre el número de repartidores no hay que cambiar nada más.
3. `cola` (ya es segura para varios hilos) e `importeCreado` (`AtomicInteger`). `entregados` e `importe` de cada `Repartidor` solo los usa su hilo, y el `main` los lee después del `join`, que garantiza que ve los valores finales.
4. Las tiendas nunca esperarían: si producen más rápido de lo que se reparte, la cola crecería sin parar y gastaría cada vez más memoria.

### M8 · El aparcamiento

**Planteamiento.**

- Versión 1: para cada intento, se recorren las plazas con `tryLock()`. La primera que se consigue es la del coche. Si no hay ninguna, `sleep(150)` y otra vuelta.
- Comprobación: cada plaza guarda su `ocupante`, protegido por el cerrojo de esa plaza. Si al entrar ya hay alguien, se lanza una excepción.
- Versión 2: una **puerta** con un cerrojo **justo** (`new ReentrantLock(true)`), que da el turno al que lleva más tiempo esperando. Cada coche hace `puerta.tryLock(800, MILLISECONDS)`: si no le toca a tiempo, se va. El que tiene la puerta es el primero de la cola: busca plaza hasta encontrarla y suelta la puerta.

```java title="Aparcamiento.java"
import java.util.Random;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

// 3 plazas y 10 coches. Cada plaza es un cerrojo: quien lo tiene, está aparcado en ella.
public class Aparcamiento {
    static final int PLAZAS = 3, COCHES = 10, INTENTOS = 5;
    static final ReentrantLock[] plazas = new ReentrantLock[PLAZAS];
    static final String[] ocupante = new String[PLAZAS];      // cada casilla la protege el cerrojo de su plaza
    static final int[] usos = new int[PLAZAS];                // ídem
    static final AtomicInteger aparcados = new AtomicInteger();
    static final AtomicInteger sinSitio = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        for (int i = 0; i < PLAZAS; i++) plazas[i] = new ReentrantLock();
        Thread[] coches = new Thread[COCHES];
        for (int c = 0; c < COCHES; c++) {
            String matricula = String.format("%04d-ABC", 1000 + c * 137);
            int semilla = c;
            coches[c] = new Thread(() -> conducir(matricula, new Random(semilla)), matricula);
            coches[c].start();
        }
        for (Thread t : coches) t.join();
        System.out.println("Aparcaron " + aparcados.get() + " · Se fueron sin sitio " + sinSitio.get()
                + " · Total " + (aparcados.get() + sinSitio.get()));
        for (int i = 0; i < PLAZAS; i++) System.out.println("Plaza " + (i + 1) + ": " + usos[i] + " coches");
    }

    static void conducir(String matricula, Random azar) {
        try {
            for (int intento = 1; intento <= INTENTOS; intento++) {
                for (int p = 0; p < PLAZAS; p++) {
                    if (plazas[p].tryLock()) {                     // ¿libre? la cojo; si no, sigo mirando
                        try {
                            if (ocupante[p] != null) throw new IllegalStateException("¡Dos coches en la plaza " + (p + 1) + "!");
                            ocupante[p] = matricula;
                            usos[p]++;
                            System.out.println(matricula + " aparca en la plaza " + (p + 1) + " (intento " + intento + ")");
                            Thread.sleep(300 + azar.nextInt(300));
                            ocupante[p] = null;
                        } finally {
                            plazas[p].unlock();                    // pase lo que pase, la plaza se libera
                        }
                        aparcados.incrementAndGet();
                        return;
                    }
                }
                Thread.sleep(150);                                 // todo lleno: doy una vuelta y vuelvo a mirar
            }
            System.out.println(matricula + " se va sin aparcar después de " + INTENTOS + " intentos");
            sinSitio.incrementAndGet();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

```java title="AparcamientoJusto.java"
import java.util.Random;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

// Versión 2: los coches hacen cola en la puerta, por orden de llegada, y esperan como mucho 0,8 s.
// La puerta es un cerrojo JUSTO (true): se lo da al que lleva más tiempo esperando. Quien tiene la puerta
// es el primero de la cola: busca plaza hasta encontrarla y después suelta la puerta para el siguiente.
public class AparcamientoJusto {
    static final int PLAZAS = 3, COCHES = 10, INTENTOS = 5;
    static final ReentrantLock[] plazas = new ReentrantLock[PLAZAS];
    static final String[] ocupante = new String[PLAZAS];      // cada casilla la protege el cerrojo de su plaza
    static final int[] usos = new int[PLAZAS];                // ídem
    static final AtomicInteger aparcados = new AtomicInteger();
    static final AtomicInteger sinSitio = new AtomicInteger();
    static final ReentrantLock puerta = new ReentrantLock(true);

    public static void main(String[] args) throws InterruptedException {
        for (int i = 0; i < PLAZAS; i++) plazas[i] = new ReentrantLock();
        Thread[] coches = new Thread[COCHES];
        for (int c = 0; c < COCHES; c++) {
            String matricula = String.format("%04d-ABC", 1000 + c * 137);
            int semilla = c;
            coches[c] = new Thread(() -> conducir(matricula, new Random(semilla)), matricula);
            coches[c].start();
        }
        for (Thread t : coches) t.join();
        System.out.println("Aparcaron " + aparcados.get() + " · Se fueron sin sitio " + sinSitio.get()
                + " · Total " + (aparcados.get() + sinSitio.get()));
        for (int i = 0; i < PLAZAS; i++) System.out.println("Plaza " + (i + 1) + ": " + usos[i] + " coches");
    }

    static void conducir(String matricula, Random azar) {
        try {
            Thread.sleep(azar.nextInt(50));                        // no llegan todos en el mismo instante
            if (!puerta.tryLock(800, TimeUnit.MILLISECONDS)) {    // espero mi turno en la cola, como mucho 0,8 s
                System.out.println(matricula + " se cansa de esperar en la cola y se va");
                sinSitio.incrementAndGet();
                return;
            }
            int miPlaza = -1;
            try {
                while (miPlaza == -1) {                            // soy el primero: busco hasta que se libere una
                    for (int p = 0; p < PLAZAS && miPlaza == -1; p++) {
                        if (plazas[p].tryLock()) miPlaza = p;
                    }
                    if (miPlaza == -1) Thread.sleep(20);
                }
            } finally {
                puerta.unlock();                                   // ya tengo plaza (o me han interrumpido): paso el turno
            }
            try {
                if (ocupante[miPlaza] != null) throw new IllegalStateException("¡Dos coches en la plaza " + (miPlaza + 1) + "!");
                ocupante[miPlaza] = matricula;
                usos[miPlaza]++;
                System.out.println(matricula + " aparca en la plaza " + (miPlaza + 1));
                Thread.sleep(300 + azar.nextInt(300));
                ocupante[miPlaza] = null;
            } finally {
                plazas[miPlaza].unlock();
            }
            aparcados.incrementAndGet();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

```text
1000-ABC aparca en la plaza 1
1822-ABC aparca en la plaza 2
1548-ABC aparca en la plaza 3
...
1685-ABC se cansa de esperar en la cola y se va
2233-ABC se cansa de esperar en la cola y se va
1959-ABC aparca en la plaza 2
Aparcaron 8 · Se fueron sin sitio 2 · Total 10
```

**Respuestas.**

1. Sí: si siempre mira justo cuando no hay sitio, puede gastar sus 5 intentos mientras otros que llegaron después encuentran plaza. Es **inanición**: no se queda bloqueado, pero nunca le toca. La versión 2 lo evita con la cola por orden de llegada.
2. `lock()` espera lo que haga falta. `tryLock()` no espera: si está libre lo coge y devuelve `true`; si no, devuelve `false` al momento. `tryLock(tiempo, unidad)` espera como mucho ese tiempo. Versión 1: `tryLock()` en las plazas, porque se quiere mirar sin esperar. Versión 2: `tryLock(800 ms)` en la puerta, porque se quiere esperar el turno con límite.
3. Crea un cerrojo **justo**: cuando se libera, se lo da al hilo que lleva más tiempo esperando. Es lo que hace falta en la puerta. Ojo: `tryLock()` sin tiempo **no respeta** el orden aunque el cerrojo sea justo.
4. Para que la plaza se libere aunque haya una excepción (por ejemplo, una interrupción durante el `sleep`). Sin el `finally`, la plaza quedaría ocupada para siempre.

### M9 · Los almacenes

**Por qué se bloquea.** El camión 1 mueve de Cádiz a Jerez: coge Cádiz y va a por Jerez. A la vez, el camión 2 mueve de Jerez a Cádiz: coge Jerez y va a por Cádiz. Cada uno tiene lo que el otro necesita y ninguno lo suelta. Se cumplen las cuatro condiciones:

- **Exclusión mutua:** un almacén solo lo puede tener un camión.
- **Retención y espera:** cada uno tiene un almacén y espera otro.
- **Sin expropiación:** nadie le quita el cerrojo a otro.
- **Espera circular:** 1 espera a 2 y 2 espera a 1.

**Planteamiento.**

- Vigía: un hilo demonio que cada segundo mira el `getState()` de cada camión. Si todos los vivos están `BLOCKED` dos veces seguidas, es un interbloqueo y termina con `System.exit(1)`.
- Arreglo A (rompe la **espera circular**): todos cogen los cerrojos en el **mismo orden**, el de su posición en el array, sea cual sea el sentido del viaje.
- Arreglo B (rompe la **retención y espera**): con `ReentrantLock`, se coge el origen y se **intenta** el destino con `tryLock()`. Si no se consigue, se suelta el origen y se vuelve a intentar. Nunca se espera teniendo algo cogido.

```java title="AlmacenesVigia.java"
import java.util.Random;

// Apartado 1: el mismo código roto, con un vigía que detecta el interbloqueo mirando el estado de los hilos.
public class AlmacenesVigia {
    static class Almacen {
        final String nombre;
        int cajas;

        Almacen(String nombre, int cajas) {
            this.nombre = nombre;
            this.cajas = cajas;
        }
    }

    static final Almacen[] almacenes = {new Almacen("Cádiz", 500), new Almacen("Jerez", 500), new Almacen("Sevilla", 500)};

    static void mover(Almacen origen, Almacen destino, int n) {
        synchronized (origen) {
            synchronized (destino) {
                if (origen.cajas >= n) {
                    origen.cajas -= n;
                    destino.cajas += n;
                }
            }
        }
    }

    // Cada segundo mira a los camiones. Si todos los que siguen vivos llevan 2 revisiones seguidas BLOCKED,
    // nadie puede avanzar: es un interbloqueo.
    static void vigilar(Thread[] camiones) {
        int seguidas = 0;
        while (true) {
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                return;
            }
            StringBuilder estados = new StringBuilder("[vigía]");
            boolean todosBloqueados = true;
            int vivos = 0;
            for (Thread t : camiones) {
                Thread.State st = t.getState();
                estados.append(' ').append(t.getName()).append('=').append(st);
                if (st != Thread.State.TERMINATED) {
                    vivos++;
                    if (st != Thread.State.BLOCKED) todosBloqueados = false;
                }
            }
            System.out.println(estados);
            seguidas = (vivos >= 2 && todosBloqueados) ? seguidas + 1 : 0;
            if (seguidas == 2) {
                System.out.println("INTERBLOQUEO: " + vivos + " camiones esperan cerrojos que tienen otros. Fin del programa.");
                System.exit(1);
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread[] camiones = new Thread[4];
        for (int c = 0; c < camiones.length; c++) {
            int semilla = c;
            camiones[c] = new Thread(() -> {
                Random azar = new Random(semilla);
                for (int viaje = 0; viaje < 100_000; viaje++) {
                    Almacen a = almacenes[azar.nextInt(3)];
                    Almacen b = almacenes[azar.nextInt(3)];
                    if (a != b) mover(a, b, 1 + azar.nextInt(20));
                }
            }, "Camión-" + (c + 1));
            camiones[c].start();
        }
        Thread vigia = new Thread(() -> vigilar(camiones), "Vigía");
        vigia.setDaemon(true);                      // si todo va bien, no impide que el programa acabe
        vigia.start();
        for (Thread t : camiones) t.join();
        int total = 0;
        for (Almacen a : almacenes) {
            System.out.println(a.nombre + ": " + a.cajas + " cajas");
            total += a.cajas;
        }
        System.out.println("Total: " + total + " (debe ser 1500)");
    }
}
```

```java title="AlmacenesOrden.java"
import java.util.Random;

// Arreglo A: todos cogen los cerrojos en el MISMO orden (el del array). Así no puede haber una espera circular.
public class AlmacenesOrden {
    static class Almacen {
        final String nombre;
        final int orden;                            // posición fija: decide qué cerrojo se coge primero
        int cajas;

        Almacen(String nombre, int cajas, int orden) {
            this.orden = orden;
            this.nombre = nombre;
            this.cajas = cajas;
        }
    }

    static final Almacen[] almacenes = {new Almacen("Cádiz", 500, 0), new Almacen("Jerez", 500, 1), new Almacen("Sevilla", 500, 2)};

    static void mover(Almacen origen, Almacen destino, int n) {
        Almacen primero = (origen.orden < destino.orden) ? origen : destino;
        Almacen segundo = (primero == origen) ? destino : origen;
        synchronized (primero) {
            synchronized (segundo) {
                if (origen.cajas >= n) {
                    origen.cajas -= n;
                    destino.cajas += n;
                }
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread[] camiones = new Thread[4];
        for (int c = 0; c < camiones.length; c++) {
            int semilla = c;
            camiones[c] = new Thread(() -> {
                Random azar = new Random(semilla);
                for (int viaje = 0; viaje < 100_000; viaje++) {
                    Almacen a = almacenes[azar.nextInt(3)];
                    Almacen b = almacenes[azar.nextInt(3)];
                    if (a != b) mover(a, b, 1 + azar.nextInt(20));
                }
            }, "Camión-" + (c + 1));
            camiones[c].start();
        }
        long inicio = System.currentTimeMillis();
        for (Thread t : camiones) t.join();
        System.out.println("Terminado en " + (System.currentTimeMillis() - inicio) + " ms");
        int total = 0;
        for (Almacen a : almacenes) {
            System.out.println(a.nombre + ": " + a.cajas + " cajas");
            total += a.cajas;
        }
        System.out.println("Total: " + total + " (debe ser 1500)");
    }
}
```

```java title="AlmacenesTryLock.java"
import java.util.Random;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

// Arreglo B: cada almacén tiene un ReentrantLock. Si no consigo el segundo, suelto el primero y lo vuelvo a intentar:
// nunca me quedo esperando mientras tengo algo cogido.
public class AlmacenesTryLock {
    static class Almacen {
        final String nombre;
        int cajas;
        final ReentrantLock cerrojo = new ReentrantLock();

        Almacen(String nombre, int cajas) {
            this.nombre = nombre;
            this.cajas = cajas;
        }
    }

    static final Almacen[] almacenes = {new Almacen("Cádiz", 500), new Almacen("Jerez", 500), new Almacen("Sevilla", 500)};

    static final AtomicInteger reintentos = new AtomicInteger();

    static void mover(Almacen origen, Almacen destino, int n) {
        while (true) {
            origen.cerrojo.lock();
            try {
                if (destino.cerrojo.tryLock()) {
                    try {
                        if (origen.cajas >= n) {
                            origen.cajas -= n;
                            destino.cajas += n;
                        }
                        return;                                    // hecho
                    } finally {
                        destino.cerrojo.unlock();
                    }
                }
            } finally {
                origen.cerrojo.unlock();                           // si no conseguí el destino, suelto el origen
            }
            reintentos.incrementAndGet();
            Thread.yield();                                        // cedo el turno antes de volver a probar
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread[] camiones = new Thread[4];
        for (int c = 0; c < camiones.length; c++) {
            int semilla = c;
            camiones[c] = new Thread(() -> {
                Random azar = new Random(semilla);
                for (int viaje = 0; viaje < 100_000; viaje++) {
                    Almacen a = almacenes[azar.nextInt(3)];
                    Almacen b = almacenes[azar.nextInt(3)];
                    if (a != b) mover(a, b, 1 + azar.nextInt(20));
                }
            }, "Camión-" + (c + 1));
            camiones[c].start();
        }
        long inicio = System.currentTimeMillis();
        for (Thread t : camiones) t.join();
        System.out.println("Terminado en " + (System.currentTimeMillis() - inicio) + " ms con " + reintentos.get() + " reintentos");
        int total = 0;
        for (Almacen a : almacenes) {
            System.out.println(a.nombre + ": " + a.cajas + " cajas");
            total += a.cajas;
        }
        System.out.println("Total: " + total + " (debe ser 1500)");
    }
}
```

```text
Terminado en 37 ms con 74 reintentos
Cádiz: 741 cajas
Jerez: 562 cajas
Sevilla: 197 cajas
Total: 1500 (debe ser 1500)
```

**Respuestas.**

1. El orden fijo rompe la espera circular. El `tryLock` que suelta y reintenta rompe la retención y espera.
2. Sí: **inanición** o *livelock*. Dos camiones podrían coger, fallar, soltar y reintentar a la vez una y otra vez sin avanzar. `Thread.yield()` (ceder el turno) lo hace muy improbable; también se puede esperar un tiempo al azar antes de reintentar.
3. Porque los camiones que ya han terminado están en `TERMINATED`, no en `BLOCKED`. Si se miraran todos, al terminar uno ya nunca se detectaría el bloqueo de los demás.

### M10 · La cocina del restaurante

**Planteamiento.**

| Hilo | Qué hace | ¿Demonio? | Cómo termina |
|---|---|---|---|
| `main` | Lanza todo, espera 3 s, cierra y espera a todos | No | Al final de `main` |
| 2 camareros | `put` de comandas en la cola | No | El `main` los **interrumpe** a los 3 s |
| 3 cocineros | `take` de la cola, horno y plancha | No | Cogen su píldora `FIN` |
| Jefe | Informe cada 500 ms | **Sí** | Muere con el programa |

- Cierre: `interrupt()` a los camareros. Si están en `sleep` o en un `put` con la cola llena, reciben `InterruptedException` y salen del bucle.
- Una comanda cuenta como tomada **después** del `put`: si la interrupción llega durante el `put`, esa comanda no ha entrado y no se cuenta.
- Después de `join` a los camareros, una `FIN` por cocinero: van detrás de las pendientes, así que se cocinan todas.
- Horno y plancha: dos `ReentrantLock` que se cogen **siempre en el mismo orden** (horno y después plancha), empiece el plato por donde empiece. Así no hay interbloqueo.
- Contadores compartidos (`tomadas`, `servidas`): `AtomicInteger`. Los platos de cada cocinero: solo los toca su hilo.

```java title="Cocina.java"
import java.util.Random;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

// La cocina de un restaurante: 2 camareros toman comandas, 3 cocineros las preparan usando el horno y la plancha.
// A los 3 segundos se cierra: no se toman más comandas, pero las que ya están se cocinan todas.
public class Cocina {
    static class Comanda {
        final String plato;
        final boolean hornoPrimero;     // unos platos van primero al horno; otros, primero a la plancha

        Comanda(String plato, boolean hornoPrimero) {
            this.plato = plato;
            this.hornoPrimero = hornoPrimero;
        }
    }

    static final Comanda FIN = new Comanda("FIN", false);
    static final BlockingQueue<Comanda> comandas = new ArrayBlockingQueue<>(4);
    static final ReentrantLock horno = new ReentrantLock();
    static final ReentrantLock plancha = new ReentrantLock();
    static final AtomicInteger tomadas = new AtomicInteger();
    static final AtomicInteger servidas = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        String[] platos = {"pizza", "lasaña", "solomillo", "pescado"};
        Thread[] camareros = new Thread[2];
        for (int i = 0; i < camareros.length; i++) {
            int semilla = i;
            camareros[i] = new Thread(() -> tomarComandas(platos, new Random(semilla)), "Camarero-" + (i + 1));
        }
        String[] nombres = {"Lola", "Manuel", "Rocío"};
        Cocinero[] cocineros = new Cocinero[nombres.length];
        Thread[] hilosCocina = new Thread[nombres.length];
        for (int i = 0; i < nombres.length; i++) {
            cocineros[i] = new Cocinero();
            hilosCocina[i] = new Thread(cocineros[i], nombres[i]);
        }
        Thread jefe = new Thread(() -> supervisar(), "Jefe");
        jefe.setDaemon(true);

        jefe.start();
        for (Thread t : hilosCocina) t.start();
        for (Thread t : camareros) t.start();

        Thread.sleep(3000);
        System.out.println("*** Se cierra la cocina: no se toman más comandas");
        for (Thread t : camareros) t.interrupt();
        for (Thread t : camareros) t.join();
        for (int i = 0; i < hilosCocina.length; i++) comandas.put(FIN);   // detrás de las pendientes
        for (Thread t : hilosCocina) t.join();

        for (int i = 0; i < nombres.length; i++) System.out.println(nombres[i] + " ha cocinado " + cocineros[i].platos + " platos");
        System.out.println("Comandas tomadas: " + tomadas.get() + " · Platos servidos: " + servidas.get()
                + (tomadas.get() == servidas.get() ? " · ¡No se ha perdido ninguna!" : " · ¡FALTAN PLATOS!"));
    }

    static void tomarComandas(String[] platos, Random azar) {
        try {
            while (true) {
                String plato = platos[azar.nextInt(platos.length)];
                comandas.put(new Comanda(plato, azar.nextBoolean()));
                tomadas.incrementAndGet();                            // solo cuenta si ha entrado en la cola
                Thread.sleep(50 + azar.nextInt(100));
            }
        } catch (InterruptedException e) {
            // cierre: el camarero deja de tomar comandas
        }
    }

    static void supervisar() {
        while (true) {
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("  [jefe] en cola: " + comandas.size() + " · tomadas: " + tomadas.get() + " · servidas: " + servidas.get());
        }
    }

    static class Cocinero implements Runnable {
        int platos = 0;

        public void run() {
            try {
                while (true) {
                    Comanda c = comandas.take();
                    if (c == FIN) return;
                    cocinar(c);
                    platos++;
                    servidas.incrementAndGet();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }

        // Da igual en qué orden se USEN: los cerrojos se COGEN siempre igual (horno y después plancha).
        // Si unos cogieran primero la plancha y otros primero el horno, habría interbloqueo.
        void cocinar(Comanda c) throws InterruptedException {
            horno.lock();
            try {
                plancha.lock();
                try {
                    Thread.sleep(c.hornoPrimero ? 30 : 20);          // primer paso
                    Thread.sleep(c.hornoPrimero ? 20 : 30);          // segundo paso
                } finally {
                    plancha.unlock();
                }
            } finally {
                horno.unlock();
            }
        }
    }
}
```

**Respuestas.**

1. Es la tabla de arriba.
2. Con `interrupt()`: `put` y `sleep` lanzan `InterruptedException` si el hilo es interrumpido mientras espera.
3. La cola de comandas (`ArrayBlockingQueue`, ya es segura), el horno y la plancha (`ReentrantLock` en orden fijo) y los contadores (`AtomicInteger`).
4. Uno: cada plato necesita los dos a la vez y solo hay uno de cada. Los 3 cocineros sirven para que siempre haya uno listo para coger la siguiente comanda en cuanto se liberan horno y plancha, pero no cocinan más rápido. Para ganar de verdad harían falta más hornos y planchas.
