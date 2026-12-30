# `/session-init` — Onboarding y configuración del proyecto

## Objetivo

Dar de alta un proyecto aislado en el workspace local, validar conectividad y esquema real de Jira Cloud Free, y crear la línea base (`project.yaml`, `triage/jira-schema.json` y `triage/graph.yaml`) para proyecto nuevo o existente.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- Workspace inicializado con `plan-cli setup` (`.opencode/` instalado y `.env` configurado localmente).
- `project_key` existente en Jira.

## Subagentes y skills

- Este comando no requiere subagentes semánticos para ejecutar el onboarding; no se invoca ningún `task` de agente por defecto.
- Skill de apoyo: `jira-package-mapper`.
- HITL: confirmación de tipo de proyecto, estado de cancelación, capacidad del equipo, formato de nombres de sprints, decisión sobre sprints futuros existentes y ruta de trabajo. En cualquier `question`, habla en español natural y explica el efecto práctico de cada opción sin mostrar nombres crudos de propiedades ni flags.
- Si el usuario pide apoyo documental adicional, el orquestador debe delegar con la herramienta `task` al subagente `doc-analyst` (nunca asumir el análisis inline).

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
   El wizard solicita y valida (en lenguaje natural, sin exponer nombres de propiedades ni flags al usuario):
   - Tipo de proyecto y alcance del trabajo.
   - Qué estado real de Jira usar cuando un ticket se cancele o descarte.
   - Capacidad del equipo y duración de los sprints, explicando el efecto práctico de cada número.
   - Formato de nombres de los sprints: muestra el formato detectado en Jira y ejemplos reales (por ejemplo, «PRJ Sprint 1, PRJ Sprint 2, PRJ Sprint 3») y permite usar el detectado, usar el clásico «Sprint 1, Sprint 2...» o escribir uno propio. Nunca fija «Sprint {n}» en silencio si Jira usa otro formato.
   - Si existen sprints futuros en Jira (por ejemplo, el sprint vacío que Jira crea en tableros nuevos), pregunta explícitamente en español natural qué hacer con cada uno: reutilizarlo y ajustarlo al plan, dejarlo tal cual está en Jira o eliminarlo al sincronizar; indica cuántos tickets tiene hoy y qué fechas tendría.
   - Elección **Empezar desde cero (proyecto nuevo)** vs **Importar lo que ya existe en Jira (proyecto existente)**.
   - Si faltan estados del preset en Jira, pregunta si desea crearlos automáticamente al aplicar la configuración y los registra en `graph.yaml -> proposed_schema.statuses`.
   - En modo no interactivo (sin TTY) usar flags explícitos:
     ```bash
     plan-cli init --project <KEY> --package <package> --route <new|existing> \
       --deprecated-status "<estado>" --duration-weeks <N> --velocity <N> --devs <N> \
       --approve-schema --non-interactive --json
     ```
     Si faltan `--package` o `--route`, falla rápido informando flags faltantes y estados disponibles. Para reconfigurar un proyecto ya inicializado sin repetir el onboarding, usar `/session-setup` (`plan-cli setup --project <KEY> --inspect` o con flags de mutación).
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

## Reporte final obligatorio

Incluir una sección `Subagentes ejecutados`:
- `task`: ninguno (no aplica en `/session-init`; solo CLI determinista y wizard HITL).
- Artefactos: `project.yaml`, `triage/jira-schema.json`, `triage/graph.yaml` (y `pull_result` si aplica Ruta B).

## Postcondiciones

- `projects/<KEY>/project.yaml`, `triage/jira-schema.json` y `triage/graph.yaml` inicializados.
- En Ruta B, advertencia visible de continuar con `/session-audit`.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.

- No realizar llamadas directas a Jira ni usar integraciones externas; toda comunicación pasa por `plan-cli check-auth`, `pull-schema`, `init`, `pull`, `apply-schema` y `sync`.
- No hardcodear IDs de campos ni nombres de estados.
- No marcar `approved: true` sin aprobación humana.
- El orquestador no debe asumir roles de subagentes (análisis documental, diseño de backlog o dependencias) inline.
