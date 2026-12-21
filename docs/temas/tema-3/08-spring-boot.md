# 8. Servicios REST con Spring Boot

## 8.1 ¿Qué es Spring Boot?

En el apartado 7 hicimos una API **a mano**: separar la ruta, mirar el método, escribir el JSON… Funciona, pero en un proyecto real es mucho trabajo y fácil de equivocarse.

**Spring Boot** es el *framework* de Java más usado para crear servicios web. Hace todo eso por ti:

| Característica | Qué significa |
|---|---|
| Servidor web incluido | Trae un servidor (Tomcat) dentro: no hay que instalar nada |
| Configuración automática | Detecta lo que usas y lo configura (si añades la dependencia web, monta el servidor HTTP) |
| *Starters* | Dependencias que agrupan todo lo necesario para algo: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`… |
| JSON automático | Convierte objetos Java a JSON y al revés (con la librería **Jackson**) |
| Un solo `.jar` | Genera un ejecutable con todo dentro: `java -jar app.jar` |
| Monitorización | Con **Actuator**, `/actuator/health` dice si el servicio está vivo |

## 8.2 Crear el proyecto

1. Entra en **start.spring.io** y elige: *Project* **Maven**, *Language* **Java**, *Spring Boot* la versión estable que salga marcada por defecto, *Java* **21** (o la que tengas instalada, si es más nueva).
2. *Group* `es.iesrafaelalberti`, *Artifact* `tareas`. El *Package name* queda `es.iesrafaelalberti.tareas`: los paquetes del código de abajo cuelgan de ahí.
3. *Dependencies*: **Spring Web**, **Spring Data JPA**, **H2 Database**, **Validation** y **Spring Boot Actuator**.
4. **Generate**, descomprime el zip y abre la carpeta con VS Code (con el *Extension Pack for Java* y *Spring Boot Extension Pack*) o con IntelliJ.
5. Arranca la clase `...Application` y abre `http://localhost:8080/actuator/health`: debe responder `{"status":"UP"}`.

El `pom.xml` que genera se parece a este (el número de versión de Spring Boot será el que hayas elegido):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.1</version>
    </parent>
    <groupId>es.iesrafaelalberti</groupId>
    <artifactId>tareas-api</artifactId>
    <version>1.0</version>
    <properties>
        <java.version>21</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## 8.3 La arquitectura por capas

Un servicio Spring Boot se organiza en **capas**. Cada una tiene un trabajo y solo habla con la de al lado:

```text
  Cliente (Postman, app, navegador)
        │  HTTP + JSON
        ▼
  Controller   ← recibe la petición, valida, convierte DTO ↔ entidad   (web)
        ▼
  Service      ← reglas de negocio: "no existe", "no se puede…"          (service)
        ▼
  Repository   ← guardar y leer (JPA genera el SQL)                       (repository)
        ▼
  Base de datos (H2 en memoria)
```

| Capa | Paquete | Qué es |
|---|---|---|
| Entidad | `domain` | La clase que se guarda en la base de datos (`@Entity`): una tarea = una fila |
| Repositorio | `repository` | Una interfaz que extiende `JpaRepository`: Spring escribe el código de `findAll`, `findById`, `save`, `delete`… |
| Servicio | `service` | La lógica de negocio. Usa el repositorio |
| DTO | `web` | Lo que entra y sale por la API (*Data Transfer Object*). No se expone la entidad tal cual |
| Controlador | `web` | Los *endpoints* HTTP. Usa el servicio |
| Errores | `web` | Convierte las excepciones en respuestas JSON con su código |

**ORM** (*Object-Relational Mapping*): JPA, con **Hibernate** por debajo, traduce objetos Java a filas de la base de datos y al revés, sin escribir SQL.

## 8.4 El código, capa a capa

=== "Entidad"

    ```java
    package es.iesrafaelalberti.tareas.domain;

    import jakarta.persistence.Column;
    import jakarta.persistence.Entity;
    import jakarta.persistence.GeneratedValue;
    import jakarta.persistence.GenerationType;
    import jakarta.persistence.Id;

    @Entity                                        // cada objeto Tarea es una fila de la tabla tarea
    public class Tarea {
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private Long id;

        @Column(nullable = false)
        private String texto;

        private boolean hecha;

        protected Tarea() { }                      // JPA necesita un constructor vacío

        public Tarea(String texto) {
            this.texto = texto;
        }

        public Long getId() { return id; }
        public String getTexto() { return texto; }
        public void setTexto(String texto) { this.texto = texto; }
        public boolean isHecha() { return hecha; }
        public void setHecha(boolean hecha) { this.hecha = hecha; }
    }
    ```

=== "Repositorio"

    ```java
    package es.iesrafaelalberti.tareas.repository;

    import es.iesrafaelalberti.tareas.domain.Tarea;
    import org.springframework.data.jpa.repository.JpaRepository;

    // Spring genera la implementación: findAll, findById, save, deleteById...
    public interface TareaRepository extends JpaRepository<Tarea, Long> {
    }
    ```

=== "DTO"

    ```java
    package es.iesrafaelalberti.tareas.web;

    import jakarta.validation.constraints.NotBlank;

    // Lo que entra y lo que sale de la API (no exponemos la entidad directamente)
    public class TareaDtos {
        public record TareaRequest(@NotBlank String texto, boolean hecha) { }
        public record TareaResponse(Long id, String texto, boolean hecha) { }
    }
    ```

=== "Servicio"

    ```java
    package es.iesrafaelalberti.tareas.service;

    import es.iesrafaelalberti.tareas.domain.Tarea;
    import es.iesrafaelalberti.tareas.repository.TareaRepository;
    import java.util.List;
    import org.springframework.stereotype.Service;

    @Service                                       // las reglas de negocio
    public class TareaService {
        private final TareaRepository repo;

        public TareaService(TareaRepository repo) {   // Spring nos pasa el repositorio (inyección de dependencias)
            this.repo = repo;
        }

        public List<Tarea> listar() {
            return repo.findAll();
        }

        public Tarea buscar(Long id) {
            return repo.findById(id).orElseThrow(() -> new NoEncontradaException(id));
        }

        public Tarea crear(String texto) {
            return repo.save(new Tarea(texto));
        }

        public Tarea actualizar(Long id, String texto, boolean hecha) {
            Tarea t = buscar(id);
            t.setTexto(texto);
            t.setHecha(hecha);
            return repo.save(t);
        }

        public void borrar(Long id) {
            repo.delete(buscar(id));
        }

        public static class NoEncontradaException extends RuntimeException {
            public NoEncontradaException(Long id) {
                super("No existe la tarea " + id);
            }
        }
    }
    ```

=== "Controlador"

    ```java
    package es.iesrafaelalberti.tareas.web;

    import es.iesrafaelalberti.tareas.domain.Tarea;
    import es.iesrafaelalberti.tareas.service.TareaService;
    import es.iesrafaelalberti.tareas.web.TareaDtos.TareaRequest;
    import es.iesrafaelalberti.tareas.web.TareaDtos.TareaResponse;
    import jakarta.validation.Valid;
    import java.net.URI;
    import java.util.List;
    import org.springframework.http.ResponseEntity;
    import org.springframework.web.bind.annotation.*;

    @RestController                                // devuelve JSON, no páginas HTML
    @RequestMapping("/api/tareas")                 // todas las rutas empiezan por aquí
    public class TareaController {
        private final TareaService service;

        public TareaController(TareaService service) {
            this.service = service;
        }

        @GetMapping                                // GET /api/tareas
        public List<TareaResponse> listar() {
            return service.listar().stream().map(TareaController::aRespuesta).toList();
        }

        @GetMapping("/{id}")                       // GET /api/tareas/3
        public TareaResponse buscar(@PathVariable Long id) {
            return aRespuesta(service.buscar(id));
        }

        @PostMapping                               // POST /api/tareas  con JSON {"texto":"..."}
        public ResponseEntity<TareaResponse> crear(@Valid @RequestBody TareaRequest req) {
            Tarea t = service.crear(req.texto());
            return ResponseEntity.created(URI.create("/api/tareas/" + t.getId())).body(aRespuesta(t));
        }

        @PutMapping("/{id}")                       // PUT /api/tareas/3
        public TareaResponse actualizar(@PathVariable Long id, @Valid @RequestBody TareaRequest req) {
            return aRespuesta(service.actualizar(id, req.texto(), req.hecha()));
        }

        @DeleteMapping("/{id}")                    // DELETE /api/tareas/3
        public ResponseEntity<Void> borrar(@PathVariable Long id) {
            service.borrar(id);
            return ResponseEntity.noContent().build();
        }

        // Mapper: de la entidad al DTO que ve el cliente
        static TareaResponse aRespuesta(Tarea t) {
            return new TareaResponse(t.getId(), t.getTexto(), t.isHecha());
        }
    }
    ```

=== "Errores"

    ```java
    package es.iesrafaelalberti.tareas.web;

    import es.iesrafaelalberti.tareas.service.TareaService.NoEncontradaException;
    import java.util.Map;
    import org.springframework.http.HttpStatus;
    import org.springframework.http.ResponseEntity;
    import org.springframework.web.bind.MethodArgumentNotValidException;
    import org.springframework.web.bind.annotation.ExceptionHandler;
    import org.springframework.web.bind.annotation.RestControllerAdvice;

    @RestControllerAdvice                          // convierte las excepciones en respuestas JSON claras
    public class ErroresApi {
        @ExceptionHandler(NoEncontradaException.class)
        public ResponseEntity<Map<String, Object>> noEncontrada(NoEncontradaException e) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).body(Map.of("estado", 404, "error", e.getMessage()));
        }

        @ExceptionHandler(MethodArgumentNotValidException.class)
        public ResponseEntity<Map<String, Object>> invalida(MethodArgumentNotValidException e) {
            return ResponseEntity.badRequest().body(Map.of("estado", 400, "error", "El texto no puede estar vacío"));
        }
    }
    ```

=== "Aplicación y configuración"

    ```java
    package es.iesrafaelalberti.tareas;

    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;

    @SpringBootApplication
    public class TareasApplication {
        public static void main(String[] args) {
            SpringApplication.run(TareasApplication.class, args);
        }
    }
    ```

    `src/main/resources/application.properties`:

    ```properties
    server.port=8080
    spring.datasource.url=jdbc:h2:mem:tareas
    spring.jpa.hibernate.ddl-auto=update
    spring.h2.console.enabled=true
    # Un hilo virtual por petición (Java 21)
    spring.threads.virtual.enabled=true
    management.endpoints.web.exposure.include=health
    ```

Las anotaciones más importantes:

| Anotación | Qué hace |
|---|---|
| `@RestController` | La clase atiende peticiones y lo que devuelven sus métodos se convierte en JSON |
| `@RequestMapping("/api/tareas")` | La ruta base de todos sus métodos |
| `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` | El método HTTP y la ruta de cada *endpoint* |
| `@PathVariable` | Un trozo de la ruta: en `/api/tareas/3`, el `3` |
| `@RequestBody` | El cuerpo JSON de la petición, convertido en objeto |
| `@Valid` + `@NotBlank` | Valida el DTO: si el texto está vacío, la petición se rechaza con un 400 |
| `ResponseEntity` | Para elegir el código de respuesta (201, 204…) y las cabeceras |
| `@RestControllerAdvice` + `@ExceptionHandler` | Convierten las excepciones en respuestas JSON con su código |
| `@Service`, `@Entity`, `@Id` | Marcan el servicio, la entidad y su clave primaria |

!!! info "Spring Boot también usa hilos"
    Cada petición se atiende en un hilo, igual que nuestro servidor del apartado 5. Con `spring.threads.virtual.enabled=true`, cada petición va en un **hilo virtual**. Por eso, si un servicio guarda datos en memoria (en vez de en la base de datos), tiene los mismos problemas de concurrencia del Tema 2.

## 8.5 Probar la API

Con Postman, o desde la terminal con `curl`:

```bash
curl -i http://localhost:8080/api/tareas
curl -i -X POST http://localhost:8080/api/tareas -H "Content-Type: application/json" -d '{"texto":"Repasar UDP"}'
curl -i http://localhost:8080/api/tareas/1
curl -i -X PUT http://localhost:8080/api/tareas/1 -H "Content-Type: application/json" -d '{"texto":"Repasar UDP","hecha":true}'
curl -i -X DELETE http://localhost:8080/api/tareas/1
curl -i -X POST http://localhost:8080/api/tareas -H "Content-Type: application/json" -d '{"texto":""}'
```

O con el `HttpClient` del apartado 7, enviando JSON con `.header("Content-Type", "application/json")`.

| Petición | Respuesta esperada |
|---|---|
| `GET /api/tareas` | `200` y `[]` (al principio está vacía) |
| `POST` con `{"texto":"Repasar UDP"}` | `201`, cabecera `Location: /api/tareas/1` y la tarea creada |
| `GET /api/tareas/1` | `200` y la tarea |
| `GET /api/tareas/99` | `404` y `{"estado":404,"error":"No existe la tarea 99"}` |
| `PUT /api/tareas/1` | `200` y la tarea cambiada |
| `DELETE /api/tareas/1` | `204` |
| `POST` con el texto vacío | `400` |

## Preguntas de repaso

1. ¿Qué te ahorra Spring Boot respecto al servidor del apartado 7?
2. ¿Qué hace cada capa: controlador, servicio y repositorio?
3. ¿Por qué no se devuelve la entidad directamente, sino un DTO?
4. ¿Qué hace `@PathVariable`? ¿Y `@RequestBody`?
5. ¿Cómo consigue el controlador devolver un 201 en vez de un 200?
6. ¿Qué es un ORM?
