# Arquitectura de TaskFlow

Esta guía presenta la estructura de la API y sigue una petición real para mostrar cómo colaboran sus capas. La aplicación es Spring Boot; su punto de entrada es `TaskflowApiApplication`, en `src/main/java/com/taskflow/TaskflowApiApplication.java`.

## Capas y paquetes

El código de producción está bajo `com.taskflow`, organizado por responsabilidad:

| Paquete | Responsabilidad |
| --- | --- |
| `controller` | Adaptar HTTP al caso de uso y devolver respuestas HTTP con DTOs. Por ejemplo, `TaskController` (`src/main/java/com/taskflow/controller/TaskController.java`) y `ProjectController` (`src/main/java/com/taskflow/controller/ProjectController.java`). |
| `service` | Orquestar los casos de uso y coordinar repositorios y dominio. `TaskService` (`src/main/java/com/taskflow/service/TaskService.java`) opera sobre tareas; `ProjectService` (`src/main/java/com/taskflow/service/ProjectService.java`) sobre proyectos. |
| `repository` | Contratos Spring Data JPA para consultar y persistir entidades. `TaskRepository` (`src/main/java/com/taskflow/repository/TaskRepository.java`) y `ProjectRepository` (`src/main/java/com/taskflow/repository/ProjectRepository.java`) extienden `JpaRepository`; Spring crea sus implementaciones en ejecución. |
| `model` | Entidades y tipos del dominio. `Task` (`src/main/java/com/taskflow/model/Task.java`) y `Project` (`src/main/java/com/taskflow/model/Project.java`) son entidades; `TaskStatus` (`src/main/java/com/taskflow/model/TaskStatus.java`) y `Priority` (`src/main/java/com/taskflow/model/Priority.java`) son enums. |
| `dto` | Contratos de entrada y salida de la API. `TaskRequest` (`src/main/java/com/taskflow/dto/TaskRequest.java`) y `TaskResponse` (`src/main/java/com/taskflow/dto/TaskResponse.java`) son records; los DTOs de autenticación viven en `com.taskflow.dto.auth`. Las entidades no se exponen directamente por HTTP. |
| `mapper` | Conversión manual entre DTOs y entidades. `TaskMapper` (`src/main/java/com/taskflow/mapper/TaskMapper.java`) centraliza el mapeo de tareas. |
| `security` | Validación de JWT y autorización que depende de datos. Incluye `JwtAuthenticationFilter` (`src/main/java/com/taskflow/security/JwtAuthenticationFilter.java`), `JwtService` (`src/main/java/com/taskflow/security/JwtService.java`) y `ProjectSecurity` (`src/main/java/com/taskflow/security/ProjectSecurity.java`). |
| `config` | Configuración de infraestructura de Spring. `SecurityConfig` (`src/main/java/com/taskflow/config/SecurityConfig.java`) define la cadena de seguridad; `DataSeeder` (`src/main/java/com/taskflow/config/DataSeeder.java`) carga datos de ejemplo. |
| `exception` y `advice` | Excepciones del dominio/API y su traducción a respuestas HTTP. `GlobalExceptionHandler` (`src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`) centraliza los errores conocidos, y las excepciones están en `com.taskflow.exception`. |

El flujo general es `controller` → `service` → `repository` → base de datos. Las reglas propias del negocio pertenecen principalmente al modelo; el servicio coordina su aplicación, y el controlador se ocupa del protocolo HTTP y la validación de entrada.

## Recorrido de `POST /projects/{projectId}/tasks`

1. **Autenticación previa:** la petición pasa primero por la cadena definida en `SecurityConfig`. Como la ruta no es pública, necesita `Authorization: Bearer <token>`. `JwtAuthenticationFilter` valida el token mediante `JwtService`, carga el usuario actual desde la base de datos mediante `JpaUserDetailsService` (`src/main/java/com/taskflow/service/JpaUserDetailsService.java`) y establece su autenticación en el contexto de Spring Security. Un token ausente o inválido no llega al controlador.
2. **Controlador y validación de forma:** `TaskController.createTask` (`src/main/java/com/taskflow/controller/TaskController.java`) recibe `projectId` de la ruta y un `TaskRequest` en el cuerpo. `@Valid` aplica las restricciones del DTO —título no vacío y de 3 a 120 caracteres, prioridad obligatoria— antes de continuar.
3. **Comprobación del proyecto:** el controlador consulta `ProjectService.buscarPorId(projectId)`, que delega en `ProjectRepository.findById` (`src/main/java/com/taskflow/repository/ProjectRepository.java`). Esa lectura comprueba en la base de datos que el proyecto exista antes de crear la tarea. Si no existe, se lanza `ProjectNotFoundException` (`src/main/java/com/taskflow/exception/ProjectNotFoundException.java`); `GlobalExceptionHandler` (`src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`) lo convierte en una respuesta 404.
4. **Creación de dominio:** el controlador delega en `TaskService.crear(request, projectId)`. El servicio llama a `TaskMapper.aEntidadNueva`, que invoca `Task.crear`. La fábrica crea la tarea en estado `TODO`, sin ID y con el ID del proyecto recibido por la ruta. También aplica la regla de que la fecha límite no puede estar en el pasado al crear. Las restricciones del DTO fallan con 400; las validaciones de creación de `Task` también se traducen a 400 por el handler global.
5. **Persistencia:** `TaskService` entrega la entidad a `TaskRepository.save` (`src/main/java/com/taskflow/repository/TaskRepository.java`). Spring Data JPA ejecuta el `INSERT` mediante JPA/Hibernate en la tabla `tasks`; `Task` (`src/main/java/com/taskflow/model/Task.java`) mapea `project_id` y mantiene una asociación de navegación de solo lectura al proyecto. La columna usa identidad, por lo que la base de datos asigna el ID al guardar.
6. **Respuesta:** el controlador convierte la entidad a `TaskResponse` mediante `TaskMapper.aResponse` y responde **201 Created**, con `Location: /tasks/{id}` apuntando al recurso de lectura y el DTO en el cuerpo.

`TaskRequest` no permite que el cliente determine el ID, el estado inicial ni el proyecto al crear: el proyecto viene de la ruta y el estado inicial lo establece el dominio. Así, la forma aceptada por HTTP y las reglas de creación quedan en sus respectivas capas.

## Dónde viven las reglas de negocio

`Task` es el centro de las reglas de una tarea: la fábrica `Task.crear` valida la creación y fija `TODO`; el constructor de rehidratación preserva invariantes sin prohibir que una tarea existente tenga una fecha ya vencida; `estaVencida` calcula si una tarea está vencida; y `setStatus` impide pasar a `DONE` sin responsable (`assigneeId`).

`TaskService` coordina esos comportamientos, pero no duplica las reglas del modelo. Por ejemplo, al cambiar el estado, aplica `setStatus` y traduce la excepción de validación a `TaskStateException` (`src/main/java/com/taskflow/exception/TaskStateException.java`), que el handler convierte en 422. Las reglas de forma de una petición se declaran en los DTOs con Bean Validation. Las reglas de autorización que dependen del propietario de un proyecto se evalúan en seguridad, no en la entidad de tarea.

## Seguridad con JWT

`SecurityConfig` configura la aplicación como **stateless**: no conserva sesiones HTTP y exige que cada petición protegida presente su token. Permite, entre otras rutas, `/auth/**`, `/info`, Swagger, la consola H2 y los recursos estáticos de la interfaz; el resto requiere autenticación. Para crear una tarea, la regla de URL exige usuario autenticado; no hay una comprobación de propietario del proyecto en esa ruta. La regla de propietario se aplica al borrar proyectos.

El inicio de sesión pasa por `AuthService` (`src/main/java/com/taskflow/service/AuthService.java`): el `AuthenticationManager` comprueba las credenciales contra el usuario cargado por `JpaUserDetailsService`, y `JwtService` emite un token firmado con fecha de emisión y expiración. Las contraseñas se almacenan con BCrypt. El payload JWT está firmado, no cifrado: sus claims no deben contener datos secretos.

En cada petición con token, `JwtAuthenticationFilter` verifica la firma y la expiración y vuelve a cargar el usuario y sus autoridades desde la base de datos. El rol incluido en el token es informativo; la autorización utiliza las autoridades cargadas. Sin credenciales válidas se responde 401; un usuario autenticado sin permiso recibe 403. Para una regla que depende de datos —el propietario de un proyecto— `ProjectSecurity` se invoca desde `@PreAuthorize` en la operación correspondiente.

## Organización de los tests

Los tests están bajo `src/test/java/com/taskflow`, separados por alcance:

| Directorio | Alcance | Ejemplos |
| --- | --- | --- |
| `unit` | Pruebas JUnit/Mockito sin levantar Spring. Aíslan reglas o servicios y reemplazan sus colaboradores por mocks. | `TaskServiceTest` (`src/test/java/com/taskflow/unit/TaskServiceTest.java`) y `TaskValidationTest` (`src/test/java/com/taskflow/unit/TaskValidationTest.java`). |
| `slice` | Pruebas de una capa. `@WebMvcTest` verifica controladores, conversión, validación y errores HTTP con servicios mockeados; `@DataJpaTest` prueba repositorios y mapeo JPA con H2 en memoria. | `TaskControllerTest` (`src/test/java/com/taskflow/slice/TaskControllerTest.java`) y `TaskRepositoryTest` (`src/test/java/com/taskflow/slice/TaskRepositoryTest.java`). |
| `integration` | Pruebas con el contexto completo, el perfil `test` y MockMvc; permiten verificar componentes reales juntos, incluida la seguridad y el flujo de JWT. | `SecurityRulesTest` (`src/test/java/com/taskflow/integration/SecurityRulesTest.java`) y `FlujoCompletoE2ETest` (`src/test/java/com/taskflow/integration/FlujoCompletoE2ETest.java`). |

La suite normal se ejecuta con `mvn -q test`. `TaskRepositoryPostgresIT` (`src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java`) es una prueba adicional contra PostgreSQL con Testcontainers: su patrón `*IT` queda fuera de la ejecución normal de Surefire y requiere habilitar explícitamente el perfil de pruebas Docker y tener Docker disponible.
