# Plan de Triage — SBX

Proyecto: Test Planning CLI
Paquete: scrum-standard
Fecha: 2026-12-26

## Esquema propuesto

- Sin objetos propuestos en `proposed_schema`.

## Tickets a crear

| ID | Tipo | Archivo | Story Points | Etiquetas |
| --- | --- | --- | --- | --- |
| EP-01 | Epic | backlog/EP-01.md | - | wave-1, harness:architecture, harness:ready |
| EP-02 | Epic | backlog/EP-02.md | - | wave-2, harness:ready |
| EP-03 | Epic | backlog/EP-03.md | - | wave-2 |
| US-01 | Story | backlog/US-01.md | 3 | wave-1, harness:ready |
| US-02 | Story | backlog/US-02.md | 5 | wave-2, harness:ready |
| US-03 | Story | backlog/US-03.md | 2 | wave-3, harness:ready |
| US-04 | Story | backlog/US-04.md | 3 | wave-3, harness:ready |
| US-05 | Story | backlog/US-05.md | 5 | wave-4, harness:ready |
| US-06 | Story | backlog/US-06.md | 2 | wave-5, harness:ready |
| US-07 | Story | backlog/US-07.md | 3 | wave-5 |
| US-08 | Story | backlog/US-08.md | 5 | wave-5 |
| US-09 | Story | backlog/US-09.md | 3 | wave-6 |
| TK-01 | Task | backlog/TK-01.md | - | workstream:manual-config |
| TK-02 | Task | backlog/TK-02.md | - | workstream:management |
| TK-03 | Task | backlog/TK-03.md | - | workstream:manual-config |

## Tickets a actualizar

- Ninguno.

## Tickets a deprecar

- Ninguno.

## Alertas de Story Points (> límite duro)

- Sin alertas de Story Points.

## Validaciones por tipo y formato

- Sin observaciones de tipo/formato.

## Etiquetas harness:ready propuestas

- EP-01 (Epic)
- EP-02 (Epic)
- US-01 (Story)
- US-02 (Story)
- US-03 (Story)
- US-04 (Story)
- US-05 (Story)
- US-06 (Story)

## Cambios en relaciones

| From | Tipo | To | Estado |
| --- | --- | --- | --- |
| EP-01 | Blocks | EP-02 | pendiente |
| EP-01 | Blocks | EP-03 | pendiente |
| US-01 | Blocks | US-02 | pendiente |
| US-02 | Blocks | US-04 | pendiente |
| US-04 | Blocks | US-05 | pendiente |
| US-05 | Blocks | US-06 | pendiente |
| US-02 | Blocks | US-07 | pendiente |
| US-02 | Blocks | US-08 | pendiente |
| US-08 | Blocks | US-09 | pendiente |
| US-05 | Relates | US-07 | pendiente |
| US-06 | Relates | US-07 | pendiente |
| TK-01 | Relates | TK-02 | pendiente |
| TK-01 | Relates | TK-03 | pendiente |
| TK-02 | Relates | TK-03 | pendiente |
