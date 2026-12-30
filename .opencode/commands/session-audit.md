# `/session-audit` — Auditoría de cobertura, alcance y gaps

## Objetivo

Comparar el backlog existente (tickets importados o locales) contra la documentación fuente para detectar brechas, desviaciones de alcance (*scope drift*), solapamientos y tickets huérfanos, y aprobar el mapeo semántico de `graph.yaml`.

## Protocolo HITL Interactivo

- **Regla imperativa uniforme:** siempre que exista una decisión pendiente (confirmación de relaciones o warnings, política de bloqueados, eliminación/recreación de sprints, colisiones de estado, conflictos o divergencias, aprobación de lote o cualquier otra confirmación HITL), el agente principal **DEBE invocar la tool `question`** de OpenCode con `header` corto, `question` clara y `options` accionables.
- **PROHIBIDO escribir preguntas HITL en texto plano al final de una respuesta sin invocar la herramienta `question`. Los subagentes (`task`) no llaman `question`: devuelven sus propuestas estructuradas al comando/agente principal, y el agente principal invoca `question` inmediatamente antes de pedir entrada al usuario.**
- La herramienta `bash` de OpenCode no es un TTY interactivo: nunca sustituyas `question` por prompts de consola, listas numeradas en texto plano ni otra terminal.

## Precondiciones

- Proyecto inicializado con tickets en `backlog/` (en proyectos existentes, haber ejecutado `plan-cli pull --all --project <KEY>` durante `/session-init`).
- Documentación presente en `projects/<KEY>/docs/`.

## Contrato de subagentes (obligatorio)

- El orquestador **tiene prohibido** ejecutar inline el análisis de documentos, el mapeo semántico o la auditoría de gaps.
- Debe invocar mediante la herramienta `task` de OpenCode al subagente `doc-analyst`:
  - **Entrada exacta del `task`:** `project_key`, modo `audit`, `project.yaml`, `triage/graph.yaml`, inventario de `projects/<KEY>/docs/` y `backlog/*.md`, y manifiesto de `plan-cli diff-impact --project <KEY>` si aplica.
  - **Salida esperada del `task`:** `projects/<KEY>/triage/reports/YYYY-MM-DD_audit-report.md`, propuesta estructurada de cambios de `sources` para `graph.yaml`, gaps numerados (`GAP-01`, ...), huérfanos y preguntas HITL. El reporte debe verificar Contract Matrix First (5 columnas obligatorias), regla mecánica de gaps, frontera estricta del DoD de cada nodo y el resultado de `plan-cli lint-specs`.
- Si el humano pide ajustes al mapeo, delegar de nuevo con `task` a `doc-analyst` pasando el feedback; no editar el mapeo inline.

## Secuencia obligatoria

1. Confirmar la existencia de `project.yaml`, `triage/graph.yaml` y documentos en `docs/`. Si faltan tickets de un proyecto existente, ejecutar el comando determinista correspondiente:
   ```bash
   plan-cli pull --all --project <KEY>
   ```
   (No ejecutar en proyectos nuevos sin trabajo previo en Jira.)
2. Ejecutar `task` → `doc-analyst` con el contrato anterior para realizar:
   - Mapeo semántico N:1 de descripciones reales de tickets contra `docs/`.
   - Auditoría individual (autocontención, EARS, DoR/DoD, Stories ≤ 5, *scope drift*).
   - Auditoría consolidada (cobertura, gaps, solapamientos, huérfanos).
   - Generación de `triage/reports/YYYY-MM-DD_audit-report.md`.
3. Ejecutar el linter semántico antes de presentar HITL:
   ```bash
   plan-cli lint-specs --project <KEY> --non-interactive --json
   ```
   Los errores deben corregirse (delegando a `doc-analyst`/`backlog-architect` según corresponda) antes de pedir aprobación; los warnings se resumen al humano en lenguaje natural con `question` o se corrigen si son *scope bleed* obvio en borradores.
4. Presentar al humano el resumen estructurado (acciones sugeridas, gaps `GAP-XX`, huérfanos y cambios propuestos de `graph.yaml`) invocando obligatoriamente la herramienta `question` de OpenCode (con `header`, `question` y `options`), ofreciendo: **Aprobar lote**, **Solicitar cambios/ediciones** o **Descartar**.
5. **Detener la ejecución por completo** esperando respuesta explícita del usuario. No modificar `graph.yaml` con el mapeo propuesto en el mismo turno sin aprobación explícita.
6. Solo cuando el usuario apruebe en un turno posterior, invocar `task` → `doc-analyst` indicando el feedback/aprobación para aplicar el mapeo aprobado en `graph.yaml`.
7. Si el humano solicita ajustes, delegar nuevamente con `task` a `doc-analyst` para regenerar el reporte y detenerse de nuevo esperando aprobación.

## HITL nativo en OpenCode

- La herramienta `bash` de OpenCode no es un TTY interactivo: no lanzar comandos de revisión interactiva ni mandar al usuario a abrir otra terminal.
- La aprobación se realiza invocando `question` dentro del chat hasta recibir respuesta explícita; nunca auto-aprobar ni escribir preguntas en texto plano.
- No ejecutar `plan-cli review --mode approve-file` ni `--approve-all` sin aprobación explícita del usuario en un turno posterior.

## Reporte final obligatorio

Incluir una sección `Subagentes ejecutados`:
- `task` → `doc-analyst` (modo auditoría): artefacto `triage/reports/YYYY-MM-DD_audit-report.md` y propuesta de mapeo.
- Si hubo una segunda invocación tras aprobación: `task` → `doc-analyst` (aplicar mapeo): artefacto `triage/graph.yaml` actualizado.
- Indicar explícitamente gaps (`GAP-XX`), huérfanos y decisiones pendientes.

## Postcondiciones

- `triage/graph.yaml` mapeado semánticamente con `sources` N:1 tipados por rol.
- `triage/reports/YYYY-MM-DD_audit-report.md` generado.
- Mapeo aprobado por HITL para habilitar `/session-triage`.

## Restricciones

- **Guardrail de código:** el agente ejecutándose en un workspace de planeación **tiene prohibido editar archivos de código fuente de plan-cli u otros repositorios externos**; solo puede operar sobre el workspace actual mediante comandos plan-cli.

- No llamar a Jira directamente ni usar integraciones externas; cualquier lectura de Jira pasa por `plan-cli`.
- No escribir ni modificar `docs/` en esta sesión (solo lectura).
- No redactar tickets definitivos ni crear archivos en `backlog/`.
- El orquestador no debe ejecutar el análisis documental inline: debe usar `task` → `doc-analyst`.
- No usar fechas en nombres de `backlog/` ni de `graph.yaml`.
