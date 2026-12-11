# Proyecto final · Semana 3 · GitHub Copilot

> Plantilla del documento del proyecto final. Se copia a `semana3/README.md` de tu repo
> `taskflow-copilot-<tu-usuario>` y se llena **con datos de tu repo**: cada sección dice de dónde
> sale cada valor. Borra las líneas que empiezan con `>` cuando termines.

**Alumno:** Kevin Atzin Larios Ramirez · **Usuario de GitHub:** `katzlario`

## 1. Qué construí

> Marca **una** fila con `x` y borra las otras dos.

| | Feature | Especificación |
|---|---|---|
| [x] | `GET /tasks/search?q=` — buscar tareas por título | [`specs/search.md`](../specs/search.md) |

## 2. El pull request

- **URL del PR (mergeado):** `https://github.com/KatzLario/taskflow-copilot-katzlario/pull/5`
- **Commit del merge en `main`:** `36c68ef (HEAD -> main, origin/main, origin/HEAD) Merge pull request #5 from KatzLario/feature/search`
- **Comentarios de Copilot code review:** `0 comentarios en línea (Approval recommended; 1 comentario resumen en el PR)`

## 3. Cómo lo hice

> Una fila por paso. La columna «Evidencia» apunta a un archivo de esta carpeta o a un comando que
> cualquiera puede repetir.

| Paso | Qué hice | Evidencia |
|---|---|---|
| Rama y spec | `git switch -c feature/search` y copié la spec a `specs/` | `git log --oneline main..feature/search` (antes del merge) |
| Implementación | `copilot -p "/crear-endpoint-taskflow ..."` con `gpt-6-luna` | `semana3/sesion-implementacion.md` (tiene la línea `Skill "crear-endpoint-taskflow" loaded successfully`) |
| Revisión | agente `revisor` sobre `semana3/proyecto-final.diff` | `semana3/revision.md` (termina con `Veredicto: APROBADO`) |
| Tests | `mvn test` en verde | `Tests run: 84, Failures: 0, Errors: 0, Skipped: 0` |
| Comprobación REST | `verificar.ps1` con `casos-search.ps1` | sección 5 de este documento |
| Code review | Copilot en el PR | la pestaña *Files changed* del PR (`https://github.com/KatzLario/taskflow-copilot-katzlario/pull/5`) |

## 4. Qué hizo el agente y qué corregí yo

| # | Qué hizo mal el agente (archivo) | Quién lo detectó | Cómo quedó corregido |
|---|---|---|---|
| 1 | Faltaban pruebas slice/HTTP para búsqueda sin distinguir mayúsculas (`q=API`), consulta sin coincidencias (`q=zzz` → `200 []`), consulta con espacios (`400`) y acceso sin token (`401`) en `BusquedaTareasControllerTest.java` | `revisor` (`semana3/revision.md`) | Prompt de corrección (`semana3/correccion-revision.md`), se añadieron los casos en `BusquedaTareasControllerTest.java` y se creó `BusquedaTareasSeguridadTest.java` (commit `ec0ceda`) |

**Lo que el agente hizo bien a la primera** (una o dos líneas): La lógica principal de búsqueda y ordenamiento alfabético en `TaskService.java` y el endpoint `GET /tasks/search` en `TaskController.java` cumplieron la especificación desde la primera implementación sin requerir cambios de código productivo.

## 5. Comprobaciones REST

> Pega completa la salida de
> `pwsh -NoProfile -File .github/skills/verificar-taskflow/verificar.ps1` en la rama `main` después
> del merge (la última línea es `RESULTADO:`).

```text
Repositorio: C:\Users\kalrm\taskflow-copilot-katzlario
URL de la app: http://127.0.0.1:8080
Empaquetando con Maven (mvn -q package -DskipTests), tarda unos segundos...
App arrancando (PID 25176). Esperando a que /info responda...
App lista en 8 s.
[OK]    GET /tasks/overdue devuelve solo la tarea 7
[OK]    GET /tasks/unassigned devuelve las tareas 4 y 6
[OK]    GET /projects/1/summary
[OK]    GET /projects/2/summary
[OK]    GET /projects/3/summary
[OK]    GET /projects/99/summary responde 404
[OK]    GET /projects/1/summary sin token responde 401
[OK]    GET /tasks/search?q=api devuelve 9 y 5, en ese orden
[OK]    GET /tasks/search?q=API devuelve lo mismo (no distingue mayúsculas)
[OK]    GET /tasks/search?q=zzz devuelve 200 con []
[OK]    GET /tasks/search?q=(espacios) responde 400 con el mensaje de la spec
[OK]    GET /tasks/search sin q responde 400 con el mensaje de la spec
[OK]    GET /tasks/search sin token responde 401
App detenida (PID 25176).
[OK]    App apagada: el puerto 8080 ya no responde
RESULTADO: 14/14 OK
```

## 6. Créditos de la semana

> **De dónde sale cada número.** El total del mes: `https://github.com/settings/billing`, en el
> resumen por producto, el de Copilot (con **View details** ves el detalle). Los del proyecto final:
> la línea `AI Credits` que imprime cada `copilot -p` al terminar.

| Qué | AI credits |
|---|---|
| Usados en diciembre según github.com (incluye semanas anteriores si usaste Copilot antes) | `<número>` |
| Implementación con la skill (`AI Credits` del PF-2) | `<número>` |
| Revisión del `revisor` (`AI Credits` del PF-3) | `<número>` |
| Correcciones del PF-4 y del PF-6, si hubo (`AI Credits`) | `<número o 0>` |
