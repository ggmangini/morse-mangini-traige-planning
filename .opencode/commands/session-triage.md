# `/session-triage` — Ingesta documental y descomposición

## Objetivo

Transformar documentación nueva, modificada o eliminada en un lote local de tickets autocontenidos, estimados, clasificados y relacionados, sin modificar Jira todavía, y obtener aprobación HITL explícita dentro de OpenCode.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- Proyecto inicializado (`project.yaml`, `jira-schema.json`, `graph.yaml`).
- Por defecto `/session-triage` solo requiere `project=<KEY>`: el manifiesto de impacto se autodescubre escaneando `projects/<KEY>/docs/`.
- `--inputs <archivos...>` y `--git-diff <rango>` son **estrictamente opcionales** y solo se usan si el usuario quiere acotar manualmente el triage a un subconjunto de archivos.

## Regla estricta de delegación a subagentes

- El orquestador **TIENE PROHIBIDO** ejecutar inline análisis de documentos, diseño/redacción de backlog o cálculo de dependencias.
- Debe invocar **secuencialmente** a los subagentes declarados usando la herramienta `task` de OpenCode, pasando a cada uno el output del anterior:
  1. `doc-analyst` →
  2. `backlog-architect` →
  3. `dependency-planner`.
- Cada `task` debe indicar entrada exacta, salida esperada y artefactos; el orquestador solo orquesta, valida y presenta HITL.
- Si un subagente devuelve gaps bloqueantes (`GAP-XX`) o información incompleta, detener la cadena y preguntar al usuario antes de continuar.
- **Contract Matrix First:** cada ticket generado debe incluir una Contract Matrix con 5 columnas obligatorias (`Contrato / Interfaz`, `Entrada / Disparador`, `Salida / Estado`, `Invariante / Regla`, `Evidencia / Nodo dueño`). No aprobar tickets sin matriz completa.
- **Regla mecánica de gaps:** si falta un dato de alcance, contrato, estado o criterio, no inventarlo; registrar gap trazable (`GAP-01`, ...) y detener la aprobación hasta decisión HITL.
- **Frontera estricta de DoD:** el DoD de cada nodo solo puede referirse a trabajo/artefactos de ese nodo; las dependencias de otros nodos se modelan con `Blocks` y se documentan en EARS/Contract Matrix.
- **Bucle obligatorio `plan-cli lint-specs`:** tras generar o editar el lote y antes de pedir aprobación HITL, ejecutar `plan-cli lint-specs --project <KEY> --non-interactive --json`. Corregir **todos** los errores en el mismo turno (reinvocando a `backlog-architect`/`dependency-planner` si aplica) y repetir hasta obtener 0 errores. Los warnings se resumen al usuario en lenguaje natural con la herramienta `question`; si son un *scope bleed* obvio en un ticket `draft`, corregirlo directamente antes de volver a mostrar el resumen.

## Principio contextual multi-documento y cobertura

Un proyecto puede tener 1, 2 o N documentos con naturalezas distintas (funcionales, diseño/tokens, arquitectura, seguridad, operación). No fuerces que documentos o secciones complementarias (ej. tokens de diseño, principios transversales, glosarios) generen tickets autónomos por sí solos: evalúa contextualmente el contenido de cada sección, vincúlala como `contextual_enrichment` solo en los tickets donde realmente aplique (quitando vínculos `sources` de tickets donde esa dimensión sea 'No aplica'), o regístrala como `reference_only` / `deferred_out_of_scope` con su justificación en `coverage.yaml`.

**Bucle obligatorio de cobertura (`plan-cli coverage`)** dentro de `/session-triage`, antes de la aprobación HITL:

```bash
plan-cli coverage --project <KEY> --write-report --non-interactive --json
```

- Clasificar contextualmente cualquier `unclassified_unreferenced` tras leer el documento real. Registrar/actualizar la clasificación con:
  ```bash
  plan-cli coverage --project <KEY> --record '<json-o-archivo>' --non-interactive --json
  ```
  El CLI calcula y estampa el hash SHA-256 real de cada sección; nunca pidas al LLM inventar ni calcular hashes a mano. `coverage.yaml` se valida con Zod.
- Los tickets individuales solo declaran `sources` de las secciones que realmente implementan/enriquecen; si una dimensión no aplica al ticket, elimina ese vínculo `sources` y deja constancia en el cuerpo ("No aplica") para evitar invalidaciones espurias.
- Resolver `BROKEN_SOURCE_ANCHOR`, `SPURIOUS_SOURCE_LINK`, `CONTAINER_GAP_ROLLUP_DRIFT` y `ORPHAN_PROTOCOL_SLICE` (o escalar una duda real a HITL vía `question` sin parafrasear literales). Un `UNCOVERED_CAPABILITY_SECTION` es error bloqueante: la sección marcada como `capability_driver` debe tener al menos un nodo activo vinculado en `graph.yaml` o cambiar de disposición contextual justificada.
- El reporte por defecto es `projects/<KEY>/triage/reports/<YYYY-MM-DD>_coverage-report.md`.

## Secuencia determinista y contratos `task`

1. **Detección de alcance e impacto (autodescubrimiento por defecto)**:
   ```bash
   plan-cli diff-impact --project <KEY>
   ```
   Sin flags, el CLI escanea automáticamente todos los archivos nuevos, modificados y eliminados en `projects/<KEY>/docs/` y emite el manifiesto JSON de impacto.
   Los parámetros `--inputs <archivos...>` y `--git-diff <rango>` son **estrictamente opcionales** y solo deben usarse cuando el usuario quiera acotar manualmente el triage a un subconjunto de archivos:
   ```bash
   # Opcional: acotar manualmente a archivos/secciones concretos
   plan-cli diff-impact --project <KEY> --inputs <archivos...>
   # Opcional: acotar manualmente mediante un rango git diff
   plan-cli diff-impact --project <KEY> --git-diff <rango>
   ```

2. **`task` → `doc-analyst` (fase de análisis documental e Índice de Triage)**:
   - **Entrada exacta:** manifiesto JSON de `plan-cli diff-impact`, `project.yaml` (incluido `global_context`), `triage/graph.yaml` y rutas de `projects/<KEY>/docs/`.
   - **Salida esperada:** **Índice de Triage obligatorio** (tickets a crear, actualizar y deprecar con fuentes N:1 por rol y Contract Matrix inicial de 5 columnas), gaps bloqueantes numerados (`GAP-01`, ...), decisiones pendientes y propuesta de `sources`. No redacta tickets finales.

3. **`task` → `backlog-architect` (redacción y actualización quirúrgica)**:
   - **Entrada exacta:** Índice de Triage y salida completa de `doc-analyst`, `project.yaml`, `jira-schema.json`, `triage/graph.yaml` y fuentes indicadas.
   - **Salida esperada:** archivos `backlog/<ID>.md` creados/actualizados (frontmatter canónico y bloques `<!-- source: <rol> -->`, Contract Matrix de 5 columnas, DoD limitado al nodo), cambios de nodos en `graph.yaml` (`draft`, `updated`, `deprecated`), etiquetas `harness:*` propuestas, `proposed_schema` con faltantes (`approved: false`) y resumen del lote. Debe aplicar `ears-criteria`, `story-splitter`, `harness-classifier` y `jira-package-mapper`, y ejecutar el bucle `plan-cli lint-specs` hasta que no queden errores.

4. **`task` → `dependency-planner` (dependencias y relaciones)**:
   - **Entrada exacta:** salida de `backlog-architect` (lote de nodos y cambios de `graph.yaml`), `project.yaml`, `jira-schema.json` y grafo actual.
   - **Salida esperada:** `triage/graph.yaml` con `parent`, `relations` (`Blocks`, `Implements`, etc.) y `proposed_schema` consistentes; informe de validación del DAG, `plan-cli lint-specs` sin errores y artefactos modificados.

5. **Bucle obligatorio `plan-cli lint-specs` antes de HITL**:
   ```bash
   plan-cli lint-specs --project <KEY> --non-interactive --json
   ```
   - Si hay errores (`DOR_INCOMPLETE_WITH_READY`, `AMBIGUOUS_CONTRACT_DISJUNCTION`, `ROLLUP_PROSE_DRIFT`, `CONTAINER_READY_MISMATCH`), delegar la corrección al subagente responsable y repetir el linter hasta que `errors` sea 0. **Ningún error puede pasar a aprobación.**
   - Si hay warnings (`SCOPE_BLEED_ACROSS_DAG`, `PREMATURE_ASYNC_INFRA_IN_DOD`, `WEAK_RELATION_HIDING_PRECONDITION`, `MISSING_INTERFACE_OR_STATE_CONTRACT`), corregir automáticamente un *scope bleed* obvio en tickets `draft`; el resto se resume al humano en lenguaje natural con `question` antes de aprobar.

6. **Revisión HITL nativa dentro de OpenCode (obligatoria)**:
   1. Ejecutar el CLI determinista para generar el reporte de triage:
      ```bash
      plan-cli review --project <KEY> --mode file
      ```
      Genera `projects/<KEY>/triage/reports/YYYY-MM-DD_triage-plan.md`.
   2. Mostrar en el chat el **resumen estructurado** del reporte: ítems/tickets propuestos (crear/actualizar/deprecar), Story Points, fuentes N:1, gaps bloqueantes (`GAP-01`, ...), decisiones pendientes, `proposed_schema` (incluidos estados) y el resultado de `lint-specs` (0 errores; warnings resumidos en natural).
   3. Invocar obligatoriamente la herramienta `question` de OpenCode (con `header`, `question` y `options`) ofreciendo exactamente:
      - **Aprobar lote**
      - **Solicitar cambios/ediciones**
      - **Descartar**
   4. **DETENER LA EJECUCIÓN POR COMPLETO** esperando la respuesta explícita del usuario.
   5. **PROHIBIDO** ejecutar `plan-cli review --project <KEY> --mode approve-file` o `plan-cli review --project <KEY> --mode file --approve-all` en el mismo turno sin aprobación explícita del usuario.
   6. Si el usuario pide cambios/ediciones, delegar de nuevo con `task` al subagente correspondiente pasando el feedback, regenerar el reporte con `--mode file` y volver a detenerse esperando aprobación.
   7. Solo cuando el usuario responda aprobando (o pida ediciones y luego apruebe) en un turno posterior, ejecutar:
      ```bash
      plan-cli review --project <KEY> --mode approve-file
      ```
      Los ítems aprobados pasan a estado `approved` en `graph.yaml`; los descartados se excluyen del lote.
- **HITL nativo en OpenCode:** la herramienta `bash` de OpenCode no es un TTY interactivo; **NO** se debe lanzar `plan-cli review --mode interactive` ni mandar al usuario a abrir otra terminal. Toda aprobación ocurre invocando `question` en el chat. `plan-cli review --mode interactive` queda solo como opción manual ajena al flujo orquestado, nunca como requisito.

## Reporte final obligatorio

Incluir una sección `Subagentes ejecutados` confirmando explícitamente cada `task`:
- `task` → `doc-analyst`: artefacto = Índice de Triage / fuentes propuestas.
- `task` → `backlog-architect`: artefacto = `backlog/<ID>.md` creados/actualizados y cambios de `graph.yaml`.
- `task` → `dependency-planner`: artefacto = `triage/graph.yaml` actualizado (parent/relations/proposed_schema).
- Indicar también el reporte `triage/reports/YYYY-MM-DD_triage-plan.md` y el resultado HITL (aprobados/descartados) cuando se ejecute la aprobación.

## Postcondiciones

- `backlog/*.md`, `triage/graph.yaml` y `triage/reports/YYYY-MM-DD_triage-plan.md` actualizados y aprobados localmente.
- Ninguna escritura en Jira: la sincronización ocurre en `/session-sync`.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.

- Prohibido llamar a Jira directamente o mediante integraciones externas; usar solo `plan-cli`.
- Prohibido que el orquestador ejecute análisis documental, redacción de backlog o modelado de dependencias inline.
- Prohibido auto-aprobar o ejecutar `approve-file`/`--approve-all` sin respuesta explícita del usuario posterior.
- No omitir frontmatter YAML o resumir detalles técnicos.
- No dejar Stories > 5 puntos ni referencias a padres/links salvo `repo_embedded_docs`.
- No usar fechas en nombres de `backlog/` ni `graph.yaml`.
