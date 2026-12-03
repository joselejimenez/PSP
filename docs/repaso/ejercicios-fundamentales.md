# Ejercicios fundamentales de repaso · Temas 1 y 2

Dos ejercicios largos para preparar la prueba: uno de **procesos** y otro de **hilos**. Cada uno junta casi todo lo que hemos visto en su tema, por partes. Nivel: **7 de 10**.

!!! info "Cómo trabajarlos"
    - Haz las partes **en orden**: cada una se apoya en la anterior.
    - Cada parte tiene una **salida de ejemplo**. Los números que dependen del azar o del ordenador (PID, tiempos, orden de las líneas) cambiarán en tu ejecución; lo demás debe coincidir.
    - Ejecuta cada programa **varias veces**: un programa concurrente que sale bien una vez no está bien.
    - Las soluciones se publicarán más adelante.

## Ejercicio 1 · Procesos: la red de estaciones meteorológicas

Una central recoge las temperaturas de varias estaciones. Cada estación se analiza en un **proceso hijo** independiente, y la central (el padre) lanza los hijos, les envía los datos, recoge los resultados y controla que ninguno se quede colgado.

Vas a escribir dos programas: `Analizador` (el hijo) y `Central` (el padre).

### Parte A · El hijo `Analizador`

`Analizador` recibe por argumento el **nombre de la estación** y lee temperaturas de la **entrada estándar**, una por línea, **hasta que se cierre**.

1. Si no recibe ningún argumento, escribe `Uso: java Analizador <estacion> [lento]` en la **salida de errores** y termina con código **2**.
2. Al empezar, escribe en la salida de errores su PID y el de su padre, con `ProcessHandle`:
    ```text
    [Cadiz] PID 208, padre 190
    ```
3. Por cada línea que no sea un número, escribe en la salida de errores un aviso como `[Jerez] linea 2 ignorada: abc` y sigue leyendo.
4. Al terminar de leer, escribe en la **salida estándar** una sola línea con la estación, el número de datos válidos, la mínima, la máxima y la media con un decimal:
    ```text
    Jerez 4 22.0 25.5 23.8
    ```
    Usa `System.out.printf(Locale.ROOT, "%s %d %.1f %.1f %.1f%n", ...)` para que el decimal salga con punto.
5. Si no ha leído **ningún dato válido**, escribe `[Huelva] sin datos validos` en la salida de errores y termina con código **1**.
6. Si recibe un segundo argumento `lento`, antes de hacer nada duerme **10 segundos** (simula una estación que no responde).

Pruébalo desde la terminal antes de seguir. Escribe unos números y termina la entrada con `Ctrl+D` (Linux y macOS) o `Ctrl+Z` seguido de `Intro` (Windows):

```text
$ java Analizador Cadiz
[Cadiz] PID 5120, padre 4987
18.5
19
hola
[Cadiz] linea 3 ignorada: hola
21.5
Cadiz 3 18.5 21.5 19.7
```

**Preguntas de la parte A**

1. Mientras `Analizador` espera a que escribas una línea, ¿en qué estado está el proceso? ¿Usa la CPU?
2. ¿Por qué los avisos van a la salida de errores y el resultado a la salida estándar? ¿Qué ventaja tiene para el padre?
3. ¿Quién es el padre del `Analizador` cuando lo lanzas desde la terminal?

### Parte B · La central lanza las estaciones a la vez

`Central` tiene estos datos:

```java
String[] estaciones = {"Cadiz", "Jerez", "Sevilla", "Huelva"};
String[][] datos = {
    {"18.5", "19.0", "21.5", "17.0"},
    {"22.0", "abc", "25.5", "24.0", "23.5"},
    {"27.0", "29.5", "31.0"},
    {"x", "y"}
};
```

1. Lanza **los cuatro** `Analizador` **a la vez**, uno por estación, con `"java", "-cp", cp, "Analizador", estacion` (`cp` sale de `System.getProperty("java.class.path")`). Guarda los `Process` en un array.
2. Nada más lanzar cada hijo, **envíale sus datos** por su entrada estándar con `outputWriter()`, una temperatura por línea, y **cierra** el flujo.
3. Cuando estén todos lanzados, recorre el array y de cada hijo:
    - lee su resultado con `inputReader()`;
    - lee todos sus avisos con `errorReader()`;
    - espera a que termine con `waitFor()`.
4. Muestra los avisos y el resultado de cada estación. Si el código no es 0, muestra solo el código.
5. Mide con `System.nanoTime()` cuánto tarda toda la parte B y muéstralo.

Salida de ejemplo:

```text
   aviso: [Cadiz] PID 208, padre 190
Cadiz -> código 0 · Cadiz 4 17.0 21.5 19.0
   aviso: [Jerez] PID 227, padre 190
   aviso: [Jerez] linea 2 ignorada: abc
Jerez -> código 0 · Jerez 4 22.0 25.5 23.8
   aviso: [Sevilla] PID 229, padre 190
Sevilla -> código 0 · Sevilla 3 27.0 31.0 29.2
   aviso: [Huelva] PID 233, padre 190
   aviso: [Huelva] linea 1 ignorada: x
   aviso: [Huelva] linea 2 ignorada: y
   aviso: [Huelva] sin datos validos
Huelva -> código 1
Tiempo: 313 ms
```

**Preguntas de la parte B**

1. ¿Por qué el PID del padre es el mismo en los cuatro hijos? Compruébalo mostrando también `ProcessHandle.current().pid()` en la central.
2. ¿Qué pasa si **no cierras** el flujo de escritura de un hijo? Pruébalo con Cádiz y explica por qué el programa se queda parado.
3. ¿Por qué hay que leer la salida del hijo **antes** de `waitFor()`?
4. Cambia el programa para que lance cada hijo y **espere a que termine** antes de lanzar el siguiente. Compara el tiempo con la versión anterior y explica la diferencia.

### Parte C · Una estación que no responde

1. Lanza un `Analizador` para la estación `Almeria` con el argumento `lento`.
2. Espéralo **como mucho 3 segundos** con `waitFor(3, TimeUnit.SECONDS)`.
3. Si no ha terminado, pídele que termine con `destroy()`. Si 2 segundos después sigue vivo, termínalo con `destroyForcibly()`.
4. Muestra si sigue vivo con `isAlive()`.

```text
Almeria: no responde, terminado. ¿Vivo? false
```

**Preguntas de la parte C**

1. ¿Qué devuelve `waitFor(3, TimeUnit.SECONDS)` y qué devuelve `waitFor()` sin argumentos?
2. ¿Qué diferencia hay entre `destroy()` y `destroyForcibly()`?

### Parte D · Redirecciones: sin pasar por Java

1. Crea desde Java un fichero `malaga.txt` con dos temperaturas, `20.0` y `22.0`.
2. Lanza un `Analizador` para `Malaga` que lea **directamente** de `malaga.txt` (`redirectInput`), escriba su resultado en `resultado.txt` (`redirectOutput`) y descarte los avisos (`redirectError(ProcessBuilder.Redirect.DISCARD)`).
3. Espera a que termine, lee la primera línea de `resultado.txt` y muéstrala junto con el código de salida.

```text
Malaga código 0, fichero: Malaga 2 20.0 22.0 21.0
```

**Preguntas de la parte D**

1. ¿Qué orden de la terminal hace lo mismo que esta parte?
2. ¿Qué diferencia hay entre usar redirecciones y usar `outputWriter()` / `inputReader()` como en la parte B?
3. ¿Qué pasaría si usaras `inheritIO()` en lugar de las redirecciones?

### Parte E · Teoría

1. En la parte B, el ordenador tiene 2 núcleos y hay 4 hijos más el padre. ¿Se ejecutan todos en **paralelo**? ¿Son **concurrentes**?
2. Mientras el padre está en `waitFor()`, ¿en qué estado está? ¿Y cuando el hijo termina?
3. Cuatro hijos llegan a la cola de listos con estas ráfagas: Cádiz 4 ms (llega en 0), Jerez 6 ms (en 1), Sevilla 2 ms (en 2) y Huelva 1 ms (en 3). Dibuja el diagrama de Gantt con **SJF no expropiativo** y con **Round Robin de quantum 2 ms**, y calcula la espera media de cada uno.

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
