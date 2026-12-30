# Plan de Sprints — SBX

Proyecto: Test Planning CLI
Fecha: 2026-12-29

## Parámetros de planificación

- Duración por sprint: 2 semanas
- Velocidad máxima: 20 puntos
- Desarrolladores en paralelo: 2
- Límite duro por User Story: 5 puntos
- Sprints sugeridos: 2
- Duración total estimada: 4 semanas
- Story Points planificados: 20

## Advertencias de validación

- Sin advertencias.

## Olas de ejecución

- **independent**: US-03, TK-01, TK-02, TK-03
- **wave-1**: EP-01, US-01
- **wave-2**: EP-02, EP-03, US-02
- **wave-3**: US-04, US-07, US-08
- **wave-4**: US-05, US-09
- **wave-5**: US-06

## Sprints sugeridos

| Sprint | Duración | Tickets | Story Points | Esfuerzo adicional (Tasks/Bugs) | Utilización y capacidad |
| --- | --- | --- | --- | --- | --- |
| Sprint 1 | 2 semanas | US-01, US-03, US-02, TK-01, TK-02, TK-03 | 10 / 20 | 16h (3 Tasks) | 10 / 20 pts (50%) — 10 pts libres: los siguientes tickets (US-04) dependen de US-02, y una sola persona tiene un tope secuencial de 10 pts por sprint (US-01 3 pts + US-02 5 pts = 8 pts; encadenar US-04 de 3 pts exigiría 11 pts seguidos para la misma persona) |
| Sprint 2 | 2 semanas | US-04, US-05, US-06 | 10 / 20 | - | 10 / 20 pts (50%) — Último sprint del lote: no quedan más tickets pendientes por asignar; 3 ticket(s) quedaron en el Backlog por bloqueos o dudas pendientes |

### Sprint 1 (2 semanas)

- US-01 (Story · 3 SP)
- US-03 (Story · 2 SP)
- US-02 (Story · 5 SP)
- TK-01 (Task · 8h · workstream:manual-config)
- TK-02 (Task · 4h · workstream:management)
- TK-03 (Task · 4h · workstream:manual-config)

**Uso de capacidad:** 10 / 20 pts (50%) — 10 pts libres: los siguientes tickets (US-04) dependen de US-02, y una sola persona tiene un tope secuencial de 10 pts por sprint (US-01 3 pts + US-02 5 pts = 8 pts; encadenar US-04 de 3 pts exigiría 11 pts seguidos para la misma persona)
- 10 pts libres: los siguientes tickets (US-04) dependen de US-02, y una sola persona tiene un tope secuencial de 10 pts por sprint (US-01 3 pts + US-02 5 pts = 8 pts; encadenar US-04 de 3 pts exigiría 11 pts seguidos para la misma persona)
- Falta de ramas paralelas desbloqueadas: no quedan tickets independientes para que el resto del equipo aproveche los 10 pts libres del sprint.

### Sprint 2 (2 semanas)

- US-04 (Story · 3 SP)
- US-05 (Story · 5 SP)
- US-06 (Story · 2 SP)

**Uso de capacidad:** 10 / 20 pts (50%) — Último sprint del lote: no quedan más tickets pendientes por asignar; 3 ticket(s) quedaron en el Backlog por bloqueos o dudas pendientes
- Último sprint del lote: no quedan más tickets pendientes por asignar; 3 ticket(s) quedaron en el Backlog por bloqueos o dudas pendientes

## Tickets con bloqueos o dudas pendientes

| ID | Título | Story Points | Origen | Motivo | Disposición |
| --- | --- | --- | --- | --- | --- |
| US-07 | Webhook de conciliación asíncrona con firma HMAC-SHA256 | 3 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-01, G-02) | Mantenido en Backlog |
| US-08 | Reembolsos parciales y totales: motor de reglas y saldo | 5 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-03) | Mantenido en Backlog |
| US-09 | Panel de Reembolsos en Backoffice | 3 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-03) | Mantenido en Backlog |

## Roll-up de Epics y Features

| ID | Tipo | Story Points | T-Shirt | Rango de sprints | Sprints abarcados |
| --- | --- | --- | --- | --- | --- |
| EP-01 | Epic | 10 | S | Sprint 1 | 1 |
| EP-02 | Epic | 13 | S | Sprint 2 | 1 |
| EP-03 | Epic | 8 | S | - | 0 |
