# `/session-triage` — Ingesta documental y descomposición

## Objetivo

Transformar documentación nueva, modificada o eliminada en un lote local de tickets autocontenidos, estimados, clasificados y relacionados, sin modificar Jira todavía, y obtener aprobación HITL.

## Precondiciones

- Proyecto inicializado (`project.yaml`, `jira-schema.json`, `graph.yaml`).
- Por defecto `/session-triage` solo requiere `project=<KEY>`: el manifiesto de impacto se autodescubre escaneando `projects/<KEY>/docs/`.
- `--inputs <archivos...>` y `--git-diff <rango>` son **estrictamente opcionales** y solo se usan si el usuario quiere acotar manualmente el triage a un subconjunto de archivos.

## Agentes y skills

1. Agente `doc-analyst` (análisis documental, mapeo N:1 e Índice de Triage).
2. Agente `backlog-architect`.
3. Agentes/skills obligatorios de redacción:
   - `ears-criteria`
   - `story-splitter`
   - `harness-classifier`
   - `jira-package-mapper`
4. Agente `dependency-planner` (parent, relaciones y `proposed_schema`).
5. HITL: `plan-cli review --mode file|interactive`.

## Secuencia determinista obligatoria

1. **Detección de alcance e impacto (autodescubrimiento por defecto)**:
   ```bash
   plan-cli diff-impact --project <KEY>
   ```
   Sin flags, el CLI escanea automáticamente **todos** los archivos nuevos, modificados y eliminados en `projects/<KEY>/docs/` y emite el manifiesto JSON de impacto.
   Los parámetros `--inputs <archivos...>` y `--git-diff <rango>` son **estrictamente opcionales** y solo deben usarse cuando el usuario quiera acotar manualmente el triage a un subconjunto de archivos:
   ```bash
   # Opcional: acotar manualmente a archivos/secciones concretos
   plan-cli diff-impact --project <KEY> --inputs <archivos...>
   # Opcional: acotar manualmente mediante un rango git diff
   plan-cli diff-impact --project <KEY> --git-diff <rango>
   ```
   Leer el JSON de manifiesto: archivos nuevos, modificados, eliminados, secciones ancladas y nodos/roles impactados.
2. **Análisis documental y Índice de Triage**: invocar `doc-analyst` para leer el manifiesto y `project.yaml.global_context`. Debe emitir **primero y obligatoriamente el Índice de Triage** (tickets a crear, actualizar y deprecar, con fuentes N:1 por rol) antes de redactar tickets individuales.
3. **Redacción y actualización quirúrgica**: invocar `backlog-architect` con los cuatro skills. Debe:
   - Crear/actualizar `projects/<KEY>/backlog/<ID>.md` sin fecha en el nombre, con Markdown enriquecido.
   - En actualizaciones, editar solo los bloques `<!-- source: <rol> -->` afectados, preservando frontmatter y demás bloques.
   - Garantizar autocontención total (única excepción: `repo_embedded_docs`).
   - Dividir obligatoriamente Stories de 8 o 13 puntos en hijas ≤ 5 preservando `sources` y trazabilidad.
   - Aplicar `harness-classifier`: proponer `harness:ready` solo si cumple DoR; nunca tocar `harness:blocked`.
   - Validar tipos/estados y registrar faltantes en `proposed_schema` con `approved: false`.
4. **Modelado de dependencias**: invocar `dependency-planner` para actualizar `parent` y `relations` en `graph.yaml`, marcar nodos como `draft`, `updated` o `deprecated`, y registrar links faltantes en `proposed_schema`.
5. **Validación HITL dual**:
   - Modo archivo para revisar diffs en VS Code:
     ```bash
     plan-cli review --project <KEY> --mode file
     ```
     Genera `triage/reports/YYYY-MM-DD_triage-plan.md`.
   - Modo interactivo punto por punto (Aprobar `[Enter]`, Abrir en VS Code `[E]`, Descartar `[X]`, con confirmación de `harness:ready`):
     ```bash
     plan-cli review --project <KEY> --mode interactive
     ```
   - Flujo de archivo con edición manual en VS Code:
     1. Generar el reporte y revisar/editar `backlog/*.md` en VS Code:
        ```bash
        plan-cli review --project <KEY> --mode file
        ```
     2. Tras la revisión manual, validar frontmatters/límites y aprobar en lote los `draft` → `approved`:
        ```bash
        plan-cli review --project <KEY> --mode approve-file
        # equivalente: plan-cli review --project <KEY> --mode file --approve-all
        ```
   Los ítems aprobados pasan a estado `approved` en `graph.yaml`; los descartados se excluyen del lote.

## Postcondiciones

- `backlog/*.md`, `triage/graph.yaml` y `triage/reports/YYYY-MM-DD_triage-plan.md` actualizados y aprobados localmente.
- Ninguna escritura en Jira: la sincronización ocurre en `/session-sync`.

## Restricciones

- Prohibido llamar a Jira directamente o mediante integraciones externas; usar solo `plan-cli`.
- No omitir frontmatter YAML o resumir detalles técnicos.
- No dejar Stories > 5 puntos ni referencias a padres/links salvo `repo_embedded_docs`.
- No usar fechas en nombres de `backlog/` ni `graph.yaml`.
