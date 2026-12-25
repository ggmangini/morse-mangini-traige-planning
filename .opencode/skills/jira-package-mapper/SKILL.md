---
name: jira-package-mapper
description: Validación de tipos, jerarquía Jira Free, estados y proposed_schema contra el paquete base.
---

# Skill `jira-package-mapper`

## Objetivo

Validar que los objetos, la jerarquía, los estados y las relaciones propuestas por la planeación sean compatibles con el paquete base de `project.yaml` y con el esquema real `triage/jira-schema.json`. Cuando falte un objeto o una relación, se registra en `proposed_schema` para aprobación HITL; nunca se crea directamente en Jira.

## Paquetes base y jerarquía

- `scrum-standard`: `Epic` → `Story`, `Task`, `Bug` → `Sub-task`.
- `product-feature`: `Epic` → `Feature` (Custom Issue Type de nivel estándar) → `Story`, `Task`, `Bug` → `Sub-task`.
- `maintenance-support`: `Epic` (opcional por módulo/trimestre) → `Bug`, `Task`, `Story` → `Sub-task`.

### Restricción de Jira Cloud Free (Team-managed)

- La jerarquía nativa solo tiene 3 niveles: **`Epic` → Estándar (`Story`/`Task`/`Bug`) → `Sub-task`**.
- Un nivel intermedio como **`Feature`** se modela como **Custom Issue Type de nivel estándar** y se enlaza mediante el link custom **`Implements / is implemented by`** (la Story implementa al Feature). No intentar crear un cuarto nivel nativo ni un parent imposible.
- El parent nativo de una Story sigue siendo válido según `parent_type` configurado en `project.yaml`; las relaciones semánticas adicionales usan `relations` en `graph.yaml`.
- Las relaciones permitidas dependen del paquete: `Parent`, `Blocks / is blocked by`, `Relates to`, `Duplicates`; `product-feature` añade `Implements / is implemented by` y `Depends on`; `maintenance-support` añade `Caused by`.

## Validación de estados reales

1. Leer los estados reales desde `triage/jira-schema.json` (nunca hardcodear nombres).
2. Cada estado pertenece a una categoría base `To Do`, `In Progress` o `Done` (`statusCategory`).
3. Verificar que `project.yaml.status_mapping`:
   - `deprecated_status` existe en `jira-schema.json` y pertenece a `Done`.
   - `categories` mapea los estados reales por categoría.
   - `active_or_done_categories` incluye las categorías que disparan alerta HITL.
4. Al deprecar/cancelar: nunca borrar el ticket; usar el `deprecated_status` configurado, Story Points `0` y comentario de justificación (lo ejecuta `plan-cli sync`).

## Aprovisionamiento de estados faltantes del paquete

- Los presets (`scrum-standard`, `product-feature`, `maintenance-support`) definen estados con `name`, `category` (`To Do` / `In Progress` / `Done`) y `description`.
- Comparar case-insensitive los estados del preset contra `jira-schema.json.statuses`. Los ausentes (incluido `Cancelled / Won't Do` en categoría `Done`) se registran en `graph.yaml -> proposed_schema.statuses` con `approved: false` hasta que el humano los apruebe en HITL.
- `project.yaml -> status_mapping.categories` conserva la unión de estados del preset (mapeados a su categoría base) más cualquier estado extra ya existente en Jira; `deprecated_status` puede ser `Cancelled / Won't Do` aunque esté pendiente de creación.
- Al aprobar (`approved: true`) y aplicar el esquema (`plan-cli init --apply-schema` o `plan-cli sync`), Jira crea los estados faltantes por categoría REST (`TODO`, `IN_PROGRESS`, `DONE`) y los conecta al workflow Team-managed con transiciones globales para permitir `transitionIssue`; luego se refresca `jira-schema.json`.

## Validación de tipos y campos

- Contrastar `node.type` con `project.yaml.hierarchy` y `standalone_types`; si un tipo requerido por el diseño no existe en `jira-schema.json`, registrarlo en `proposed_schema.issue_types` con `name`, `hierarchy_level` y `approved: false`.
- Detectar el campo Story Points dinámicamente desde `jira-schema.json` (`Story Points` o `Story point estimate`); nunca usar un ID hardcodeado.
- Si falta una relación, registrarla en `proposed_schema.link_types` con `name`, `inward`, `outward` y `approved: false`.
- Los elementos con `approved: false` no se crean; solo `plan-cli sync` crea los que el humano aprobó (`approved: true`) y luego refresca `jira-schema.json`.

## Formato de `proposed_schema`

```yaml
proposed_schema:
  issue_types:
    - name: "Feature"
      hierarchy_level: 0
      approved: false
  link_types:
    - name: "Implements"
      inward: "is implemented by"
      outward: "implements"
      approved: false
  statuses:
    - name: "Cancelled / Won't Do"
      category: "Done"
      description: "Requerimiento deprecado o descartado que no se ejecutará; se conserva con Story Points en 0 para trazabilidad."
      approved: false
```

## Checklist de validación

| Verificación | Resultado esperado |
| --- | --- |
| Tipo existe en `jira-schema.json` | Si no existe → `proposed_schema.issue_types` con `approved: false` |
| Nivel jerárquico compatible con Jira Free | Epic nivel 1, estándar nivel 0, Sub-task hija; Feature estándar vía `Implements` |
| Link existe | Si no existe → `proposed_schema.link_types` con `approved: false` |
| Relación permitida por paquete | Solo relaciones del paquete o links custom aprobados |
| Estado real mapeado | Estado presente en `jira-schema.json` con categoría correcta |
| Estado deprecated configurado | Existe y está en categoría `Done` |
| Story Points | Field ID dinámico localizado en `jira-schema.json` |
| Salida | Cambios guardados en `graph.yaml` / `project.yaml`; ninguna escritura directa a Jira |

## Prohibiciones

- No escribir en Jira ni ejecutar operaciones de API directamente.
- No asumir nombres de estados o IDs de campos: usar siempre `project.yaml` y `jira-schema.json`.
- No marcar `approved: true` por cuenta propia: la aprobación es HITL.
