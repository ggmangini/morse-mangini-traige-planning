# `/session-plan` — Cálculo de olas y sprints sugeridos

## Objetivo

Calcular el orden óptimo de ejecución (`independent`, `wave-1..N`) y generar la propuesta de sprints respetando dependencias, velocidad y paralelismo, sin alterar el contenido de los tickets.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- `triage/graph.yaml` con nodos y relaciones `Blocks` definidos.
- `project.yaml` con `sprint_planning` configurado (`duration_weeks`, `velocity_points`, `developers_count`).

## Contrato de subagentes (obligatorio)

- El orquestador **tiene prohibido** ejecutar inline análisis de dependencias, detección de ciclos o cálculo de rebalanceo de sprints.
- Debe invocar mediante la herramienta `task` de OpenCode al subagente `dependency-planner`:
  - **Entrada exacta del `task`:** `project_key`, `project.yaml`, `jira-schema.json`, `triage/graph.yaml`, `triage/reports/YYYY-MM-DD_sprints-plan.md` recién generado y advertencias del CLI.
  - **Salida esperada del `task`:** informe de validación del DAG (ciclos/referencias rotas con ruta exacta si existen), verificación de olas/sprints frente a `velocity_points`/`developers_count`/`duration_weeks` y, si hace falta, propuesta concreta de cambio de `parent`/`relations` o división de tickets; nunca edita el reporte histórico.

## Secuencia determinista obligatoria

1. **Validar integridad del DAG**:
   ```bash
   plan-cli validate-graph --project <KEY>
   ```
   Detecta referencias rotas, aristas `Blocks` activas con nodos `deprecated` y ciclos. Si hay un ciclo (ej. `<ID_A> -> <ID_B> -> <ID_A>`), detener el flujo, mostrar la ruta exacta y delegar la corrección con `task` → `dependency-planner` antes de continuar. `validate-graph` incluye el linter semántico; los errores de `lint-specs` deben corregirse antes de aprobar y los warnings se resumen al humano en natural.
2. **Calcular olas y generar plan de sprints**:
   ```bash
   plan-cli plan --project <KEY> --non-interactive --json
   ```
   El comando determinista:
   - Ejecuta Kahn sobre aristas `Blocks` activas excluyendo `deprecated`.
   - Clasifica cada nodo como `independent` o `wave-1..N` y actualiza `execution_order` y etiquetas de planeación en `graph.yaml` y frontmatter de `backlog/*.md`.
   - **Precheck vivo de board/sprints**: salvo `--offline`, lee boards/sprints reales de Jira. Sprints `closed` son históricos inmutables y congelados (solo sus tickets no completados hacen carry-over a sprints futuros); los sprints `active` permanecen intactos salvo `--include-active-sprint` (opcionalmente con `--active-remaining-points <N>`).
   - **Reconciliación de sprints futuros**: si un sprint `future` vivo no está adoptado/trackeado, el plan devuelve `status: "sprint_reconciliation_required"` y `exitCode=2` sin persistir. Resolver con decisión humana explícita por sprint:
     ```bash
     plan-cli plan --project <KEY> --future-sprint <id|SP-ID>=<adopt|modify|delete>
     ```
     `delete` marca el sprint para eliminación HITL en `/session-sync`; nunca se borra en `plan`.
   - **Sprints y fechas**: crea/actualiza registros `graph.sprints` (`SP-*`), nombres según `naming_pattern`, número siguiente (`next_sprint_number`) y fechas según `date_mode` (`fixed`/`chained`/`undated`) y `cadence`. Override manual:
     ```bash
     plan-cli plan --project <KEY> --override-sprint <SP-ID> \
       --start <YYYY-MM-DD> --end <YYYY-MM-DD> --cascade <true|false>
     ```
     Sin `--cascade` en no-TTY devuelve `status: "cascade_confirmation_required"` y `exitCode=2`. La cascada salta sprints posteriores `source: adopted` con fechas fijas de Jira.
   - **Timeline Modo 1 exclusivo**: solo Epic y Feature reciben `start_date`/`due_date` (rango de sprints de sus hijos); Story/Task/Bug nunca reciben fechas. Epic/Feature se excluyen de `sprint.ticket_ids`.
   - **Bloqueados**: tickets con `harness:blocked` se reportan en `blocked_tickets`; por defecto se incluyen según `include_blocked_in_sprints`, o se fuerza con `--include-blocked` / `--exclude-blocked`. Cuando el usuario pasa explícitamente `--include-blocked` o `--exclude-blocked` (o confirma esa elección en HITL dentro de `/session-plan` y se reejecuta con el flag correspondiente), la política efectiva queda persistida en `project.yaml -> sprint_planning.include_blocked_in_sprints` y las corridas subsecuentes de `plan-cli plan` sin flag respetan esa decisión sin revertirla.
   - **Camino crítico convergente**: al insertar un nodo en un sprint, el planner calcula `chainCost(u) = points(u) + max(ancestros Blocks en el sprint)` y verifica que ningún nodo del sprint supere el tope secuencial por persona (`ceil(velocity_points / developers_count)`); una convergencia de ramas paralelas usa el máximo de sus cadenas y nunca suma ramas paralelas.
   - **Frontera de review**: `plan-cli review` nunca recalcula ni pisa `graph.sprints`, `node.sprint_id` ni la política de bloqueados; solo audita/aprueba y sincroniza frontmatter respetando las asignaciones vigentes. Si review retira `harness:ready` de un nodo asignado a sprint mientras la política excluye bloqueados, el CLI emite una nota recomendando reejecutar `plan-cli plan` explícitamente.
   - Distribuye tickets activos en sprints respetando orden de olas, `velocity_points`, `duration_weeks` y `developers_count`.
   - Calcula roll-up de Story Points y rango de sprints estimado para Epic y Feature.
   - Valida el límite duro de ≤ 5 puntos en User Stories y emite advertencias.
   - Genera `projects/<KEY>/triage/reports/YYYY-MM-DD_sprints-plan.md`.
   - **Tickets con bloqueos o dudas pendientes**: si `blocked_tickets.length > 0`, informa claramente al humano cuáles tickets tienen dudas documentales o bloqueos operativos en Jira, por qué (origen y motivo) y si quedaron incluidos tentativamente en sprints o enviados al Backlog. Permite confirmar o cambiar con `question` si prefieren incluirlos tentativamente (`--include-blocked`) o dejarlos en el Backlog (`--exclude-blocked`), explicando el efecto práctico en el calendario y sin mostrar nombres crudos de propiedades ni flags en la pregunta. Cuando el humano confirme la elección, reejecuta `plan-cli plan --project <KEY>` con el flag correspondiente (`--include-blocked` o `--exclude-blocked`) para que la política efectiva quede persistida en `project.yaml` y futuras corridas sin flag no la reviertan. Nunca cambies etiquetas ni documentos desde `plan`.
   - Si el CLI devuelve `sprint_reconciliation_required` o `cascade_confirmation_required`, presenta el detalle al humano con `question` en lenguaje natural explicando qué pasará en Jira y en el calendario con cada alternativa (por ejemplo: «En Jira existe un sprint futuro llamado "PRJ Sprint 1" con 0 tickets. Puedo reutilizarlo como primer sprint de tu plan con las fechas nuevas, dejarlo tal cual está o eliminarlo al sincronizar moviendo antes sus tickets al Backlog. ¿Qué prefieres?»). **No** muestres al usuario nombres crudos de propiedades, llaves ni flags en la pregunta; luego reintenta con los flags deterministas correspondientes y no continúes al rebalanceo hasta resolverlo.
   - Valida la **Contract Matrix First** (5 columnas obligatorias), la **regla mecánica de gaps**, el **DoD aislado al nodo** y el bloque gestionado de roll-up; `plan-cli lint-specs` se ejecuta también de forma obligatoria en este paso.
3. **Bucle obligatorio `plan-cli lint-specs`**:
   ```bash
   plan-cli lint-specs --project <KEY> --non-interactive --json
   ```
   - Corregir todos los errores (`DOR_INCOMPLETE_WITH_READY`, `AMBIGUOUS_CONTRACT_DISJUNCTION`, `ROLLUP_PROSE_DRIFT`, `CONTAINER_READY_MISMATCH`) antes de pasar a HITL; repetir el linter hasta `errors: 0`.
   - Warnings (`SCOPE_BLEED_ACROSS_DAG`, `PREMATURE_ASYNC_INFRA_IN_DOD`, `WEAK_RELATION_HIDING_PRECONDITION`, `MISSING_INTERFACE_OR_STATE_CONTRACT`): corregir automáticamente un *scope bleed* obvio en borradores; el resto resumirlo al usuario con `question` en lenguaje natural.
4. **Delegar validación/análisis de dependencias** con `task` → `dependency-planner` usando el contrato anterior. Pasar al subagente el reporte y el grafo actuales; el orquestador no calcula dependencias inline.
5. **HITL nativo en OpenCode**: presentar el resumen del reporte (olas, sprints, roll-ups, advertencias y hallazgos de `dependency-planner`) e invocar obligatoriamente la herramienta `question` de OpenCode (con `header`, `question` y `options`) ofreciendo: **Aprobar lote**, **Solicitar cambios/ediciones** o **Descartar**. Detener la ejecución hasta respuesta explícita del usuario.
6. **Rebalanceo opcional solo tras aprobación**: si el usuario aprueba o solicita cambios en un turno posterior, invocar `task` → `dependency-planner` para aplicar los ajustes aprobados de `parent`/`relations` y luego reejecutar en orden:
   ```bash
   plan-cli validate-graph --project <KEY>
   plan-cli lint-specs --project <KEY> --non-interactive --json
   plan-cli plan --project <KEY>
   ```
   No ejecutar `plan-cli review --mode approve-file` ni `--approve-all` en el mismo turno sin aprobación explícita.
- La herramienta `bash` de OpenCode no es un TTY interactivo: no lanzar `plan-cli review --mode interactive` ni mandar al usuario a otra terminal para aprobar.

## Reporte final obligatorio

Incluir una sección `Subagentes ejecutados`:
- `task` → `dependency-planner`: artefacto = informe de validación DAG/rebalanceo (y `triage/graph.yaml` actualizado si hubo cambios aprobados).
- Si el flujo no requirió cambios de agente, confirmar igualmente la ejecución del `task` de validación con su resultado.
- Artefacto determinista: `triage/reports/YYYY-MM-DD_sprints-plan.md`.

## Postcondiciones

- `graph.yaml` y frontmatter de `backlog/*.md` con `execution_order` y etiquetas `independent`/`wave-*` actualizados.
- `triage/reports/YYYY-MM-DD_sprints-plan.md` generado.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.

- No llamar a Jira directamente ni usar integraciones externas; todo el cálculo y los reportes pertenecen al CLI determinista.
- El orquestador no debe calcular dependencias ni rebalanceos inline: debe delegar con `task` → `dependency-planner`.
- No editar manualmente el reporte histórico de sprints.
- No modificar el contenido de los tickets durante el cálculo de olas/sprints (solo `execution_order` y etiquetas de planeación).
- Ningún subagente puede ejecutar `plan-cli sync` ni `plan-cli review --mode approve-file`.
