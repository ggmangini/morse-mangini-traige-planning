# `/session-sync` — Sincronización determinista hacia Jira

## Objetivo

Reconciliar el estado aprobado del workspace local hacia Jira Cloud Free protegiendo trabajo activo, dashboards, etiquetas externas y tolerando fallos parciales con checkpointing por ticket.

## Precondiciones

- Cambios en estado `approved` (o `updated`/`deprecated` listos para sincronizar) en `triage/graph.yaml`.
- Conexión válida previamente comprobada con `plan-cli check-auth --project <KEY>` y `project.yaml`/`jira-schema.json` presentes.

## Agentes y skills

- Ejecutor determinista: `plan-cli sync` (no requiere agente semántico).
- HITL obligatorio para colisiones de estado en tickets `In Progress` o `Done`.

## Secuencia determinista obligatoria

1. Confirmar que el lote fue aprobado mediante `/session-triage` y HITL. No sincronizar nodos en estado `draft` o `conflict`.
2. Ejecutar el motor de sincronización:
   ```bash
   plan-cli sync --project <KEY>
   ```
   El comando ejecuta en orden interno:
   - **Pre-check HITL de estado vivo**: consulta el estado en Jira de nodos con `jira_key != null` pendientes (`updated`/`deprecated`). Si un ticket está en categoría `In Progress` o `Done`, pausa y solicita decisión humana por ticket:
     1. Actualizar descripción + comentario de alerta.
     2. Crear nueva Story de ajuste enlazada con `Relates to`.
     3. Descartar cambio.
     En modo no interactivo se pueden pasar resoluciones explícitas con `--resolve <NODE=1|2|3|ACTION>`.
   - **Esquema propuesto**: aplica primero `proposed_schema` solo en ítems con `approved: true` y refresca `triage/jira-schema.json`.
   - **Pasada 1**: ordena nodos top-down según jerarquía; crea o actualiza tickets convirtiendo Markdown enriquecido → ADF, mapeando Story Points al field ID dinámico y haciendo merge seguro de etiquetas (preserva `harness:blocked` y etiquetas externas). Para `deprecated`: transición a `Cancelled / Won't Do`, Story Points `0` y comentario ADF de justificación; nunca borra tickets. Guarda checkpoint inmediato en `graph.yaml` tras cada ticket (`jira_key`, `status: synced`, `content_hash`).
   - **Pasada 2**: reconcilia `issuelinks` (elimina obsoletos, crea faltantes, elimina `Blocks` de cancelados), marca `synced: true` y actualiza `last_sync`.
3. Si el proceso falla a mitad de la Pasada 1, informar el ticket fallido. Al reintentar, el checkpoint evita duplicar los tickets ya sincronizados.
4. Presentar al humano el resumen: creados, actualizados, deprecados, links eliminados/creados y `last_sync`.

## Postcondiciones

- Jira refleja el grafo local aprobado.
- `graph.yaml` con nodos `status: synced`, `jira_key`, `content_hash` y `last_sync` actualizados.
- `triage/jira-schema.json` refrescado si se aplicó esquema propuesto.

## Restricciones

- Prohibido llamar a Jira directamente o mediante integraciones externas; toda lectura/escritura pasa exclusivamente por `plan-cli sync` (que usa el cliente HTTP interno del CLI).
- No overwritar tickets `In Progress`/`Done` sin decisión HITL.
- No eliminar tickets en Jira bajo ninguna circunstancia.
- No borrar etiquetas externas ni `harness:blocked` durante el merge.
