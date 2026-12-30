# `/session-sync` — Sincronización determinista hacia Jira

## Objetivo

Reconciliar el estado aprobado del workspace local hacia Jira Cloud Free protegiendo trabajo activo, dashboards, etiquetas externas y tolerando fallos parciales con checkpointing por ticket.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- Cambios en estado `approved` (o `updated`/`deprecated` listos para sincronizar) en `triage/graph.yaml`.
- Conexión válida previamente comprobada con `plan-cli check-auth --project <KEY>` y `project.yaml`/`jira-schema.json` presentes.

## Subagentes y ejecutor

- Ejecutor determinista: `plan-cli sync` (no requiere subagente semántico; no se invoca ningún `task` de agente en el camino normal).
- **Contrato de subagentes:** ningún subagente puede ejecutar `plan-cli sync` ni `plan-cli review --mode approve-file`; el orquestador ejecuta únicamente los comandos deterministas y la resolución HITL con el usuario. Si se delegara un `task` de lectura, debe ser solo para consultar artefactos, nunca para escribir Jira ni aprobar el lote.
- HITL obligatorio para colisiones de estado en tickets `In Progress` o `Done`.

## Secuencia determinista obligatoria

1. Confirmar que el lote fue aprobado mediante `/session-triage`, `/session-plan`, `/session-review` y HITL. No sincronizar nodos en estado `draft` o `conflict`.
   - **Puerta obligatoria de calidad:** ejecutar `plan-cli lint-specs --project <KEY> --non-interactive --json` antes de sincronizar. Todo error debe corregirse en el mismo turno (reinvocando al subagente correspondiente) antes de aprobar/sincronizar; los warnings se resumen al usuario en lenguaje natural con `question` o se corrigen si son *scope bleed* obvio en borradores. Verificar Contract Matrix First (5 columnas obligatorias), regla mecánica de gaps y DoD aislado al nodo.
2. Ejecutar el motor de sincronización:
   ```bash
   plan-cli sync --project <KEY> --non-interactive --json
   ```
   El comando ejecuta en orden interno:
   - **Pre-check HITL de estado vivo**: consulta el estado en Jira de nodos con `jira_key != null` pendientes (`updated`/`deprecated`). Si un ticket está en categoría `In Progress` o `Done`, pausa y solicita decisión humana por ticket:
     1. Actualizar descripción + comentario de alerta.
     2. Crear nueva Story de ajuste enlazada con `Relates to`.
     3. Descartar cambio.
     En OpenCode, recoger la decisión por ticket con la herramienta `question` (la `bash` de OpenCode no es TTY interactivo) y pasarla explícitamente con `--resolve <NODE=1|2|3|ACTION>` en la ejecución del CLI. **Regla de UX para `question`:** explica el caso en lenguaje natural y di qué efecto real tiene cada opción en Jira; no muestres al usuario nombres de propiedades ni flags (nada de `status_category`, `collision.options`, `--resolve` ni fragmentos JSON). Ejemplo: «El ticket PRJ-12 ya está en curso en Jira. ¿Qué prefieres hacer con el cambio que preparamos? 1) Actualizarlo y dejar un comentario avisando al equipo, 2) Crear un ticket aparte con el ajuste pendiente sin tocar el que está en curso, o 3) Descartar el cambio local y dejar Jira tal como está.» Sin TTY/prompts el CLI devuelve JSON con `status: "collisions_detected"` y `exitCode=2`:
     ```bash
     plan-cli sync --project <KEY> --resolve <NODE>=<1|2|3> --non-interactive --json
     ```
   - **Esquema propuesto**: aplica primero `proposed_schema` solo en ítems con `approved: true`, crea/conecta estados y refresca `triage/jira-schema.json`.
   - **Sprints (nunca inicia/cierra sprints)**: crea sprints `future` planificados (`pending_action: create`) y actualiza (`pending_action: update`) sin enviar transiciones operativas ni sobrescribir el estado vivo en el PUT. Las fechas solo se envían si `date_mode != undated` o el sprint tiene `date_override: true`. Sprints `closed` no se tocan.
   - **Eliminación HITL de sprints futuros**: si un sprint tiene `pending_action: delete`, el CLI exige confirmación explícita por sprint:
     ```bash
     plan-cli sync --project <KEY> --confirm-delete-sprint <jiraId|SP-ID>
     ```
     En OpenCode, antes de confirmar pregunta con `question` en lenguaje natural: «El sprint futuro "PRJ Sprint 1" está marcado para eliminarse y hoy tiene 0 tickets. Voy a mover sus tickets al Backlog y después lo borraré en Jira. ¿Confirmas que quieres eliminarlo?». Explica que si cancela, el sprint se queda intacto en Jira. No menciones flags ni propiedades en la pregunta. Sin confirmación devuelve JSON con `status: "sprint_deletions_confirmation_required"` y `exitCode=2`. Solo se elimina si el sprint vivo en Jira sigue en estado `future`; primero mueve sus tickets al Backlog y luego ejecuta el DELETE. Nunca elimina un sprint `active` o `closed`.
   - **Movimiento de tickets**: mueve tickets sincronizados a su sprint destino en lotes de máximo 50 issues y mueve a Backlog los tickets sin sprint, `deprecated` o cuyo sprint se elimina. Epic/Feature nunca se mueven a sprints.
   - **Pasada 1**: ordena nodos top-down según jerarquía; crea o actualiza tickets convirtiendo Markdown enriquecido → ADF, mapeando Story Points al field ID dinámico y haciendo merge seguro de etiquetas (preserva `harness:blocked` y etiquetas externas). Solo Epic/Feature envían fechas Timeline (`Start date`/`duedate`) y únicamente si `jira-schema.json` declara el campo permitido para ese issue type; Story/Task/Bug nunca envían fechas. Para `deprecated`: transición a `Cancelled / Won't Do`, Story Points `0` y comentario ADF de justificación; nunca borra tickets. Guarda checkpoint inmediato en `graph.yaml` tras cada ticket (`jira_key`, `status: synced`, `content_hash`).
   - **Pasada 2**: reconcilia `issuelinks` (elimina obsoletos, crea faltantes, elimina `Blocks` de cancelados), marca `synced: true` y actualiza `last_sync`.
3. Si el proceso falla a mitad de la Pasada 1, informar el ticket fallido. Al reintentar, el checkpoint evita duplicar los tickets ya sincronizados.
4. Presentar al humano el resumen: creados, actualizados, deprecados, links eliminados/creados, estados conectados y `last_sync`.

## Reporte final obligatorio

Incluir una sección `Subagentes ejecutados`:
- `task`: ninguno (no aplica; ejecutor único = `plan-cli sync`).
- Artefactos: `triage/graph.yaml` actualizado con nodos `synced`, `jira_key`, `content_hash`, `last_sync`; `triage/jira-schema.json` refrescado si se aplicó esquema.

## Postcondiciones

- Jira refleja el grafo local aprobado.
- `graph.yaml` con nodos `status: synced`, `jira_key`, `content_hash` y `last_sync` actualizados.
- `triage/jira-schema.json` refrescado si se aplicó esquema propuesto.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.

- Prohibido llamar a Jira directamente o mediante integraciones externas; toda lectura/escritura pasa exclusivamente por `plan-cli sync` (que usa el cliente HTTP interno del CLI).
- No overwritar tickets `In Progress`/`Done` sin decisión HITL explícita.
- No eliminar tickets en Jira bajo ninguna circunstancia.
- No borrar etiquetas externas ni `harness:blocked` durante el merge.
- Ningún subagente puede ejecutar `plan-cli sync` ni `plan-cli review --mode approve-file` / `--approve-all`.
