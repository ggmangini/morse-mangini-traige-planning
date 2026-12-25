---
name: harness-classifier
description: Contrato literal de etiquetas harness y workstream para clasificar tickets.
---

# Skill `harness-classifier`

## Contrato literal e inalterable de etiquetas `harness:`

El CLI de ejecución `harness` interpreta estas etiquetas con significados exactos. La planeación no puede redefinirlas ni inventar variantes.

| Etiqueta | Significado funcional exacto | Objetos permitidos |
| --- | --- | --- |
| `harness:ready` | "este ticket está listo para que el CLI lo tome". `harness list` solo muestra los que la tienen; `harness scan <padre>` solo incorpora hijos que la tienen y avisa omitidos. | Epic, Story, Task, Bug, Sub-task (cuando cumple DoR) |
| `harness:dev` | "Task de desarrollo normal". Es el comportamiento por defecto si una `Task` no tiene `spike` ni `design`. | Task; opcionalmente Bug |
| `harness:design` | "Task de diseño" (componentes visuales, especificaciones, assets, referencias). | Task |
| `harness:spike` | "Task de investigación / spike" (alcance, hallazgos, riesgos, recomendación, estimación; solo lectura/investigación, no modifica código de producto). | Task |
| `harness:architecture` | "Epic base de arquitectura del proyecto". Marca el Epic que `harness` usa como referencia arquitectónica. | **Únicamente** el Epic base de arquitectura del proyecto (**máximo 1 por proyecto**); NO se asigna a Epics funcionales/de producto. |

## Precedencia y reglas de asignación

1. **Precedencia funcional en Tasks:** `harness:spike` > `harness:design` > `harness:dev`.
   - Si una Task tiene varias etiquetas de tipo, se interpreta primero `spike`, luego `design`, luego `dev`.
   - La planeación debe normalizar y proponer **como máximo una** etiqueta de tipo por Task, eligiendo la de mayor precedencia.
   - Si una Task no tiene ninguna de las tres, el comportamiento asumido es `dev`; no es obligatorio añadir `harness:dev`.
2. **`harness:ready`:** se propone **marcada por defecto únicamente cuando el ticket cumple íntegramente su DoR** y el humano la confirma o desmarca en la validación HITL. Si falta DoR, no se propone.
3. **`harness:architecture` (exclusividad):** se asigna **únicamente al Epic base de arquitectura del proyecto** (como máximo **1 Epic** por proyecto). Los Epics funcionales o de producto normales **no** llevan `harness:architecture`.
4. **Trabajo humano no-código con `workstream:*`:** los tickets clasificados con `workstream:management` o `workstream:manual-config` (y `workstream:ui-ux` cuando sea diseño humano fuera del CLI) **no deben llevar `harness:ready` ni `harness:dev`/`harness:design`/`harness:spike`**, aunque cumplan DoR. Esto es intencional para que el CLI de ejecución `harness` los ignore.
5. Por objeto:
   - **Epic:** `harness:architecture` solo si es el Epic base de arquitectura (máximo 1 por proyecto); los Epics funcionales/de producto no lo llevan. `harness:ready` solo si cumple DoR y no es trabajo humano no-código `workstream:*`.
   - **Story / Sub-task:** `harness:ready` si cumple DoR y no es trabajo humano no-código `workstream:*` (otras etiquetas de tipo no cambian su comportamiento; no asignarlas).
   - **Task:** `harness:ready` y una de `harness:dev` / `harness:design` / `harness:spike` (o ninguna → `dev`) solo cuando es trabajo apto para `harness`; si tiene `workstream:management`, `workstream:manual-config` o `workstream:ui-ux` humano fuera del CLI, no lleva ninguna etiqueta `harness:`.
   - **Bug:** `harness:ready` si cumple DoR y no es trabajo humano no-código `workstream:*`; puede llevar `harness:dev`, pero su comportamiento se define por ser Bug.
6. **Prohibición absoluta:** `harness:blocked` es una etiqueta operativa externa administrada por `harness`/operación. La planeación **nunca** debe proponerla, añadirla, quitarla ni sobrescribirla. Cualquier `harness:*` no listada arriba también es externa y debe preservarse intacta.
7. El merge seguro de etiquetas lo ejecuta exclusivamente `plan-cli sync`; nunca se reemplaza el array completo de etiquetas remotas.

## Etiquetas de planeación y `workstream:*`

Las etiquetas de planeación son ignoradas por `harness` por diseño y conviven con las externas:

- Orden de ejecución: `independent`, `wave-1`, `wave-2`, ..., `wave-N` (las calcula `plan-cli plan`; no inventarlas manualmente si el plan las recalcula).
- Clasificación de trabajo no-código con `workstream:*`:
  - `workstream:management`: coordinación, negocio, seguimiento, decisiones.
  - `workstream:ui-ux`: diseño visual, especificaciones UX, investigación de interfaz (diseño humano fuera del CLI).
  - `workstream:manual-config`: configuración manual en Jira/entornos/terceros, tareas operativas no-código.
  - Otros `workstream:*` solo si el proyecto los define explícitamente.
- Los tickets con `workstream:management` o `workstream:manual-config` (y `workstream:ui-ux` cuando sea diseño humano fuera del CLI) **no deben llevar `harness:ready` ni `harness:dev`/`harness:design`/`harness:spike`**, aunque cumplan DoR; así `harness` los ignora por completo.

Para trabajo de discovery/arquitectura/UI se recomienda modelar `Task` con `harness:spike`, `harness:design`, `workstream:*` y Epic con `harness:architecture` desde el día 1.

## Procedimiento de clasificación

1. Determinar el tipo real del objeto (`Epic`, `Feature`, `Story`, `Task`, `Bug`, `Sub-task`).
2. Evaluar el DoR del ticket (skill `ears-criteria`).
3. Asignar etiquetas de planeación: `workstream:*` cuando sea trabajo no-código y `wave-*`/`independent` según `graph.yaml`.
4. Asignar etiquetas `harness:` permitidas según tipo y precedencia:
   - Epic → `harness:architecture` únicamente si es el Epic base de arquitectura del proyecto (máximo 1 por proyecto); los Epics funcionales/de producto no llevan `harness:architecture`. Añadir `harness:ready` si cumple DoR y no es trabajo humano no-código.
   - Task → si es trabajo humano no-código (`workstream:management`, `workstream:manual-config` o `workstream:ui-ux` fuera del CLI), no asignar ninguna etiqueta `harness:`; en caso contrario elegir `spike`/`design`/`dev` según contenido y añadir `harness:ready` si cumple DoR.
   - Story/Sub-task/Bug → solo `harness:ready` si cumple DoR y no es trabajo humano no-código (Bug puede `harness:dev`).
5. Verificar que no se haya tocado `harness:blocked` ni etiquetas externas.
6. Guardar la propuesta en `graph.yaml` (`labels.planning` y `labels.harness`) para revisión HITL; la escritura final en Jira ocurre solo vía `plan-cli sync`.

## Tabla de decisión rápida

| Tipo | Tipo harness permitido | `harness:ready` | `workstream:*` típico |
| --- | --- | --- | --- |
| Epic base de arquitectura | `harness:architecture` (máximo 1 por proyecto) | Sí, si DoR | No aplica |
| Epic funcional / producto | Ninguno (`harness:architecture` prohibido) | Sí, si DoR y no es no-código | No aplica |
| Story | Ninguno | Sí, si DoR y no es no-código | No aplica |
| Task código | `spike` / `design` / `dev` (uno) | Sí, si DoR | No aplica |
| Task/gestión no-código | Ninguno | **No** (aunque cumpla DoR) | `management`, `ui-ux`, `manual-config` |
| Bug | Opcional `dev` | Sí, si DoR y no es no-código | No aplica |
| Sub-task | Ninguno | Sí, si DoR y no es no-código | No aplica |

## Prohibiciones

- No proponer `harness:blocked` ni eliminarla durante triage, revisión o sync.
- No asignar `harness:architecture` a Epics funcionales/de producto ni a más de un Epic por proyecto.
- No asignar `harness:spike`, `harness:design` o `harness:dev` a Story, Epic o Sub-task.
- No asignar `harness:architecture` a objetos que no sean el Epic base de arquitectura.
- No asignar `harness:ready`, `harness:dev`, `harness:design` ni `harness:spike` a tickets con `workstream:management`, `workstream:manual-config` o `workstream:ui-ux` (diseño humano fuera del CLI), aunque cumplan DoR, para que `harness` los ignore.
- No marcar `harness:ready` por defecto en tickets con DoR incompleto.
