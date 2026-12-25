# `/session-init` — Onboarding y configuración del proyecto

## Objetivo

Dar de alta un proyecto aislado en el workspace local, validar conectividad y esquema real de Jira Cloud Free, y crear la línea base (`project.yaml`, `triage/jira-schema.json` y `triage/graph.yaml`) para proyecto nuevo o existente.

## Precondiciones

- Workspace inicializado con `plan-cli setup` (`.opencode/` instalado y `.env` configurado localmente).
- `project_key` existente en Jira.

## Agentes y skills

- Skill: `jira-package-mapper`.
- HITL: confirmación de paquete, mapeo de estados, parámetros de sprint y ruta A/B.

## Secuencia determinista obligatoria

1. Verificar workspace y credenciales:
   ```bash
   plan-cli setup
   plan-cli check-auth --project <KEY>
   ```
   Si falla autenticación, proyecto inexistente o un permiso crítico, detener el flujo mostrando el error exacto. No continuar con credenciales inválidas.
2. Descargar el esquema real de Jira:
   ```bash
   plan-cli pull-schema --project <KEY>
   ```
   Esto genera `projects/<KEY>/triage/jira-schema.json` con issue types, custom fields (Story Points dinámico), estados con `statusCategory` y link types.
3. Cargar el skill `jira-package-mapper` y revisar el esquema contra los paquetes base (`scrum-standard`, `product-feature`, `maintenance-support`). Sugerir tipos, jerarquía, relaciones, estados y elementos faltantes para `proposed_schema`.
4. Ejecutar el wizard HITL de configuración:
   ```bash
   plan-cli init --project <KEY>
   ```
   El wizard solicita y valida:
   - Selección de paquete base.
   - Mapeo de estados reales de `jira-schema.json` + estados del preset (categorías `To Do` / `In Progress` / `Done` y estado de deprecación, incluyendo `Cancelled / Won't Do` aunque todavía no exista en Jira).
   - Parámetros de sprints (`duration_weeks`, `velocity_points`, `developers_count`).
   - Elección **Proyecto Nuevo (Ruta A)** vs **Proyecto Existente (Ruta B)**.
   - Si faltan estados del preset en Jira, el wizard pregunta si desea aprobarlos de inmediato (`approved: true`) y los registra en `graph.yaml -> proposed_schema.statuses`.
5. Ejecutar la ruta elegida:
   - **Ruta A — Proyecto Nuevo:** `plan-cli init` crea `project.yaml`, `docs/`, `backlog/`, `triage/reports/` y `triage/graph.yaml` con los estados faltantes propuestos. Si el humano aprobó estados/tipos/links en `proposed_schema` (`approved: true`), aplicarlos directamente desde el onboarding con:
     ```bash
     plan-cli init --project <KEY> --apply-schema
     # o, tras el init:
     plan-cli sync --project <KEY>
     ```
     Esto crea los estados faltantes en Jira, los conecta al workflow activo con transiciones globales, crea tipos/links aprobados y refresca `triage/jira-schema.json`.
     Si la conexión del workflow falla, los estados pendientes permanecen en `proposed_schema.statuses` para reintentar con:
     ```bash
     plan-cli apply-schema --project <KEY>
     # o plan-cli sync --project <KEY>
     ```
   - **Ruta B — Proyecto Existente:** descargar todos los tickets existentes con parent, etiquetas e issuelinks:
     ```bash
     plan-cli pull --all --project <KEY>
     ```
     Esto escribe `backlog/<LOCAL_ID>.md` sin fecha y puebla `triage/graph.yaml` con `jira_key`, `content_hash`, relaciones y `sources: []`. Indicar al usuario continuar obligatoriamente con `/session-audit` antes de crear nuevos tickets.
6. Registrar hallazgos y confirmar al humano las rutas de `project.yaml`, `jira-schema.json` y `graph.yaml`.

## Postcondiciones

- `projects/<KEY>/project.yaml`, `triage/jira-schema.json` y `triage/graph.yaml` inicializados.
- En Ruta B, advertencia visible de continuar con `/session-audit`.

## Restricciones

- No realizar llamadas directas a Jira ni usar integraciones externas; toda comunicación pasa por `plan-cli check-auth`, `pull-schema`, `init`, `pull` y `sync`.
- No hardcodear IDs de campos ni nombres de estados.
- No marcar `approved: true` sin aprobación humana.
