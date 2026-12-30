---
name: ears-criteria
description: Reglas estrictas de criterios de aceptación EARS, DoR/DoD y Markdown enriquecido, con aplicabilidad delimitada por tipo de objeto.
---

# Skill `ears-criteria`

## Objetivo

Redactar y validar criterios verificables en sintaxis **EARS** y checklists **DoR/DoD** con formato Markdown enriquecido, delimitando estrictamente qué reglas aplican a cada tipo de objeto Jira.

## Ámbito de aplicación (obligatorio)

- `## Historia de Usuario` (“Como / Quiero / Para”), los 5 patrones EARS granulares, el checklist DoR de historia y `story_points <= 5` aplican **EXCLUSIVAMENTE a `type: "Story"`**.
- `Epic` (3 variantes), `Feature`, `Task` (4 variantes), `Bug` y `Sub-task` **NO** deben redactarse con narrativa de User Story ni con EARS granulares de historia; cada uno usa su plantilla y criterios propios.
- El formato Markdown enriquecido (`H2`/`H3`, negritas, itálicas, `<u>subrayados</u>`, tablas, listas, código) aplica a todos los tipos.

## Sintaxis EARS obligatoria (solo `type: "Story"`)

| Tipo | Patrón | Cuándo usarlo |
| --- | --- | --- |
| **Ubiquitous** | `The system shall <comportamiento>.` | Comportamiento permanente. |
| **Event-driven** | `When <evento>, the system shall <comportamiento>.` | Reacción a un evento. |
| **State-driven** | `While <estado>, the system shall <comportamiento>.` | Condicionado por un estado. |
| **Unwanted behavior** | `If <condición no deseada>, then the system shall <comportamiento>.` | Errores, fallos o condiciones indeseadas. |
| **Optional feature** | `Where <característica>, the system shall <comportamiento>.` | Capacidad opcional habilitada. |

### Reglas estrictas para Story

- Un criterio = un comportamiento observable y verificable; evitar verbos ambiguos.
- Incluir datos concretos, límites, estados y resultados esperados de las fuentes.
- No inventar reglas: si falta información, registrar gap mecánico trazable (`GAP-01`, ...) en el Índice de Triage o en DoR. **Regla mecánica de gaps:** nunca rellenar un dato ausente con suposiciones; el gap bloquea `harness:ready`.
- Mantener trazabilidad con `<!-- source: functional -->` en `## Criterios de Aceptación (EARS)`.
- Si hay idempotencia, reintento, timeout o error, incluir obligatoriamente **Unwanted behavior**.
- Cada Story debe incluir **Contract Matrix First** con las 5 columnas obligatorias (`Contrato / Interfaz`, `Entrada / Disparador`, `Salida / Estado`, `Invariante / Regla`, `Evidencia / Nodo dueño`) y evitar disyunciones ambiguas (`200 o 400`, `sugerido`, `TODO`, `TBD`).
- **Frontera estricta de DoD:** el DoD solo puede afirmar trabajo/artefactos propiedad de la propia Story; las precondiciones de otros nodos van en EARS/Contract Matrix y en relaciones `Blocks`.

```markdown
## Contratos e Interfaces
| Contrato / Interfaz | Entrada / Disparador | Salida / Estado | Invariante / Regla | Evidencia / Nodo dueño |
| --- | --- | --- | --- | --- |
| `POST /inventario/movimientos` | Confirmación de movimiento de bodega | Estado `registrado` observable | Idempotente por `clave_movimiento` | Prueba de integración del nodo |

## Criterios de Aceptación (EARS)
<!-- source: functional -->
- **When** el usuario confirma un movimiento de inventario con datos válidos, **the system shall** registrar una clave de idempotencia única.
- **While** el movimiento está en estado `pendiente`, **the system shall** impedir un segundo descuento de stock para la misma orden.
- **If** ocurre un timeout de red, **then the system shall** reintentar con la misma clave sin duplicar el movimiento.
- **Where** la ubicación es de cuarentena, **the system shall** solicitar confirmación explícita del responsable.
```

## DoR/DoD y Story Points (solo `type: "Story"`)

### Checklist DoR de Story

| Verificación | Criterio | Evidencia |
| --- | --- | --- |
| Valor y alcance | Resultado de valor acotado | `## Historia de Usuario` |
| Autocontención | Sin dependencia de padres/links (salvo `repo_embedded_docs`) | Cuerpo completo |
| Fuentes N:1 | Fuentes con rol en `graph.yaml` y bloques `<!-- source: <rol> -->` | `sources` |
| Reglas de negocio | Reglas, validaciones y excepciones | `## Contexto Funcional y Reglas de Negocio` |
| Arquitectura | Restricciones técnicas e invariantes | `## Lineamientos Técnicos y de Arquitectura` |
| UI/UX | Especificaciones visuales y de interacción si aplica | `## Especificaciones de UI / UX` |
| Criterios EARS | Al menos un criterio EARS por comportamiento | `## Criterios de Aceptación (EARS)` |
| Estimación | `story_points` en escala Fibonacci configurada y ≤ `max_points_before_split` (por defecto 5) | Frontmatter y `graph.yaml` |
| Dependencias | `parent` y `Blocks`/relaciones modeladas | `graph.yaml` |

### Checklist DoD de Story

- [ ] Criterios EARS implementados y demostrados.
- [ ] Pruebas unitarias/integración aprobadas, incluidos caminos de error EARS.
- [ ] Validación funcional en QA.
- [ ] Documentación técnica/migraciones actualizadas cuando corresponda.
- [ ] Ticket autocontenido actualizado si cambió una regla.

Si falta cualquier ítem de DoR, no se propone `harness:ready`.

## Matriz de verificación esperada por tipo

| Objeto / variante | ¿Historia de Usuario + EARS granulares? | Frontmatter/métricas esperadas | Secciones/criterios propios | `harness:ready` |
| --- | --- | --- | --- | --- |
| **Epic / Feature (contenedor)** | **No** | `tshirt_size`, `rollup_points`, `sprint_range`, bloque gestionado de roll-up | Criterios de capacidad / arquitectónicos y Contract Matrix de 5 columnas | Por álgebra de contenedor: todos los hijos activos `harness:ready` y sin gaps propios → `harness:ready`; algunos listos y otros bloqueados → `harness:partial`; 0 hijos listos → ninguna de las dos. Un contenedor sin `harness:ready` nunca bloquea hijos listos. |
| **Story** | **Sí, obligatorio** | `story_points` Fibonacci ≤ 5, `execution_order` | Historia de Usuario, contexto funcional, lineamientos técnicos, UI/UX, Contract Matrix, Criterios EARS, DoR, DoD aislado al nodo | Sí si cumple DoR |
| **Task — `harness:dev`** | **No** | `estimate` (`story_points` solo si `task.metric === "fibonacci"`), `execution_order` | Objetivo técnico, especificación autocontenida, entregables verificables, DoD | Sí si está lista |
| **Task — `harness:design`** | **No** | `estimate`, `execution_order` | Objetivo de diseño, componentes/estados/assets, entregables/referencias, DoD | Sí si está lista |
| **Task — `harness:spike`** | **No** | `estimate`, `execution_order` | Pregunta/alcance de investigación, hipótesis/riesgos/restricciones, hallazgos/recomendación/estimación | Sí si está lista |
| **Task — `workstream:*`** | **No** | `estimate`, `execution_order` (sin `harness` de tipo) | Objetivo operativo/gestión, actividades manuales/responsables, evidencia de cierre | **No** (sin `harness:ready` ni `harness:dev|design|spike`) |
| **Bug** | **No** | `severity`, `priority`, `estimate_hours` opcional (sin `story_points`) | Resumen/impacto, entorno/pasos, actual vs esperado, contexto técnico, criterios de verificación/DoD | Sí con pasos reproducibles y resultado esperado claros; `harness:dev` opcional |
| **Sub-task** | **No** | `estimate` (sin duplicar `story_points` del padre) | Objetivo atómico, detalle técnico/operativo autocontenido, criterio de terminación/DoD | Sí si es ejecutable por `harness` |

## Formato rico Markdown obligatorio (todos los tipos)

- Encabezados jerárquicos `##` y `###` (no usar `#` en el cuerpo).
- Negritas `**texto**`, itálicas `*texto*`, subrayados `<u>texto</u>` (marca `underline` de ADF).
- Tablas Markdown completas con encabezado y separador `| --- | --- |`.
- Listas ordenadas/no ordenadas y bloques de código con lenguaje (` ```typescript `).
- Código inline con backticks. No usar HTML distinto de `<u>...</u>`.
- Mantener bloques `<!-- source: <rol> -->` para edición quirúrgica N:1.

## Prohibición Explícita Anti-Paráfrasis

- *"PROHIBIDO silenciar warnings de `lint-specs` reemplazando términos técnicos, constantes, estados de enum, nombres de componentes o etiquetas de UI de las fuentes por sinónimos, perífrasis o descripciones genéricas."*
- *"Un warning `SCOPE_BLEED_ACROSS_DAG` solo puede resolverse de dos formas legítimas: (1) eliminando del EARS/DoD del nodo actual la verificación del componente que se construye en otro nodo posterior/bloqueado (dejando en el nodo actual únicamente lo que él mismo implementa), o (2) registrando la relación `Blocks` correspondiente en `graph.yaml` si realmente depende de un nodo previo listo."*
- *"Un warning `WEAK_RELATION_HIDING_PRECONDITION` se resuelve promoviendo la relación a `Blocks` en `graph.yaml` (con confirmación HITL), jamás difuminando el texto del DoD."*

## Prohibiciones

- No exigir ni redactar `## Historia de Usuario`, EARS granulares, DoR de historia ni `story_points <= 5` en objetos distintos de `Story`.
- No redactar “Como [rol], quiero...” en `Epic`, `Feature`, `Task`, `Bug` o `Sub-task`.
- No asignar `story_points` directos a `Epic`, `Feature`, `Bug` o `Sub-task` (salvo `0` en cancelación si aplica).
- No proponer `harness:ready` en Tasks `workstream:*` ni en objetos con gap bloqueante abierto; en contenedores `Epic`/`Feature` se aplica el álgebra de hijos activos (`ready`/`partial`/ninguna).
- No redactar criterios que dependan de leer el Epic padre, un Feature enlazado o comentarios de Jira (salvo `repo_embedded_docs`).
- No proponer `harness:ready` en Stories con DoR incompleto ni con errores de `plan-cli lint-specs`.
