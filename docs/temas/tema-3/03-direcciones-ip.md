# 3. Direcciones IP e interfaces de red en Java

Java tiene en el paquete **`java.net`** las clases para trabajar con la red. Hay de dos tipos:

- **De bajo nivel**, para las capas de red y transporte: direcciones IP, sockets…
- **De alto nivel**, para la capa de aplicación: URL, HTTP…

En este apartado empezamos por lo más básico: **las direcciones IP** y **las tarjetas de red** del equipo.

| Clase | Para qué sirve |
|---|---|
| `InetAddress` | Representa una **dirección IP** (IPv4 o IPv6). Sabe preguntar al DNS. |
| `NetworkInterface` | Representa una **interfaz de red** del equipo: la Wi-Fi, el cable, el *loopback*… |
| `InterfaceAddress` | La configuración IP de una interfaz: su IP, la **máscara** y la dirección de **broadcast**. |

## 3.1 `InetAddress`: direcciones IP

`InetAddress` no tiene constructor: los objetos se piden con métodos `static`.

| Método | Qué devuelve |
|---|---|
| `InetAddress.getLocalHost()` | La dirección de **mi equipo** |
| `InetAddress.getLoopbackAddress()` | La dirección de *loopback*: `127.0.0.1`, el nombre `localhost` |
| `InetAddress.getByName("github.com")` | La IP de un nombre: **pregunta al DNS** |
| `InetAddress.getAllByName("github.com")` | **Todas** las IP de un nombre (un dominio grande puede tener varias) |
| `ip.getHostAddress()` | La IP en texto: `"140.82.114.3"` |
| `ip.getHostName()` | El nombre: `"github.com"` |

### Mi equipo

```java
import java.net.InetAddress;
import java.net.UnknownHostException;

public class MiEquipo {
    public static void main(String[] args) throws UnknownHostException {
        InetAddress yo = InetAddress.getLocalHost();          // mi equipo
        System.out.println("Nombre del equipo: " + yo.getHostName());
        System.out.println("Mi IP:             " + yo.getHostAddress());

        InetAddress local = InetAddress.getLoopbackAddress(); // "yo mismo" en la red
        System.out.println("Loopback:          " + local.getHostName() + " -> " + local.getHostAddress());
    }
}
```

```text
Nombre del equipo: PC-AULA-12
Mi IP:             192.168.1.37
Loopback:          localhost -> 127.0.0.1
```

La salida cambia en cada ordenador.

!!! info "¿Qué es el *loopback*?"
    `127.0.0.1` (o `localhost`) es una dirección especial que siempre significa **«este mismo equipo»**. Los datos que se envían ahí no salen a la red: vuelven al propio ordenador. Es lo que usaremos para probar un servidor y un cliente en el mismo PC.

### Preguntar al DNS

`getByName()` hace lo mismo que el navegador cuando escribes una dirección: le pregunta al **DNS** qué IP tiene ese nombre. Si el nombre no existe, lanza `UnknownHostException`.

```java
import java.net.InetAddress;
import java.net.UnknownHostException;

public class Resolver {
    public static void main(String[] args) {
        String[] nombres = {"github.com", "localhost", "esto.no.existe"};
        for (String nombre : nombres) {
            try {
                InetAddress ip = InetAddress.getByName(nombre);   // pregunta al DNS
                System.out.println(nombre + " -> " + ip.getHostAddress());
            } catch (UnknownHostException e) {
                System.out.println(nombre + " -> no se encuentra (el DNS no lo conoce)");
            }
        }
    }
}
```

```text
github.com -> 140.82.114.3
localhost -> 127.0.0.1
esto.no.existe -> no se encuentra (el DNS no lo conoce)
```

La IP de `github.com` puede variar según desde dónde se pregunte.

### Un nombre, varias IP

Los servicios grandes tienen muchos servidores, así que un mismo nombre puede tener varias direcciones. `getAllByName()` las devuelve todas, y con `instanceof` sabemos si cada una es IPv4 o IPv6:

```java
import java.net.Inet4Address;
import java.net.InetAddress;
import java.net.UnknownHostException;

public class TodasLasIP {
    public static void main(String[] args) {
        try {
            InetAddress[] ips = InetAddress.getAllByName("github.com");   // un nombre puede tener varias IP
            for (InetAddress ip : ips) {
                String tipo = (ip instanceof Inet4Address) ? "IPv4" : "IPv6";
                System.out.println(tipo + ": " + ip.getHostAddress());
            }
        } catch (UnknownHostException e) {
            System.out.println("No se ha podido resolver: ¿hay conexión a internet?");
        }
    }
}
```

```text
IPv4: 140.82.114.3
```

!!! tip "Compáralo con el comando del sistema"
    `nslookup github.com` (en Windows, Linux y macOS) hace la misma consulta al DNS.

## 3.2 `NetworkInterface`: las tarjetas de red

Un ordenador puede tener varias **interfaces de red**: la Wi-Fi, el cable Ethernet, el *loopback*, una VPN, las de las máquinas virtuales… `NetworkInterface` permite recorrerlas todas.

| Método | Qué hace |
|---|---|
| `NetworkInterface.getNetworkInterfaces()` | Todas las interfaces del equipo (una `Enumeration` que se recorre con `hasMoreElements()` y `nextElement()`) |
| `ni.getName()` / `ni.getDisplayName()` | Su nombre corto (`eth0`, `wlan0`) y su nombre descriptivo |
| `ni.isUp()` | Si está activa |
| `ni.isLoopback()` | Si es la de *loopback* |
| `ni.getHardwareAddress()` | Su **dirección MAC**: un array de 6 bytes (o `null` si no tiene) |
| `ni.getInterfaceAddresses()` | Su configuración IP: una lista de `InterfaceAddress` |

Y de cada `InterfaceAddress`:

| Método | Qué devuelve |
|---|---|
| `getAddress()` | La IP (un `InetAddress`) |
| `getNetworkPrefixLength()` | La longitud de la **máscara**: 24 equivale a `255.255.255.0` |
| `getBroadcast()` | La dirección de **broadcast** de su red (solo en IPv4; en IPv6 devuelve `null`) |

```java
import java.net.InterfaceAddress;
import java.net.NetworkInterface;
import java.net.SocketException;
import java.util.Enumeration;

public class Interfaces {
    public static void main(String[] args) throws SocketException {
        Enumeration<NetworkInterface> interfaces = NetworkInterface.getNetworkInterfaces();
        while (interfaces.hasMoreElements()) {
            NetworkInterface ni = interfaces.nextElement();
            if (!ni.isUp()) {
                continue;                                     // solo las que están activas
            }
            System.out.println("Interfaz: " + ni.getName() + " (" + ni.getDisplayName() + ")");
            System.out.println("  MAC: " + mac(ni.getHardwareAddress()));
            for (InterfaceAddress dir : ni.getInterfaceAddresses()) {
                String broadcast = (dir.getBroadcast() == null) ? "(no tiene)" : dir.getBroadcast().getHostAddress();
                System.out.println("  IP: " + dir.getAddress().getHostAddress()
                        + "/" + dir.getNetworkPrefixLength()
                        + "   broadcast: " + broadcast);
            }
        }
    }

    // Convierte los 6 bytes de la MAC en el formato de siempre: 00:1A:2B:3C:4D:5E
    static String mac(byte[] bytes) {
        if (bytes == null) {
            return "(no tiene)";
        }
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < bytes.length; i++) {
            sb.append(String.format("%02X", bytes[i]));
            if (i < bytes.length - 1) {
                sb.append(":");
            }
        }
        return sb.toString();
    }
}
```

```text
Interfaz: eth0 (eth0)
  MAC: 02:FC:00:00:00:01
  IP: 192.0.2.2/24   broadcast: 192.0.2.255
Interfaz: lo (lo)
  MAC: (no tiene)
  IP: 127.0.0.1/8   broadcast: (no tiene)
```

En tu equipo saldrán más interfaces y con otros nombres. En Windows, el nombre descriptivo es el de la tarjeta, por ejemplo `Intel(R) Wi-Fi 6 AX201`. Si tu equipo tiene IPv6, también aparecerán sus direcciones.

!!! tip "Compáralo con el comando del sistema"
    `ipconfig /all` (Windows) o `ip a` (Linux) / `ifconfig` (macOS) muestran la misma información: interfaces, MAC, IP y máscara.

## 3.3 Ejercicios

### E1 · El detective de dominios ★

1. Crea un array con estos dominios: `www.youtube.com`, `www.juntadeandalucia.es`, `github.com` y uno inventado, como `www.estoesinventado123.es`.
2. Para cada uno, muestra su IP o, si no existe, `NO EXISTE`.
3. Al final, muestra cuántos se han encontrado.
4. Comprueba una de las IP con `nslookup`.

```text
www.youtube.com -> 142.250.200.142
www.juntadeandalucia.es -> 217.12.31.94
github.com -> 140.82.114.3
www.estoesinventado123.es -> NO EXISTE
Encontrados: 3 de 4
```

(Las IP de la salida son de ejemplo: las tuyas pueden ser otras.)

??? success "Solución de E1"
    ```java
    import java.net.InetAddress;
    import java.net.UnknownHostException;

    public class Detective {
        public static void main(String[] args) {
            String[] dominios = {"www.youtube.com", "www.juntadeandalucia.es", "github.com", "www.estoesinventado123.es"};
            int encontrados = 0;
            for (String dominio : dominios) {
                try {
                    InetAddress ip = InetAddress.getByName(dominio);
                    System.out.println(dominio + " -> " + ip.getHostAddress());
                    encontrados++;
                } catch (UnknownHostException e) {
                    System.out.println(dominio + " -> NO EXISTE");
                }
            }
            System.out.println("Encontrados: " + encontrados + " de " + dominios.length);
        }
    }
    ```

### E2 · Mi tarjeta de red ★★

Muestra solo la información útil de tu tarjeta de red:

1. Recorre las interfaces y **descarta** las que no estén activas y la de *loopback*.
2. De cada interfaz que quede, muestra **solo sus direcciones IPv4** (pista: `dir.getAddress() instanceof Inet4Address`), con su máscara y su broadcast.
3. Compara el resultado con lo que muestra `ipconfig` o `ip a`. ¿Coinciden la IP y la máscara?

```text
Intel(R) Wi-Fi 6 AX201 160MHz
  IP:        192.168.1.37
  Máscara:   /24
  Broadcast: 192.168.1.255
```

??? success "Solución de E2"
    ```java
    import java.net.Inet4Address;
    import java.net.InterfaceAddress;
    import java.net.NetworkInterface;
    import java.net.SocketException;
    import java.util.Enumeration;

    public class MiTarjeta {
        public static void main(String[] args) throws SocketException {
            Enumeration<NetworkInterface> interfaces = NetworkInterface.getNetworkInterfaces();
            while (interfaces.hasMoreElements()) {
                NetworkInterface ni = interfaces.nextElement();
                if (!ni.isUp() || ni.isLoopback()) {
                    continue;                                   // fuera las apagadas y el loopback
                }
                for (InterfaceAddress dir : ni.getInterfaceAddresses()) {
                    if (dir.getAddress() instanceof Inet4Address) { // solo IPv4
                        System.out.println(ni.getDisplayName());
                        System.out.println("  IP:        " + dir.getAddress().getHostAddress());
                        System.out.println("  Máscara:   /" + dir.getNetworkPrefixLength());
                        System.out.println("  Broadcast: " + dir.getBroadcast().getHostAddress());
                    }
                }
            }
        }
    }
    ```

## Preguntas de repaso

1. ¿Por qué `InetAddress` no se crea con `new`? ¿Cómo se consigue un objeto?
2. ¿Qué hace `getByName()` por dentro? ¿Qué excepción lanza si el nombre no existe?
3. ¿Qué es la dirección `127.0.0.1`? ¿Para qué nos va a servir?
4. ¿Por qué un mismo nombre puede tener varias IP?
5. ¿Qué diferencia hay entre una dirección MAC y una dirección IP?
6. Una interfaz tiene la IP `192.168.1.37/24`. ¿Qué significa el `/24`? ¿Cuál será su broadcast?
