# `/session-audit` — Auditoría de cobertura, alcance y gaps

## Objetivo

Comparar el backlog existente (tickets importados o locales) contra la documentación fuente para detectar brechas, desviaciones de alcance (*scope drift*), solapamientos y tickets huérfanos, y aprobar el mapeo semántico de `graph.yaml`.

## Precondiciones

- Proyecto inicializado con tickets en `backlog/` (en proyectos existentes, haber ejecutado `plan-cli pull --all --project <KEY>` durante `/session-init`).
- Documentación presente en `projects/<KEY>/docs/`.

## Agentes y skills

- Agente responsable: `doc-analyst`.
- Skill de apoyo: `ears-criteria` (evaluación individual de criterios y DoR/DoD).
- HITL: validación del mapeo semántico en `graph.yaml`.

## Secuencia obligatoria

1. Confirmar la existencia de `project.yaml`, `triage/graph.yaml` y documentos en `docs/`. Si faltan tickets de un proyecto existente, ejecutar el comando determinista correspondiente:
   ```bash
   plan-cli pull --all --project <KEY>
   ```
   (No ejecutar en proyectos nuevos sin trabajo previo en Jira.)
2. Invocar al agente `doc-analyst` con el objetivo de auditoría. El agente debe:
   - Realizar el **mapeo semántico N:1** entre descripciones reales de tickets y `docs/`, proponiendo `sources` con `path` (archivo#sección), `role` y `hash` en `graph.yaml`.
   - Ejecutar la **auditoría individual** por ticket junto al skill `ears-criteria`: autocontención, criterios EARS, DoR/DoD, Stories ≤ 5 puntos y *scope drift* respecto a fuentes.
   - Ejecutar la **auditoría consolidada** del backlog completo contra `docs/`: requisitos/objetivos cubiertos, gaps sin cubrir y solapamientos entre tickets.
   - Identificar **tickets huérfanos** sin respaldo documental.
3. El agente `doc-analyst` genera el reporte histórico:
   ```text
   projects/<KEY>/triage/reports/YYYY-MM-DD_audit-report.md
   ```
   con diagnóstico y acciones sugeridas: crear faltantes, enriquecer existentes, cerrar/deprecar huérfanos y corregir mapeos. El prefijo `YYYY-MM-DD_` es obligatorio.
4. Presentar al humano el reporte y los cambios propuestos de `graph.yaml` para **aprobación HITL**. El humano valida el mapeo semántico y las acciones sugeridas antes de habilitar `/session-triage`.
5. Si el humano solicita ajustes, actualizar únicamente los `sources`/mapeos afectados en `graph.yaml` y regenerar el reporte con la fecha correspondiente.

## Postcondiciones

- `triage/graph.yaml` mapeado semánticamente con `sources` N:1 tipados por rol.
- `triage/reports/YYYY-MM-DD_audit-report.md` generado.
- Mapeo aprobado por HITL para habilitar `/session-triage`.

## Restricciones

- No llamar a Jira directamente ni usar integraciones externas; cualquier lectura de Jira pasa por `plan-cli`.
- No escribir ni modificar `docs/` en esta sesión (solo lectura).
- No redactar tickets definitivos ni crear archivos en `backlog/` (corresponde a `backlog-architect` en `/session-triage`).
- No usar fechas en nombres de `backlog/` ni de `graph.yaml`.
