---
name: story-splitter
description: Regla dura Fibonacci <= 5 puntos y heurísticas de corte vertical preservando fuentes.
---

# Skill `story-splitter`

## Regla dura inapelable

- Las **User Stories** se estiman con escala Fibonacci (`1, 2, 3, 5, 8, 13`).
- El límite duro es **5 Story Points** (`estimation.story.max_points_before_split` en `project.yaml`).
- Si el autocálculo de una historia da **8 o 13**, está **prohibido** dejarla como una sola historia: debe dividirse obligatoriamente en múltiples User Stories de **≤ 5 puntos**.
- Si el límite configurado en un proyecto concreto es menor, prevalece el valor de `project.yaml`.
- La división no puede perder alcance ni detalle técnico; cada hija debe seguir siendo autocontenida.

## Heurísticas de corte vertical

Dividir siempre en **rebanadas verticales** que entreguen valor verificable de extremo a extremo (UI/entrada → regla de negocio → persistencia/efecto observable → pruebas), nunca por capas horizontales ("todo el frontend", "todo el backend").

Aplicar en este orden según el contenido de la historia:

1. **Flujo de negocio / pasos del usuario**: separar el camino principal de pasos posteriores con valor propio (ej. registrar entrada de mercancía vs. confirmar ubicación y conciliación de inventario).
2. **Variantes de regla**: extraer reglas independientes u opcionales a historias propias (ej. ubicación por defecto, lote vencido, unidad de medida alternativa).
3. **Caminos de error y resiliencia**: separar reintentos, timeouts, idempotencia y cancelaciones cuando representen comportamiento verificable distinto.
4. **Roles / permisos / canales**: separar actores o canales si tienen criterios de aceptación propios.
5. **Volumen / operaciones masivas**: extraer procesamiento por lotes o exportaciones de la operación unitaria.
6. **UI/UX compleja**: separar estados vacíos, accesibilidad o variantes responsive solo si no rompen la verticalidad del valor.

Si tras cortar una historia todavía supera 5 puntos, repetir el corte hasta que todas las hijas queden en Fibonacci ≤ 5.

## Trazabilidad y autocontención

- Todas las hijas deben conservar **las mismas fuentes `sources`** (mismo `path`, `role`, `hash`) de la historia original; nunca eliminar trazabilidad al dividir.
- Cada hija debe incluir en su propio cuerpo todos los bloques `<!-- source: <rol> -->` que necesite; está prohibido que una hija dependa de leer a su hermana o padre.
- Registrar la relación de dependencia entre hijas en `graph.yaml`:
  - `parent`: el mismo padre que la historia original.
  - `Blocks`: solo cuando una hija realmente bloquee a otra; si son paralelas, no inventar bloqueos.
  - `Relates to`: entre hermanas cuando compartan contexto sin bloqueo.
- Crear IDs locales nuevos con el `id_prefix` configurado en `project.yaml`/`jira-schema.json` para el tipo (nunca un prefijo fijo de otro proyecto) y marcar los nodos como `draft` para revisión HITL.
- Cada hija debe conservar la **Contract Matrix First** (5 columnas obligatorias: `Contrato / Interfaz`, `Entrada / Disparador`, `Salida / Estado`, `Invariante / Regla`, `Evidencia / Nodo dueño`), aplicar la **regla mecánica de gaps** (si falta un dato, registrar `GAP-XX`, no inventarlo) y mantener el **DoD aislado al nodo** (sin artefactos de otras historias).
- Tras dividir, ejecutar `plan-cli lint-specs --project <KEY> --non-interactive --json` y corregir todos los errores antes de continuar.
- Documentar en el Índice de Triage el mapeo `historia original → historias hijas` y el alcance cubierto por cada una para demostrar cobertura 100 %.

## Matriz de verificación de corte

| Verificación | Regla |
| --- | --- |
| Límite duro | Todas las hijas ≤ `max_points_before_split` (por defecto 5) |
| Sin pérdida de alcance | La unión de criterios EARS de las hijas cubre el 100 % de la original |
| Verticalidad | Cada hija incluye valor verificable y sus propios criterios de aceptación |
| Autocontención | Ninguna hija exige leer a otra historia, Epic o Feature enlazado |
| Trazabilidad | Cada hija conserva exactamente las `sources` de la original |
| Dependencias | `parent` y `Blocks`/`Relates to` actualizados en `graph.yaml` |
| Formato | Markdown enriquecido válido y frontmatter completo |

## Plantilla de salida del split

```markdown
### División obligatoria de `<ID_ORIGINAL>` (13 pts)

| Hija propuesta | Alcance vertical | Story Points | Bloqueada por |
| --- | --- | --- | --- |
| `<PREFIX>-01` | Registrar entrada de mercancía en bodega | 5 | independiente |
| `<PREFIX>-02` | Validar lote y ubicación con idempotencia | 5 | `<PREFIX>-01` |
| `<PREFIX>-03` | Confirmar movimiento y conciliación de stock | 3 | `<PREFIX>-02` |

Fuentes preservadas en las tres hijas: `docs/FRD-inventario.md#entradas` (functional), `docs/ARCH-convenciones.md#idempotencia` (architecture), `docs/UI-bodega.md#panel-movimientos` (ui).
```

## Prohibiciones

- No dividir por capas técnicas horizontales sin valor entregable.
- No dejar una hija con 8 o 13 puntos "para refinamiento posterior".
- No eliminar ni cambiar roles de las fuentes originales.
- No mover reglas de negocio a comentarios o a historias enlazadas: deben quedar en el cuerpo de cada hija.
