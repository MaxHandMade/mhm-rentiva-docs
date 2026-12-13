---
id: payment-troubleshooting
title: "Solución de problemas de pagos y finanzas"
sidebar_label: "Problemas de pagos"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Una guía técnica para diagnosticar y resolver discrepancias entre los procesos de pago (WooCommerce, iyzico, Stripe, etc.) y el libro contable (Ledger).
:::

# 💳 Solución de problemas de pagos y finanzas

Los errores de pago suelen originarse en las conexiones de la API, en la correspondencia de estados o en bloqueos de la base de datos.

---

## 🛑 1. Códigos de error habituales y soluciones

### HTTP 400 / 401 (Solicitud incorrecta / No autorizado)
- **Motivo:** Las claves de la API (clave pública/privada) se han introducido incorrectamente o hay una discrepancia entre el modo de prueba y el modo real.
- **Solución:** Comprueba las claves y el «Modo de funcionamiento» en la pestaña MHM Rentiva > Ajustes de pago.

### HTTP 403 (Acceso denegado)
- **Motivo:** Es posible que el cortafuegos del servidor (WAF/Cloudflare) esté bloqueando las direcciones IP del proveedor de pagos.
- **Solución:** Añade a la lista blanca los rangos de IP del proveedor de pagos (p. ej., iyzico, Stripe).

### HTTP 500 (Error del servidor)
- **Motivo:** Un error de PHP o un conflicto en la base de datos durante el proceso de callback.
- **Solución:** Revisa el archivo `wp-content/debug.log` y depura los errores en el método `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Problemas de correspondencia de estados

### ¿Pago «Completado» pero la reserva sigue «Pendiente»?
- **Comprobación:** Asegúrate de que el estado del pedido de WooCommerce sea `processing` o `completed`.
- **Detalle técnico:** MHM Rentiva escucha los hooks de estado de WooCommerce (`woocommerce_order_status_changed`). Si la activación automática no se produce, puede haber un conflicto con algún plugin.
- **Solución:** Actualiza el pedido manualmente y comprueba si el estado de MHM Rentiva se sincroniza.

---

## 📖 3. Incoherencias en el libro contable (Ledger)

### Intentos de doble gasto
- **Situación:** Una solicitud de pago al proveedor aparece como aprobada, pero el saldo no se ha reducido.
- **Motivo:** `AtomicPayoutService` puede haberse quedado detenido por un bloqueo de transacción.
- **Solución:** Verifica mediante SQL si existe un registro en la tabla `mhmrentiva_ledger` con el `UUID` correspondiente.

### ¿No se ha creado el crédito de comisión?
- **Motivo:** El motor de comisiones (`CommissionEngine`) solo procesa reservas con el estado `completed` (viaje finalizado).
- **Solución:** Confirma que la reserva ha finalizado realmente y que su estado es `completed`.

---

## 🛠️ 4. Prueba de conexión de la API (idempotencia)

En todas las llamadas a la API se utiliza una clave `idempotency`:
- **Diagnóstico:** Se evita que la misma solicitud de pago se envíe varias veces.
- **Solución:** Si recibes un error de callback, busca el valor `transaction_id` del proveedor de pagos en `AdvancedLogger` y comprueba si hay una entrada duplicada.

## 🙋 5. Carrito, página de pago e invitados: preguntas frecuentes

### ¿Por qué mi carrito o mi página de pago tienen un aspecto «clásico» cuando uso el bloque Carrito/Finalizar compra?
Mientras haya un alquiler en el carrito, MHM Rentiva muestra el carrito clásico de WooCommerce y la página de pago clásica, para que aparezcan los pasos de la reserva, el anticipo y el importe restante. Un carrito que solo contiene productos de la tienda mantiene el bloque Carrito. Para mantener el bloque Carrito, desactiva **Página de carrito clásica** en la pestaña MHM Rentiva > Ajustes > Pago; consulta [Ajustes de pago](../02-core-configuration/payments.md).

### ¿Por qué no aparece «Contra reembolso» para un alquiler?
Nunca se ofrece para una reserva: un anticipo pagado en la puerta no es un anticipo, y el importe restante se paga de todos modos en la recogida. Los pedidos que solo contienen productos de la tienda lo mantienen. Si contra reembolso es tu único método activado, activa el pago con tarjeta o la transferencia bancaria en WooCommerce > Ajustes > Pagos. Si aun así se elige (por ejemplo, en el bloque Finalizar compra con el ajuste de carrito clásico desactivado), aparece en la lista pero se rechaza al elegirlo, con el mensaje «El pago contra reembolso no está disponible para una reserva. Elige otro método de pago.»

### ¿Por qué hay dos líneas para el mismo vehículo en el carrito, o por qué ha cambiado una línea?
Si se vuelve a elegir el mismo vehículo para fechas que se solapan (por ejemplo, después de pulsar el botón Atrás del navegador), se sustituye la línea anterior y se informa al cliente con «Tu carrito ya contenía ... Ahora contiene tu última elección». El importe no se duplica. Un vehículo distinto, o fechas consecutivas, se mantienen como líneas separadas. Si un carrito sigue conteniendo el mismo vehículo dos veces para fechas que se solapan, la página de pago indica «Tu carrito contiene ... más de una vez para fechas que se solapan. Elimina la línea sobrante para continuar.» y el cliente elimina la línea sobrante.

### Un cliente dice que el vehículo dejó de estar disponible al pagar.
Otro cliente reservó esas fechas antes. El cliente ve un único mensaje indicando que el vehículo ya no está disponible para esas fechas y, en la página del carrito, la línea se elimina con ese motivo. Puede elegir otras fechas u otro vehículo.

### Un botón dice «Entendido, no volver a mostrar esto». ¿Qué hace?
Oculta el aviso sobre las páginas de carrito o de pago basadas en bloques solo para ti; los demás administradores lo siguen viendo. El aviso solo aparece en las pantallas de MHM Rentiva y en la página Plugins.

### El cliente es un invitado. ¿Cómo ve su reserva?
En la página de pago, un invitado ve la casilla **¿Crear una cuenta?** de WooCommerce mientras haya un alquiler en el carrito. Si crea una cuenta, la reserva aparece en **Mi cuenta**. Sin cuenta no tiene página de Mi cuenta; la página de agradecimiento y los correos electrónicos incluyen los datos de la reserva.

## 🙋 6. Pago restante en línea: preguntas frecuentes {#remaining-payment-faq}

Estas preguntas se aplican cuando **Pago restante** está configurado como **En línea, antes de que termine el periodo de cancelación gratuita**. Consulta [Pago restante](../02-core-configuration/payments.md#remaining-payment).

### ¿Por qué se ha cancelado una reserva sin reembolso?
El cliente no pagó el importe restante antes del plazo (la recogida menos el **Plazo de cancelación (horas)**). Lo que se pagó se conserva y el cliente recibió el correo electrónico de cancelación. El historial de la reserva indica el motivo. Si quieres cancelar tú mismo una reserva así después de que se haya agotado el plazo del cliente, usa **Cancelar sin reembolso** en el cuadro **Gestión de pagos**.

### El plazo ha vencido y la reserva no se ha cancelado.
MHM Rentiva no cancela por sí mismo cuando una transferencia bancaria del importe restante está **En espera** en WooCommerce (confírmala o usa **Cancelar sin reembolso**), cuando la reserva ha cambiado sin que el cliente lo haya pedido (el cliente dispone de al menos 24 horas tras el correo electrónico) o cuando no se pueden distinguir sus pagos (un pedido compartido con otros artículos, más de una moneda o registros que no coinciden). Un aviso en la lista de reservas y en el escritorio cuenta estas reservas y enlaza a ellas.

### El cliente pagó después de que se cancelara la reserva.
El pago no se aplica y la reserva no se reabre. Un aviso en la reserva ofrece **Reembolsar este pago** o **Reabrir la reserva** (si las fechas siguen libres). Se informa al cliente de que el pago se está revisando.

### La opción de anticipo no se ofrece para una reserva.
Con el pago restante en línea, el anticipo solo se ofrece cuando la recogida está más lejos que las horas de cancelación gratuita más 24 horas. Si está más cerca, el cliente paga el importe completo.

### Un cliente no puede añadir otro artículo ni usar un cupón con una reserva.
Una reserva cuyo importe restante se paga en línea se paga por separado, y por ahora no se pueden usar cupones con ella. El cliente la completa primero y después sigue comprando.

### Faltan Marcar pago recibido, Procesar importe restante o la subida del comprobante.
No se ofrecen en una reserva cuyo importe restante se paga en línea, porque todos los pagos pasan por un pedido de WooCommerce. Usa **Enviar enlace de pago** para cobrar el resto.

### Se ha rechazado una tarjeta. ¿Se cancela la reserva?
No. La reserva queda a la espera del pago y el cliente puede volver a pagar desde el enlace **Pagar** de WooCommerce. Solo se cancela automáticamente si no llega ningún pago dentro del **Plazo de pago (minutos)**.

## 🙋 6. Pago restante en línea: preguntas frecuentes

Estas preguntas se aplican cuando **Pago restante** está configurado como **En línea, antes de que termine el periodo de cancelación gratuita**. Consulta [Pago restante](../02-core-configuration/payments.md#remaining-payment).

### ¿Por qué se ha cancelado una reserva sin reembolso?
El cliente no pagó el importe restante antes del plazo (la recogida menos el **Plazo de cancelación (horas)**). Lo que se pagó se conserva y el cliente recibió el correo electrónico de cancelación. El historial de la reserva indica el motivo. Si quieres cancelar tú mismo una reserva así después de que se haya agotado el plazo del cliente, usa **Cancelar sin reembolso** en el cuadro **Gestión de pagos**.

### El plazo ha vencido y la reserva no se ha cancelado.
MHM Rentiva no cancela por sí mismo cuando una transferencia bancaria del importe restante está **En espera** en WooCommerce (confírmala o usa **Cancelar sin reembolso**), cuando la reserva ha cambiado sin que el cliente lo haya pedido (el cliente dispone de al menos 24 horas tras el correo electrónico) o cuando no se pueden distinguir sus pagos (un pedido compartido con otros artículos, más de una moneda o registros que no coinciden). Un aviso en la lista de reservas y en el escritorio cuenta estas reservas y enlaza a ellas.

### El cliente pagó después de que se cancelara la reserva.
El pago no se aplica y la reserva no se reabre. Un aviso en la reserva ofrece **Reembolsar este pago** o **Reabrir la reserva** (si las fechas siguen libres). Se informa al cliente de que el pago se está revisando.

### La opción de anticipo no se ofrece para una reserva.
Con el pago restante en línea, el anticipo solo se ofrece cuando la recogida está más lejos que las horas de cancelación gratuita más 24 horas. Si está más cerca, el cliente paga el importe completo.

### Un cliente no puede añadir otro artículo ni usar un cupón con una reserva.
Una reserva cuyo importe restante se paga en línea se paga por separado, y por ahora no se pueden usar cupones con ella. El cliente la completa primero y después sigue comprando.

### Faltan Marcar pago recibido, Procesar importe restante o la subida del comprobante.
No se ofrecen en una reserva cuyo importe restante se paga en línea, porque todos los pagos pasan por un pedido de WooCommerce. Usa **Enviar enlace de pago** para cobrar el resto.

### Se ha rechazado una tarjeta. ¿Se cancela la reserva?
No. La reserva queda a la espera del pago y el cliente puede volver a pagar desde el enlace **Pagar** de WooCommerce. Solo se cancela automáticamente si no llega ningún pago dentro del **Plazo de pago (minutos)**.

## Lista de comprobación
1. Validez de las claves de la API (prueba frente a real).
2. Bloqueos del cortafuegos (WAF).
3. Corrección de la URL de webhook/callback.
4. Sincronización de estados de WooCommerce.
5. Hay un método de pago distinto de contra reembolso activado para los alquileres.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | 6.5.0 | Se han añadido preguntas sobre el pago restante. |
| 01.12.2026 | 6.5.0 | Se han añadido preguntas sobre el pago restante. |
| 18.11.2026 | 6.4.0 | Se han añadido preguntas sobre el carrito, la página de pago y los invitados. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se han añadido los códigos de error de la API, la correspondencia de estados y detalles sobre la coherencia del libro contable (Ledger). |
