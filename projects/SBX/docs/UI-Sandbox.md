# Especificación UI/UX — Checkout, Reembolsos y Estados de Respuesta

## 1. Modal de Tarjeta y Estados de Respuesta {#modal-checkout}

Esta especificación visual complementa `docs/frd_sandbox.md#checkout-completo`.

### Componentes y Reglas Visuales
- **Formulario de tarjeta:** Campos para titular, número de tarjeta (con máscara automática de 4 dígitos), `MM/AA`, `CVV` y selector de moneda (`MXN` / `USD`).
- **Estado de carga (<u>pending</u>):** Al hacer clic en **Pagar ahora**, deshabilitar el botón inmediatamente, mostrar *spinner* inline con el texto *"Procesando pago seguro, no cierres esta ventana..."* para evitar dobles clics.
- **Estado <u>authorized</u>:** Mostrar insignia de pre-autorización y fecha límite de captura.
- **Manejo visual de errores:**

| Código de backend | Mensaje visible al usuario | Estilo visual | Acción sugerida |
| --- | --- | --- | --- |
| `AMOUNT_LIMIT_EXCEEDED` | *"El monto supera el límite permitido por transacción."* | Banner rojo + foco en resumen | Reducir monto o dividir orden |
| `PROCESSOR_TIMEOUT` | *"La confirmación está tardando. Reintentar sin cargo doble."* | Banner ámbar + botón **Verificar estado sin doble cobro** | Reintentar con misma clave |
| `CARD_DECLINED` | *"Tu banco rechazó el cargo. Verifica tus datos o usa otra tarjeta."* | Texto de error bajo el formulario | Cambiar método de pago |
| `MERCHANT_SUSPENDED` | *"El comercio no está habilitado para procesar cobros."* | Modal bloqueante | Contactar soporte |

## 2. Panel de Reembolsos en Backoffice {#refunds-ui}

- Mostrar desglose de `Monto original`, `Reembolsado acumulado` y `Saldo disponible`.
- Permitir seleccionar **Reembolso total** o **Monto parcial** con validación en tiempo real.
- Mostrar confirmación modal con advertencia en <u>negrita y subrayado</u> antes de ejecutar el reembolso.