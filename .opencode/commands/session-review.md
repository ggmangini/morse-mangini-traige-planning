# `/session-review` — Revisión de calidad de especificaciones antes de aprobar

## Objetivo

Revisar y endurecer el lote local (`backlog/*.md`, `triage/graph.yaml`) antes de la aprobación HITL o de sincronizar con Jira, aplicando la Contract Matrix, la regla mecánica de gaps, el aislamiento estricto del DoD y el linter semántico determinista.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- Lote local generado o actualizado por `/session-triage`, `/session-audit` o `/session-plan`.
- `project.yaml`, `jira-schema.json`, `triage/graph.yaml` y `backlog/*.md` presentes.

## Reglas obligatorias de revisión

### Contract Matrix First (5 columnas obligatorias)

Cada ticket debe contener una Contract Matrix con exactamente estas 5 columnas:

| Contrato / Interfaz | Entrada / Disparador | Salida / Estado | Invariante / Regla | Evidencia / Nodo dueño |
| --- | --- | --- | --- | --- |

- Rechazar contratos ambiguos o disyunciones sin decisión (`200 o 400`, `A/B`, "sugerido", "por definir", `TODO`, `TBD`) en tickets que pretendan `harness:ready`.
- Si un contrato describe una transición de estado o acción remota/diferida, exigir identificador de interfaz/entrada o referencia de persistencia en el ticket o en sus ancestros `Blocks`.
- En la Contract Matrix, un nodo transversal de observabilidad/logging/auditoría/métricas solo puede ser dueño de sus propios primitivos (formato de log, propagación de correlación, sanitización, registro de contadores); **nunca** de colas/DLQ, procesamiento de `worker`/consumidor ni validación de firmas/autenticidad de entregas de subsistemas asíncronos que se implementan en otras historias (incluso si el nodo transversal `Blocks` al consumidor bloqueado). La propiedad de la cola/DLQ y la verificación de entregas permanece en el nodo dueño del subsistema asíncrono.

### Prohibición Explícita Anti-Paráfrasis

- *"PROHIBIDO silenciar warnings de `lint-specs` reemplazando términos técnicos, constantes, estados de enum, nombres de componentes o etiquetas de UI de las fuentes por sinónimos, perífrasis o descripciones genéricas."*
- *"Un warning `SCOPE_BLEED_ACROSS_DAG` solo puede resolverse de dos formas legítimas: (1) eliminando del EARS/DoD del nodo actual la verificación del componente que se construye en otro nodo posterior/bloqueado (dejando en el nodo actual únicamente lo que él mismo implementa), o (2) registrando la relación `Blocks` correspondiente en `graph.yaml` si realmente depende de un nodo previo listo."*
- *"Un warning `WEAK_RELATION_HIDING_PRECONDITION` se resuelve promoviendo la relación a `Blocks` en `graph.yaml` (con confirmación HITL), jamás difuminando el texto del DoD."*

## Regla mecánica de gaps

- Si falta un dato indispensable de alcance, contrato, estado o criterio, no inventarlo: registrar un gap trazable (`GAP-01`, `GAP-02`, ...) y mantener el ticket bloqueado hasta decisión HITL.
- Un DoR con checkboxes pendientes o marcadores sin resolver impide `harness:ready`.

### Frontera estricta de DoD (aislamiento por nodo)

- El `## Definition of Done (DoD)` de un nodo solo puede cubrir trabajo, archivos, pruebas y artefactos propiedad de ese nodo.
- Si el DoD/EARS exige un artefacto de otro nodo: mover el requisito al nodo dueño o modelar `Blocks` desde el dueño hacia el dependiente; nunca esconder la precondición con `Relates to`.
- Un nodo transversal de observabilidad/logging/auditoría no debe exigir en su DoD/EARS/Contract Matrix la entrega en `dead-letter queue`, el procesamiento de cola/worker ni la verificación de autenticidad de mensajes del subsistema asíncrono de otra historia; retirar ese alcance del nodo transversal y conservarlo en el nodo dueño del subsistema (`PREMATURE_ASYNC_INFRA_IN_DOD`).
- Un *scope bleed* detectado en un ticket `draft` se corrige automáticamente antes de volver a mostrar el resumen.
- **Frontera de review:** `plan-cli review` no recalcula sprints ni reasigna `node.sprint_id`/`graph.sprints`; preserva la política de bloqueados y las asignaciones vigentes de `graph.yaml`. Si retira `harness:ready` de un nodo previamente asignado mientras la política vigente excluye bloqueados, emite una nota recomendando reejecutar `plan-cli plan` en lugar de replanificar en silencio.

## Principio contextual multi-documento y cobertura

Un proyecto puede tener 1, 2 o N documentos con naturalezas distintas (funcionales, diseño/tokens, arquitectura, seguridad, operación). No fuerces que documentos o secciones complementarias (ej. tokens de diseño, principios transversales, glosarios) generen tickets autónomos por sí solos: evalúa contextualmente el contenido de cada sección, vincúlala como `contextual_enrichment` solo en los tickets donde realmente aplique (quitando vínculos `sources` de tickets donde esa dimensión sea 'No aplica'), o regístrala como `reference_only` / `deferred_out_of_scope` con su justificación en `coverage.yaml`.

**Bucle obligatorio de cobertura (`plan-cli coverage`)** dentro de `/session-review`, antes de la aprobación HITL:

```bash
plan-cli coverage --project <KEY> --write-report --non-interactive --json
```

- Clasificar contextualmente cualquier `unclassified_unreferenced` tras leer el documento real. Registrar/actualizar la clasificación con:
  ```bash
  plan-cli coverage --project <KEY> --record '<json-o-archivo>' --non-interactive --json
  ```
  El CLI calcula y estampa el hash SHA-256 real de cada sección; nunca pidas al LLM inventar ni calcular hashes a mano. `coverage.yaml` se valida con Zod.
- Resolver `BROKEN_SOURCE_ANCHOR`, `SPURIOUS_SOURCE_LINK`, `CONTAINER_GAP_ROLLUP_DRIFT` y `ORPHAN_PROTOCOL_SLICE` (o escalar una duda real a HITL vía `question` sin parafrasear literales). Un `UNCOVERED_CAPABILITY_SECTION` es error bloqueante.
- Si un ticket conserva un `source` de un rol que su cuerpo declara "No aplica", eliminar el vínculo espurio en `graph.yaml`; si una sección complementaria no origina requisitos, clasificarla como `reference_only`, `contextual_enrichment` o `deferred_out_of_scope` con justificación.
- El reporte por defecto es `projects/<KEY>/triage/reports/<YYYY-MM-DD>_coverage-report.md`.

## Secuencia determinista obligatoria

1. **Ejecutar el linter semántico (bucle obligatorio):**
   ```bash
   plan-cli lint-specs --project <KEY> --non-interactive --json
   ```
   - **Errores** (`DOR_INCOMPLETE_WITH_READY`, `AMBIGUOUS_CONTRACT_DISJUNCTION`, `ROLLUP_PROSE_DRIFT`, `CONTAINER_READY_MISMATCH`): corregir el ticket/contenedor en el mismo turno (delegando con `task` a `backlog-architect` o `dependency-planner` si hace falta) y repetir el linter hasta que `errors` sea 0. **Ningún error puede llegar a la aprobación HITL.**
   - **Warnings** (`SCOPE_BLEED_ACROSS_DAG`, `PREMATURE_ASYNC_INFRA_IN_DOD`, `WEAK_RELATION_HIDING_PRECONDITION`, `MISSING_INTERFACE_OR_STATE_CONTRACT`, `FRONTMATTER_GRAPH_DRIFT`, `SOURCE_LITERAL_DILUTION`): corregir automáticamente un *scope bleed* obvio en borradores; resumir al usuario el resto en español natural con la herramienta `question` (sin nombres crudos de propiedades ni flags), explicando el efecto práctico de cada opción. Para `FRONTMATTER_GRAPH_DRIFT`, completar la auditoría de Matriz de Contratos antes de ejecutar la sincronización canónica de Capa 1. Para `SOURCE_LITERAL_DILUTION`, restaurar los literales exactos de las fuentes; nunca sustituirlos por paráfrasis. Para `PREMATURE_ASYNC_INFRA_IN_DOD`, retirar del nodo transversal la propiedad de cola/DLQ o verificación de autenticidad de entregas y dejarla en la historia dueña del subsistema asíncrono.
2. **Verificar Contract Matrix, gaps y DoD aislado** en el lote; cualquier hallazgo se delega al subagente responsable y se repite el paso 1.
   - **Auditoría de Matriz en backlog existente:** si `lint-specs` reporta errores o warnings (incluido `FRONTMATTER_GRAPH_DRIFT`) al auditar un backlog existente, antes de proponer las correcciones HITL el agente debe construir/verificar la **Matriz de Contratos de 5 columnas** (Capa 3) para todos los nodos señalados, corregir sus contratos/DoD y después ejecutar la sincronización canónica de Capa 1 (`syncFrontmatterFromGraph` mediante `plan-cli plan`, `plan-cli sync` o `plan-cli pull` según corresponda) para reparar automáticamente el frontmatter desfasado. No proponer aprobación hasta que la matriz de contratos y `lint-specs` estén consistentes.
3. **Generar reporte de revisión determinista:**
   ```bash
   plan-cli review --project <KEY> --mode file --json
   ```
   El reporte debe mostrar 0 errores de `lint-specs`, warnings resumidos en lenguaje natural y el estado de cada ticket.
4. **HITL nativo en OpenCode:** presentar el resumen e invocar obligatoriamente la herramienta `question` (con `header`, `question` y `options`) para pedir respuesta explícita. No ejecutar `plan-cli review --mode approve-file` ni `--approve-all` en el mismo turno sin aprobación explícita del usuario en un turno posterior.

## Reporte final obligatorio

Incluir:
- Resultado de `plan-cli lint-specs` (0 errores) y resumen en lenguaje natural de warnings corregidos o consultados al usuario.
- Hallazgos de Contract Matrix, gaps `GAP-XX` y frontera de DoD.
- Decisión HITL y, si aplica, resultado de `plan-cli review --mode approve-file`.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.
- Prohibido llamar a Jira directamente o mediante integraciones externas; usar solo `plan-cli`.
- Prohibido aprobar el lote con errores de `lint-specs` pendientes.
- No ejecutar `plan-cli review --mode interactive` desde `bash` de OpenCode (no es TTY interactivo).
