---
name: harness-classifier
description: Contrato literal de etiquetas harness y workstream para clasificar tickets por tipo de objeto.
---

# Skill `harness-classifier`

## Contrato literal e inalterable de etiquetas `harness:`

El CLI de ejecución `harness` interpreta estas etiquetas con significados exactos. La planeación no puede redefinirlas ni inventar variantes.

| Etiqueta | Significado funcional exacto | Objetos permitidos |
| --- | --- | --- |
| `harness:ready` | "este ticket está listo para que el CLI lo tome". `harness list` solo muestra los que la tienen; `harness scan <padre>` solo incorpora hijos que la tienen y avisa omitidos. | Epic, Feature, Story, Task, Bug, Sub-task según el contrato por objeto. |
| `harness:dev` | "Task de desarrollo normal". Es el comportamiento por defecto si una `Task` no tiene `spike` ni `design`. | Task; opcionalmente Bug. |
| `harness:design` | "Task de diseño" (componentes visuales, especificaciones, assets, referencias). | Task. |
| `harness:spike` | "Task de investigación / spike" (alcance, hallazgos, riesgos, recomendación, estimación; solo lectura/investigación, no modifica código de producto). | Task. |
| `harness:architecture` | "Epic base de arquitectura del proyecto". Marca el Epic que `harness` usa como referencia arquitectónica. | **Únicamente** el Epic base de arquitectura del proyecto (**máximo 1 por proyecto**); NO se asigna a Epics funcionales/de producto. |

## Reglas de precedencia

1. **Precedencia funcional en Tasks:** `harness:spike` > `harness:design` > `harness:dev`.
   - Si una Task tiene varias etiquetas de tipo, se interpreta primero `spike`, luego `design`, luego `dev`.
   - La planeación debe normalizar y proponer **como máximo una** etiqueta de tipo por Task, eligiendo la de mayor precedencia.
   - Si una Task no tiene ninguna de las tres, el comportamiento asumido es `dev`; no es obligatorio añadir `harness:dev`.
2. **`harness:architecture` (exclusividad):** se asigna **únicamente al Epic base de arquitectura del proyecto** (máximo **1 Epic** por proyecto). Los Epics funcionales, de capacidad o de producto **no** llevan `harness:architecture`.
3. **`harness:blocked` (protección absoluta):** es una etiqueta operativa externa administrada por `harness`/operación. La planeación **nunca** debe proponerla, añadirla, quitarla ni sobrescribirla. Cualquier `harness:*` no listada arriba también es externa y debe preservarse intacta.
4. El merge seguro de etiquetas lo ejecuta exclusivamente `plan-cli sync`; nunca se reemplaza el array completo de etiquetas remotas.

## Contrato completo por objeto

| Objeto | Etiquetas `harness:` esperadas | Regla de `harness:ready` |
| --- | --- | --- |
| **Epic / Feature (contenedor)** | `harness:architecture` solo si es el Epic base de arquitectura (máximo 1 por proyecto) | No se decide por sí mismo: se reconcilia por **álgebra de contenedor**. Todos los hijos activos `harness:ready` y sin checkboxes/gaps propios abiertos → `harness:ready` (sin `harness:partial`). Algunos hijos listos y otros bloqueados → `harness:partial` (sin `harness:ready`). 0 hijos listos → ni `harness:ready` ni `harness:partial`. Un contenedor sin `harness:ready` **nunca** bloquea a hijos listos. |
| **Story** | Sin etiquetas de tipo adicionales | **SÍ lleva `harness:ready` por defecto** si cumple DoR y está autocontenida. |
| **Sub-task** (desarrollo) | Sin etiquetas de tipo adicionales | **SÍ lleva `harness:ready` por defecto** si cumple completitud técnica/DoR y es ejecutable por `harness`. |
| **Task** — desarrollo / diseño / investigación | Una de `harness:dev` / `harness:design` / `harness:spike` (precedencia `spike > design > dev`) | **SÍ lleva `harness:ready`** si está autocontenida y lista para ejecución. |
| **Task** — operativa manual / administrativa / gestión (`workstream:manual-config`, `workstream:management`, `workstream:ui-ux` fuera del CLI, etc.) | **Ninguna** etiqueta `harness:dev` / `harness:design` / `harness:spike` | **NO lleva `harness:ready`** (100% fuera del código; `harness` debe ignorarla). |
| **Bug** | Opcionalmente `harness:dev` | **SÍ lleva `harness:ready` por defecto** cuando tiene pasos reproducibles y resultado esperado claros. |

## Etiquetas de planeación y `workstream:*`

Las etiquetas de planeación son ignoradas por `harness` por diseño y conviven con las externas:

- Orden de ejecución: `independent`, `wave-1`, `wave-2`, ..., `wave-N` (las calcula `plan-cli plan`).
- Clasificación de trabajo no-código con `workstream:*`:
  - `workstream:management`: coordinación, negocio, seguimiento, decisiones.
  - `workstream:ui-ux`: diseño visual, especificaciones UX, investigación de interfaz (diseño humano fuera del CLI).
  - `workstream:manual-config`: configuración manual en Jira/entornos/terceros, tareas operativas no-código.
  - Otros `workstream:*` solo si el proyecto los define explícitamente.
- Los tickets con `workstream:management` o `workstream:manual-config` (y `workstream:ui-ux` cuando sea diseño humano fuera del CLI) **no deben llevar `harness:ready` ni `harness:dev`/`harness:design`/`harness:spike`**, aunque cumplan DoR; así `harness` los ignora por completo.

## Procedimiento de clasificación

1. Determinar el tipo real del objeto (`Epic`, `Feature`, `Story`, `Task`, `Bug`, `Sub-task`) y sus variantes.
2. Evaluar el DoR / completitud del alcance o capacidad. Para `Epic` y `Feature` verificar si existen gaps bloqueantes abiertos.
3. Asignar etiquetas de planeación: `workstream:*` cuando sea trabajo no-código y `wave-*`/`independent` según `graph.yaml`.
4. Asignar etiquetas `harness:` según el contrato por objeto:
   - Epic/Feature → `harness:architecture` solo si es el Epic base; `harness:ready`/`harness:partial` por álgebra de hijos activos (nunca propagar bloqueo de contenedor a hijos listos).
   - Story/Sub-task → `harness:ready` si cumple DoR/completitud técnica.
   - Task técnica → `spike`/`design`/`dev` + `harness:ready` si está lista. Task no-código `workstream:*` → ninguna etiqueta `harness:`.
   - Bug → `harness:ready` si es reproducible con resultado esperado claro; `harness:dev` opcional.
5. Verificar que no se haya tocado `harness:blocked` ni etiquetas externas.
6. Guardar la propuesta en `graph.yaml` (`labels.planning` y `labels.harness`) para revisión HITL; la escritura final en Jira ocurre solo vía `plan-cli sync`.
7. Ejecutar `plan-cli lint-specs --project <KEY> --non-interactive --json`; corregir todo error antes de proponer `harness:ready` y resumir warnings al orquestador.

## Prohibiciones

- No proponer `harness:blocked` ni eliminarla durante triage, revisión o sync.
- No asignar `harness:architecture` a Epics funcionales/de producto ni a más de un Epic por proyecto.
- No asignar `harness:spike`, `harness:design` o `harness:dev` a Story, Epic, Feature o Sub-task.
- No mantener `harness:ready` en un contenedor con hijos activos no listos o con gaps propios; no dejar `harness:partial` cuando todos los hijos están listos.
- No asignar `harness:ready`, `harness:dev`, `harness:design` ni `harness:spike` a Tasks operativas/manuales/de gestión `workstream:*`.
