# Ejercicios de repaso y mejora · Temas 1 y 2

!!! abstract "Datos de la tarea"
    - **Individual**, en casa. **Entrega:** lunes 11 de enero de 2027, 23:59. No se califica: sirve para repasar y para el plan de mejora.
    - **Acepta la tarea en Classroom50:** [t1t2-repaso-mejora](https://classroom50.org/IES-Rafael-Alberti/psp/assignments/t1t2-repaso-mejora/accept). Se crea tu repositorio con una carpeta para cada ejercicio, los ficheros que te damos y el enunciado de cada uno.
    - **En Moodle** entrega la URL de tu repositorio (tarea «Temas 1 y 2 · Ejercicios de repaso y mejora»).
    - Las respuestas a las preguntas de todos los ejercicios van en `RESPUESTAS.md`. Haz commit cada vez que termines una parte y push a menudo.

Diez ejercicios largos, **como los del examen o más difíciles**: cuatro de procesos y seis de hilos. Sirven para repasar y para el plan de mejora de nota.

El enunciado dice **qué** tiene que hacer el programa y **qué debe salir**. **El cómo es tuyo:** no hay pistas ni pasos. Antes de programar, haz un esquema: qué procesos o hilos hay, qué comparten, quién espera a quién y qué puede salir mal.

!!! info "Antes de empezar"
    - Todo en Java (JDK 21 o superior). Los procesos hijo se lanzan como `java Hijo.java argumentos`, así funciona igual en Windows, Linux y macOS.
    - Donde pone **«te damos»**, el código está en un desplegable y también en este zip: [repaso-mejora.zip](descargas/repaso-mejora.zip).
    - Los tiempos y el orden de algunas líneas cambian en cada ejecución y en cada equipo. Los números que no dependen del tiempo (totales, recuentos) tienen que salirte iguales.
    - Además del código, responde a las **preguntas** de cada ejercicio por escrito: en el examen también se pregunta el porqué.

## Tema 1 · Procesos

### M1 · El juez automático

Un juez automático corrige las entregas de un ejercicio: ejecuta el programa de cada alumno con unos datos de entrada y compara lo que escribe con la salida correcta.

El ejercicio que tenían que hacer los alumnos lee números enteros por la entrada estándar, uno por línea, y escribe su suma y su máximo. Te damos la carpeta `entregas` con cinco entregas (`ana.java`, `luis.java`, `marta.java`, `pepe.java` y `sara.java`), el fichero `entrada.txt` con los datos y `esperada.txt` con la salida correcta.

??? note "Te damos: entrada.txt, esperada.txt y las cinco entregas"
    `entrada.txt`

    ```text
    5
    -3
    12
    7
    -20
    ```

    `esperada.txt`

    ```text
    Suma: 1
    Máximo: 12
    ```

    ```java title="ana.java"
    import java.util.Scanner;

    public class SumaMaximo {
        public static void main(String[] args) {
            Scanner sc = new Scanner(System.in);
            int suma = 0, maximo = Integer.MIN_VALUE;
            while (sc.hasNextLine()) {
                String linea = sc.nextLine().trim();
                if (linea.isEmpty()) continue;
                int n = Integer.parseInt(linea);
                suma += n;
                if (n > maximo) maximo = n;
            }
            System.out.println("Suma: " + suma);
            System.out.println("Máximo: " + maximo);
        }
    }
    ```

    ```java title="luis.java"
    import java.util.Scanner;

    public class SumaMaximo {
        public static void main(String[] args) {
            Scanner sc = new Scanner(System.in);
            int suma = 0, maximo = 0;
            int leidos = 0;
            while (sc.hasNextInt()) {
                int n = sc.nextInt();
                leidos++;
                if (leidos == 5) break;          // "solo hay 5 números"
                suma += n;
                if (n > maximo) maximo = n;
            }
            System.out.println("Suma: " + suma);
            System.out.println("Máximo: " + maximo);
        }
    }
    ```

    ```java title="marta.java"
    import java.io.BufferedReader;
    import java.io.InputStreamReader;

    public class SumaMaximo {
        public static void main(String[] args) throws Exception {
            BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
            int[] numeros = new int[3];
            int i = 0;
            String linea;
            while ((linea = in.readLine()) != null) {
                numeros[i++] = Integer.parseInt(linea.trim());
            }
            int suma = 0, maximo = numeros[0];
            for (int n : numeros) { suma += n; if (n > maximo) maximo = n; }
            System.out.println("Suma: " + suma);
            System.out.println("Máximo: " + maximo);
        }
    }
    ```

    ```java title="pepe.java"
    import java.util.Scanner;

    public class SumaMaximo {
        public static void main(String[] args) {
            Scanner sc = new Scanner(System.in);
            int suma = 0, maximo = Integer.MIN_VALUE;
            String linea = sc.nextLine();
            while (!linea.isEmpty()) {             // nunca lee la siguiente línea
                int n = Integer.parseInt(linea.trim());
                suma += n;
                if (n > maximo) maximo = n;
            }
            System.out.println("Suma: " + suma);
            System.out.println("Máximo: " + maximo);
        }
    }
    ```

    ```java title="sara.java"
    public class SumaMaximo {
        public static void main(String[] args) {
            int suma = 0
            System.out.println("Suma: " + suma);
        }
    }
    ```

Escribe `Juez.java`.

**Requisitos:**

- Ejecuta **todas las entregas de la carpeta a la vez**, cada una en su propio proceso y con `entrada.txt` como entrada estándar. Si se añade o se quita una entrega, el juez no se cambia.
- Ninguna entrega puede tardar más de **5 segundos**. El juez entero tampoco: si todas se cuelgan, el juez termina en unos 5 segundos, no en 25.
- Clasifica cada entrega:
    - **CORRECTO** si termina bien y su salida coincide con `esperada.txt` (sin tener en cuenta espacios al principio o al final ni líneas vacías).
    - **INCORRECTO** si termina bien pero la salida no coincide. Muestra lo que dio.
    - **ERROR** si termina con un código distinto de 0. Muestra el código.
    - **TIEMPO AGOTADO** si no termina a tiempo.
- La salida y los errores de cada entrega se guardan en la carpeta `informes`, en `alumno-salida.txt` y `alumno-errores.txt`.
- Al terminar, **no puede quedar vivo ningún proceso** de las entregas. Compruébalo.
- Al final, un resumen con cuántas hay de cada tipo y el tiempo total.

```text
Lanzadas 5 entregas a la vez
ana      CORRECTO
luis     INCORRECTO (dio Suma: 21 | Máximo: 12)
marta    ERROR (código 1, ver informes/marta-errores.txt)
pepe     TIEMPO AGOTADO (más de 5 s)
sara     ERROR (código 1, ver informes/sara-errores.txt)
Correctos 1 · Incorrectos 1 · Errores 2 · Tiempo agotado 1 · Total 5005 ms
```

**Preguntas:**

1. Mira `informes/marta-errores.txt` y `informes/sara-errores.txt`. Las dos dan código 1, pero el error es de un tipo muy distinto. ¿Cuál es cada uno y en qué momento ocurre?
2. Un compañero lee la salida de cada hijo con `getInputStream().readAllBytes()` antes de llamar a `waitFor`. ¿Qué le pasa con la entrega de pepe? ¿Por qué?
3. ¿Qué diferencia hay entre `destroy()` y `destroyForcibly()`? ¿Cuál has usado y por qué?
4. Los procesos de las entregas, ¿se ejecutan de forma concurrente, paralela o las dos cosas? Depende de algo: ¿de qué?

### M2 · La cadena de procesos

Tres programas pequeños se encadenan como en una tubería de la terminal (`|`): la salida de uno es la entrada del siguiente.

- **Generador** (te lo damos): `java Generador.java N SEMILLA` escribe N productos, uno por línea, con el formato `nombre;precio` (precio en euros, entero).
- **Filtro**: `java Filtro.java MINIMO` lee productos y escribe solo los que cuestan `MINIMO` o más, con el **IVA** aplicado (`precio * (100 + IVA) / 100`, en enteros). El IVA lo lee de la **variable de entorno** `IVA`; si no existe, usa 21. Si `MINIMO` no es un número, escribe un aviso por la salida de **errores** y termina con código **2**.
- **Sumador**: `java Sumador.java` lee productos y escribe `Productos: n · Total: t €`.

??? note "Te damos: Generador.java"
    ```java title="Generador.java"
    import java.util.Random;

    // java Generador.java N SEMILLA -> N líneas "producto;precio" (precio en euros, de 1 a 100)
    public class Generador {
        public static void main(String[] args) {
            int n = Integer.parseInt(args[0]);
            Random azar = new Random(Long.parseLong(args[1]));
            String[] nombres = {"teclado", "raton", "monitor", "cable", "webcam", "altavoz"};
            for (int i = 1; i <= n; i++) {
                System.out.println(nombres[azar.nextInt(nombres.length)] + i + ";" + (1 + azar.nextInt(100)));
            }
        }
    }
    ```

Escribe `Filtro.java`, `Sumador.java` y `Cadena.java`, el padre que hace lo siguiente:

1. Encadena `Generador 20 7 | Filtro 50 | Sumador` con **IVA del 10 %** solo para el filtro, y muestra el resultado.
2. La misma cadena **sin** la variable `IVA`, aunque exista en el sistema.
3. La misma cadena con el mínimo `abc`. El padre detecta **qué proceso** de la cadena ha fallado y con qué código, y en ese caso no muestra el resultado.
4. Sin generador: el **padre le envía al filtro** estos productos, con IVA del 4 % y mínimo 60, y muestra lo que devuelve el filtro y su código de salida: `silla;80`, `mesa;150`, `lampara;20`, `estanteria;60`.

Los avisos de error de los hijos tienen que verse en la consola del padre.

```text
== 1. Cadena completa: Generador | Filtro | Sumador (IVA 10 %)
Productos: 9 · Total: 684 €
== 2. Mismo filtro, IVA por defecto
Productos: 9 · Total: 750 €
== 3. Mínimo no válido
Filtro: el mínimo debe ser un número entero
Falló Filtro con código 2
No se muestra el resultado: la cadena no ha terminado bien
== 4. El padre le da los datos al filtro
  silla;83
  mesa;156
  estanteria;62
Filtro terminó con código 0
```

**Preguntas:**

1. En el caso 4, si el padre no cierra el flujo de escritura hacia el filtro, el programa se queda parado. ¿Quién espera a quién?
2. ¿Por qué la variable `IVA` que pones al filtro no la ven el generador ni el sumador? ¿La ve el padre?
3. En el caso 3, ¿qué códigos de salida dan el generador y el sumador? ¿Por qué?
4. ¿Qué es una tubería (*pipe*) y quién la crea en este ejercicio?

### M3 · El supervisor

Un servicio tiene que estar siempre en marcha. Si falla o se cuelga, un **supervisor** lo vuelve a arrancar. Te damos el servicio: el intento 1 falla con una excepción, el intento 2 se queda colgado y el intento 3 termina bien.

??? note "Te damos: Servicio.java"
    ```java title="Servicio.java"
    // TE LO DAMOS. java Servicio.java INTENTO
    // Intento 1: falla con una excepción. Intento 2: se queda colgado. Intento 3 o más: termina bien.
    public class Servicio {
        public static void main(String[] args) throws Exception {
            int intento = Integer.parseInt(args[0]);
            System.out.println("Servicio arrancado (intento " + intento + ")");
            for (int i = 1; i <= 3; i++) {
                System.out.println("  trabajando... " + i);
                Thread.sleep(200);
            }
            if (intento == 1) throw new IllegalStateException("no se pudo abrir la base de datos");
            if (intento == 2) {
                System.out.println("  esperando una respuesta que no llega...");
                while (true) Thread.sleep(1000);
            }
            System.out.println("Servicio terminado sin errores");
        }
    }
    ```

Escribe `Supervisor.java`.

**Requisitos:**

- Muestra su propio PID al empezar.
- Lanza el servicio pasándole el número de intento. De cada intento muestra el **PID** del hijo y el **ejecutable** con el que se ha lanzado, obtenidos del propio proceso.
- La salida **y los errores** del servicio van **juntos** a `servicio.log`. El log se borra al arrancar el supervisor, pero **no** entre intentos: al final tiene lo de todos.
- Si un intento dura más de **2 segundos**, se considera colgado: primero se le pide que termine; si sigue vivo al cabo de 1 segundo, se le mata.
- Si el servicio falla o se cuelga, se espera 1 segundo y se vuelve a lanzar, como mucho **5 intentos**. Si termina bien, se acaba.
- Al final, una tabla con cada intento: número, PID, duración y resultado.

```text
Supervisor con PID 893
Intento 1: PID 914 · /usr/lib/jvm/java-21-openjdk-amd64/bin/java
  -> falló con código 1 en 1070 ms
Intento 2: PID 934 · /usr/lib/jvm/java-21-openjdk-amd64/bin/java
  -> colgado: se ha parado (código 143) en 2012 ms
Intento 3: PID 954 · /usr/lib/jvm/java-21-openjdk-amd64/bin/java
  -> terminó bien en 1238 ms
Servicio terminado correctamente
Intento  PID      ms     Resultado
1        914      1070   falló con código 1
2        934      2012   colgado: se ha parado (código 143)
3        954      1238   terminó bien
```

**Preguntas:**

1. ¿Por qué el PID del servicio es distinto en cada intento?
2. El código del intento colgado depende del sistema (en Linux y macOS suele ser 143 o 137; en Windows, 1). ¿Por qué no da 0 ni el código de una excepción?
3. ¿En qué estados del ciclo de vida de un proceso pasa el servicio en el intento 2, desde que se lanza hasta que se le para?
4. Si el log se abriera sin añadir al final, ¿qué contendría al terminar?

### M4 · Primos en paralelo

Contar los números primos que hay hasta **20 000 000** cuesta varios segundos. Vamos a repartir el trabajo entre varios procesos y medir cuánto se gana.

**Requisitos:**

- `Primos.java DESDE HASTA` escribe cuántos primos hay en ese rango. Para saber si un número es primo, basta con probar si lo divide algún número hasta su raíz cuadrada.
- `Reparto.java` cuenta los primos hasta 20 000 000 con **1, 2, 4 y 8 procesos** hijo, partiendo el rango en tramos seguidos iguales. Los hijos tienen que trabajar **a la vez**. Para cada caso muestra el total, el tiempo y la **aceleración** respecto a 1 proceso. Muestra también cuántos núcleos tiene el equipo.
- El total tiene que ser siempre **1 270 607**.
- Después, escribe `RepartoEquilibrado.java`: un reparto distinto que haga que, con tantos procesos como núcleos, la aceleración se acerque más al número de procesos. Compáralo con el primero.

Ejemplo en un equipo de 2 núcleos (tus tiempos serán otros):

```text
Núcleos de este equipo: 2
Procesos  Primos   Tiempo (ms)  Aceleración
1         1270607  6615         1,00
2         1270607  4812         1,37
4         1270607  4932         1,34
8         1270607  6354         1,04
```

**Preguntas:**

1. Con 2 procesos en 2 núcleos, ¿por qué no se tarda la mitad con el reparto en tramos seguidos? ¿Qué hijo termina antes?
2. ¿Por qué con 8 procesos no se gana nada en un equipo de 2 núcleos, e incluso se pierde?
3. En tu reparto equilibrado, ¿cuántos procesos dan el mejor tiempo en tu equipo? ¿Por qué?
4. ¿Esto es programación concurrente, paralela o distribuida? ¿Qué cambiaría para que fuera distribuida?
5. Cada hijo es una máquina virtual de Java nueva. ¿Qué parte del tiempo se pierde en eso? ¿Cómo lo medirías?

## Tema 2 · Hilos

### M5 · La carrera

Seis corredores (`Ana`, `Luis`, `Marta`, `Pepe`, `Sara` e `Iván`) hacen una carrera de **100 metros**. Cada uno es un hilo: cada 100 ms avanza entre 1 y 10 metros al azar.

**Requisitos:**

- La carrera termina cuando llegan **3 corredores** a la meta. En ese momento **se para a los demás**, que quedan retirados con los metros que llevaban. Ninguno puede llegar a la meta después del tercero.
- Un **juez** enseña cada 300 ms los metros de cada corredor. El juez no puede impedir que el programa termine.
- Ana tiene la **máxima prioridad**; los demás, la normal.
- El programa muestra el **estado** del hilo de Ana antes de salir, a mitad de carrera y al final.
- Al final, el podio por orden de llegada y los retirados con sus metros.

```text
Estado de Ana antes de salir: NEW
  [juez] Ana=0 Luis=0 Marta=0 Pepe=0 Sara=0 Iván=0
Estado de Ana a mitad de carrera: TIMED_WAITING
  [juez] Ana=11 Luis=16 Marta=16 Pepe=3 Sara=13 Iván=11
...
Iván llega en 1ª posición
Marta llega en 2ª posición
Luis llega en 3ª posición
Ana se retira con 86 m
Pepe se retira con 66 m
Sara se retira con 80 m
Estado de Ana al final: TERMINATED
PODIO
  1. Iván
  2. Marta
  3. Luis
RETIRADOS
  Ana con 86 m
  Pepe con 66 m
  Sara con 80 m
```

**Preguntas:**

1. Ana tiene la prioridad máxima. ¿Gana siempre? ¿Para qué sirve entonces la prioridad?
2. ¿Por qué a mitad de carrera Ana está casi siempre en `TIMED_WAITING` y no en `RUNNABLE`?
3. ¿Qué datos comparten los hilos? ¿Qué podría salir mal si no los protegieras? Pon un ejemplo concreto con dos corredores.
4. ¿Qué pasa si interrumpes a un hilo que en ese momento no está dormido?
5. ¿Qué pasaría si el juez no fuera demonio?

### M6 · Las visitas de una web

Te damos un programa con 8 hilos que simulan 10 000 visitas cada uno a una web. Cuenta las visitas, cuántas personas hay dentro y el máximo que ha habido a la vez. **Da resultados imposibles.**

??? note "Te damos: VisitasRoto.java"
    ```java title="VisitasRoto.java"
    // TE LO DAMOS. 8 hilos simulan 10.000 visitas cada uno a una web. Algo falla.
    public class VisitasRoto {
        static class Estadisticas {
            int visitas = 0;          // visitas totales
            int dentro = 0;           // personas que están ahora mismo en la web
            int maximo = 0;           // máximo de personas a la vez

            void entra() {
                visitas++;
                dentro++;
                if (dentro > maximo) maximo = dentro;
            }

            void sale() {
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
            System.out.println("Visitas: " + e.visitas + " (deben ser 80000)");
            System.out.println("Dentro al terminar: " + e.dentro + " (debe ser 0)");
            System.out.println("Máximo a la vez: " + e.maximo + " (debe estar entre 1 y 8)");
            System.out.println("Tiempo: " + (System.currentTimeMillis() - inicio) + " ms");
        }
    }
    ```

**Requisitos:**

1. Ejecútalo varias veces y anota los resultados.
2. Explica **cada** resultado imposible: qué línea lo provoca y un **intercalado concreto** de dos hilos (paso a paso, con los valores) que lo produce. Explica también cómo puede salir un máximo **mayor que 8**.
3. Arréglalo con `synchronized`, protegiendo lo mínimo necesario.
4. Arréglalo usando **clases atómicas** para los contadores. ¿Basta con hacer atómicos los tres campos? Si no basta, explica con un intercalado qué falla y arréglalo.
5. Compara los tiempos de las dos versiones arregladas.

Las dos versiones arregladas tienen que dar siempre:

```text
visitas 80000 · dentro 0 · máximo entre 1 y 8
```

**Preguntas:**

1. Si solo `entra()` fuera `synchronized`, pero `sale()` no, ¿qué podría salir mal?
2. ¿Por qué `visitas++` no es una operación atómica?
3. En la versión arreglada, ¿por qué el máximo suele ser bastante menor que 8?

### M7 · El reparto de pedidos

Tres tiendas (`T1`, `T2`, `T3`) crean **20 pedidos cada una**, con un importe de entre 5 y 100 €. Dos repartidores (`Rosa` y `Juan`) los entregan. Entre las tiendas y los repartidores hay una cola de **5 pedidos como mucho**.

**Requisitos:**

- Las tiendas y los repartidores trabajan **a la vez**. Una tienda tarda entre 5 y 15 ms en preparar cada pedido; un repartidor, 20 ms en entregarlo.
- Si la cola está llena, la tienda espera. Si está vacía, el repartidor espera.
- Cuando las tres tiendas han terminado y **se han entregado todos los pedidos**, los repartidores terminan y el programa acaba solo, sin `System.exit` y sin cortar a nadie a mitad de entrega.
- Al final: cuántos pedidos y cuánto dinero ha entregado cada repartidor, el total entregado y el total creado por las tiendas, que **tienen que coincidir**.

```text
Rosa: 30 pedidos, 1497 €
Juan: 30 pedidos, 1706 €
Total repartido: 60 pedidos, 3203 € (creados: 60 pedidos, 3203 €)
```

El reparto entre Rosa y Juan cambia en cada ejecución; los totales, no (si usas las mismas semillas).

**Preguntas:**

1. ¿Cómo sabe cada repartidor que ya no va a haber más pedidos? ¿Por qué no basta con mirar si la cola está vacía?
2. Si tuvieras 3 repartidores, ¿qué cambiaría en tu solución?
3. ¿Qué variables comparten varios hilos y cómo las has protegido? ¿Hay alguna que solo use un hilo?
4. ¿Qué pasaría si la cola no tuviera límite?

### M8 · El aparcamiento

Un aparcamiento tiene **3 plazas** y llegan **10 coches** a la vez. Cada plaza se representa con un `ReentrantLock`: el coche que tiene el cerrojo de una plaza está aparcado en ella. Cada coche está aparcado entre 300 y 600 ms.

**Versión 1 · Dar vueltas.** Si el coche encuentra una plaza libre, aparca. Si están todas ocupadas, da una vuelta (150 ms) y vuelve a mirar. Después de **5 intentos** sin sitio, se va.

**Versión 2 · Hacer cola.** Los coches hacen **cola en la puerta, por orden de llegada**. Cada coche espera su turno **como mucho 0,8 s**; si no le llega, se va. El primero de la cola espera hasta que se libere una plaza.

**Requisitos (las dos versiones):**

- **Nunca** puede haber dos coches en la misma plaza. Compruébalo en el código.
- Las plazas se liberan siempre, pase lo que pase.
- Al final: cuántos aparcaron, cuántos se fueron (la suma tiene que ser 10) y cuántos coches usaron cada plaza.

```text
1137-ABC aparca en la plaza 2 (intento 1)
1274-ABC aparca en la plaza 3 (intento 1)
1000-ABC aparca en la plaza 1 (intento 1)
1411-ABC aparca en la plaza 1 (intento 4)
1548-ABC aparca en la plaza 2 (intento 5)
1685-ABC aparca en la plaza 3 (intento 5)
1822-ABC se va sin aparcar después de 5 intentos
...
Aparcaron 6 · Se fueron sin sitio 4 · Total 10
Plaza 1: 2 coches
Plaza 2: 2 coches
Plaza 3: 2 coches
```

**Preguntas:**

1. En la versión 1, ¿puede un coche que llegó de los primeros irse sin aparcar mientras otros que llegaron después sí aparcan? ¿Cómo se llama ese problema?
2. ¿Qué diferencia hay entre `lock()`, `tryLock()` y `tryLock(tiempo, unidad)`? ¿Cuál usas en cada sitio y por qué?
3. ¿Qué hace un `ReentrantLock` creado con `new ReentrantLock(true)`? ¿Lo necesitas en algún sitio?
4. ¿Por qué el `unlock()` va en un `finally`?

### M9 · Los almacenes

Te damos un programa en el que 4 camiones mueven cajas entre 3 almacenes (Cádiz, Jerez y Sevilla, con 500 cajas cada uno). **A veces se queda parado para siempre.**

??? note "Te damos: AlmacenesRoto.java"
    ```java title="AlmacenesRoto.java"
    import java.util.Random;

    // TE LO DAMOS. 4 camiones mueven cajas entre 3 almacenes. A veces el programa se queda parado para siempre.
    public class AlmacenesRoto {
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

**Requisitos:**

1. Añade un **vigía**: un hilo que cada segundo muestre el estado de cada camión y, si detecta durante 2 revisiones seguidas que **todos los camiones vivos están bloqueados**, avise de que hay un interbloqueo y termine el programa. Si no hay interbloqueo, el vigía no puede impedir que el programa acabe.
2. Explica **por qué** se bloquea, con un ejemplo concreto de dos camiones, y qué **cuatro condiciones** se cumplen.
3. Arréglalo de **dos formas distintas**, cada una rompiendo una condición diferente:
    - Una, sin cambiar `synchronized` por otra cosa.
    - Otra, con `ReentrantLock`.
4. En las dos versiones arregladas, el total tiene que ser siempre **1500** cajas y el programa tiene que terminar siempre. Muestra el tiempo de cada una.

```text
[vigía] Camión-1=BLOCKED Camión-2=BLOCKED Camión-3=BLOCKED Camión-4=BLOCKED
[vigía] Camión-1=BLOCKED Camión-2=BLOCKED Camión-3=BLOCKED Camión-4=BLOCKED
INTERBLOQUEO: 4 camiones esperan cerrojos que tienen otros. Fin del programa.
```

```text
Terminado en 84 ms
Cádiz: 771 cajas
Jerez: 532 cajas
Sevilla: 197 cajas
Total: 1500 (debe ser 1500)
```

**Preguntas:**

1. ¿Qué condición rompe cada uno de tus arreglos?
2. En el arreglo con `ReentrantLock`, ¿puede haber algún problema aunque no haya interbloqueo? ¿Cuál?
3. ¿Por qué el vigía mira solo los camiones vivos?

### M10 · La cocina del restaurante

El ejercicio final junta todo el Tema 2.

En la cocina de un restaurante, **2 camareros** toman comandas (una cada 50–150 ms) y las dejan en una cola de **4 comandas** como mucho. **3 cocineros** (`Lola`, `Manuel` y `Rocío`) las preparan. Cada plato necesita **el horno y la plancha a la vez** durante 50 ms. La mitad de los platos se empiezan en el horno y la otra mitad en la plancha.

Un **jefe de cocina** enseña cada 500 ms cuántas comandas hay en la cola, cuántas se han tomado y cuántas se han servido.

A los **3 segundos** se cierra la cocina:

- Los camareros **dejan de tomar comandas en ese mismo momento**, aunque estén esperando a que haya sitio en la cola.
- Las comandas que ya están en la cola **se cocinan todas**.
- Después, los cocineros terminan y el programa acaba solo.

**Requisitos:**

- No puede haber interbloqueo entre el horno y la plancha.
- No se puede perder ninguna comanda: las tomadas tienen que ser **igual** que las servidas. Una comanda solo cuenta como tomada si ha entrado en la cola.
- El jefe no puede impedir que el programa termine.
- Al final: los platos de cada cocinero, las comandas tomadas y los platos servidos.

```text
  [jefe] en cola: 0 · tomadas: 10 · servidas: 9
  [jefe] en cola: 0 · tomadas: 20 · servidas: 19
  ...
*** Se cierra la cocina: no se toman más comandas
  [jefe] en cola: 1 · tomadas: 59 · servidas: 58
Lola ha cocinado 20 platos
Manuel ha cocinado 20 platos
Rocío ha cocinado 19 platos
Comandas tomadas: 59 · Platos servidos: 59 · ¡No se ha perdido ninguna!
```

**Preguntas:**

1. Haz una tabla con todos los hilos del programa: qué hace cada uno, si es demonio y cómo termina.
2. ¿Cómo has hecho que los camareros paren aunque estén esperando en la cola llena?
3. ¿Qué recursos y datos comparten los hilos y con qué herramienta has protegido cada uno?
4. Con 3 cocineros y un único horno y una única plancha, ¿cuántos platos se pueden cocinar a la vez? ¿Sirve de algo tener 3 cocineros?

<!-- si-visible: repaso/ejercicios-mejora-soluciones.md -->
!!! success "Soluciones"
    Las soluciones están en [Ejercicios de repaso y mejora: soluciones](ejercicios-mejora-soluciones.md).
<!-- fin -->
