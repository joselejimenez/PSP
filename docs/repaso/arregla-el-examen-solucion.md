# Arregla el examen: solución

Las versiones arregladas de la [práctica guiada](arregla-el-examen.md) y un resumen de cada error.

## Ejercicio 1 · Los cinco errores

| Paso | Síntoma | Error | Arreglo |
|---|---|---|---|
| 1 | `Stream closed` | El error se leía con `inputReader()`, que ya estaba cerrado | Leer el error con `errorReader()` |
| 2 | No sale el listado | Faltaba `inheritIO()` | `new ProcessBuilder(listar("asignaturas")).inheritIO().start()` |
| 3 | `ad` al día con 1 PDF | Se contaban todas las líneas | Contar solo las que terminan en `.pdf` |
| 4 | Tarda 8 segundos | La copia se lanzaba al final y se esperaba sin límite | Lanzarla antes de leer las revisiones y esperar con `waitFor(2, TimeUnit.SECONDS)` |
| 5 | `¿Sigue viva? true` | `destroy()` no espera a que muera | `waitFor` después de `destroy()` y, si hace falta, `destroyForcibly()` |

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

## Ejercicio 2 · Los cinco errores

| Paso | Síntoma | Error | Arreglo |
|---|---|---|---|
| 1 | `NullPointerException` | `poll()` no espera y devuelve `null` | `take()` |
| 2 | No termina | Un solo `FIN` para tres reponedores | Un `FIN` por reponedor, después de los `join()` de los camiones |
| 3 | Cajas repetidas | `get()` e `incrementAndGet()` por separado | `getAndIncrement()` |
| 4 | Casi todo por escalera | El `return` salía sin `unlock()` | `unlock()` en un `finally` |
| 5 | La pantalla no se apaga | Era un hilo demonio | Sin demonio; `interrupt()` y `join()` antes del resumen |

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

`Pantalla.java` y `Caja.java` no cambian.

## Retos

1. Con 10 ms casi nadie espera lo suficiente y muchas más cajas suben por la escalera. Con 100 ms siempre da tiempo a que se libere el montacargas (cada subida dura 30 ms) y todas suben por él.
2. Un camión con el almacén lleno está en `WAITING`: esperando dentro de `put()`.
3. No hace falta sincronizar: cada reponedor solo escribe en **su** posición del array, así que no hay dato compartido. El `main` lo lee después de los `join()`.
4. Con `ls` o `dir`, que tardan muy poco, apenas se nota. La copia tarda 8 segundos: si se lanza después de esperar a todo, el programa tarda 8 segundos más; lanzada a la vez, se solapa con la revisión.
