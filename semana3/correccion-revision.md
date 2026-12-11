# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `5d3f7f58-3a42-49dd-a2a4-1638df77d13b`  
> - **Started:** 11/12/2026, 11:59:33 a.m.  
> - **Duration:** 1m 24s  
> - **Exported:** 11/12/2026, 12:00:57 p.m.  

---

<sub>2s</sub>

### User

Lee semana3/revision.md y aplica solo los hallazgos \<números> de su tabla. Puedes cambiar los tests que agregaste en esta rama (git diff main); no modifiques los tests que ya estaban en main. Al terminar corre mvn -q test.

---

<sub>7s</sub>

### Copilot

Voy a revisar la tabla de `semana3\revision.md` y el diff frente a `main` para identificar qué hallazgos están indicados y qué tests de esta rama pueden tocarse.

---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\semana3\\revision.md.**

`C:\Users\kalrm\taskflow-copilot-katzlario\semana3\revision.md`

```
File too large to read at once (66.1 KB). Consider using the rg tool to search within the file, or view with view_range to read specific sections.

[cost: 1% used · $0.30 left]
```


---

<sub>8s</sub>

### `powershell`

**Revisa cambios locales y diff frente a main**

<details>
<summary>Arguments</summary>

```json
{
  "command": "git status --short; git diff --stat main; git diff --name-only main",
  "description": "Revisa cambios locales y diff frente a main"
}
```

</details>

<details>
<summary>21 lines</summary>

```
 semana3/creditos.txt                               |    2 +
 semana3/proyecto-final.diff                        |  184 ++
 semana3/revision.md                                | 1565 ++++++++++++++
 semana3/sesion-implementacion.md                   | 2241 ++++++++++++++++++++
 specs/search.md                                    |   86 +
 .../com/taskflow/controller/TaskController.java    |   10 +
 .../java/com/taskflow/service/TaskService.java     |   10 +
 .../slice/BusquedaTareasControllerTest.java        |   68 +
 .../taskflow/unit/BusquedaTareasServiceTest.java   |   62 +
 9 files changed, 4228 insertions(+)
semana3/creditos.txt
semana3/proyecto-final.diff
semana3/revision.md
semana3/sesion-implementacion.md
specs/search.md
src/main/java/com/taskflow/controller/TaskController.java
src/main/java/com/taskflow/service/TaskService.java
src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
<shellId: 0 completed with exit code 0>

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `rg`

**(?i)(hallazgo|tabla|número|\\|\\s\*(id|#|n\[úu\]m))**

`"(?i)(hallazgo|tabla|número|\|\s*(id|#|n[úu]m))" (semana3\revision.md)`

<details>
<summary>5 matches</summary>

```
C:\Users\kalrm\taskflow-copilot-katzlario\semana3\revision.md:1114:  32-  *   - el usuario en memoria -> la tabla users (vía JpaUserDetailsService);
C:\Users\kalrm\taskflow-copilot-katzlario\semana3\revision.md:1398: *   - el usuario en memoria -> la tabla users (vía JpaUserDetailsService);
C:\Users\kalrm\taskflow-copilot-katzlario\semana3\revision.md:1555:| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
C:\Users\kalrm\taskflow-copilot-katzlario\semana3\revision.md:1557:| 1 | Sugerencia | `BusquedaTareasControllerTest.java:25-26, 55-62` | Tests que prueban algo | Los tests requeridos están cubiertos. No se prueban algunos resultados de la tabla de la especificación: consulta sin coincidencias (`200 []`), consulta con solo espacios vía HTTP y acceso sin token (`401`). `addFilters = false` excluye la comprobación de seguridad en este slice. | Añadir pruebas para esos resultados si se busca cubrir también todos los ejemplos de la especificación. |

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\main\\java\\com\\taskflow\\controller\\TaskController.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\main\java\com\taskflow\controller\TaskController.java`

<details>
<summary>152 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.TaskRequest;
import com.taskflow.dto.TaskResponse;
import com.taskflow.dto.TaskStatusUpdateRequest;
import com.taskflow.exception.ProjectNotFoundException;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.List;

/**
 * TaskController — la PUERTA HTTP de las tareas: CRUD completo, y la entidad Task NO sale por la
 * puerta: toda firma habla en DTOs (TaskRequest / TaskResponse).
 *
 * Contrato de responsabilidades: el controller traduce HTTP <-> dominio y delega. Además de
 * TaskService, inyecta ProjectService para el cableo Task↔Project (validar que el
 * proyecto exista al crear una tarea bajo su path).
 *
 * La checked TaskValidationException se declara con throws y SUBE al GlobalExceptionHandler (que la
 * mapea a 400). No se atrapa aquí porque tiene un handler global esperándola: una excepción se
 * maneja en la capa que PUEDE hacer algo con ella, y ésa es el advice.
 */
@RestController
@Tag(name = "Tasks", description = "CRUD de tareas: crear bajo un proyecto, leer, reemplazar, cambiar estado y borrar.")
public class TaskController {

    private final TaskService taskService;
    private final ProjectService projectService;

    public TaskController(TaskService taskService, ProjectService projectService) {
        this.taskService = taskService;
        this.projectService = projectService;
    }

    /** GET /tasks — todas o filtradas por ?status= / ?priority=. Devuelve TaskResponse. */
    @Operation(summary = "Lista tareas",
            description = "Todas las tareas, o filtradas por ?status= / ?priority=. Devuelve TaskResponse.")
    @GetMapping("/tasks")
    public List<TaskResponse> getTasks(
            @RequestParam(name = "status", required = false) TaskStatus status,
            @RequestParam(name = "priority", required = false) Priority priority) {
        List<Task> tareas;
        if (status != null) {
            tareas = taskService.porEstado(status);
        } else if (priority != null) {                 // mismo patrón que ?status=
            tareas = taskService.porPrioridad(priority);
        } else {
            tareas = taskService.listar();
        }
        return tareas.stream().map(TaskMapper::aResponse).toList();
    }

    @Operation(summary = "Busca tareas por título",
            description = "Busca en todos los proyectos títulos que contengan el texto indicado, sin distinguir mayúsculas.")
    @GetMapping("/tasks/search")
    public List<TaskResponse> searchTasks(@RequestParam(name = "q", required = false) String q)
            throws TaskValidationException {
        return taskService.buscarPorTitulo(q).stream()
                .map(TaskMapper::aResponse)
                .toList();
    }

    /** GET /tasks/overdue — todas las tareas vencidas, ordenadas por fecha ascendente. */
    @Operation(summary = "Lista tareas vencidas",
            description = "Todas las tareas vencidas, ordenadas por fecha límite ascendente.")
    @GetMapping("/tasks/overdue")
    public List<TaskResponse> getOverdueTasks() {
        return taskService.vencidas().stream()
                .map(TaskMapper::aResponse)
                .toList();
    }

        @GetMapping("/tasks/unassigned")
    public List<TaskResponse> getUnassignedTasks() {
        return taskService.sinResponsable().stream()
            .map(TaskMapper::aResponse)
            .toList();
    }

    /** GET /tasks/{id} — 200 con TaskResponse, o 404 uniforme (orElseThrow -> advice). */
    @Operation(summary = "Obtiene una tarea por id",
            description = "200 con el TaskResponse; 404 uniforme si el id no existe.")
    
    @GetMapping("/tasks/{id}")
    public TaskResponse getTaskPorId(@PathVariable("id") Long id) {
        Task task = taskService.buscarPorId(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        return TaskMapper.aResponse(task);
    }

    /**
     * POST /projects/{projectId}/tasks — crea una tarea bajo un proyecto. 201 + header Location
     * apuntando a donde el recurso SE LEE (/tasks/{id}), no a la URL de creación. @Valid dispara Bean
     * Validation (400 si falla). Cableo: si el proyecto no existe -> 404 (ProjectNotFoundException).
     */
    @Operation(summary = "Crea una tarea dentro de un proyecto",
            description = "El proyecto debe existir (404 si no). La tarea nace en estado TODO.")
    @PostMapping("/projects/{projectId}/tasks")
    public ResponseEntity<TaskResponse> createTask(@PathVariable("projectId") Long projectId,
                                                   @Valid @RequestBody TaskRequest request)
            throws TaskValidationException {
        projectService.buscarPorId(projectId)
                .orElseThrow(() -> new ProjectNotFoundException(projectId));
        Task creada = taskService.crear(request, projectId);
        URI location = ServletUriComponentsBuilder.fromCurrentContextPath()
                .path("/tasks/{id}")
                .buildAndExpand(creada.getId())
                .toUri();
        return ResponseEntity.created(location).body(TaskMapper.aResponse(creada));
    }

    /** PUT /tasks/{id} — reemplazo COMPLETO. 200 con TaskResponse; 404 si no existe. */
    @Operation(summary = "Reemplaza una tarea por completo",
            description = "Semántica PUT: conserva id, status y projectId; el resto viene del cuerpo.")
    @PutMapping("/tasks/{id}")
    public TaskResponse updateTask(@PathVariable("id") Long id,
                                   @Valid @RequestBody TaskRequest request)
            throws TaskValidationException {
        Task actualizada = taskService.reemplazar(id, request);
        return TaskMapper.aResponse(actualizada);
    }

    /** DELETE /tasks/{id} — 204 No Content; 404 uniforme si no existe (advice). */
    @Operation(summary = "Borra una tarea",
            description = "204 No Content; 404 uniforme si la tarea no existe.")
    @DeleteMapping("/tasks/{id}")
    public ResponseEntity<Void> deleteTask(@PathVariable("id") Long id) {
        taskService.eliminar(id);
        return ResponseEntity.noContent().build();
    }

    /**
     * PATCH /tasks/{id}/status — cambia SOLO el estado. 200 con TaskResponse; 404 si no existe; y
     * 422 si la regla de estado lo prohíbe (DONE sin assignee), vía TaskStateException.
     */
    @Operation(summary = "Cambia el estado de una tarea",
            description = "TODO/IN_PROGRESS/DONE. Pasar a DONE sin responsable responde 422.")
    @PatchMapping("/tasks/{id}/status")
    public TaskResponse patchStatus(@PathVariable("id") Long id,
                                    @Valid @RequestBody TaskStatusUpdateRequest request) {
        Task actualizada = taskService.cambiarStatus(id, request.status());
        return TaskMapper.aResponse(actualizada);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\main\\java\\com\\taskflow\\service\\TaskService.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\main\java\com\taskflow\service\TaskService.java`

<details>
<summary>134 lines</summary>

```
package com.taskflow.service;

import com.taskflow.dto.TaskRequest;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskStateException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

/**
 * TaskService — la capa de negocio de las tareas. Orquesta; las reglas viven en Task (título 3-120,
 * projectId obligatorio, dueDate no en el pasado al crear, no DONE sin assignee).
 *
 * Piezas clave:
 *   - crear(...) recibe el projectId del PATH (no un id fijo) y arma la entidad con el TaskMapper
 *     (que pasa por la factory Task.crear).
 *   - reemplazar (PUT), eliminar (DELETE) y cambiarStatus (PATCH); completar(...) DELEGA en
 *     cambiarStatus.
 *   - cambiarStatus TRADUCE la checked TaskValidationException que lanza setStatus a la unchecked
 *     TaskStateException -> el advice la mapea a 422. Sin tocar el dominio.
 *
 * La existencia del proyecto al crear (404) se valida en el controller (contra ProjectService): este
 * service no depende del repositorio de proyectos, y así el filtrado por proyecto vive solo en
 * ProjectService.tareasDe.
 */
@Service
public class TaskService {

    private final TaskRepository repository;

    public TaskService(TaskRepository repository) {
        this.repository = repository;
    }

    /**
     * Crea una tarea a partir del DTO de entrada y el projectId del PATH. El TaskMapper pasa por la
     * factory Task.crear (status=TODO, id=null, regla "dueDate no en el pasado"); el repositorio le
     * asigna el id en save. La checked sube al advice si el título o la fecha no cumplen (-> 400).
     */
    public Task crear(TaskRequest request, Long projectId) throws TaskValidationException {
        Task nueva = TaskMapper.aEntidadNueva(request, projectId);
        return repository.save(nueva);
    }

    /**
     * Reemplazo COMPLETO (PUT): busca la tarea (404 si no existe), y arma una tarea rehidratada con el
     * MISMO id, conservando status y projectId actuales; el resto viene del request. save hace upsert.
     */
    public Task reemplazar(Long id, TaskRequest request) throws TaskValidationException {
        Task actual = repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        Task reemplazo = TaskMapper.aReemplazo(id, actual.getStatus(), actual.getProjectId(), request);
        return repository.save(reemplazo);
    }

    /**
     * Elimina una tarea (DELETE): existe -> borra (204 en el controller); no existe -> TaskNotFound
     * -> el advice responde 404. El findById previo hace explícito el "no existe" (vía Optional).
     */
    public void eliminar(Long id) {
        repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        repository.deleteById(id);
    }

    /**
     * Cambia el estado (PATCH): busca la tarea (404 si no existe) y aplica setStatus, que puede lanzar
     * la CHECKED TaskValidationException por la regla "no DONE sin assignee". La CAPTURA y la TRADUCE
     * a la unchecked TaskStateException -> el advice la mapea a 422. El dominio (setStatus) no se toca.
     */
    public Task cambiarStatus(Long id, TaskStatus nuevoStatus) {
        Task task = repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        try {
            task.setStatus(nuevoStatus);
        } catch (TaskValidationException e) {
            throw new TaskStateException(e.getMessage());
        }
        return repository.save(task);
    }

    /**
     * Completa una tarea (la pasa a DONE). DELEGA en cambiarStatus(id, DONE): un
     * solo camino para "cambiar de estado", que además hereda la traducción a 422.
     */
    public Task completar(Long id) {
        return cambiarStatus(id, TaskStatus.DONE);
    }

    /**
     * Lista todas las tareas ordenadas con la estrategia POR_URGENCIA (reuso LITERAL de la Strategy de
     * TaskOrders): vencidas primero, luego prioridad HIGH->LOW, luego fecha ascendente (nulls al final).
     */
    public List<Task> listar() {
        return repository.findAll().stream()
                .sorted(TaskOrders.POR_URGENCIA)
                .toList();
    }

    /** Lista todas las tareas vencidas, de la más antigua a la más reciente. */
    public List<Task> vencidas() {
        return repository.findAll().stream()
                .filter(Task::estaVencida)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }
    
    public List<Task> sinResponsable() {
        return repository.findAll().stream()
            .filter(ReportService.SIN_ASIGNAR)
            .sorted(TaskOrders.POR_FECHA)
            .toList();
    }

    /** Filtra las tareas por estado (?status=). '==' entre enums es seguro. */
    public List<Task> porEstado(TaskStatus status) {
        return repository.findAll().stream()
                .filter(t -> t.getStatus() == status)
                .toList();
    }

    /** Busca una tarea por id: delega en el repositorio y deja subir el Optional TAL CUAL. */
    public Optional<Task> buscarPorId(Long id) {
        return repository.findById(id);
    }

    /** Busca tareas por fragmento de título, ignorando mayúsculas y ordenando alfabéticamente. */
    public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
        if (q == null || q.strip().isEmpty()) {
            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
        }
        return repository.findByTitleContainingIgnoreCase(q.strip()).stream()
                .sorted(TaskOrders.POR_TITULO)
                .toList();
    }

    /** Filtro por prioridad (?priority=): MISMO patrón que porEstado. */
    public List<Task> porPrioridad(Priority priority) {
        return repository.findAll().stream()
                .filter(t -> t.getPriority() == priority)
                .toList();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### Copilot

La tabla solo contiene el hallazgo **#1**, así que aplicaré únicamente ese: ampliar las pruebas de búsqueda para cubrir resultados vacíos, espacios por HTTP y acceso sin token, sin alterar tests heredados de `main`.

---

<sub>13s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\test\\java\\com\\taskflow\\slice\\BusquedaTareasControllerTest.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java`

<details>
<summary>56 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.TaskController;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.List;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(TaskController.class)
@AutoConfigureMockMvc(addFilters = false)
class BusquedaTareasControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private TaskService taskService;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void buscarTareas_conCoincidencias_devuelve200ConIdsYTitulos() throws Exception {
        when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
                tarea(9L, "Documentar la API con Swagger"),
                tarea(5L, "Optimizar consultas de la API")));

        mockMvc.perform(get("/tasks/search").param("q", "api"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].id").value(9))
                .andExpect(jsonPath("$[0].title").value("Documentar la API con Swagger"))
                .andExpect(jsonPath("$[1].id").value(5))
                .andExpect(jsonPath("$[1].title").value("Optimizar consultas de la API"));
    }

    @Test
    void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {
        when(taskService.buscarPorTitulo(null))
                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));

        mockMvc.perform(get("/tasks/search"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
    }

    private Task tarea(Long id, String titulo) throws TaskValidationException {
        return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\test\\java\\com\\taskflow\\unit\\BusquedaTareasServiceTest.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\unit\BusquedaTareasServiceTest.java`

<details>
<summary>49 lines</summary>

```
package com.taskflow.unit;

import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class BusquedaTareasServiceTest {

    @Mock
    private TaskRepository repository;

    @InjectMocks
    private TaskService service;

    @Test
    void buscarPorTitulo_ordenaPorTitulo() throws TaskValidationException {
        Task zebra = tarea(1L, "Zebra");
        Task alfa = tarea(2L, "Alfa");
        when(repository.findByTitleContainingIgnoreCase("a")).thenReturn(List.of(zebra, alfa));

        assertEquals(List.of(2L, 1L),
                service.buscarPorTitulo("a").stream().map(Task::getId).toList());
    }

    @Test
    void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());

        assertEquals(List.of(), service.buscarPorTitulo("  api "));

        verify(repository).findByTitleContainingIgnoreCase("api");
    }

    @Test
    void buscarPorTitulo_consultaNulaOVacia_lanzaExcepcionSinConsultarRepositorio() {
        assertThrows(TaskValidationException.class, () -> service.buscarPorTitulo(null));
        assertThrows(TaskValidationException.class, () -> service.buscarPorTitulo("   "));

        verify(repository, never()).findByTitleContainingIgnoreCase(org.mockito.ArgumentMatchers.any());
    }

    private Task tarea(Long id, String titulo) throws TaskValidationException {
        return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\specs\\search.md.**

`C:\Users\kalrm\taskflow-copilot-katzlario\specs\search.md`

<details>
<summary>70 lines</summary>

````
# Especificación — `GET /tasks/search?q=`

## Qué

Un endpoint que busca tareas por su título, en todos los proyectos, para encontrar una tarea sin
recorrer la lista completa. «api» encuentra «Documentar la API con Swagger».

```
GET /tasks/search?q=api
Authorization: Bearer <token>
```

## Reglas

1. Coincide toda tarea cuyo `title` **contiene** `q`, sin distinguir mayúsculas de minúsculas. La
   consulta ya existe en el repositorio: `TaskRepository.findByTitleContainingIgnoreCase(String)`.
   Úsala; no escribas SQL, `@Query` ni un filtro sobre `findAll()`.
2. Antes de buscar, `q` se recorta con `strip()`: `"  api "` busca `"api"`.
3. `q` es obligatorio. Si falta, o si después de recortarlo queda vacío, responde **`400`** con el
   `ErrorResponse` uniforme de siempre y el mensaje `El parámetro 'q' es obligatorio.`. Para eso el
   servicio lanza `TaskValidationException`, que el `GlobalExceptionHandler` ya convierte en 400.
4. Orden: alfabético por título, con el comparador que ya existe, `TaskOrders.POR_TITULO`.
5. Respuesta: `200` con una lista de `TaskResponse` (el mismo DTO que `GET /tasks`, con el mapper que
   ya existe, `TaskMapper.aResponse`). Si nada coincide, `200` con `[]`.
6. Seguridad: igual que el resto de `/tasks` (sin token → `401`). No cambies `SecurityConfig`.

## Dónde

- **Sin DTO ni mapper nuevos**: la respuesta es una lista del `TaskResponse` que ya existe.
- Método nuevo en `TaskService`:
  `public List<Task> buscarPorTitulo(String q) throws TaskValidationException`.
- Endpoint nuevo en `TaskController`: `@GetMapping("/tasks/search")`, con
  `@RequestParam(name = "q", required = false) String q`. El `required = false` es a propósito: así
  el «falta `q`» llega al servicio y sale con el mismo 400 uniforme que el «`q` vacío».
- Hoy `GET /tasks/search` responde `400` con «El parámetro 'id' tiene un valor ilegible»: lo atrapa
  `GET /tasks/{id}`. Con el endpoint nuevo, Spring prefiere la ruta literal `/tasks/search` sin
  importar en qué orden declares los métodos. No escribas un comentario que diga lo contrario.

> **Por qué no se reutiliza `ReportService.buscarPorTitulo`**, que hace casi lo mismo: habría que
> inyectar `ReportService` en `TaskController`, y el slice `TaskControllerTest` (que no puedes tocar)
> dejaría de arrancar. Medido: sus 10 tests fallan con `No qualifying bean of type
> 'com.taskflow.service.ReportService'`. Es la regla «no agregues dependencias nuevas al constructor
> de un controller que ya existe» de la skill `crear-endpoint-taskflow`.

## Tests que deben existir al terminar

Los dos en **clases nuevas** (las que ya existen no se tocan):

- **Unit** `src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java`, con
  `@Mock TaskRepository` e `@InjectMocks TaskService`:
  - el repositorio devuelve dos tareas en orden **no** alfabético y el servicio las regresa ordenadas
    por título (el test falla si quitas el orden);
  - `"  api "` llama al repositorio con `"api"` (`verify`);
  - `null` y `"   "` lanzan `TaskValidationException` y el repositorio **nunca** se llama.
- **Slice** `src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java`, con
  `@WebMvcTest(TaskController.class)`, `@AutoConfigureMockMvc(addFilters = false)` y `@MockitoBean`
  de `TaskService`, `ProjectService` (el constructor de `TaskController` recibe los dos) y
  `JwtAuthenticationFilter`:
  - `GET /tasks/search?q=api` → `200` y el JSON trae los ids y títulos que devolvió el servicio, en
    ese orden;
  - `GET /tasks/search` sin `q`, con el servicio lanzando `TaskValidationException` → `400` y
    `$.message` = `El parámetro 'q' es obligatorio.`.

## Resultado esperado con la semilla

Con la app arrancada con el perfil `h2` y el token de `ana`:

| Petición | Resultado |
|---|---|
| `GET /tasks/search?q=api` | `200`, ids `[9, 5]`: «Documentar la API con Swagger» y «Optimizar consultas de la API», en ese orden |
| `GET /tasks/search?q=API` | lo mismo: `[9, 5]` |
| `GET /tasks/search?q=zzz` | `200` con `[]` |
| `GET /tasks/search?q=%20%20` | `400` con `message` = `El parámetro 'q' es obligatorio.` |
| `GET /tasks/search` | `400` con el mismo mensaje |
| `GET /tasks/search?q=api` sin token | `401` |

## Restricciones para el agente

- No modifiques, borres ni desactives ningún test existente.
- No toques archivos fuera de `TaskService.java`, `TaskController.java` y las dos clases de test
  nuevas.
- Al terminar, `mvn -q test` tiene que pasar completo.

El pull request del proyecto final lleva además `semana3/`, `.github/skills/verificar-taskflow/casos-search.ps1`
y una línea nueva en `verificar.ps1`. Esos archivos los agregas tú en el proceso (PF-2 a PF-7 de la guía),
no el agente: no cuentan contra esta restricción.


[cost: 1% used · $0.30 left]
````

</details>


---

<sub>13s</sub>

### `rg`

**addFilters\\s\*=\\s\*false|status\\(401\\)|unauthorized|with\\(user\\(|jwt\\(**

`"addFilters\s*=\s*false|status\(401\)|unauthorized|with\(user\(|jwt\(" in *.java (src\test\java)`

<details>
<summary>11 matches</summary>

```
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java:26:@AutoConfigureMockMvc(addFilters = false)
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\TaskControllerTest.java:48: *   3. @AutoConfigureMockMvc(addFilters = false) -> la seguridad NO se prueba en el slice: se prueba
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\TaskControllerTest.java:58: * Aquí no hay token: ningún filtro lo exige (addFilters = false).
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\TaskControllerTest.java:61:@AutoConfigureMockMvc(addFilters = false)
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:26:@AutoConfigureMockMvc(addFilters = false)
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\ProjectSummaryEmptyControllerTest.java:26:@AutoConfigureMockMvc(addFilters = false)
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\ProjectControllerTest.java:37: * @WebMvcTest + @MockitoBean del service + addFilters=false + @MockitoBean del filtro JWT.
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\ProjectControllerTest.java:43: * addFilters=false NO corre el filtro de seguridad que normalmente puebla request.getUserPrincipal(),
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\ProjectControllerTest.java:45: * la alternativa cuando se quiere method security en el slice; aquí se elige addFilters=false y la
C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\ProjectControllerTest.java:49:@AutoConfigureMockMvc(addFilters = false)

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>17s</sub>

### `view` — Failed

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\main\\java\\com\\taskflow\\security\\SecurityConfig.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\main\java\com\taskflow\security\SecurityConfig.java`

```
Path does not exist
```


---

<sub>17s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\test\\java\\com\\taskflow\\slice\\TaskControllerTest.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\TaskControllerTest.java (lines 1-120)`

<details>
<summary>104 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.TaskController;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskStateException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Project;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.List;
import java.util.Optional;

import static org.hamcrest.Matchers.matchesPattern;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/**
 * TaskControllerTest — SLICE web. El CRUD no necesita un @SpringBootTest lento: le basta
 * @WebMvcTest. Aquí NO se levanta JPA, ni el seeder, ni la seguridad real: solo la
 * capa web (controller + advice + Jackson + validación). El service es un @MockitoBean.
 *
 * Las 3 anotaciones CLAVE del slice:
 *   1. @WebMvcTest(TaskController.class) -> levanta SOLO la capa web de este controller.
 *   2. @MockitoBean del/los service(s) -> el colaborador ausente, programado con when(...).
 *   3. @AutoConfigureMockMvc(addFilters = false) -> la seguridad NO se prueba en el slice: se prueba
 *      donde vive, en integration/. Sin esto, el slice aplica la seguridad default de Boot y TODO da 401.
 *
 * Tropiezo típico: el slice ESCANEA los Filter @Component, y JwtAuthenticationFilter arrastra
 * JwtService/JpaUserDetailsService al contexto -> "No qualifying bean of type 'JwtService'". Solución:
 * @MockitoBean JwtAuthenticationFilter (se mockea el filtro para que el slice no cargue sus dependencias).
 *
 * @Mock vs @MockitoBean: aquí HAY contexto Spring -> @MockitoBean (sustituye un bean). En
 * unit/ NO hay Spring -> @Mock. Regla mecánica: ¿la clase tiene una anotación @...Test de Spring? -> bean.
 *
 * Aquí no hay token: ningún filtro lo exige (addFilters = false).
 */
@WebMvcTest(TaskController.class)
@AutoConfigureMockMvc(addFilters = false)
class TaskControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private TaskService taskService;

    @MockitoBean
    private ProjectService projectService;   // TaskController también inyecta ProjectService (cableo Task<->Project)

    // Sin esto: el slice intenta construir el Filter @Component real -> No qualifying bean 'JwtService'.
    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    // ==================== GET (contra el stub del service, no una semilla) ====================

    @Test
    void getTasks_sinFiltro_retorna200YLista() throws Exception {
        when(taskService.listar()).thenReturn(List.of(
                tarea(1L, "Primera", TaskStatus.TODO),
                tarea(2L, "Segunda", TaskStatus.IN_PROGRESS)));

        mockMvc.perform(get("/tasks"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(2))
                .andExpect(jsonPath("$[0].title").value("Primera"));
    }

    @Test
    void getOverdueTasks_retorna200ConLaTarea() throws Exception {
        when(taskService.vencidas()).thenReturn(List.of(
                tarea(7L, "Corregir bug de fechas", TaskStatus.IN_PROGRESS)));

        mockMvc.perform(get("/tasks/overdue"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].id").value(7))
                .andExpect(jsonPath("$[0].title").value("Corregir bug de fechas"));
    }

    @Test
    void getTaskPorId_existente_retorna200ConElTitulo() throws Exception {
        when(taskService.buscarPorId(1L)).thenReturn(Optional.of(tarea(1L, "Diseñar esquema de BD", TaskStatus.TODO)));

        mockMvc.perform(get("/tasks/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Diseñar esquema de BD"))
                .andExpect(jsonPath("$.projectId").value(1));
    }

    @Test
    void getTaskPorId_inexistente_retorna404() throws Exception {
        // El service dice "no está" (Optional vacío); el controller lanza -> el advice (SÍ vive en el slice) responde 404.
        when(taskService.buscarPorId(999L)).thenReturn(Optional.empty());

        mockMvc.perform(get("/tasks/999"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.status").value(404));
    }

[cost: 2% used · $0.30 left]
```

</details>


---

<sub>17s</sub>

### `rg`

**SecurityFilterChain|JwtAuthenticationFilter|AuthenticationEntryPoint|requestMatchers**

`"SecurityFilterChain|JwtAuthenticationFilter|AuthenticationEntryPoint|requestMatchers" in *.java (src\main\java\com\taskflow)`

<details>
<summary>24 matches</summary>

```
[grep content: 20 matches across 3 file(s) under C:/Users/kalrm/taskflow-copilot-katzlario/src/main/java/com/taskflow; delimited groups]

security/JwtAuthenticationFilter.java (3 match(es)):
  21:  * JwtAuthenticationFilter — la LÓGICA CENTRAL de la autenticación JWT. Corre UNA vez por request
  32: public class JwtAuthenticationFilter extends org.springframework.web.filter.OncePerRequestFilter {
  37:     public JwtAuthenticationFilter(JwtService jwtService, UserDetailsService userDetailsService) {

config/SecurityConfig.java (16 match(es)):
  3: import com.taskflow.security.JwtAuthenticationFilter;
  22: import org.springframework.security.web.AuthenticationEntryPoint;
  24: import org.springframework.security.web.SecurityFilterChain;
  30:  *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
  33:  *   - Basic Auth -> JWT stateless (nuestro JwtAuthenticationFilter).
  43:     private final JwtAuthenticationFilter jwtAuthenticationFilter;
  45:     public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
  50:      * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
  55:     public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
  84:                         .requestMatchers(HttpMethod.GET,
  87:                         .requestMatchers("/auth/**").permitAll()
  92:                         .requestMatchers("/info").permitAll()
  93:                         .requestMatchers("/swagger-ui/**", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
  94:                         .requestMatchers("/h2-console/**").permitAll()
  102:                         .authenticationEntryPoint(restAuthenticationEntryPoint())
  154:     public AuthenticationEntryPoint restAuthenticationEntryPoint() {

controller/AuthController.java:64:      * desde el Authentication (lo puso el JwtAuthenticationFilter); no recibe ningún id del cliente.

[cost: 2% used · $0.30 left]
```

</details>


---

<sub>19s</sub>

### `powershell`

**Confirma que los tests son exclusivos de esta rama**

<details>
<summary>Arguments</summary>

```json
{
  "command": "git diff main -- src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java",
  "description": "Confirma que los tests son exclusivos de esta rama"
}
```

</details>

<details>
<summary>144 lines</summary>

```diff
diff --git a/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
new file mode 100644
index 0000000..364a0ad
--- /dev/null
+++ b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
@@ -0,0 +1,68 @@
+package com.taskflow.slice;
+
+import com.taskflow.controller.TaskController;
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.security.JwtAuthenticationFilter;
+import com.taskflow.service.ProjectService;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.springframework.beans.factory.annotation.Autowired;
+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
+import org.springframework.test.context.bean.override.mockito.MockitoBean;
+import org.springframework.test.web.servlet.MockMvc;
+
+import java.util.List;
+
+import static org.mockito.Mockito.when;
+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
+
+@WebMvcTest(TaskController.class)
+@AutoConfigureMockMvc(addFilters = false)
+class BusquedaTareasControllerTest {
+
+    @Autowired
+    private MockMvc mockMvc;
+
+    @MockitoBean
+    private TaskService taskService;
+
+    @MockitoBean
+    private ProjectService projectService;
+
+    @MockitoBean
+    private JwtAuthenticationFilter jwtAuthenticationFilter;
+
+    @Test
+    void buscarTareas_conCoincidencias_devuelve200ConIdsYTitulos() throws Exception {
+        when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
+                tarea(9L, "Documentar la API con Swagger"),
+                tarea(5L, "Optimizar consultas de la API")));
+
+        mockMvc.perform(get("/tasks/search").param("q", "api"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$[0].id").value(9))
+                .andExpect(jsonPath("$[0].title").value("Documentar la API con Swagger"))
+                .andExpect(jsonPath("$[1].id").value(5))
+                .andExpect(jsonPath("$[1].title").value("Optimizar consultas de la API"));
+    }
+
+    @Test
+    void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {
+        when(taskService.buscarPorTitulo(null))
+                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));
+
+        mockMvc.perform(get("/tasks/search"))
+                .andExpect(status().isBadRequest())
+                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
+    }
+
+    private Task tarea(Long id, String titulo) throws TaskValidationException {
+        return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
+    }
+}
diff --git a/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java b/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
new file mode 100644
index 0000000..fa5bfda
--- /dev/null
+++ b/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
@@ -0,0 +1,62 @@
+package com.taskflow.unit;
+
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.repository.TaskRepository;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.junit.jupiter.api.extension.ExtendWith;
+import org.mockito.InjectMocks;
+import org.mockito.Mock;
+import org.mockito.junit.jupiter.MockitoExtension;
+
+import java.util.List;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertThrows;
+import static org.mockito.Mockito.never;
+import static org.mockito.Mockito.verify;
+import static org.mockito.Mockito.when;
+
+@ExtendWith(MockitoExtension.class)
+class BusquedaTareasServiceTest {
+
+    @Mock
+    private TaskRepository repository;
+
+    @InjectMocks
+    private TaskService service;
+
+    @Test
+    void buscarPorTitulo_ordenaPorTitulo() throws TaskValidationException {
+        Task zebra = tarea(1L, "Zebra");
+        Task alfa = tarea(2L, "Alfa");
+        when(repository.findByTitleContainingIgnoreCase("a")).thenReturn(List.of(zebra, alfa));
+
+        assertEquals(List.of(2L, 1L),
+                service.buscarPorTitulo("a").stream().map(Task::getId).toList());
+    }
+
+    @Test
+    void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
+        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());
+
+        assertEquals(List.of(), service.buscarPorTitulo("  api "));
+
+        verify(repository).findByTitleContainingIgnoreCase("api");
+    }
+
+    @Test
+    void buscarPorTitulo_consultaNulaOVacia_lanzaExcepcionSinConsultarRepositorio() {
+        assertThrows(TaskValidationException.class, () -> service.buscarPorTitulo(null));
+        assertThrows(TaskValidationException.class, () -> service.buscarPorTitulo("   "));
+
+        verify(repository, never()).findByTitleContainingIgnoreCase(org.mockito.ArgumentMatchers.any());
+    }
+
+    private Task tarea(Long id, String titulo) throws TaskValidationException {
+        return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
+    }
+}
<shellId: 1 completed with exit code 0>

[cost: 2% used · $0.30 left]
```

</details>


---

<sub>25s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\src\\main\\java\\com\\taskflow\\config\\SecurityConfig.java.**

`C:\Users\kalrm\taskflow-copilot-katzlario\src\main\java\com\taskflow\config\SecurityConfig.java`

<details>
<summary>165 lines</summary>

```
package com.taskflow.config;

import com.taskflow.security.JwtAuthenticationFilter;
import jakarta.servlet.DispatcherType;
import java.util.List;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

/**
 * SecurityConfig — la configuración de seguridad de la API. Reemplaza CADA default de
 * spring-boot-starter-security:
 *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
 *     WebSecurityConfigurerAdapter MURIÓ en Spring Security 6, los tutoriales viejos no compilan);
 *   - el usuario en memoria -> la tabla users (vía JpaUserDetailsService);
 *   - Basic Auth -> JWT stateless (nuestro JwtAuthenticationFilter).
 *
 * @EnableMethodSecurity habilita @PreAuthorize (la regla de owner en el DELETE de proyectos).
 * Decisión de diseño: reglas por URL para lo GRUESO (aquí) + UN @PreAuthorize para lo DATA-DRIVEN.
 */
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    /**
     * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
     * anyRequest().authenticated() SIEMPRE al final (declararlo antes de un permitAll ->
     * IllegalStateException y la app NI ARRANCA).
     */
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                // CSRF deshabilitado: protege apps con SESIÓN/cookies (un atacante forja requests que
                // viajan con tu cookie). Con token en header no hay cookie que forjar. En una app
                // server-side con sesión NO se deshabilita.
                .csrf(csrf -> csrf.disable())
                // CORS ANTES que todo lo demas: sin esto, un frontend servido en otro origen
                // (localhost:5173, :3000, :4200...) ni siquiera llega. El navegador manda primero
                // un OPTIONS de preflight, ese OPTIONS no lleva token, cae en
                // anyRequest().authenticated() -> 401, y el navegador cancela la peticion real.
                // El sintoma que ve quien programa el front es un error de CORS que no menciona
                // autenticacion por ningun lado. Con .cors(), Spring Security atiende el preflight
                // ANTES de la cadena de autenticacion.
                .cors(cors -> cors.configurationSource(corsConfigurationSource()))
                .authorizeHttpRequests(auth -> auth
                        // ERROR primero, y no es un detalle: cuando Spring no encuentra un handler
                        // responde 404 y REENVIA a /error. Ese reenvio vuelve a pasar por esta cadena,
                        // /error no estaba permitido, y el resultado era un 401 "No autenticado" para
                        // CUALQUIER ruta mal escrita. Quien se equivocaba en una letra de la URL se
                        // ponia a arreglar su login, que no era el problema. Permitiendo el dispatch
                        // de ERROR, el codigo real (404) llega intacto al cliente.
                        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
                        // La UI estática (index.html, register.html,
                        // projects.html, project.html, help.html y sus css/js), que vive
                        // en src/main/resources/static/. Sin esta línea, anyRequest()
                        // .authenticated() devuelve 401 hasta para "/" y el navegador no
                        // llega ni a pintar el login: la UI no se puede servir desde aquí.
                        // Solo GET, y solo la raíz o rutas con extensión — el API no usa
                        // extensiones, así que no hay forma de que choquen.
                        .requestMatchers(HttpMethod.GET,
                                "/", "/*.html", "/css/**", "/js/**", "/favicon.ico").permitAll()
                        // Público: login/registro y las herramientas de doc/consola.
                        .requestMatchers("/auth/**").permitAll()
                        // /info: metadatos del servicio (nombre + versión) — PÚBLICO para el smoke
                        // test de un despliegue (curl http://<host>:8080/info). Sin esta línea
                        // heredaría anyRequest().authenticated() -> 401 sin token, y el smoke test
                        // no podría distinguir "no desplegado" de "desplegado y pidiendo login".
                        .requestMatchers("/info").permitAll()
                        .requestMatchers("/swagger-ui/**", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
                        .requestMatchers("/h2-console/**").permitAll()
                        // Todo lo demás exige autenticación (sin token -> 401).
                        .anyRequest().authenticated())
                // Stateless: el servidor no guarda sesión; cada request se autoexplica con su token.
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                // Sin este entry point, el anónimo recibiría 403; lo forzamos a 401 JSON (la
                // distinción 401 vs 403 depende de esto).
                .exceptionHandling(eh -> eh
                        .authenticationEntryPoint(restAuthenticationEntryPoint())
                        .accessDeniedHandler(restAccessDeniedHandler()))
                // La consola H2 se pinta en un <frame>: permitir same-origin para que no salga en blanco.
                .headers(h -> h.frameOptions(f -> f.sameOrigin()))
                // Nuestro filtro JWT ANTES del de user/password: si hay Bearer válido, ya deja autenticado.
                .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    /**
     * CORS para frontends servidos en otro origen. Origen abierto A PROPOSITO: cada frontend corre en
     * su propio puerto (Vite 5173, CRA 3000, Angular 4200...) y mantener una lista de orígenes
     * sería pelearse con ella a cada cambio.
     *
     * allowCredentials queda en FALSE, y por eso "*" es admisible: el token viaja en la cabecera
     * Authorization, no en una cookie. Si algun dia se pasara a cookies, "*" dejaria de estar
     * permitido por la propia especificacion y habria que enumerar los origenes.
     */
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration cfg = new CorsConfiguration();
        cfg.setAllowedOriginPatterns(List.of("*"));
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        cfg.setAllowedHeaders(List.of("*"));
        cfg.setAllowCredentials(false);
        cfg.setMaxAge(3600L);   // el navegador cachea el preflight una hora
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", cfg);
        return source;
    }

    /** BCrypt: salt automático + factor de costo. El mismo password da hashes DISTINTOS -> matches(). */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    /**
     * AuthenticationManager: Spring lo arma a partir de los
     * beans presentes (nuestro UserDetailsService + PasswordEncoder) en un DaoAuthenticationProvider.
     * Lo usa AuthService.login para verificar credenciales.
     */
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    /**
     * Entry point: responde 401 JSON cuando un request SIN autenticación toca un endpoint
     * protegido. "No sé quién eres" -> 401 (autenticación), distinto del 403 (autorización).
     */
    @Bean
    public AuthenticationEntryPoint restAuthenticationEntryPoint() {
        return (request, response, authException) -> {
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":401,\"message\":\"No autenticado: falta un token válido.\"}");
        };
    }

    /**
     * Access denied handler: 403 JSON cuando un usuario AUTENTICADO no tiene permiso
     * (la regla @PreAuthorize del owner al borrar un proyecto ajeno). Distinto del 401.
     */
    @Bean
    public AccessDeniedHandler restAccessDeniedHandler() {
        return (request, response, ex) -> {
            response.setStatus(HttpStatus.FORBIDDEN.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":403,\"message\":\"Sin permiso para esta operación.\"}");
        };
    }
}


[cost: 2% used · $0.29 left]
```

</details>


---

<sub>41s</sub>

### `apply_patch`

<details>
<summary>Arguments</summary>

```json
"*** Begin Patch\n*** Update File: src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java\n@@\n     void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {\n         when(taskService.buscarPorTitulo(null))\n                 .thenThrow(new TaskValidationException(\"El parámetro 'q' es obligatorio.\"));\n \n         mockMvc.perform(get(\"/tasks/search\"))\n                 .andExpect(status().isBadRequest())\n                 .andExpect(jsonPath(\"$.message\").value(\"El parámetro 'q' es obligatorio.\"));\n     }\n \n+    @Test\n+    void buscarTareas_sinCoincidencias_devuelveListaVacia() throws Exception {\n+        when(taskService.buscarPorTitulo(\"zzz\")).thenReturn(List.of());\n+\n+        mockMvc.perform(get(\"/tasks/search\").param(\"q\", \"zzz\"))\n+                .andExpect(status().isOk())\n+                .andExpect(jsonPath(\"$\").isEmpty());\n+    }\n+\n+    @Test\n+    void buscarTareas_conSoloEspacios_devuelve400ConMensajeUniforme() throws Exception {\n+        when(taskService.buscarPorTitulo(\"  \"))\n+                .thenThrow(new TaskValidationException(\"El parámetro 'q' es obligatorio.\"));\n+\n+        mockMvc.perform(get(\"/tasks/search\").param(\"q\", \"  \"))\n+                .andExpect(status().isBadRequest())\n+                .andExpect(jsonPath(\"$.message\").value(\"El parámetro 'q' es obligatorio.\"));\n+    }\n+\n     private Task tarea(Long id, String titulo) throws TaskValidationException {\n         return new Task(id, titulo, \"Descripción\", TaskStatus.TODO, Priority.MED, 1L, null, null);\n     }\n }\n*** Add File: src/test/java/com/taskflow/slice/BusquedaTareasSeguridadTest.java\n+package com.taskflow.slice;\n+\n+import com.taskflow.config.SecurityConfig;\n+import com.taskflow.controller.TaskController;\n+import com.taskflow.security.JwtAuthenticationFilter;\n+import com.taskflow.service.ProjectService;\n+import com.taskflow.service.TaskService;\n+import jakarta.servlet.FilterChain;\n+import jakarta.servlet.ServletRequest;\n+import jakarta.servlet.ServletResponse;\n+import org.junit.jupiter.api.Test;\n+import org.springframework.beans.factory.annotation.Autowired;\n+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;\n+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;\n+import org.springframework.test.context.bean.override.mockito.MockitoBean;\n+import org.springframework.test.context.ContextConfiguration;\n+import org.springframework.context.annotation.Import;\n+import org.springframework.test.web.servlet.MockMvc;\n+\n+import static org.mockito.ArgumentMatchers.any;\n+import static org.mockito.Mockito.doAnswer;\n+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;\n+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;\n+\n+@WebMvcTest(TaskController.class)\n+@AutoConfigureMockMvc\n+@Import(SecurityConfig.class)\n+class BusquedaTareasSeguridadTest {\n+\n+    @Autowired\n+    private MockMvc mockMvc;\n+\n+    @MockitoBean\n+    private TaskService taskService;\n+\n+    @MockitoBean\n+    private ProjectService projectService;\n+\n+    @MockitoBean\n+    private JwtAuthenticationFilter jwtAuthenticationFilter;\n+\n+    @Test\n+    void buscarTareas_sinToken_devuelve401() throws Exception {\n+        doAnswer(invocation -> {\n+            FilterChain chain = invocation.getArgument(2);\n+            chain.doFilter(invocation.getArgument(0), invocation.getArgument(1));\n+            return null;\n+        }).when(jwtAuthenticationFilter).doFilter(\n+                any(ServletRequest.class), any(ServletResponse.class), any(FilterChain.class));\n+\n+        mockMvc.perform(get(\"/tasks/search\").param(\"q\", \"api\"))\n+                .andExpect(status().isUnauthorized());\n+    }\n+}\n*** End Patch\n"
```

</details>

```
Added 1 file(s): C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\BusquedaTareasSeguridadTest.java
Modified 1 file(s): C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java

[cost: 3% used · $0.29 left]
```


---

<sub>43s</sub>

### `apply_patch`

<details>
<summary>Arguments</summary>

```json
"*** Begin Patch\n*** Update File: src/test/java/com/taskflow/slice/BusquedaTareasSeguridadTest.java\n@@\n import org.junit.jupiter.api.Test;\n import org.springframework.beans.factory.annotation.Autowired;\n import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;\n import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;\n-import org.springframework.test.context.bean.override.mockito.MockitoBean;\n-import org.springframework.test.context.ContextConfiguration;\n import org.springframework.context.annotation.Import;\n+import org.springframework.test.context.bean.override.mockito.MockitoBean;\n*** End Patch\n"
```

</details>

```
Modified 1 file(s): C:\Users\kalrm\taskflow-copilot-katzlario\src\test\java\com\taskflow\slice\BusquedaTareasSeguridadTest.java

[cost: 3% used · $0.29 left]
```


---

<sub>44s</sub>

### Copilot

Las pruebas nuevas ya cubren esos tres casos. Ahora ejecutaré la suite completa solicitada y corregiré cualquier fallo limitado a estas adiciones.

---

<sub>1m 18s</sub>

### `powershell`

**Ejecuta la suite completa de pruebas**

<details>
<summary>Arguments</summary>

```json
{
  "command": "mvn -q test",
  "description": "Ejecuta la suite completa de pruebas",
  "initial_wait": 180,
  "mode": "sync"
}
```

</details>

<details>
<summary>7 lines</summary>

```
Output too large to read at once (33.0 KB). Saved to: C:\Users\kalrm\AppData\Local\Temp\1797012049413-copilot-tool-output-24384-e977a53b-d718-4dd0-af4d-e30d3a7f25a6.txt
Consider using tools like rg (for searching), head/tail (for viewing start/end), view with view_range (for specific sections), or jq (for JSON) to examine portions of the output.

Preview (first 500 chars):
12:00:30.505 [main] INFO org.springframework.test.context.support.AnnotationConfigContextLoaderUtils -- Could not detect default configuration classes for test class [com.taskflow.integration.AuthControllerTest]: AuthControllerTest does not declare any static, non-private, non-final, nested classes annotated with @Configuration.
12:00:30.940 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper -- Found @SpringBootConfiguration com.taskflow.TaskflowApiApplication fo
<shellId: 2 completed with exit code 0>

[cost: 3% used · $0.29 left]
```

</details>


---

<sub>1m 21s</sub>

### `powershell`

**Verifica el diff final de los tests**

<details>
<summary>Arguments</summary>

```json
{
  "command": "git status --short; git diff --check; git diff --stat; git diff -- src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java src/test/java/com/taskflow/slice/BusquedaTareasSeguridadTest.java",
  "description": "Verifica el diff final de los tests",
  "initial_wait": 30
}
```

</details>

<details>
<summary>35 lines</summary>

```diff
 M src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
?? src/test/java/com/taskflow/slice/BusquedaTareasSeguridadTest.java
 .../taskflow/slice/BusquedaTareasControllerTest.java  | 19 +++++++++++++++++++
 1 file changed, 19 insertions(+)
diff --git a/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
index 364a0ad..65aa48a 100644
--- a/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
+++ b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
@@ -62,6 +62,25 @@ class BusquedaTareasControllerTest {
                 .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
     }
 
+    @Test
+    void buscarTareas_sinCoincidencias_devuelveListaVacia() throws Exception {
+        when(taskService.buscarPorTitulo("zzz")).thenReturn(List.of());
+
+        mockMvc.perform(get("/tasks/search").param("q", "zzz"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$").isEmpty());
+    }
+
+    @Test
+    void buscarTareas_conSoloEspacios_devuelve400ConMensajeUniforme() throws Exception {
+        when(taskService.buscarPorTitulo("  "))
+                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));
+
+        mockMvc.perform(get("/tasks/search").param("q", "  "))
+                .andExpect(status().isBadRequest())
+                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
+    }
+
     private Task tarea(Long id, String titulo) throws TaskValidationException {
         return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
     }
<shellId: 3 completed with exit code 0>

[cost: 3% used · $0.29 left]
```

</details>


---

<sub>1m 24s</sub>

### Copilot

Apliqué el único hallazgo de la tabla (**#1**): añadí pruebas para `200 []`, una consulta con solo espacios vía HTTP y `401` sin token. No modifiqué tests que ya estaban en `main`.

`mvn -q test` pasó.

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
