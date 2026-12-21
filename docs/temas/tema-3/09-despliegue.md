# 9. Desplegar el servicio: Git, Docker y Render

Un servicio en `localhost` solo lo ves tú. Para que una app móvil o una web lo usen, hay que **desplegarlo** en un servidor accesible desde internet. Este apartado es de lectura: los pasos que se siguen en un proyecto real.

## 9.1 Subir el proyecto a GitHub

Plataformas como Render despliegan **desde un repositorio de GitHub**. Desde la carpeta del proyecto (donde está el `pom.xml`):

```bash
git --version                          # comprobar que Git está instalado
git init                               # convertir la carpeta en un repositorio
git add .
git commit -m "Primera versión de la API de tareas"
git branch -M main
git remote add origin https://github.com/tu-usuario/tareas-api.git   # el repositorio creado en GitHub
git push -u origin main
```

## 9.2 Docker: «si funciona en mi máquina, funciona en todas»

**Docker** empaqueta la aplicación **con todo lo que necesita** (el JDK, las librerías) en una **imagen**. Una imagen en marcha es un **contenedor**: como una máquina virtual muy ligera.

| Concepto | Analogía |
|---|---|
| Imagen | Una plantilla o receta (como una ISO) |
| Contenedor | La aplicación funcionando a partir de esa imagen |
| `Dockerfile` | Las instrucciones para construir la imagen |

Un `Dockerfile` para la API de tareas, en dos fases (compilar y ejecutar):

```dockerfile
# Fase 1: compilar con Maven y JDK 21
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY . .
RUN mvn -q clean package -DskipTests

# Fase 2: solo lo necesario para ejecutar
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
CMD ["sh", "-c", "java -Dserver.port=${PORT:-8080} -jar app.jar"]
```

| Instrucción | Qué hace |
|---|---|
| `FROM` | La imagen de partida (Maven con JDK 21; después, solo el JRE) |
| `WORKDIR` | La carpeta de trabajo dentro del contenedor |
| `COPY` | Copia ficheros al contenedor |
| `RUN` | Ejecuta un comando al construir la imagen (aquí, compilar) |
| `EXPOSE` | El puerto que usa la aplicación |
| `CMD` | El comando que arranca la aplicación |

Para probarlo en tu equipo, con Docker instalado:

```bash
docker build -t tareas-api .
docker run -p 8080:8080 tareas-api
```

**Kubernetes** va un paso más allá: gestiona muchos contenedores a la vez en varios servidores (arrancarlos, repartir la carga, reiniciarlos si se caen).

## 9.3 Render

**Render** es una plataforma **PaaS** (*Platform as a Service*): despliega aplicaciones web y bases de datos sin que gestiones el servidor.

1. Crea una cuenta (con la cuenta educativa `g.educaand.es`).
2. **New → Web Service** y conecta tu repositorio de GitHub.
3. Elige **Docker** como entorno: Render usará tu `Dockerfile`.
4. Al terminar, te da una dirección pública con HTTPS, por ejemplo `https://tareas-api.onrender.com/api/tareas`.
5. Si quieres una base de datos de verdad en vez de H2, crea una **PostgreSQL** en Render y pon sus datos de conexión en las variables de entorno del servicio.

El `CMD` del `Dockerfile` usa `${PORT:-8080}` porque Render indica en la variable `PORT` el puerto donde tiene que escuchar la aplicación.

## 9.4 Cuando algo no funciona

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `Connection refused` | El servidor no está arrancado o está en otro puerto | Arráncalo; comprueba IP y puerto |
| `Address already in use` / `BindException` | Ya hay algo escuchando en ese puerto (a menudo, tu servidor anterior) | Páralo, o usa otro puerto. `netstat -an` muestra los puertos ocupados |
| El cliente se queda colgado en `readLine()` | El otro lado envió con `print` (sin salto de línea) o sin *autoflush* | `println` y `new PrintWriter(..., true)` |
| El cliente UDP se queda colgado | Se perdió el datagrama y no hay límite | `setSoTimeout(ms)` |
| `UnknownHostException` | El nombre no existe o no hay DNS | Revisa el nombre; prueba `nslookup` |
| `HttpTimeoutException` | El servidor tarda más que el `timeout` | Sube el límite o revisa el servidor |
| `404` en tu API | La ruta o el método no coinciden | Revisa `@RequestMapping`, `@GetMapping`… y el método HTTP |
| `400` en tu API | El JSON no es válido o no pasa la validación | Revisa el cuerpo y la cabecera `Content-Type: application/json` |
| `500` en tu API | Una excepción en el servidor | Mira la consola del servidor: ahí está la traza |
| Funciona en local pero no en Render | Puerto fijo, falta una variable de entorno… | Escucha en `PORT`; revisa los *logs* de Render |

!!! tip "Wireshark"
    **Wireshark** captura el tráfico de red y muestra cada paquete capa a capa. Con él puedes ver el saludo TCP, los datagramas UDP y las peticiones HTTP de tus programas: es la mejor forma de *ver* los modelos OSI y TCP/IP del apartado 1.
