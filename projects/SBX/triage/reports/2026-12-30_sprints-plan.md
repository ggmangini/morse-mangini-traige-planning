# Plan de Sprints — SBX

Proyecto: Test Planning CLI
Fecha: 2026-12-30

## Parámetros de planificación

- Duración por sprint: 2 semanas
- Velocidad máxima: 20 puntos
- Desarrolladores en paralelo: 2
- Límite duro por User Story: 5 puntos
- Sprints sugeridos: 2
- Duración total estimada: 4 semanas
- Story Points planificados: 13

## Advertencias de validación

- Sin advertencias.

## Olas de ejecución

- **independent**: TK-01
- **wave-1**: EP-01, US-01, TK-03
- **wave-2**: EP-02, EP-03, US-03, TK-02
- **wave-3**: US-02
- **wave-4**: US-04, US-07, US-08
- **wave-5**: US-05, US-09
- **wave-6**: US-06

## Sprints sugeridos

| Sprint | Duración | Tickets | Story Points | Esfuerzo adicional (Tasks/Bugs) | Utilización y capacidad |
| --- | --- | --- | --- | --- | --- |
| Sprint 1 | 2 semanas | US-01, US-02, US-03, TK-01, TK-02, TK-03 | 10 / 20 | 16h (3 Tasks) | 10 / 20 pts (50%) — 10 pts libres sin usar: no quedan más tickets disponibles para llenar este sprint |
| Sprint 2 | 2 semanas | US-04 | 3 / 20 | - | 3 / 20 pts (15%) — Último sprint del lote: no quedan más tickets pendientes por asignar; 5 ticket(s) quedaron en el Backlog por bloqueos o dudas pendientes |

### Sprint 1 (2 semanas)

- US-01 (Story · 3 SP)
- US-02 (Story · 5 SP)
- US-03 (Story · 2 SP)
- TK-01 (Task · 8h · workstream:manual-config)
- TK-02 (Task · 4h · workstream:management)
- TK-03 (Task · 4h · workstream:manual-config)

**Uso de capacidad:** 10 / 20 pts (50%) — 10 pts libres sin usar: no quedan más tickets disponibles para llenar este sprint
- 10 pts libres sin usar: no quedan más tickets disponibles para llenar este sprint

### Sprint 2 (2 semanas)

- US-04 (Story · 3 SP)

**Uso de capacidad:** 3 / 20 pts (15%) — Último sprint del lote: no quedan más tickets pendientes por asignar; 5 ticket(s) quedaron en el Backlog por bloqueos o dudas pendientes
- Último sprint del lote: no quedan más tickets pendientes por asignar; 5 ticket(s) quedaron en el Backlog por bloqueos o dudas pendientes

## Tickets con bloqueos o dudas pendientes

| ID | Título | Story Points | Origen | Motivo | Disposición |
| --- | --- | --- | --- | --- | --- |
| US-05 | Autorización idempotente del cobro con reintento ante timeout | 5 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (D-07, G-04) | Mantenido en Backlog |
| US-06 | Captura diferida de tarjeta tokenizada y estado `authorized` | 2 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-05) | Mantenido en Backlog |
| US-07 | Webhook de conciliación asíncrona con firma HMAC-SHA256 | 3 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-01, G-02) | Mantenido en Backlog |
| US-08 | Reembolsos parciales y totales: motor de reglas y saldo | 5 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-03) | Mantenido en Backlog |
| US-09 | Panel de Reembolsos en Backoffice | 3 | Dudas/gaps documentales | Sin harness:ready — dudas/gaps documentales pendientes (G-03) | Mantenido en Backlog |

## Roll-up de Epics y Features

| ID | Tipo | Story Points | T-Shirt | Rango de sprints | Sprints abarcados |
| --- | --- | --- | --- | --- | --- |
| EP-01 | Epic | 10 | S | Sprint 1 | 1 |
| EP-02 | Epic | 13 | S | Sprint 2 | 1 |
| EP-03 | Epic | 8 | S | - | 0 |
