# `/session-plan` — Cálculo de olas y sprints sugeridos

## Objetivo

Calcular el orden óptimo de ejecución (`independent`, `wave-1..N`) y generar la propuesta de sprints respetando dependencias, velocidad y paralelismo, sin alterar el contenido de los tickets.

## Precondiciones

- `triage/graph.yaml` con nodos y relaciones `Blocks` definidos.
- `project.yaml` con `sprint_planning` configurado (`duration_weeks`, `velocity_points`, `developers_count`).

## Agentes y skills

- CLI determinista obligatorio.
- Agente opcional: `dependency-planner` (rebalanceo o corrección de dependencias si el humano lo solicita).

## Secuencia determinista obligatoria

1. **Validar integridad del DAG**:
   ```bash
   plan-cli validate-graph --project <KEY>
   ```
   Detecta referencias rotas, aristas `Blocks` activas con nodos `deprecated` y ciclos. Si hay un ciclo (ej. `US-01 -> US-02 -> US-01`), detener el flujo, mostrar la ruta exacta y corregir `graph.yaml` antes de continuar.
2. **Calcular olas y generar plan de sprints**:
   ```bash
   plan-cli plan --project <KEY>
   ```
   El comando determinista:
   - Ejecuta Kahn sobre aristas `Blocks` activas excluyendo `deprecated`.
   - Clasifica cada nodo como `independent` o `wave-1..N` y actualiza `execution_order` y etiquetas de planeación en `graph.yaml` y frontmatter de `backlog/*.md`.
   - Distribuye tickets activos en sprints respetando orden de olas, `velocity_points`, `duration_weeks` y `developers_count`.
   - Calcula roll-up de Story Points y rango de sprints estimado para Epic y Feature.
   - Valida el límite duro de ≤ 5 puntos en User Stories y emite advertencias.
   - Genera el reporte histórico:
     ```text
     projects/<KEY>/triage/reports/YYYY-MM-DD_sprints-plan.md
     ```
3. **Revisión humana**: presentar el reporte y las advertencias de validación. Si hay advertencias de Stories > 5 puntos, volver a `/session-triage` o invocar `story-splitter` antes de sincronizar.
4. **Rebalanceo opcional**: si el humano lo solicita, invocar `dependency-planner` para proponer ajustes de `parent`/`relations` o división de tickets y luego reejecutar en orden:
   ```bash
   plan-cli validate-graph --project <KEY>
   plan-cli plan --project <KEY>
   ```

## Postcondiciones

- `graph.yaml` y frontmatter de `backlog/*.md` con `execution_order` y etiquetas `independent`/`wave-*` actualizados.
- `triage/reports/YYYY-MM-DD_sprints-plan.md` generado.

## Restricciones

- No llamar a Jira directamente ni usar integraciones externas; todo el cálculo y los reportes pertenecen al CLI determinista.
- No editar manualmente el reporte histórico de sprints.
- No modificar el contenido de los tickets durante el cálculo de olas/sprints (solo `execution_order` y etiquetas de planeación).
