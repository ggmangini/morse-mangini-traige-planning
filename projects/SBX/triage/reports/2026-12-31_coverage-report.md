# Reporte de Cobertura Multi-Documento — SBX

Fecha: 2026-12-31
Estado global: ok

## Resumen Ejecutivo por Documento Fuente

| Documento | Título | Secciones | covered_driver | applied_enrichment | justified_reference | deferred | referenced_unclassified | unclassified_unreferenced | uncovered_driver |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| docs/frd_sandbox.md | FRD Sandbox — Módulo de Pagos, Reembolsos y Configuración Operativa | 9 | 8 | 0 | 1 | 0 | 0 | 0 | 0 |
| docs/UI-Sandbox.md | Especificación UI/UX — Checkout, Reembolsos y Estados de Respuesta | 4 | 2 | 0 | 2 | 0 | 0 | 0 | 0 |

## Cobertura Sección por Sección

| Documento | Sección/Ancla | Disposición Contextual | Nodos Vinculados | Estado de Hash | Justificación Contextual |
| --- | --- | --- | --- | --- | --- |
| docs/frd_sandbox.md | FRD Sandbox — Módulo de Pagos, Reembolsos y Configuración Operativa (#frd-sandbox-modulo-de-pagos-reembolsos-y-configuracion-operativa) | reference_only | - | válido | Sección raíz/contenedora del FRD; su contenido operativo se clasifica en las secciones hijas arquitectura-pagos, checkout-completo, refunds-flow, config-manual-merchant y management-launch. |
| docs/frd_sandbox.md | 1. Arquitectura Base del Servicio de Pagos (#arquitectura-pagos) | capability_driver | EP-01, EP-02, EP-03, US-01, US-02, US-03, US-04, US-05, US-06, US-07, US-08 | válido | Define la base arquitectónica obligatoria (PostgreSQL 16, Redis, payment_intents, idempotency_keys, middleware de idempotencia, auditoría y webhooks) que origina EP-01 y las historias base. |
| docs/frd_sandbox.md | 2. Flujo de Checkout, Autorización, Captura y Reintentos (#checkout-completo) | capability_driver | EP-02, US-04, US-05, US-06, US-07 | válido | Agrupa el flujo de checkout, autorización, captura y conciliación asíncrona que origina EP-02 y se descompone en US-04, US-05, US-06 y US-07. |
| docs/frd_sandbox.md | 2.1 Captura y pre-validación de pago (#2-1-captura-y-pre-validacion-de-pago) | capability_driver | US-04 | válido | Define las reglas de pre-validación de tarjeta, límite de monto y comercio suspendido con sus rechazos, origen de US-04. |
| docs/frd_sandbox.md | 2.2 Autorización y captura idempotente (#2-2-autorizacion-y-captura-idempotente) | capability_driver | US-05, US-06 | válido | Define POST /api/v1/payments, lock Redis por Idempotency-Key, reintento ante timeout y captura diferida de 72 horas, origen de US-05 y US-06. |
| docs/frd_sandbox.md | 2.3 Conciliación asíncrona por Webhook (#2-3-conciliacion-asincrona-por-webhook) | capability_driver | US-07 | válido | Define POST /api/v1/webhooks/processor, verificación HMAC-SHA256 y actualización transaccional de payment_intents.status, origen de US-07. |
| docs/frd_sandbox.md | 3. Reembolsos Parciales y Totales (#refunds-flow) | capability_driver | EP-03, US-08, US-09 | válido | Define reembolsos parciales y totales sobre transacciones captured, validación de saldo, motivo e idempotencia, origen de EP-03, US-08 y US-09. |
| docs/frd_sandbox.md | 4. Alta Manual de Cuenta Comercial, Cumplimiento y Credenciales Live (#config-manual-merchant) | capability_driver | TK-01 | válido | Define actividades administrativas manuales previas a producción (contrato, CLABE, KYC/AML, credenciales live), origen de TK-01. |
| docs/frd_sandbox.md | 5. Coordinación de Lanzamiento y Ventana de QA (#management-launch) | capability_driver | TK-02, TK-03 | válido | Define coordinación de lanzamiento, revisión de runbooks y confirmación del tablero de alertas con umbral > 5% en 5 minutos, origen de TK-02 y TK-03. |
| docs/UI-Sandbox.md | Especificación UI/UX — Checkout, Reembolsos y Estados de Respuesta (#especificacion-ui-ux-checkout-reembolsos-y-estados-de-respuesta) | reference_only | - | válido | Sección raíz/contenedora de la especificación UI/UX; su contenido se clasifica en las secciones modal-checkout, componentes-y-reglas-visuales y refunds-ui. |
| docs/UI-Sandbox.md | 1. Modal de Tarjeta y Estados de Respuesta (#modal-checkout) | capability_driver | EP-02, US-04, US-05, US-06 | válido | Especifica el modal de tarjeta y el manejo visual de errores de checkout que complementa el flujo de EP-02 y las historias US-04, US-05 y US-06. |
| docs/UI-Sandbox.md | Componentes y Reglas Visuales (#componentes-y-reglas-visuales) | contextual_enrichment | - | válido | Subsección de detalle visual del modal de checkout (formulario, estado pending, insignia authorized y tabla de errores) que enriquece el contexto de US-04, US-05 y US-06 sin originar tickets autónomos. |
| docs/UI-Sandbox.md | 2. Panel de Reembolsos en Backoffice (#refunds-ui) | capability_driver | EP-03, US-09 | válido | Especifica el panel de reembolsos en backoffice (Monto original, Reembolsado acumulado, Saldo disponible, reembolso total/parcial y confirmación modal), origen de US-09. |

## Hallazgos de Cobertura de Secciones

- Sin hallazgos de cobertura de secciones.

## Hallazgos de Vínculos `sources`

- Sin hallazgos de vínculos.

## Hallazgos de Roll-up de Gaps en Contenedores

- Sin hallazgos de roll-up de gaps.

## Hallazgos de Partición entre Historias Hermanas

- Sin hallazgos de partición entre historias.

## Secciones Pendientes de Clasificación Contextual

- Ninguna.
