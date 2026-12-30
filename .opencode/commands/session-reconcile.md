# `/session-reconcile` — Flujo inverso Jira → Docs

## Objetivo

Absorber ediciones o tickets creados directamente en Jira, resolver conflictos con decisión humana y actualizar los documentos fuente sin provocar bucles de sincronización.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- Proyecto sincronizado previamente (`last_sync` registrado en `triage/graph.yaml`).

## Contrato de subagentes (obligatorio)

- El orquestador **tiene prohibido** ejecutar inline el análisis documental inverso, el enrutamiento por bloques `<!-- source: <rol> -->`, la generación del delta o la aplicación sobre `docs/`.
- Debe invocar mediante la herramienta `task` de OpenCode al subagente `doc-reconciler` en dos fases separadas por la aprobación HITL:
  - **Fase `proposal`:**
    - **Entrada exacta:** resultado de `plan-cli pull --project <KEY>`, `backlog/*.md`, `triage/graph.yaml`, `project.yaml` y `docs/*.md`.
    - **Salida esperada:** `triage/reports/YYYY-MM-DD_changelog-proposal.md` con únicamente el delta, tickets operativos con `doc_impact: "none"`, resumen de cambios propuestos y decisiones pendientes. No aplica cambios en `docs/`.
  - **Fase `apply` (solo tras aprobación explícita del usuario en turno posterior):**
    - **Entrada exacta:** proposal aprobado/aprobación parcial explícita y feedback del usuario.
    - **Salida esperada:** cambios aplicados en `docs/*.md`, `sources[].hash` actualizados mediante `plan-cli refresh-doc-hashes --project <KEY>` y resumen de artefactos.

## Principio contextual multi-documento y cobertura

Un proyecto puede tener 1, 2 o N documentos con naturalezas distintas (funcionales, diseño/tokens, arquitectura, seguridad, operación). No fuerces que documentos o secciones complementarias (ej. tokens de diseño, principios transversales, glosarios) generen tickets autónomos por sí solos: evalúa contextualmente el contenido de cada sección, vincúlala como `contextual_enrichment` solo en los tickets donde realmente aplique (quitando vínculos `sources` de tickets donde esa dimensión sea 'No aplica'), o regístrala como `reference_only` / `deferred_out_of_scope` con su justificación en `coverage.yaml`.

**Bucle obligatorio de cobertura (`plan-cli coverage`)** dentro de `/session-reconcile`, antes de cerrar la reconciliación:

```bash
plan-cli coverage --project <KEY> --write-report --non-interactive --json
```

- Clasificar contextualmente cualquier `unclassified_unreferenced` tras leer el documento real. Registrar/actualizar la clasificación con:
  ```bash
  plan-cli coverage --project <KEY> --record '<json-o-archivo>' --non-interactive --json
  ```
  El CLI calcula y estampa el hash SHA-256 real de cada sección; nunca pidas al LLM inventar ni calcular hashes a mano. `coverage.yaml` se valida con Zod.
- Resolver `BROKEN_SOURCE_ANCHOR`, `SPURIOUS_SOURCE_LINK`, `CONTAINER_GAP_ROLLUP_DRIFT` y `ORPHAN_PROTOCOL_SLICE` (o escalar una duda real a HITL vía `question` sin parafrasear literales). Un `UNCOVERED_CAPABILITY_SECTION` es error bloqueante.
- Si una sección cambió, actualizar/validar su clasificación contextual en `coverage.yaml` con `--record` para que el hash quede estampado nuevamente por el CLI.
- El reporte por defecto es `projects/<KEY>/triage/reports/<YYYY-MM-DD>_coverage-report.md`.

## Secuencia determinista obligatoria

1. **Pull incremental Jira → local**:
   ```bash
   plan-cli pull --project <KEY> --non-interactive --json
   ```
   Ejecuta JQL `project = <KEY> AND updated >= "<last_sync>"`, convierte ADF → Markdown preservando formato, registra tickets nuevos con ID local y actualiza `graph.yaml`. Si un ticket existente cambió en Jira y también localmente, el comando pausa y exige resolución humana (ver diferencias, quedarse con la versión local, quedarse con la versión de Jira o combinar a mano en VS Code). En OpenCode, presenta las opciones con `question` en lenguaje natural, explicando qué pasará en Jira con cada una y sin mostrar nombres de propiedades, llaves ni flags; no lances la TUI interactiva. Sin TTY/prompts el resultado JSON queda con `status: "conflicts_detected"` y `exitCode=2`.
   Incluir `--all` solo para una descarga inicial completa (Ruta B), no para el flujo incremental normal.
   - **Estado vivo de sprints y divergencias de planificación**: el pull lee el board/sprints vivos de Jira, actualiza `graph.sprints[].state` (incluido carry-over al cerrar sprints) y audita membresía de tickets/Backlog, cambios de nombre/fechas de sprint y fechas Timeline de Epic/Feature. Las discrepancias se persisten en `graph.planning_divergences` (`ticket_sprint`, `sprint_name`, `sprint_dates`, `timeline_dates`).
   - Sin TTY/prompts, si quedan divergencias pendientes el CLI devuelve JSON con `status: "planning_divergences_required"` y `exitCode=2`. En OpenCode, resúmelas en español claro con `question` (por ejemplo: «En Jira el sprint "PRJ Sprint 1" ahora se llama "PRJ Sprint 1 - Enero" y va del 5 al 16 de enero; en tu plan local dice otra cosa. ¿Quieres adoptar lo de Jira o mantener tu plan local?»), explicando el efecto práctico de adoptar Jira (tu copia local se actualiza y recordará esas fechas) frente a mantener local (tu plan se conserva y se enviará a Jira en la próxima sincronización). **No** muestres nombres crudos de propiedades, IDs internos ni flags en la formulación de `question`. Luego resuelve de forma determinista con una decisión por divergencia (ID de divergencia o `SP-ID`/nodo):
     ```bash
     plan-cli pull --project <KEY> --resolve-planning <ID|SP-ID>=<adopt_jira|keep_local> --json
     ```
     - `adopt_jira` actualiza `graph.yaml` con el valor remoto y marca los flags de override correspondientes (`date_override` en sprint o `manual_dates_override` en Epic/Feature); `keep_local` conserva el plan local y lo deja listo para que el próximo `plan-cli sync` lo empuje a Jira.
2. **`task` → `doc-reconciler` (fase `proposal`)**: invocar con el contrato de entrada/salida anterior para enrutar cambios por bloque de rol, clasificar `doc_impact: "none"` en tickets operativos y generar exclusivamente `triage/reports/YYYY-MM-DD_changelog-proposal.md`. Aplicar **Contract Matrix First** (5 columnas obligatorias), **regla mecánica de gaps** (no inventar datos; registrar `GAP-XX`) y **frontera estricta de DoD** (solo artefactos del nodo). Tras cualquier cambio en `backlog/*.md`, ejecutar el bucle obligatorio `plan-cli lint-specs --project <KEY> --non-interactive --json` y corregir todos los errores antes de HITL; los warnings se resumen al humano en natural con `question` o se corrigen si son *scope bleed* obvio en borradores.
3. **HITL nativo dentro de OpenCode (obligatorio)**:
   1. Presentar en el chat el resumen estructurado del proposal: archivos/secciones a modificar, tickets implicados, tickets con `doc_impact: "none"`, gaps bloqueantes (`GAP-01`, ...), decisiones pendientes y el resumen de `lint-specs` (0 errores; warnings en lenguaje natural).
   2. Invocar obligatoriamente la herramienta `question` de OpenCode (con `header`, `question` y `options`) ofreciendo: **Aprobar lote**, **Solicitar cambios/ediciones** o **Descartar**.
   3. **DETENER LA EJECUCIÓN POR COMPLETO** esperando respuesta explícita del usuario.
   4. **PROHIBIDO** ejecutar `plan-cli review --mode approve-file`, `--approve-all` o aplicar cambios en `docs/` sin aprobación explícita del usuario en un turno posterior.
   5. Si el usuario pide cambios, delegar de nuevo con `task` → `doc-reconciler` (fase `proposal`) pasando el feedback y volver a detenerse.
   6. **Solo tras aprobación explícita del usuario en un turno posterior**, invocar `task` → `doc-reconciler` (fase `apply`) para aplicar únicamente los cambios aprobados sobre `docs/*.md` y luego ejecutar:
      ```bash
      plan-cli refresh-doc-hashes --project <KEY>
      plan-cli lint-specs --project <KEY> --non-interactive --json
      ```
      Esto actualiza `sources[].hash` en `graph.yaml` para evitar bucles y confirma que no quedan errores de especificación antes de cerrar.
- **HITL nativo en OpenCode:** la herramienta `bash` de OpenCode no es un TTY interactivo; **NO** se debe lanzar `plan-cli review --mode interactive` ni mandar al usuario a abrir otra terminal. La aprobación ocurre invocando `question` en el chat hasta recibir respuesta explícita.
4. **Verificación de cierre** (antes de `diff-impact` y tras resolver conflictos/divergencias):
   ```bash
   plan-cli verify-sync --project <KEY> --non-interactive --json
   ```
   Audita además de los checks existentes (`missing_issues`, `issuetype_mismatches`, `parent_mismatches`, `missing_links`, `inverted_links`, `label_mismatches`, `sp_mismatches`): sprints del board (`sprint_mismatches`), membresía ticket-sprint (`ticket_sprint_mismatches`) y fechas Timeline exclusivas de Epic/Feature (`timeline_date_mismatches`). Si `ok` es `false`, presentar discrepancias y resolverlas antes de cerrar (`exitCode=1`).

5. **Verificación opcional de impacto documental** (tras aplicar):
   ```bash
   plan-cli diff-impact --project <KEY>
   ```
   Confirmar que no quedan impactos pendientes en los documentos actualizados.

## Reporte final obligatorio

Incluir una sección `Subagentes ejecutados`:
- `task` → `doc-reconciler` (fase `proposal`): artefacto = `triage/reports/YYYY-MM-DD_changelog-proposal.md` + resumen de cambios/decisiones.
- Si hubo aprobación y ejecución posterior: `task` → `doc-reconciler` (fase `apply`): artefacto = lista de cambios en `docs/*.md` y `sources[].hash` refrescados.
- Indicar el resultado del HITL (aprobado total/parcial/descartado).

## Postcondiciones

- `backlog/`, `triage/graph.yaml` y `docs/` sincronizados con Jira.
- `triage/reports/YYYY-MM-DD_changelog-proposal.md` registrado.
- `sources[].hash` actualizados tras la aplicación del delta.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.

- Prohibido llamar a Jira directamente o mediante integraciones externas; toda lectura/escritura a Jira pasa exclusivamente por `plan-cli pull`.
- Prohibido que el orquestador ejecute análisis/enrutamiento/aplicación documental inline; debe usar `task` → `doc-reconciler`.
- No modificar `backlog/*.md` para conflictos sin resolución HITL.
- No aplicar cambios en `docs/` sin aprobación humana explícita del proposal en turno posterior.
- No ejecutar `plan-cli sync`, `plan-cli review --mode approve-file` ni `--approve-all` desde subagentes.
- No omitir `plan-cli refresh-doc-hashes` al finalizar la aplicación.
- Usar prefijo `YYYY-MM-DD_` solo en reportes bajo `triage/reports/`.
