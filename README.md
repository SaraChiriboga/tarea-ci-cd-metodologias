# 📋 To-Do List API REST & Pipeline CI/CD en AWS EC2

---

## 🎯 Objetivo del Proyecto

Diseñar, implementar, probar y automatizar el ciclo de vida completo de un servicio backend profesional aplicando buenas prácticas de ingeniería de software: arquitectura en capas, control de versiones basado en **GitFlow**, pruebas automatizadas con umbral mínimo de cobertura, análisis estático de código y despliegue continuo en la nube con verificación automática de disponibilidad.

---

## 🛠️ Stack Tecnológico

| Categoría | Tecnología | Versión / Detalle |
| :--- | :--- | :--- |
| **Lenguaje** | Java (JDK) | 17 |
| **Framework** | Spring Boot | 4.0.10 (Web MVC, Data JPA, Validation, Actuator) |
| **Build Tool** | Gradle (Wrapper) | 9.9.2 |
| **Base de Datos** | H2 Database | En memoria (`dev`/tests) y persistente en disco (`prod`) |
| **Documentación API** | SpringDoc OpenAPI / Swagger UI | 3.0.0 + Colección Postman (`postman-todolist.json`) |
| **Utilidades** | Lombok | Reducción de código repetitivo en entidades |
| **Pruebas Automatizadas** | JUnit 5, Mockito, MockMvc, `@DataJpaTest` | 25 pruebas unitarias y de integración |
| **Calidad de Código** | JaCoCo & Checkstyle | JaCoCo `0.8.13` (mín. 70 % líneas) / Checkstyle `10.21.4` |
| **Control de Versiones & Sync** | Git, GitHub & GitHub Actions | GitFlow + espejo automático hacia GitLab |
| **CI/CD & Cloud** | GitLab CI/CD & AWS EC2 (Ubuntu) | Pipeline de 6 etapas + servicio `systemd` |

---

## 📂 Estructura del Proyecto

```text
tarea-ci-cd/
├── .github/workflows/
│   └── sync-to-gitlab.yml              # Sincronización automática GitHub -> GitLab
├── .gitlab-ci.yml                      # Definición del pipeline CI/CD (6 etapas)
├── config/checkstyle/
│   └── checkstyle.xml                  # Reglas de estilo y calidad estática
├── postman-todolist.json               # Colección de pruebas manuales para Postman
├── build.gradle                        # Dependencias, JaCoCo, Checkstyle y bootJar
└── src/
    ├── main/
    │   ├── java/com/udla/todolist/
    │   │   ├── ToDoListApiApplication.java
    │   │   ├── controller/
    │   │   │   └── TaskController.java
    │   │   ├── dto/
    │   │   │   ├── TaskRequest.java
    │   │   │   └── TaskResponse.java
    │   │   ├── exception/
    │   │   │   ├── ErrorResponse.java
    │   │   │   ├── GlobalExceptionHandler.java
    │   │   │   └── TaskNotFoundException.java
    │   │   ├── model/
    │   │   │   └── Task.java
    │   │   ├── repository/
    │   │   │   └── TaskRepository.java
    │   │   └── service/
    │   │       ├── TaskService.java
    │   │       └── impl/TaskServiceImpl.java
    │   └── resources/
    │       ├── application.properties
    │       ├── application-dev.properties
    │       └── application-prod.properties
    └── test/java/com/udla/todolist/
        ├── ToDoListApiApplicationTests.java
        ├── controller/TaskControllerTest.java
        ├── repository/TaskRepositoryTest.java
        └── service/TaskServiceImplTest.java
```

---

## 📈 Desarrollo del Proyecto por Fases

### Fase 1: Configuración Inicial, Arquitectura Base y Estrategia GitFlow

En esta primera fase se establecieron los cimientos técnicos del proyecto y el gobierno del repositorio:

* **Arquitectura en capas:** Se estructuró la aplicación bajo el paquete raíz `com.udla.todolist`, separando responsabilidades en `model`, `repository`, `service`, `dto`, `controller` y `exception`.
* **Gestión de perfiles de entorno:**
  * `application.properties`: Define el nombre de la aplicación (`to-do-list-api`), activa el perfil `dev` por defecto y expone los endpoints de observabilidad de **Spring Boot Actuator** (`/actuator/health` y `/actuator/info`).
  * `application-dev.properties`: Configura H2 en memoria (`jdbc:h2:mem:todolistdb`) y habilita la consola web en `/h2-console` para desarrollo local.
  * `application-prod.properties`: Configura H2 persistente en archivo (`/home/ubuntu/to-do-list-api/data/todolistdb`), desactiva los logs SQL y deshabilita la consola web de H2 por seguridad en producción.
* **Flujo de trabajo en Git (GitFlow):**
  * `main`: Rama protegida de producción. Solo recibe código estable desde `develop` y dispara el despliegue automático hacia AWS EC2.
  * `develop`: Rama de integración continua donde convergen las funcionalidades mediante Pull Requests revisados.
  * `feature/*`: Ramas aisladas para cada incremento funcional (`feature/capa-datos`, `feature/api-rest`, `feature/pruebas-calidad`), siguiendo **Conventional Commits** (`chore:`, `feat:`, `test:`, `fix:`, `ci:`, `refactor:`).
* **Puente de automatización GitHub ➔ GitLab:** Se implementó el workflow `.github/workflows/sync-to-gitlab.yml` en GitHub Actions para replicar automáticamente cada `push` de cualquier rama hacia GitLab, permitiendo trabajar con Pull Requests en GitHub mientras GitLab ejecuta los pipelines de CI/CD.

---

### Fase 2: Capa de Persistencia y Lógica de Negocio

En esta fase se modeló el dominio de tareas y se implementó el acceso a datos junto con las reglas de negocio:

* **Entidad `Task` (`model/Task.java`):** Mapeada a la tabla `tasks` con los atributos:
  * `id` (`Long`, clave primaria autogenerada).
  * `title` (`String`, obligatorio, máximo 100 caracteres).
  * `description` (`String`, opcional, máximo 500 caracteres).
  * `completed` (`boolean`, `false` por defecto).
  * `createdAt` (`LocalDateTime`, inmutable y asignado automáticamente mediante `@PrePersist`).
* **Repositorio `TaskRepository`:** Extiende `JpaRepository<Task, Long>` para proveer persistencia estándar sobre H2.
* **Capa de Servicio (`TaskService` y `TaskServiceImpl`):** Implementa las operaciones CRUD de forma transaccional (`@Transactional`, con `readOnly = true` para lecturas), garantizando que al crear se ignoren `id`/`createdAt` entrantes y lanzando la excepción de dominio `TaskNotFoundException` cuando se consulta, actualiza o elimina un identificador inexistente.

---

### Fase 3: Exposición de API REST, Validaciones y Documentación

En esta fase se construyó la interfaz HTTP desacoplada de las entidades internas de base de datos:

* **DTOs inmutables (`record`):**
  * `TaskRequest`: Valida la entrada con Jakarta Validation (`@NotBlank` y `@Size(max = 100)` en `title`; `@Size(max = 500)` en `description`) y convierte los datos a la entidad `Task`.
  * `TaskResponse`: Representación de salida expuesta al cliente sin acoplar la entidad JPA.
* **Controlador REST (`TaskController`):** Expone el recurso `/api/tasks` documentado con anotaciones OpenAPI (`@Tag`, `@Operation`, `@ApiResponse`):

| Método | Endpoint | Descripción | Códigos HTTP |
| :---: | :--- | :--- | :---: |
| `POST` | `/api/tasks` | Crea una nueva tarea y devuelve cabecera `Location` | `201`, `400` |
| `GET` | `/api/tasks` | Lista todas las tareas registradas | `200` |
| `GET` | `/api/tasks/{id}` | Obtiene el detalle de una tarea por su ID | `200`, `404` |
| `PUT` | `/api/tasks/{id}` | Actualiza `title`, `description` y `completed` | `200`, `400`, `404` |
| `DELETE` | `/api/tasks/{id}` | Elimina una tarea existente | `204`, `404` |
| `GET` | `/actuator/health` | Endpoint de verificación de salud del servicio | `200` |

* **Manejo Global de Excepciones (`GlobalExceptionHandler` y `ErrorResponse`):** Centraliza mediante `@RestControllerAdvice` la traducción de `TaskNotFoundException` (`404`), errores de validación (`400`), JSON mal formado (`400`), tipos de parámetro inválidos (`400`) y errores inesperados (`500`) hacia un formato JSON uniforme (`timestamp`, `status`, `error`, `message`, `path`, `details`).
* **Documentación interactiva y pruebas manuales:** Se habilitó **Swagger UI** en `/swagger-ui.html` y se incluyó la colección `postman-todolist.json` con escenarios positivos y de error (`400` y `404`).

---

### Fase 4: Pruebas Automatizadas y Aseguramiento de Calidad

En esta fase se incorporó la batería de pruebas automatizadas y controles de calidad estática y de cobertura en `build.gradle`:

* **Suite de 25 pruebas automatizadas (ejecutadas con H2 en memoria):**
  * `TaskServiceImplTest` (**9 pruebas**): Pruebas unitarias con JUnit 5 y Mockito para todos los flujos CRUD y manejo de `TaskNotFoundException`.
  * `TaskControllerTest` (**13 pruebas**): Pruebas de capa web con `MockMvc` validando códigos HTTP, payloads JSON, validaciones de DTO y respuestas de `GlobalExceptionHandler`.
  * `TaskRepositoryTest` (**2 pruebas**): Pruebas de integración de persistencia con `@DataJpaTest` y verificación de `@PrePersist`.
  * `ToDoListApiApplicationTests` (**1 prueba**): Verificación de carga íntegra del contexto de Spring Boot.
* **Cobertura de código con JaCoCo (`0.8.13`):**
  * Genera reportes en formato HTML (`build/reports/jacoco/test/html/index.html`) y XML (`build/reports/jacoco/test/jacocoTestReport.xml`) tras cada ejecución de pruebas.
  * Exige un **mínimo obligatorio del 70 % de cobertura de líneas** mediante `jacocoTestCoverageVerification`.
* **Análisis estático con Checkstyle (`10.21.4`):**
  * Reglas definidas en `config/checkstyle/checkstyle.xml` con política estricta (`ignoreFailures = false`, `maxWarnings = 0`).

---

### Fase 5: Integración Continua (CI) en GitLab

En esta fase se automatizó la validación continua del código mediante `.gitlab-ci.yml` sobre contenedores Docker `gradle:jdk17` con permisos de ejecución garantizados en `before_script` (`chmod +x gradlew`):

1. **`build` (`build_job`):** Compila el código fuente con `./gradlew compileJava`.
2. **`test` (`test_job`):** Ejecuta las 25 pruebas unitarias/integración con `./gradlew test` y publica reportes JUnit (`build/test-results/test/**/TEST-*.xml`) y artefactos HTML.
3. **`quality` (`quality_job`):** Genera y archiva los reportes de cobertura de código con `./gradlew jacocoTestReport`.
4. **`packing` (`packing_job`):** Se ejecuta en `develop` y `main`; empaqueta la aplicación en un JAR ejecutable (`build/libs/to-do-list-api-0.0.1-SNAPSHOT.jar`) mediante `./gradlew bootJar` y lo conserva como artefacto para el despliegue.

---

### Fase 6: Despliegue Continuo (CD) y Verificación en AWS EC2

En la fase final se completó la entrega continua hacia la nube de AWS, restringida exclusivamente a la rama de producción (`main`):

5. **`deploy` (`deploy_job`):**
   * Configura el cliente SSH en el runner utilizando las variables protegidas de GitLab (`AWS_KEY` tipo *File*, `EC2_HOST` y `EC2_USER`).
   * Renombra el artefacto generado a `app.jar` y lo transfiere de forma segura vía `scp` al directorio `/home/ubuntu/to-do-list-api/` de la instancia EC2.
   * Reinicia el servicio administrado por `systemd` en Ubuntu (`sudo systemctl restart todo-list-api`), ejecutando la API con el perfil `prod`.
6. **`verify` (`verify_job`):**
   * Espera el arranque de Spring Boot y consulta automáticamente el health check (`http://<EC2_HOST>:8080/actuator/health`) con reintentos (`curl --retry 6 --retry-delay 5 --retry-connrefused`), fallando el pipeline si el servicio no responde `200 OK`.

#### Diagrama del Flujo CI/CD Completo

```mermaid
flowchart LR
    A["Push / Merge en GitHub"] --> B["GitHub Actions (Sync to GitLab)"]
    B --> C["1. Build (compileJava)"]
    C --> D["2. Test (25 pruebas JUnit)"]
    D --> E["3. Quality (JaCoCo Report)"]
    E --> F["4. Packing (bootJar)"]
    F -->|"Solo rama main"| G["5. Deploy (SCP + systemd en AWS EC2)"]
    G --> H["6. Verify (Actuator /health)"]
```

---

## 🌐 Acceso al Despliegue (Producción en AWS EC2)

La API se encuentra desplegada en una instancia Ubuntu de **AWS EC2** en el puerto **`8080`** bajo el servicio `systemd` `todo-list-api` (`/home/ubuntu/to-do-list-api/app.jar`):

| Recurso | Enlace | Uso |
| :--- | :--- | :--- |
| **Swagger UI (OpenAPI 3)** | `http://3.142.254.22:8080/swagger-ui.html` | Interfaz interactiva para probar todos los endpoints CRUD desde el navegador |
| **API REST Base** | `http://3.142.254.22:8080/api/tasks` | Consumo directo de los endpoints `GET`, `POST`, `PUT` y `DELETE` |
| **Health Check (Actuator)** | `http://3.142.254.22:8080/actuator/health` | Verificación de estado del servicio (`{"status":"UP"}`) |
| **Pipelines CI/CD (GitLab)** | https://gitlab.com/SaraChiriboga/tarea-ci-cd-metodologias/-/pipelines | Historial de ejecuciones de las 6 etapas, reportes JUnit y artefactos JaCoCo/JAR |

* **Pruebas en Postman:** Importar el archivo `postman-todolist.json` incluido en la raíz del repositorio y actualizar la variable `baseUrl` a `http://3.142.254.22:8080`.

---

## 🚀 Cómo Ejecutar y Probar Localmente

### 1. Clonar el repositorio
```bash
git clone https://github.com/SaraChiriboga/tarea-ci-cd-metodologias.git
cd tarea-ci-cd-metodologias
```

### 2. Comandos principales de Gradle

| Comando | Descripción |
| :--- | :--- |
| `./gradlew compileJava` | Compila el proyecto |
| `./gradlew test` | Ejecuta las 25 pruebas automatizadas y genera el reporte JaCoCo |
| `./gradlew check` | Ejecuta pruebas + Checkstyle + verificación de cobertura mínima (70 %) |
| `./gradlew jacocoTestReport` | Regenera los reportes HTML y XML de cobertura |
| `./gradlew bootJar` | Genera el JAR ejecutable en `build/libs/to-do-list-api-0.0.1-SNAPSHOT.jar` |
| `./gradlew bootRun` | Levanta la aplicación en local con el perfil `dev` |

### 3. Endpoints locales disponibles tras `bootRun`
* **API Base:** `http://localhost:8080/api/tasks`
* **Swagger UI:** `http://localhost:8080/swagger-ui.html`
* **Health Check (Actuator):** `http://localhost:8080/actuator/health`
* **Consola H2:** `http://localhost:8080/h2-console` *(JDBC URL: `jdbc:h2:mem:todolistdb`, User: `sa`, Password: vacía)*

---

## 🔐 Variables Requeridas para el Pipeline CI/CD

Para que la sincronización y el despliegue funcionen de extremo a extremo, se requieren los siguientes secretos configurados:

| Plataforma | Variable | Tipo | Propósito |
| :--- | :--- | :--- | :--- |
| **GitHub Actions** | `GITLAB_TOKEN` | Secret | Token de acceso para sincronizar ramas hacia GitLab |
| **GitLab CI/CD** | `AWS_KEY` | File | Clave privada SSH (`.pem`) de la instancia EC2 |
| **GitLab CI/CD** | `EC2_HOST` | Variable | Dirección IP pública o DNS de la instancia EC2 |
| **GitLab CI/CD** | `EC2_USER` | Variable | Usuario SSH del servidor Ubuntu (ej. `ubuntu`) |

---

## 💡 Conclusiones y Reflexiones

### Conclusiones
* **Arquitectura limpia y mantenible:** Separar el proyecto en capas bien definidas (`controller`, `dto`, `service`, `repository`, `model`, `exception`) junto con DTOs inmutables (`record`) y un manejador global de errores permitió obtener una API REST consistente, fácil de probar y auto-documentada con OpenAPI/Swagger.
* **Calidad verificable y automatizada:** Integrar 25 pruebas automatizadas con H2 en memoria, verificación de cobertura mínima del 70 % con JaCoCo y análisis estático con Checkstyle asegura que cada cambio cumpla estándares técnicos antes de llegar a integración o producción.
* **Entrega continua de extremo a extremo:** El pipeline de 6 etapas en GitLab CI/CD (`build`, `test`, `quality`, `packing`, `deploy` y `verify`), acoplado a la sincronización automática desde GitHub, demuestra cómo eliminar pasos manuales repetitivos y garantizar que solo versiones compiladas, probadas y empaquetadas se desplieguen en AWS EC2 con verificación automática mediante `/actuator/health`.

### Reflexiones y Lecciones Aprendidas
* **Importancia de la disciplina en GitFlow:** Mantener ramas aisladas (`feature/*`), integrar mediante Pull Requests hacia `develop` y reservar `main` exclusivamente para despliegues estables reduce conflictos, facilita las revisiones de código y protege el entorno de producción.
* **Contenedores efímeros e independencia de etapas:** En CI/CD cada job corre en un entorno limpio; por ello, garantizar configuraciones globales como permisos de ejecución (`chmod +x gradlew`), artefactos explícitos y validación previa de la sintaxis YAML resulta esencial para evitar fallos entre etapas.
* **Infraestructura y seguridad como parte del código:** Un despliegue exitoso no depende únicamente de que la aplicación compile; requiere gestión adecuada de secretos (clave SSH tipo *File* y variables protegidas), configuración precisa de *Security Groups* en AWS EC2 (puertos `22` y `8080`), persistencia segura en producción (deshabilitando la consola H2) y tolerancia en la verificación post-despliegue mediante reintentos mientras inicia el servicio.
