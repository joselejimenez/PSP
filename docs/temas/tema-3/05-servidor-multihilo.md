# 5. Servidor multihilo, hilos virtuales y semáforos

Aquí se junta todo lo del Tema 2 con la red: un servidor real atiende a **muchos clientes a la vez**, y para eso usa **hilos**.

## 5.1 Un hilo por cliente

La idea es separar los dos trabajos del servidor:

- El **hilo principal** solo hace una cosa: `accept()`. En cuanto llega un cliente, lo **delega** a un hilo nuevo y vuelve a esperar al siguiente.
- Cada **hilo de atención** se encarga de la conversación con **su** cliente.

```text
                    ┌──▶ hilo Atencion-1 ── conversa con el cliente A
  main: accept() ───┼──▶ hilo Atencion-2 ── conversa con el cliente B
  (solo acepta)     └──▶ hilo Atencion-3 ── conversa con el cliente C
```

La clase `Atencion` ya la teníamos: es un `Runnable`. El servidor multihilo solo cambia **una línea** respecto al iterativo:

```java
import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;

public class ServidorMultihilo {
    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(6000)) {
            System.out.println("Servidor multihilo en el puerto 6000");
            int n = 0;
            while (true) {
                Socket cliente = servidor.accept();                 // el hilo principal SOLO acepta
                n++;
                new Thread(new Atencion(cliente), "Atencion-" + n).start();   // y delega
            }
        }
    }
}
```

| Servidor | Cómo atiende | 3 clientes a la vez |
|---|---|---|
| Iterativo | `new Atencion(cliente).run()`: en el hilo `main`, de uno en uno | 3100 ms |
| Multihilo | `new Thread(new Atencion(cliente)).start()`: cada uno en su hilo | **1104 ms** |

```text
Servidor multihilo en el puerto 6000
Atencion-3 atiende a 60658
Atencion-2 atiende a 60646
Atencion-1 atiende a 60642
```

Los tres clientes se atienden a la vez y el tiempo total es el de **un** cliente.

!!! info "`run()` frente a `start()`, otra vez"
    Es el mismo error que en el Tema 2: con `run()` el código se ejecuta en el hilo `main` y no hay concurrencia. La diferencia entre un servidor iterativo y uno multihilo es justo esa.

## 5.2 Con hilos virtuales

Un hilo normal (de plataforma) es caro: con miles de clientes, el sistema se queda sin memoria. Los **hilos virtuales** de Java 21 son muy ligeros: se pueden tener cientos de miles. Encajan perfectamente en un servidor, donde cada hilo pasa casi todo el tiempo **esperando** a la red.

La forma más cómoda de usarlos es un **ejecutor** que crea un hilo virtual por cada tarea:

```java
import java.io.IOException;
import java.net.ServerSocket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ServidorVirtual {
    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(6000);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Servidor con hilos virtuales en el puerto 6000");
            while (true) {
                ejecutor.submit(new Atencion(servidor.accept()));   // un hilo virtual por cliente
            }
        }
    }
}
```

| Pieza | Qué hace |
|---|---|
| `Executors.newVirtualThreadPerTaskExecutor()` | Un ejecutor que lanza **un hilo virtual por cada tarea** que le das |
| `ejecutor.submit(tarea)` | Le da una tarea (un `Runnable`) para que la ejecute en su propio hilo |
| `try (ExecutorService ejecutor = ...)` | Al cerrarse, **espera** a que terminen todas sus tareas, como un `join()` de todas |

Con 50 clientes a la vez el tiempo total sigue siendo de un cliente: `Tiempo total: 1169 ms`.

!!! tip "Los hilos virtuales no tienen nombre"
    `Thread.currentThread().getName()` devuelve una cadena vacía en un hilo virtual. Por eso `Atencion` usa `threadId()` cuando no hay nombre.

## 5.3 Datos compartidos entre clientes

Todos los hilos del servidor comparten los objetos `static`. Si varios clientes modifican el mismo dato a la vez, vuelve la **condición de carrera** del Tema 2.

En la calculadora, `Protocolo.peticiones` cuenta las peticiones de **todos** los clientes. Por eso es un `AtomicInteger`: con un `int` normal y `peticiones++`, con muchos clientes a la vez se perderían cuentas.

```text
STATS   <- OK peticiones atendidas: 2
```

La regla es la del Tema 2:

| Si el dato compartido es… | Protégelo con… |
|---|---|
| Un contador o un número suelto | `AtomicInteger` |
| Varias operaciones que van juntas (comprobar y restar, mover entre dos cuentas, una lista o un mapa) | `synchronized` sobre un cerrojo común |
| Algo donde no quieres esperar, o quieres esperar con límite | `ReentrantLock` con `tryLock` |

## 5.4 Limitar los clientes a la vez: `Semaphore`

A veces un servidor **no puede** atender a todos a la vez: tiene 3 mesas de juego, 10 conexiones a la base de datos, una licencia para 2 usuarios… Para eso está el **semáforo**.

Un `Semaphore` es un contador de **permisos**:

| Método | Qué hace |
|---|---|
| `new Semaphore(2)` | Crea un semáforo con 2 permisos (2 plazas) |
| `acquire()` | Coge un permiso. Si no queda ninguno, **espera** a que alguien lo devuelva |
| `tryAcquire()` | Intenta cogerlo. Si no queda, devuelve `false` **sin esperar** |
| `tryAcquire(2, TimeUnit.SECONDS)` | Espera como mucho 2 segundos |
| `release()` | Devuelve el permiso. Va **siempre en un `finally`**, como el `unlock()` |

Es como el aparcamiento del Tema 2 pero con N plazas: un `synchronized` deja pasar a **uno**; un semáforo deja pasar a **N**.

Este servidor atiende como mucho a **2 clientes a la vez**. Al resto les responde `OCUPADO` y cierra:

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;

// Atiende como mucho a 2 clientes a la vez; al resto les dice que está ocupado
public class ServidorLimitado {
    static final Semaphore plazas = new Semaphore(2);

    public static void main(String[] args) throws IOException {
        try (ServerSocket servidor = new ServerSocket(6000);
             ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            System.out.println("Servidor limitado a 2 clientes en el puerto 6000");
            while (true) {
                Socket cliente = servidor.accept();
                ejecutor.submit(() -> {
                    if (plazas.tryAcquire()) {                       // ¿queda plaza?
                        try {
                            new Atencion(cliente).run();
                        } finally {
                            plazas.release();                        // dejar la plaza libre SIEMPRE
                        }
                    } else {
                        try (cliente; PrintWriter salida = new PrintWriter(cliente.getOutputStream(), true)) {
                            salida.println("OCUPADO");
                        } catch (IOException e) {
                            // nada
                        }
                    }
                });
            }
        }
    }
}
```

Con 4 clientes a la vez:

```text
Cliente-4: el servidor está ocupado
Cliente-1: el servidor está ocupado
Cliente-3: OK 2
Cliente-2: OK 2
```

!!! question "¿`acquire()` o `tryAcquire()`?"
    Con `acquire()`, el tercer cliente **espera** a que quede una plaza libre: es una cola. Con `tryAcquire()` se le rechaza al momento. Depende de lo que pida el enunciado: «espera su turno» es `acquire()`; «si está lleno, avísale» es `tryAcquire()`.

## Preguntas de repaso

1. ¿Qué hace el hilo principal de un servidor multihilo? ¿Y cada hilo de atención?
2. ¿Qué cambia entre el servidor iterativo y el multihilo? ¿Por qué tarda 1 s en vez de 3 s?
3. ¿Por qué los hilos virtuales son buenos para un servidor?
4. ¿Qué hace `newVirtualThreadPerTaskExecutor()`? ¿Y el `try` alrededor del ejecutor?
5. En el servidor, ¿por qué `peticiones` es un `AtomicInteger`?
6. ¿Qué diferencia hay entre un `Semaphore(1)`, un `Semaphore(3)` y un `synchronized`?
7. ¿Por qué el `release()` va en un `finally`? ¿Qué pasaría si un cliente provoca una excepción y no se devuelve el permiso?
