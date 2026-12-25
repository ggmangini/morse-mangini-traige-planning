# FRD Sandbox — Módulo de Pagos, Reembolsos y Configuración Operativa

## 1. Arquitectura Base del Servicio de Pagos {#arquitectura-pagos}

El microservicio de pagos debe establecer una base arquitectónica con **PostgreSQL 16** y **Redis** para control de concurrencia, auditoría y trazabilidad transaccional.

- Todas las operaciones mutables (`POST`, `PUT`, `PATCH`, `DELETE`) deben exigir la cabecera HTTP `Idempotency-Key` (UUID v4).
- La tabla `payment_intents` debe almacenar `id`, `merchant_id`, `order_id`, `amount_cents`, `currency`, `status` (<u>pending</u>, <u>authorized</u>, <u>captured</u>, <u>refunded</u>, <u>failed</u>), `processor_tx_id` y `created_at`.
- La tabla `idempotency_keys` debe almacenar la clave, el hash del request, el snapshot de respuesta y la fecha de expiración.
- **Regla de bloqueo técnico:** Ningún endpoint de cobro, reembolso o conciliación puede implementarse antes de que exista la migración de `payment_intents`, `idempotency_keys` y el middleware de idempotencia.

| Componente | Tecnología | Regla crítica | Observabilidad |
| --- | --- | --- | --- |
| Persistencia | PostgreSQL 16 | Índice `UNIQUE` en `(merchant_id, idempotency_key)` | Métricas de lock wait |
| Lock distribuido | Redis | TTL de *30 segundos* mientras el estado sea <u>pending</u> | Contador de contención |
| Auditoría | JSON estructurado | Enmascarar PAN dejando solo `last4` | Logs con `correlation_id` |
| Webhooks | Cola / Worker | Firma HMAC-SHA256 obligatoria | Dead-letter queue |

```typescript
export interface PaymentIntentRecord {
  id: string;
  merchantId: string;
  orderId: string;
  idempotencyKey: string;
  amountCents: number;
  currency: "MXN" | "USD";
  status: "pending" | "authorized" | "captured" | "refunded" | "failed";
  processorTxId?: string;
}
```

## 2. Flujo de Checkout, Autorización, Captura y Reintentos {#checkout-completo}

> Alcance estimado: Este bloque agrupa validación de tarjeta, autorización con procesador externo, manejo de timeouts con reintentos idempotentes, captura en dos pasos y conciliación por webhook asíncrono (complejidad equivalente a **13 Story Points**, por lo que debe descomponerse en rebanadas verticales de `<= 5` puntos).

### 2.1 Captura y pre-validación de pago
- Validar algoritmo de Luhn, fecha de expiración futura, código de seguridad y monto `amount_cents > 0`.
- Si el monto supera `10000000` centavos (`$100,000.00 MXN`), rechazar con código `AMOUNT_LIMIT_EXCEEDED` (HTTP 422).
- Si el comercio está suspendido, rechazar con `MERCHANT_SUSPENDED` (HTTP 403).

### 2.2 Autorización y captura idempotente
- Al recibir `POST /api/v1/payments`, adquirir lock en Redis por `Idempotency-Key`.
- Si la clave ya existe con estado <u>captured</u>, devolver exactamente el mismo payload HTTP 200 sin volver a cobrar.
- Si el procesador externo tarda más de **5 segundos** (timeout), registrar intento fallido y permitir reintento seguro con la misma `Idempotency-Key` sin generar doble cargo.
- En pagos con tarjeta tokenizada, permitir captura diferida hasta por **72 horas**.

### 2.3 Conciliación asíncrona por Webhook
- Exponer `POST /api/v1/webhooks/processor` verificando firma HMAC-SHA256 en la cabecera `X-Processor-Signature`.
- Si la firma es inválida o el timestamp excede 5 minutos, responder HTTP 401 y registrar alerta de seguridad.
- Si el evento es `payment.captured`, `payment.failed` o `chargeback.opened`, actualizar `payment_intents.status` de forma transaccional y emitir evento de dominio.

## 3. Reembolsos Parciales y Totales {#refunds-flow}

El módulo debe soportar reembolsos sobre transacciones en estado <u>captured</u>:

- Validar que `refund_amount_cents > 0` y que la suma de reembolsos acumulados no exceda `amount_cents`.
- Exigir `Idempotency-Key` distinta a la del cobro original.
- Registrar el motivo del reembolso (`customer_request`, `duplicate_charge`, `fraud_suspected`, `merchant_error`).
- Actualizar el estado a <u>refunded</u> cuando el saldo reembolsable llegue a `0`.

## 4. Alta Manual de Cuenta Comercial, Cumplimiento y Credenciales Live {#config-manual-merchant}

Antes de salir a producción, el equipo de operaciones, legal y finanzas debe ejecutar gestiones manuales fuera del código:

- Firmar el contrato comercial con el procesador de pagos y dar de alta la cuenta bancaria CLABE de liquidación.
- Completar el cuestionario KYC/AML del adquirente y aprobar el límite de contracargos.
- Generar manualmente las llaves `PROCESSOR_LIVE_KEY` y `PROCESSOR_WEBHOOK_SECRET` en el portal web del proveedor y cargarlas en el gestor de secretos corporativo.
- *Esta actividad es 100% administrativa y de configuración manual en portales externos; no implica desarrollo de software.*

## 5. Coordinación de Lanzamiento y Ventana de QA {#management-launch}

- Agendar revisión conjunta con Producto, QA y Soporte para validar runbooks de rollback.
- Confirmar tablero de alertas en observabilidad y umbral de tasa de rechazo (`> 5%` en 5 minutos).