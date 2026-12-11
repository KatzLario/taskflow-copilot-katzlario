# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `a0c2ac0b-53c5-440c-b775-477223c36a94`  
> - **Started:** 11/12/2026, 10:35:10 a.m.  
> - **Duration:** 45s  
> - **Exported:** 11/12/2026, 10:35:55 a.m.  

---

<sub>3s</sub>

### Warning

MCP servers: 2 still pending (taskflow, playwright). Open /mcp for details.

---

<sub>3s</sub>

### User

Revisa semana3/proyecto-final.diff contra la especificación specs/\<feature>.md.

---

<sub>8s</sub>

### `glob`

**semana3/proyecto-final.diff**

`"semana3/proyecto-final.diff"`

```
C:\Users\kalrm\taskflow-copilot-katzlario\semana3\proyecto-final.diff

[cost: 0% used · $0.30 left]
```


---

<sub>8s</sub>

### `glob`

**specs/\*.md**

`"specs/*.md"`

```
C:\Users\kalrm\taskflow-copilot-katzlario\specs\unassigned.md
C:\Users\kalrm\taskflow-copilot-katzlario\specs\search.md
C:\Users\kalrm\taskflow-copilot-katzlario\specs\overdue.md

[cost: 0% used · $0.30 left]
```


---

<sub>8s</sub>

### `glob`

**\*\*/AGENTS.md**

`"**/AGENTS.md"`

```
No files matched the pattern.

[cost: 0% used · $0.30 left]
```


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\semana3\\proyecto-final.diff.**

`C:\Users\kalrm\taskflow-copilot-katzlario\semana3\proyecto-final.diff`

<details>
<summary>183 lines</summary>

```diff
diff --git a/src/main/java/com/taskflow/controller/TaskController.java b/src/main/java/com/taskflow/controller/TaskController.java
index 0bcae89..d079062 100644
--- a/src/main/java/com/taskflow/controller/TaskController.java
+++ b/src/main/java/com/taskflow/controller/TaskController.java
@@ -72,6 +72,16 @@ public class TaskController {
         return tareas.stream().map(TaskMapper::aResponse).toList();
     }
 
+    @Operation(summary = "Busca tareas por título",
+            description = "Busca en todos los proyectos títulos que contengan el texto indicado, sin distinguir mayúsculas.")
+    @GetMapping("/tasks/search")
+    public List<TaskResponse> searchTasks(@RequestParam(name = "q", required = false) String q)
+            throws TaskValidationException {
+        return taskService.buscarPorTitulo(q).stream()
+                .map(TaskMapper::aResponse)
+                .toList();
+    }
+
     /** GET /tasks/overdue — todas las tareas vencidas, ordenadas por fecha ascendente. */
     @Operation(summary = "Lista tareas vencidas",
             description = "Todas las tareas vencidas, ordenadas por fecha límite ascendente.")
diff --git a/src/main/java/com/taskflow/service/TaskService.java b/src/main/java/com/taskflow/service/TaskService.java
index bdd03a5..0e22a51 100644
--- a/src/main/java/com/taskflow/service/TaskService.java
+++ b/src/main/java/com/taskflow/service/TaskService.java
@@ -131,6 +131,16 @@ public class TaskService {
         return repository.findById(id);
     }
 
+    /** Busca tareas por fragmento de título, ignorando mayúsculas y ordenando alfabéticamente. */
+    public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
+        if (q == null || q.strip().isEmpty()) {
+            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
+        }
+        return repository.findByTitleContainingIgnoreCase(q.strip()).stream()
+                .sorted(TaskOrders.POR_TITULO)
+                .toList();
+    }
+
     /** Filtro por prioridad (?priority=): MISMO patrón que porEstado. */
     public List<Task> porPrioridad(Priority priority) {
         return repository.findAll().stream()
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


[cost: 0% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\specs\\unassigned.md.**

`C:\Users\kalrm\taskflow-copilot-katzlario\specs\unassigned.md`

<details>
<summary>39 lines</summary>

```
# Especificación — `GET /tasks/unassigned`

## Qué

Un endpoint que lista las tareas sin responsable de todos los proyectos, para repartirlas.

## Reglas

1. Una tarea está sin responsable si `assigneeId` es `null`. La regla ya existe como predicado:
   `ReportService.SIN_ASIGNAR`. Úsalo; no escribas otra vez `t.getAssigneeId() == null`.
2. Entran tareas en cualquier estado (`TODO`, `IN_PROGRESS` o `DONE`): la regla es solo el responsable.
3. Orden: por `dueDate` ascendente, con las que no tienen fecha al final. Es exactamente
   `TaskOrders.POR_FECHA`: úsalo.
4. Respuesta: `200` con una lista de `TaskResponse` (vía `TaskMapper.aResponse`). Si no hay tareas sin
   responsable, `200` con `[]`.
5. Seguridad: igual que el resto de `/tasks` (sin token → `401`). No cambies `SecurityConfig`.

## Dónde

- Método nuevo en `TaskService`: `public List<Task> sinResponsable()`. No lo confundas con
  `ReportService.sinAsignar()`, que devuelve un conteo (`long`) y no se toca.
- Endpoint nuevo en `TaskController`: `@GetMapping("/tasks/unassigned")`, junto a `GET /tasks/overdue`.
  Spring elige la ruta literal `/tasks/unassigned` antes que la plantilla `/tasks/{id}` sin importar
  en qué orden estén declarados los métodos: **no escribas comentarios sobre el orden de declaración**.

## Tests que deben existir al terminar

- Unit en `TaskServiceTest`, dentro de un `@Nested` llamado `SinResponsable`:
  - con el repositorio devolviendo, **en este orden**, una tarea sin responsable con fecha en 10 días,
    una con responsable, una sin responsable sin fecha y una sin responsable con fecha en 2 días,
    `sinResponsable()` devuelve exactamente las tres sin responsable en el orden: la de 2 días, la de
    10 días y la sin fecha. Compara los ids en orden (`assertEquals(List.of(...), ids)`).
    Este test tiene que **fallar** si alguien quita el `.sorted(...)` del servicio.
  - con el repositorio devolviendo solo tareas con responsable, devuelve una lista vacía.
- Slice en `TaskControllerTest`: `GET /tasks/unassigned` responde `200` y el JSON trae el `id` y el
  `assigneeId` (`null`) de lo que devuelve `taskService.sinResponsable()`. **No pruebes el orden en el
  slice**: ahí la lista la inventa el mock, así que el orden solo se prueba en el unit.

## Resultado esperado con la semilla

Con la app arrancada con el perfil `h2`, `GET /tasks/unassigned` devuelve dos tareas, en este orden:
la `4` («Escribir tests MockMvc», vence en 7 días) y la `6` («Publicar en la tienda», vence en 10 días).

## Restricciones

- No modifiques ningún test existente.
- No toques archivos fuera de `TaskService.java`, `TaskController.java`, `TaskServiceTest.java` y
  `TaskControllerTest.java`.
- No escribas comentarios que afirmen algo que no verificaste.
- Al terminar, `mvn -q test` tiene que pasar completo.


[cost: 0% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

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


[cost: 0% used · $0.30 left]
````

</details>


---

<sub>12s</sub>

### `view`

**view the file at C:\\Users\\kalrm\\taskflow-copilot-katzlario\\specs\\overdue.md.**

`C:\Users\kalrm\taskflow-copilot-katzlario\specs\overdue.md`

<details>
<summary>30 lines</summary>

```
# Especificación — `GET /tasks/overdue`

## Qué

Un endpoint que lista las tareas vencidas de todos los proyectos, para ver de un vistazo qué se
atrasó sin revisar proyecto por proyecto.

## Reglas

1. Una tarea está vencida si `Task.estaVencida()` devuelve `true` (ya existe: tiene `dueDate`, la
   fecha ya pasó y el estado no es `DONE`). No reimplementes la regla: úsala.
2. Orden: por `dueDate` ascendente (la más vencida primero). Usa el comparador que ya existe,
   `TaskOrders.POR_FECHA`.
3. Respuesta: `200` con una lista de `TaskResponse` (el mismo DTO que `GET /tasks`, vía
   `TaskMapper.aResponse`). Si no hay vencidas, `200` con `[]`.
4. Seguridad: igual que el resto de `/tasks` (sin token → `401`). No cambies `SecurityConfig`.

## Dónde

- Método nuevo en `TaskService`: `public List<Task> vencidas()`.
- Endpoint nuevo en `TaskController`: `@GetMapping("/tasks/overdue")`. Spring la elige antes que `GET /tasks/{id}` sin importar el orden de declaración: no escribas comentarios sobre ese orden (hoy `GET /tasks/overdue` responde `400` con «El
  parámetro 'id' tiene un valor ilegible»).

## Tests que deben existir al terminar

- Unit en `TaskServiceTest`: devuelve solo vencidas y en orden; una tarea `DONE` con fecha pasada NO
  aparece; una sin `dueDate` NO aparece.
- Slice en `TaskControllerTest`: `GET /tasks/overdue` responde `200` y el JSON trae el id y el title de las tareas que devuelve el servicio (el orden se prueba en el unit).

## Resultado esperado con la semilla

Con la app arrancada con el perfil `h2`, `GET /tasks/overdue` devuelve una sola tarea: la `7`
(«Corregir bug de fechas», `IN_PROGRESS`, vencida ayer). Las tareas `2` y `8` también tienen fecha
pasada, pero están `DONE`.

## Restricciones

- No modifiques ningún test existente.
- No toques archivos fuera de `TaskService.java`, `TaskController.java`, `TaskServiceTest.java` y
  `TaskControllerTest.java`.
- Al terminar, `mvn -q test` tiene que pasar completo.


[cost: 0% used · $0.30 left]
```

</details>


---

<sub>18s</sub>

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

<sub>18s</sub>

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

<sub>18s</sub>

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

<sub>18s</sub>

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

<sub>19s</sub>

### `rg`

**POR\_TITULO|findByTitleContainingIgnoreCase|GlobalExceptionHandler|SecurityFilterChain|/tasks/\\\*\\\***

`"POR_TITULO|findByTitleContainingIgnoreCase|GlobalExceptionHandler|SecurityFilterChain|/tasks/\*\*" (src\main\java)`

<details>
<summary>105 matches</summary>

```
[grep content: 40 matches across 13 file(s) under C:/Users/kalrm/taskflow-copilot-katzlario/src/main/java/com/taskflow; delimited groups]

exception/UsernameAlreadyExistsException.java (1 match(es)):
  3- /**
  4-  * UsernameAlreadyExistsException — se lanza al registrar (POST /auth/register) un username que YA
  5:  * existe. El GlobalExceptionHandler la mapea a 409 Conflict: el request está bien formado, pero
  6-  * choca con el estado actual del recurso (username único).
  7-  *

service/TaskService.java (2 match(es)):
  137-             throw new TaskValidationException("El parámetro 'q' es obligatorio.");
  138-         }
  139:         return repository.findByTitleContainingIgnoreCase(q.strip()).stream()
  140:                 .sorted(TaskOrders.POR_TITULO)
  141-                 .toList();
  142-     }

advice/GlobalExceptionHandler.java (2 match(es)):
  20- 
  21- /**
  22:  * GlobalExceptionHandler — el INTERCEPTOR GLOBAL de excepciones de la API. Centraliza en un solo
  23-  * lugar lo que sin él queda disperso: el 404 a mano en cada controller, el 400 default feo de Boot,
  24-  * y la TaskValidationException dando 500.
  40-  */
  41- @RestControllerAdvice
  42: public class GlobalExceptionHandler {
  43- 
  44-     /** 404 — recurso inexistente. Un solo handler para las dos excepciones de "no encontrado". */

config/SecurityConfig.java (20 match(es)):
  22- import org.springframework.security.web.AuthenticationEntryPoint;
  23- import org.springframework.security.web.access.AccessDeniedHandler;
  24: import org.springframework.security.web.SecurityFilterChain;
  25- import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
  26- 
  28-  * SecurityConfig — la configuración de seguridad de la API. Reemplaza CADA default de
  29-  * spring-boot-starter-security:
  30:  *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
  31-  *     WebSecurityConfigurerAdapter MURIÓ en Spring Security 6, los tutoriales viejos no compilan);
  32-  *   - el usuario en memoria -> la tabla users (vía JpaUserDetailsService);
  48- 
  49-     /**
  50:      * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
  51-      * anyRequest().authenticated() SIEMPRE al final (declararlo antes de un permitAll ->
  52-      * IllegalStateException y la app NI ARRANCA).
  53-      */
  54-     @Bean
  55:     public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
  56-         http
  57-                 // CSRF deshabilitado: protege apps con SESIÓN/cookies (un atacante forja requests que

exception/ProjectNotFoundException.java (1 match(es)):
  3- /**
  4-  * ProjectNotFoundException — se lanza cuando se busca un proyecto por id y NO existe. El
  5:  * GlobalExceptionHandler la mapea a 404, en el MISMO handler que TaskNotFoundException (un solo
  6-  * @ExceptionHandler con dos tipos).
  7-  *

repository/TaskRepository.java (5 match(es)):
  33- 
  34-     /** LIKE case-insensitive: título que CONTIENE el fragmento (la BD hace el filtrado). */
  35:     List<Task> findByTitleContainingIgnoreCase(String fragment);
  36- 
  37-     /** El complemento de findByStatus: todas MENOS las de ese estado (Not). Sirve a "pendientes". */

exception/TaskValidationException.java (1 match(es)):
  7-  * Al ser checked, el compilador OBLIGA a quien la recibe a decidir qué hacer en vez de
  8-  * dejar que el programa reviente: declararla con throws y dejarla subir (el
  9:  * GlobalExceptionHandler la responde como 400) o capturarla y traducirla (TaskService.
  10-  * cambiarStatus la convierte en TaskStateException -> 422).
  11-  */

exception/TaskStateException.java (1 match(es)):
  3- /**
  4-  * TaskStateException — el request está BIEN FORMADO, pero el ESTADO del dominio no permite la
  5:  * operación. El GlobalExceptionHandler la mapea a 422 Unprocessable Entity.
  6-  *
  7-  * Por qué existe (decisión de diseño, 422 vs 400): "pasar a DONE una tarea sin

exception/TaskNotFoundException.java (1 match(es)):
  11-  *     Task t = repo.findById(id).orElseThrow(() -> new TaskNotFoundException(id));
  12-  *
  13:  * Guarda el id que no se encontró (útil para el mensaje y para el log). El GlobalExceptionHandler
  14-  * la mapea a un 404.
  15-  */

controller/TaskController.java (1 match(es)):
  39-  * proyecto exista al crear una tarea bajo su path).
  40-  *
  41:  * La checked TaskValidationException se declara con throws y SUBE al GlobalExceptionHandler (que la
  42-  * mapea a 400). No se atrapa aquí porque tiene un handler global esperándola: una excepción se
  43-  * maneja en la capa que PUEDE hacer algo con ella, y ésa es el advice.

service/TaskOrders.java (2 match(es)):
  31-                     Comparator.nullsLast(Comparator.naturalOrder()));
  32- 
  33:     /** POR_TITULO — orden alfabético por título, sin distinguir mayúsculas/minúsculas. */
  34:     public static final Comparator<Task> POR_TITULO =
  35-             Comparator.comparing(Task::getTitle, String.CASE_INSENSITIVE_ORDER);
  36- 

service/ReportService.java (2 match(es)):
  76-     /**
  77-      * Buscar por título: las tareas cuyo título CONTIENE q, sin distinguir mayúsculas.
  78:      * derived: el LIKE lo hace la BD (findByTitleContainingIgnoreCase); viajan menos filas que traer todo y filtrar en memoria.
  79-      */
  80-     public List<Task> buscarPorTitulo(String q) {
  81:         return repo.findByTitleContainingIgnoreCase(q);
  82-     }
  83- 

security/JwtAuthenticationFilter.java (1 match(es)):
  25-  *
  26-  * Contraste clave: este filtro corre ANTES del DispatcherServlet, así que el
  27:  * @ControllerAdvice (GlobalExceptionHandler) NO ve las excepciones que aquí se lancen. Por eso un token
  28-  * corrupto se atrapa AQUÍ con try/catch y se responde 401 a mano — si no, el parser lanzaría y el
  29-  * usuario vería un 500 en vez del 401 que corresponde.

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>28s</sub>

### `rg`

**searchTasks|@GetMapping\\("/tasks/search"\\)|buscarPorTitulo|findByTitleContainingIgnoreCase|POR\_TITULO|@Test|addFilters|param\\("q"|SecurityFilterChain|anyRequest\\(\\)\\.authenticated|TaskValidationException**

`"searchTasks|@GetMapping\("/tasks/search"\)|buscarPorTitulo|findByTitleContainingIgnoreCase|POR_TITULO|@Test|addFilters|param\("q"|SecurityFilterChain|anyRequest\(\)\.authenticated|TaskValidationException" (src\main\java\com\taskflow\controller\TaskController.java, src\main\java\com\taskflow\service\TaskService.java, src\test\java\com\taskflow\unit\BusquedaTareasServiceTest.java, src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java, src\main\java\com\taskflow\config\SecurityConfig.java)`

<details>
<summary>129 matches</summary>

```
[grep content: 65 matches across 5 file(s) under C:/Users/kalrm/taskflow-copilot-katzlario/src; delimited groups]

main/java/com/taskflow/config/SecurityConfig.java (22 match(es)):
  23- import org.springframework.security.web.access.AccessDeniedHandler;
  24: import org.springframework.security.web.SecurityFilterChain;
  25- import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
  29-  * spring-boot-starter-security:
  30:  *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
  31-  *     WebSecurityConfigurerAdapter MURIÓ en Spring Security 6, los tutoriales viejos no compilan);
  49-     /**
  50:      * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
  51:      * anyRequest().authenticated() SIEMPRE al final (declararlo antes de un permitAll ->
  52-      * IllegalStateException y la app NI ARRANCA).
  54-     @Bean
  55:     public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
  56-         http
  63-                 // un OPTIONS de preflight, ese OPTIONS no lleva token, cae en
  64:                 // anyRequest().authenticated() -> 401, y el navegador cancela la peticion real.
  65-                 // El sintoma que ve quien programa el front es un error de CORS que no menciona
  89-                         // test de un despliegue (curl http://<host>:8080/info). Sin esta línea
  90:                         // heredaría anyRequest().authenticated() -> 401 sin token, y el smoke test
  91-                         // no podría distinguir "no desplegado" de "desplegado y pidiendo login".
  95-                         // Todo lo demás exige autenticación (sin token -> 401).
  96:                         .anyRequest().authenticated())
  97-                 // Stateless: el servidor no guarda sesión; cada request se autoexplica con su token.

test/java/com/taskflow/slice/BusquedaTareasControllerTest.java (9 match(es)):
  3- import com.taskflow.controller.TaskController;
  4: import com.taskflow.exception.TaskValidationException;
  5- import com.taskflow.model.Priority;
  25- @WebMvcTest(TaskController.class)
  26: @AutoConfigureMockMvc(addFilters = false)
  27- class BusquedaTareasControllerTest {
  40- 
  41:     @Test
  42-     void buscarTareas_conCoincidencias_devuelve200ConIdsYTitulos() throws Exception {
  43:         when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
  44-                 tarea(9L, "Documentar la API con Swagger"),
  46- 
  47:         mockMvc.perform(get("/tasks/search").param("q", "api"))
  48-                 .andExpect(status().isOk())
  54- 
  55:     @Test
  56-     void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {
  57:         when(taskService.buscarPorTitulo(null))
  58:                 .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));
  59- 
  64- 
  65:     private Task tarea(Long id, String titulo) throws TaskValidationException {
  66-         return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);

main/java/com/taskflow/controller/TaskController.java (8 match(es)):
  7- import com.taskflow.exception.TaskNotFoundException;
  8: import com.taskflow.exception.TaskValidationException;
  9- import com.taskflow.mapper.TaskMapper;
  40-  *
  41:  * La checked TaskValidationException se declara con throws y SUBE al GlobalExceptionHandler (que la
  42-  * mapea a 400). No se atrapa aquí porque tiene un handler global esperándola: una excepción se
  76-             description = "Busca en todos los proyectos títulos que contengan el texto indicado, sin distinguir mayúsculas.")
  77:     @GetMapping("/tasks/search")
  78:     public List<TaskResponse> searchTasks(@RequestParam(name = "q", required = false) String q)
  79:             throws TaskValidationException {
  80:         return taskService.buscarPorTitulo(q).stream()
  81-                 .map(TaskMapper::aResponse)
  122-                                                    @Valid @RequestBody TaskRequest request)
  123:             throws TaskValidationException {
  124-         projectService.buscarPorId(projectId)
  139-                                    @Valid @RequestBody TaskRequest request)
  140:             throws TaskValidationException {
  141-         Task actualizada = taskService.reemplazar(id, request);

main/java/com/taskflow/service/TaskService.java (10 match(es)):
  5- import com.taskflow.exception.TaskStateException;
  6: import com.taskflow.exception.TaskValidationException;
  7- import com.taskflow.mapper.TaskMapper;
  25-  *     cambiarStatus.
  26:  *   - cambiarStatus TRADUCE la checked TaskValidationException que lanza setStatus a la unchecked
  27-  *     TaskStateException -> el advice la mapea a 422. Sin tocar el dominio.
  46-      */
  47:     public Task crear(TaskRequest request, Long projectId) throws TaskValidationException {
  48-         Task nueva = TaskMapper.aEntidadNueva(request, projectId);
  55-      */
  56:     public Task reemplazar(Long id, TaskRequest request) throws TaskValidationException {
  57-         Task actual = repository.findById(id)
  74-      * Cambia el estado (PATCH): busca la tarea (404 si no existe) y aplica setStatus, que puede lanzar
  75:      * la CHECKED TaskValidationException por la regla "no DONE sin assignee". La CAPTURA y la TRADUCE
  76-      * a la unchecked TaskStateException -> el advice la mapea a 422. El dominio (setStatus) no se toca.
  82-             task.setStatus(nuevoStatus);
  83:         } catch (TaskValidationException e) {
  84-             throw new TaskStateException(e.getMessage());
  134-     /** Busca tareas por fragmento de título, ignorando mayúsculas y ordenando alfabéticamente. */
  135:     public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
  136-         if (q == null || q.strip().isEmpty()) {
  137:             throw new TaskValidationException("El parámetro 'q' es obligatorio.");
  138-         }
  139:         return repository.findByTitleContainingIgnoreCase(q.strip()).stream()
  140:                 .sorted(TaskOrders.POR_TITULO)
  141-                 .toList();

test/java/com/taskflow/unit/BusquedaTareasServiceTest.java (16 match(es)):
  2- 
  3: import com.taskflow.exception.TaskValidationException;
  4- import com.taskflow.model.Priority;
  31- 
  32:     @Test
  33:     void buscarPorTitulo_ordenaPorTitulo() throws TaskValidationException {
  34-         Task zebra = tarea(1L, "Zebra");
  35-         Task alfa = tarea(2L, "Alfa");
  36:         when(repository.findByTitleContainingIgnoreCase("a")).thenReturn(List.of(zebra, alfa));
  37- 
  38-         assertEquals(List.of(2L, 1L),
  39:                 service.buscarPorTitulo("a").stream().map(Task::getId).toList());
  40-     }
  41- 
  42:     @Test
  43:     void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
  44:         when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());
  45- 
  46:         assertEquals(List.of(), service.buscarPorTitulo("  api "));
  47- 
  48:         verify(repository).findByTitleContainingIgnoreCase("api");
  49-     }
  50- 
  51:     @Test
  52:     void buscarPorTitulo_consultaNulaOVacia_lanzaExcepcionSinConsultarRepositorio() {
  53:         assertThrows(TaskValidationException.class, () -> service.buscarPorTitulo(null));
  54:         assertThrows(TaskValidationException.class, () -> service.buscarPorTitulo("   "));
  55- 
  56:         verify(repository, never()).findByTitleContainingIgnoreCase(org.mockito.ArgumentMatchers.any());
  57-     }
  58- 
  59:     private Task tarea(Long id, String titulo) throws TaskValidationException {
  60-         return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>28s</sub>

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


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>37s</sub>

### Copilot

| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
|---|---|---|---|---|---|
| 1 | Sugerencia | `BusquedaTareasControllerTest.java:25-26, 55-62` | Tests que prueban algo | Los tests requeridos están cubiertos. No se prueban algunos resultados de la tabla de la especificación: consulta sin coincidencias (`200 []`), consulta con solo espacios vía HTTP y acceso sin token (`401`). `addFilters = false` excluye la comprobación de seguridad en este slice. | Añadir pruebas para esos resultados si se busca cubrir también todos los ejemplos de la especificación. |

**Casos sin test:** `q=API` con los mismos resultados que `q=api`; `q=zzz` → `200 []`; `q` con espacios → `400` uniforme desde HTTP; petición sin token → `401`.

Veredicto: APROBADO

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
