# `/session-setup` — Configuración y reconfiguración de proyecto

## Objetivo

Configurar o reconfigurar las reglas del proyecto en `project.yaml` y reconciliar en Jira/grafo el tablero, sprints, calendario, nomenclatura, capacidad y política de tickets con dudas o bloqueos, manteniendo el flujo completo Documentos ↔ `graph.yaml` ↔ Jira.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Frontera estricta de `/session-setup`

- `plan-cli setup --project <KEY>` **solo configura las reglas del proyecto** (`project.yaml`): tablero, sprints, calendario, nomenclatura, capacidad y política de tickets con dudas o bloqueos.
- `setup --project` **no audita ni modifica etiquetas de tickets ni documentos** (`backlog/*.md`, `docs/`, `triage/gaps*`).
- Por defecto, `plan-cli setup --project <KEY>` **solo actualiza `project.yaml`**. No toca `graph.yaml` ni `triage/reports/*_sprints-plan.md` salvo que el humano pida explícitamente recalcular el plan (o se pase la opción explícita de recálculo en modo CLI).
- El recálculo del plan de sprints es **condicional**: se pregunta al humano si quiere recalcularlo ahora o solo guardar la configuración.

## Precondiciones

- Workspace inicializado con `plan-cli setup` sin proyecto.
- Proyecto dado de alta con `/session-init` y credenciales válidas en `.env`.

## Secuencia determinista obligatoria

1. **Inspección previa sin cambios**:
   ```bash
   plan-cli setup --project <KEY> --inspect --json
   ```
   El resultado incluye:
   - Nombre del tablero detectado y sprints terminados, en curso y futuros.
   - Para cada sprint futuro: nombre, fechas actuales e `issue_count` (cuántos tickets tiene hoy).
   - `detected_naming_pattern`: el formato real usado en Jira (por ejemplo `"{project} Sprint {n}"`, `"Sprint {n}"` o `"<prefijo> {n}"`).
   - `naming_pattern_examples`: ejemplos concretos de los próximos nombres (por ejemplo `PRJ Sprint 1, PRJ Sprint 2, PRJ Sprint 3`).
   - Capacidad actual del equipo: personas trabajando en paralelo, puntos de historia por sprint y duración en semanas.
   - Política actual para tickets con dudas documentales o bloqueos.

2. **Resumen legible para el humano (antes de preguntar)**:
   Presenta en el chat un resumen en lenguaje natural, sin nombres técnicos:
   - Nombre del tablero de Jira.
   - Cuántos sprints hay terminados, cuántos en curso y cuántos futuros; muestra nombres, fechas y cuántos tickets tiene cada futuro.
   - Capacidad del equipo explicada en palabras: personas, puntos por sprint y semanas por sprint.
   - Formato de nombres que ya usan en Jira y ejemplos de cómo quedarían los próximos sprints.
   - Política por defecto para tickets con dudas documentales o bloqueos:
     - Opción recomendada por defecto: **incluirlos de forma tentativa en los sprints futuros** para proyectar el calendario completo, dejando claro en el plan que siguen bloqueados o con dudas.
     - Alternativa: **dejarlos en el Backlog** hasta cerrar las dudas documentales o desbloquearlos en Jira, para no comprometerlos en el calendario.

3. **Decisiones HITL con `question` (preguntas claras y sin jerga)**:
   Usa la herramienta `question` con español natural, directo y autoexplicativo. **Nunca** muestres al usuario nombres crudos de propiedades internas, nombres internos de configuración, fragmentos JSON ni opciones de línea de comandos. Cada opción debe explicar su efecto práctico en Jira y en el calendario.

   Preguntas sugeridas:
   1. **Nombres de los sprints**:
      - *Pregunta*: «En Jira los sprints se llaman así: "PRJ Sprint 1". ¿Cómo quieres nombrar los sprints de tu plan?»
      - Opción 1: **Usar el mismo formato que ya usan en Jira** — «Se llamarán "PRJ Sprint 1", "PRJ Sprint 2", "PRJ Sprint 3"...».
      - Opción 2: **Usar el formato clásico** — «Se llamarán "Sprint 1", "Sprint 2", "Sprint 3"...».
      - Opción 3: **Escribir un formato propio** — pide un ejemplo concreto y explica que `{n}` será el número del sprint y `{project}` el código del proyecto; muestra los tres primeros nombres resultantes.
   2. **Sprints futuros ya existentes en Jira** (uno por cada sprint futuro detectado):
      - *Pregunta*: «Encontré en Jira un sprint futuro llamado "PRJ Sprint 1" con 0 tickets, programado del 4 al 15 de enero de 2027. ¿Qué quieres hacer con él?»
      - Opción 1: **Reutilizarlo para tu plan (recomendado si está vacío)** — «Lo renombro con el formato elegido y le pongo las fechas nuevas de tu primer sprint; así no queda un sprint vacío huérfano en Jira».
      - Opción 2: **Dejarlo exactamente como está en Jira** — «Conservo su nombre y sus fechas actuales sin tocarlos».
      - Opción 3: **Eliminarlo al sincronizar** — «Primero muevo sus tickets al Backlog y después lo borro en Jira con confirmación; el plan empieza limpio desde el sprint 1».
   3. **Sprint en curso** (solo si existe uno activo):
      - *Pregunta*: «Hay un sprint en curso llamado "PRJ Sprint 2" con 4 tickets. ¿Quieres que el plan también reparta trabajo nuevo dentro de ese sprint activo?»
      - Explica: si dice que sí, se aprovecha la capacidad restante del sprint actual; si dice que no, el sprint en curso queda intacto y el plan empieza en el siguiente sprint.
   4. **Tickets con dudas documentales o bloqueos**:
      - *Pregunta*: «Cuando un ticket tenga dudas documentales pendientes o esté bloqueado en Jira, ¿cómo prefieres tratarlo al planificar?»
      - Opción 1: **Incluirlo tentativamente en los sprints futuros** — «Así proyectamos el calendario completo; el reporte mostrará qué tickets tienen dudas o bloqueos y si quedaron incluidos tentativamente».
      - Opción 2: **Dejarlo en el Backlog hasta cerrar las dudas o desbloquearlo** — «No lo comprometemos en el calendario; el plan solo reparte trabajo listo y esos tickets quedan en el Backlog».
   5. **Recalcular el plan ahora o solo guardar la configuración**:
      - *Pregunta*: «¿Quieres recalcular el plan de sprints ahora mismo con esta configuración nueva, o prefieres solo guardar la configuración del proyecto?»
      - Opción 1: **Recalcular el plan ahora** — «Actualizaremos `graph.yaml` y el reporte de sprints con los nombres, fechas y sprints reconciliados contra Jira».
      - Opción 2: **Solo guardar la configuración** — «Guardamos únicamente las reglas del proyecto en `project.yaml`; no tocaremos `graph.yaml`, los reportes de sprint, las etiquetas de tickets ni los documentos».

4. **Guardar la configuración elegida** (sin recalcular el plan todavía):
   ```bash
   plan-cli setup --project <KEY> \
     --board-id <ID> \
     --naming-pattern "<formato elegido>" \
     --date-mode <fixed|chained|undated> \
     --start <YYYY-MM-DD> \
     --cadence <workdays|calendar> \
     --duration-weeks <N> --velocity <N> --devs <N> \
     --include-blocked-in-sprints <true|false> \
     --future-sprint <id>=<adopt|modify|delete> \
     --include-active-sprint \
     --non-interactive --json
   ```
   Notas de interpretación (solo para el orquestador, no para mostrarlas al usuario):
   - `include-blocked-in-sprints=true` = incluir tentativamente tickets con dudas o bloqueos en sprints futuros; `false` = mantenerlos en el Backlog.
   - `modify` = reutilizar el sprint futuro existente y ajustarlo al nuevo plan; `adopt` = dejarlo tal cual está en Jira; `delete` = marcarlo para eliminación confirmada durante la sincronización y numerar el plan nuevo desde 1 (o después del último sprint terminado/en curso).
   - En modo no interactivo, si faltan decisiones para sprints futuros existentes, el CLI devuelve `status: "sprint_reconciliation_required"` y `exitCode=2`; vuelve a preguntar al humano en lenguaje natural y reintenta.
   - La numeración automática del siguiente sprint se calcula como el mayor número de sprints terminados o en curso más uno; un sprint futuro vacío de fábrica no hace saltar el plan a 2.
   - Nunca se fija `"Sprint {n}"` en silencio: siempre se usa el formato detectado, el clásico o el personalizado según la elección humana.
   - Este paso **no modifica `graph.yaml` ni `triage/reports/*_sprints-plan.md`** ni etiquetas/documentos de tickets.

5. **Recálculo condicional del plan**:
   - **Si el humano eligió solo guardar la configuración**: termina el flujo aquí. No ejecutes `plan-cli plan`, no toques `graph.yaml` ni `triage/reports/*_sprints-plan.md` y no audites ni modifiques etiquetas de tickets ni documentos.
   - **Si el humano eligió recalcular el plan ahora**: ejecuta el plan contra Jira para que `graph.yaml` quede reconciliado con los sprints reales:
     ```bash
     plan-cli plan --project <KEY> --non-interactive --json \
       --future-sprint <id>=<adopt|modify|delete> \
       --include-active-sprint
     ```
     - Pasa exactamente las decisiones de sprints futuros y del sprint en curso que el usuario eligió.
     - No uses modo offline: el plan debe leer el tablero y los sprints reales de Jira.
     - Si el usuario eligió reutilizar (`modify`) el sprint futuro existente, el resultado debe quedar numerado 1, 2 y 3, conservando el identificador real de Jira en el primer sprint y sin sprints vacíos huérfanos.
     - Si eligió eliminarlo (`delete`), los sprints nuevos se numeran desde 1 y el sprint sobrante queda marcado para borrado con confirmación en `/session-sync`.
     - Si el plan devuelve `status: "sprint_reconciliation_required"` o `status: "cascade_confirmation_required"`, presenta el detalle en lenguaje natural con `question` y reintenta con las decisiones corregidas.
     - El plan puede recalcular y regenerar sprints locales no sincronizados; no debe quedar ningún ticket con un sprint inexistente en `graph.yaml`.

6. **Validar el grafo** (solo si se recalculó el plan):
   ```bash
   plan-cli validate-graph --project <KEY>
   ```

## Regla estricta de comunicación HITL

- Cuando uses la herramienta `question`, **habla como gestor de producto o líder de equipo**, no como línea de comandos.
- **Prohibido** incluir en la pregunta nombres crudos de propiedades internas, nombres internos de configuración o frases técnicas de línea de comandos; traduce siempre todo a lenguaje de producto/gestión.
- Explica siempre con ejemplos concretos: nombres resultantes («PRJ Sprint 1, PRJ Sprint 2»), fechas resultantes («del 4 al 15 de enero de 2027»), cuántos tickets tiene hoy el sprint detectado y qué pasará en Jira con cada opción.
- Explica especialmente la política de tickets con dudas o bloqueos: incluirlos tentativamente permite ver el calendario completo; dejarlos en el Backlog evita comprometerlos hasta que se resuelvan las dudas o el bloqueo en Jira.

## Reporte final obligatorio

Incluir:
- Resumen en lenguaje natural de lo encontrado en Jira: tablero, sprints terminados/en curso/futuros y capacidad del equipo.
- Formato de nombres elegido y ejemplos de los próximos nombres.
- Política elegida para tickets con dudas documentales o bloqueos.
- Decisión tomada para cada sprint futuro existente y si se aprovechó el sprint en curso.
- Si se recalculo o no el plan: si solo se guardó, confirmar que `graph.yaml`, reportes, etiquetas y documentos no se modificaron; si se recalculo, listar sprints resultantes y rutas actualizadas.
- Resultado del `question` HITL en palabras del usuario.

## Restricciones

- No llamar a Jira directamente ni usar integraciones externas; toda comunicación pasa por `plan-cli setup --project`, `plan-cli plan`, `plan-cli validate-graph`, `plan-cli pull` y `plan-cli sync`.
- No usar el modo offline en el paso de recálculo del plan cuando el humano lo solicite.
- No editar `project.yaml` ni `graph.yaml` a mano para estas mutaciones.
- No modificar sprints cerrados ni fechas de sprints adoptados fijos de Jira durante una cascada.
- No fijar `"Sprint {n}"` como formato sin que el humano lo haya elegido o sin exponer el formato detectado en Jira.
- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de `plan-cli` u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos `plan-cli`.
