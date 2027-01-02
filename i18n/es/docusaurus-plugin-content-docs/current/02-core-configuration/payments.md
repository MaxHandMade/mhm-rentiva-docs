---
id: payments
title: "Configuración de pagos"
sidebar_label: "Ajustes de pago"
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva basa sus operaciones financieras en **WooCommerce**, la plataforma de comercio electrónico más popular del mundo. Esto significa que puedes usar cientos de pasarelas de pago (Stripe, PayPal, iyzico, etc.) sin ningún desarrollo adicional.

---

## 💳 Escenarios del flujo de pago

El sistema gestiona los pagos a través de dos canales principales:

### 1. Pagos en la parte pública (cliente)
Todas las transacciones de alquiler que realizan los clientes en tu web pasan por el carrito de **WooCommerce**.
- **Proceso:** El cliente selecciona un vehículo > fija las fechas > hace clic en «Alquilar ahora» > el producto se añade al carrito > introduce los datos de la tarjeta en la página de pago.
- **Nota importante:** Cuando el cliente completa el pago, el pedido de WooCommerce pasa a «En proceso» o «Completado»; en consecuencia, la reserva de MHM Rentiva se establece automáticamente como «Confirmado».
- **Invitados:** Un visitante que no ha iniciado sesión puede reservar sin cuenta. El formulario de reserva no pide nada adicional; el nombre, el correo electrónico y el teléfono de los datos de facturación de la página de pago se guardan en la reserva.

### 2. Aspecto del carrito y de la página de pago

Las páginas de carrito y de pago muestran los pasos de la reserva y un resumen del alquiler (vehículo, fechas, desglose del precio) encima del formulario de WooCommerce. Los importes se etiquetan según lo que paga el cliente:

| Dónde | Etiqueta | Significado |
| :--- | :--- | :--- |
| Carrito y página de pago | **A pagar ahora** | El importe que se cobra ahora (el anticipo o el precio completo; 0 en una [solicitud de alquiler](#pay-at-pickup)). |
| Resumen de la reserva | **A pagar en la recogida** | El importe restante que se paga cuando se entrega el vehículo. Cuando el importe restante se paga en línea, esta fila muestra en su lugar, por ejemplo, **En línea antes del 24 de diciembre de 2026 a las 10:00**. |
| Página de agradecimiento | **Anticipo pagado** / **Anticipo a enviar** | La fila del anticipo refleja el estado del dinero: pago recibido o transferencia bancaria aún pendiente de enviar. |

Cuando el carrito tiene un alquiler junto con otros productos, las opciones de pago de la página de pago usan el color de acento de la tarjeta del anticipo. Para desarrolladores de temas: en ese caso los tokens de acento `--rvs-*` se declaran en `#payment`, así que un tema los lee en `#payment` o en un elemento situado debajo.

### 3. Página de carrito clásica

Cuando el carrito contiene un alquiler, MHM Rentiva muestra las páginas de carrito y de pago **clásicas** de WooCommerce aunque tus páginas usen el bloque Carrito o Finalizar compra, para que se muestren los pasos de la reserva, el anticipo y el importe restante. Un carrito que solo contiene productos de la tienda mantiene el bloque Carrito, y un pedido sin reserva sigue usando el bloque Finalizar compra.

- **Ajuste:** MHM Rentiva > Ajustes > pestaña Pago > **Página de carrito clásica** (activado por defecto). Desactívalo solo si has personalizado el propio bloque Carrito.
- El carrito clásico se mantiene hasta que se vacía ese carrito.
- Si tu página de carrito o de pago usa un bloque, un administrador ve un aviso en las pantallas de MHM Rentiva y en la página Plugins que lo explica. Haz clic en **Entendido, no volver a mostrar esto** para ocultarlo; la elección se guarda por administrador.
- Con el ajuste desactivado, el bloque Finalizar compra puede seguir mostrando todos los métodos de pago para un alquiler, pero un método que no está permitido para alquileres (ver más abajo) se rechaza al elegirlo.

### 4. El contra reembolso no se ofrece para alquileres

El método **Contra reembolso** de WooCommerce nunca se ofrece para un alquiler: un anticipo pagado en la puerta no es un anticipo, y lo restante se paga de todos modos en la recogida. Esto se aplica a cualquier carrito que contenga una reserva, incluido un carrito mixto (un pedido tiene un solo método de pago). El ajuste de contra reembolso de tu tienda no se modifica, así que los pedidos solo de la tienda lo conservan.

- Si el contra reembolso es el único método activado, el cliente ve: «El contra reembolso no se ofrece para alquileres y todavía no hay ningún otro método de pago configurado. Ponte en contacto con nosotros para completar tu reserva.» Activa otro método (tarjeta, transferencia bancaria) en WooCommerce > Ajustes > Pagos.
- Si aun así se elige este método (por ejemplo, en el bloque Finalizar compra con el ajuste de carrito clásico desactivado), se rechaza con «El contra reembolso no está disponible para una reserva. Elige otro método de pago.» y no se crea ninguna reserva.

### 5. Oferta de cuenta para invitados

Mientras haya un alquiler en el carrito, un invitado ve la casilla «¿Crear una cuenta?» de WooCommerce en la página de pago, aunque el ajuste de tu tienda para crear cuentas al finalizar la compra esté desactivado. Ese ajuste de la tienda no se modifica y los demás carritos lo siguen. Un invitado que crea una cuenta ve la reserva en **Mi cuenta**; un invitado que no la crea no tiene página Mi cuenta, así que ve la reserva en la página de agradecimiento y en los correos electrónicos.

### 6. Elegir de nuevo el mismo vehículo

Si el mismo vehículo se vuelve a enviar al carrito con fechas que se solapan (por ejemplo, el cliente pulsa el botón Atrás del navegador y vuelve a hacer clic en «Alquilar ahora»), la nueva elección **sustituye** a la línea anterior en lugar de añadirse junto a ella. El cliente ve: «Tu carrito ya contenía "Vehículo" para fechas que se solapan. Ahora contiene tu última elección (fecha - fecha).» El importe no se duplica. Un vehículo distinto, o fechas consecutivas (un alquiler se devuelve cuando se recoge el siguiente), se mantienen como líneas separadas.

Si aun así un carrito acaba conteniendo el mismo vehículo dos veces para fechas que se solapan, la página de pago no culpa a otro cliente; dice: «Tu carrito contiene "Vehículo" más de una vez para fechas que se solapan. Elimina la línea sobrante para continuar.»

Cuando dos clientes compiten por las mismas fechas, el que pierde ve un único mensaje indicando que el vehículo ya no está disponible para esas fechas. En la página del carrito se elimina la línea y se muestra ese motivo.

### 7. Pagos desde la administración y fuera de línea
Se usan para las reservas creadas manualmente desde el panel de administración.
- **Cobro en efectivo:** Si cobras en efectivo al entregar el vehículo, puedes marcarlo como «Pago fuera de línea» desde los detalles de la reserva.
- **Transferencia bancaria:** Funciona integrada con el método «BACS» (transferencia bancaria) de WooCommerce. Tras un pedido por transferencia, la página de agradecimiento muestra una tarjeta **Tu transferencia** con el número de pedido como referencia, el importe a enviar (el total del pedido tal como lo cobra WooCommerce, incluidos impuestos, cupones y cargos) y el importe a pagar en la recogida. Un cliente con sesión iniciada sube el justificante de la transferencia desde la reserva en Mi cuenta (**Subir comprobante**); a un invitado se le pide que envíe el justificante por correo electrónico, con el número de pedido, a la dirección de correo de la tienda. La reserva se confirma cuando apruebas el pago.
  - **Hora límite de pago:** mientras **Activar cancelación automática** está activa, la tarjeta muestra además **Enviar antes de** con la hora (la hora de la reserva más el **Plazo de pago (minutos)**) y la frase «Si el pago no se aprueba antes de esa hora, la reserva se cancela automáticamente.». El correo de la reserva del cliente termina con el mismo aviso, con fecha y hora («Envía tu transferencia antes de: …»); se añade aunque hayas editado el cuerpo del correo, y también cuando vuelves a enviar el correo desde la pantalla de la reserva. No se muestra en una transferencia del importe restante, con la cancelación automática desactivada ni en una reserva que no se cancela automáticamente (por ejemplo, una que introdujiste a mano como fuera de línea o una que espera una revisión de reembolso).
  - **Los datos de tu cuenta (desde la 6.10.0):** el correo de confirmación y la reserva en Mi cuenta muestran además tus cuentas bancarias, la referencia y el importe a enviar, para el primer pago y para el importe restante.
  - **Archivo del comprobante:** JPG, PNG o PDF, de hasta 5 MB (o el límite de subida del servidor, si es menor). Un archivo mayor se rechaza con «El comprobante es demasiado grande. El tamaño máximo es 5 MB.»
- **Pedidos no pagados:** Un pedido que no tiene una reserva detrás (por ejemplo, una página de pago que se interrumpió) no se puede pagar, así que no puede llegar dinero sin una reserva.

![Tarjeta de transferencia en la página de agradecimiento](/img/docs/screens/thankyou-transfer-send-by.webp)

*Página de agradecimiento: datos bancarios y la tarjeta de transferencia con "Enviar antes de"*

### 8. Reserva en una sola página {#one-page-booking}

Desde la 6.10.0. Con **Reserva en una sola página** activada en **MHM Rentiva > Ajustes > pestaña Pago**, el botón **Reservar ahora** de un coche con fechas lleva directamente a la página de finalizar compra. Allí el cliente elige las fechas y los extras, acepta el contrato de alquiler, introduce sus datos y paga. No hay un paso de reserva aparte.

- Está **activada en una primera instalación y desactivada en un sitio que ya usa MHM Rentiva**, hasta que la actives.
- En ese caso, el carrito contiene un solo alquiler cada vez.
- Los alquileres que se pagan en la recogida, los traslados y los carritos con otros productos mantienen los dos pasos.

---

## 💰 Sistema de anticipo

MHM Rentiva incluye una lógica avanzada de anticipo (pago por adelantado).
- **Configuración:** Establece el anticipo por vehículo o para todo el sitio en MHM Rentiva > Ajustes > pestaña Pago: **Tipo de pago del alquiler** (*Pago completo obligatorio*, *Anticipo (porcentaje)* o [*Pago en la recogida*](#pay-at-pickup)) y **Porcentaje de anticipo (%)**. Un vehículo con su propio porcentaje de anticipo usa ese porcentaje en su lugar. El anticipo por defecto para todo el sitio es del 10 %.
- **Cómo funciona:** Si el coste total del alquiler del vehículo es 1000 y el anticipo está configurado al 20 %, solo se reflejan 200 en el carrito de WooCommerce. Los 800 restantes aparecen como **A pagar en la recogida**, o como **En línea antes del 24 de diciembre de 2026 a las 10:00** cuando el importe restante se paga en línea (ver más abajo).
- **Las dos partes siempre suman el total.** El importe restante es el total menos el anticipo, así que una reserva con anticipo nunca cuesta ni un céntimo más que su total.

:::tip Nota para desarrolladores
La clase `DepositCalculator::calculate_deposit()` se usa para los cálculos del anticipo. Esta clase también tiene en cuenta los servicios adicionales y los impuestos.
:::

---

## ⏰ Pago restante: en la recogida o en línea {#remaining-payment}

En una reserva con anticipo, **Pago restante** determina cómo se cobra el resto. Configúralo en **MHM Rentiva > Ajustes > Gestión de reservas**, en **Ajustes de gestión de tiempos**.

| Opción | Qué ocurre |
| :--- | :--- |
| **En la recogida** (por defecto) | El cliente paga el importe restante cuando se le entrega el vehículo. Así es como MHM Rentiva ha funcionado siempre. |
| **En línea, antes de que termine el periodo de cancelación gratuita** | El cliente paga el importe restante a través de tu web, mediante un enlace de pago, antes de que termine la cancelación gratuita. Si no lo ha pagado para entonces, la reserva se cancela y el anticipo no se reembolsa. |

El periodo de cancelación gratuita es el **Plazo de cancelación (horas)** de la misma sección. El plazo de pago vence ese número de horas antes de la recogida.

Cuando guardas el ajuste como **En línea**, un aviso enumera lo que cambia: ya no puedes marcar un importe restante como pagado en efectivo para tus propios vehículos (se paga mediante un enlace de pago), las reservas manuales de estos vehículos se crean por el importe completo con un enlace de pago en lugar de un pago fuera de línea, y la opción de anticipo no se ofrece cuando faltan menos del periodo de cancelación más 24 horas para la recogida.

:::info Las reservas existentes no cambian
Una reserva registra sus condiciones de pago restante al crearse: la política, las horas de cancelación gratuita y el plazo. Cambiar el ajuste más adelante no afecta a las reservas que ya existen. Las reservas hechas antes de la 6.5.0 se pagan en la recogida, como antes. No se ejecuta ningún paso en la base de datos al actualizar.
:::

### Qué ve el cliente

- **Página del vehículo:** la línea del anticipo dice «Se paga al reservar; el resto, en línea antes de que termine el periodo de cancelación gratuita».
- **Carrito y página de pago:** la fila que antes mostraba **A pagar en la recogida** muestra, por ejemplo, **En línea antes del 24 de diciembre de 2026 a las 10:00**, con una frase debajo: «Si el resto no se paga antes del 24 de diciembre de 2026 a las 10:00, la reserva se cancela y el anticipo no se reembolsa.» El resumen de la reserva, la tarjeta de transferencia bancaria y el correo de confirmación usan la misma redacción.
- **Mi cuenta:** la reserva muestra la fecha límite de pago y un botón **Pagar el importe restante**. Este abre un pedido de WooCommerce por el importe pendiente, que se paga con cualquier método de pago activo en tu web.
- **Correo electrónico:** se envía un recordatorio con el importe y el enlace de pago 24 horas antes del plazo.

Solo se ofrece un anticipo cuando hay tiempo para pagar el resto: cuando faltan menos de las horas de cancelación gratuita más 24 horas para la recogida, el cliente paga el importe completo.

![Tarjeta de reserva con el resto en línea](/img/docs/screens/booking-card-remaining-online.webp)

*Página del vehículo: tarjeta de reserva con el depósito y "En línea antes del …" para el resto*

![Pago con el resto en línea](/img/docs/screens/checkout-remaining-online.webp)

*Pago: resumen de la reserva con el depósito, el resto y su plazo*

![Detalle de reserva en Mi cuenta con "Pagar el importe restante"](/img/docs/screens/account-booking-remaining.webp)

*Mi cuenta > detalle de reserva: progreso, plazo del resto y "Pagar el importe restante"*

### Qué puedes hacer como administrador

En la pantalla de edición de la reserva, en la caja **Gestión de pagos**:

- **Enviar enlace de pago** envía al cliente por correo electrónico el enlace del importe restante, en cualquier momento.
- **Cancelar sin reembolso** aparece cuando el plazo del cliente ha vencido y el importe restante sigue sin pagar. Introduce el motivo (es obligatorio y se guarda en el historial de la reserva) y confirma. Al cliente no se le reembolsa nada y recibe el mismo correo que en la cancelación automática.
- **Marcar como pagado**, **Procesar importe restante** y la subida del comprobante por parte del cliente no se ofrecen en estas reservas, porque todos los pagos pasan por un pedido de WooCommerce. Tampoco se ofrece aprobar un justificante de transferencia bancaria.

MHM Rentiva también muestra avisos en su lista de reservas y en el escritorio para los casos que requieren tu atención: una deuda sin pagar después de entregar el vehículo, una retención que venció sin pago, un pago que llegó después de la cancelación, una transferencia bancaria todavía pendiente después del plazo y una reserva introducida a mano que nadie ha pagado. Cada aviso enlaza a las reservas correspondientes.

### Qué ocurre al vencer el plazo

- Una reserva que todavía debe el importe restante se **cancela sin reembolso**, y solo antes de la recogida. Lo que el cliente pagó se conserva y el cliente recibe el correo de cancelación.
- **Una transferencia bancaria en espera aplaza la cancelación.** Un pedido que espera en WooCommerce como **En espera** (una transferencia que aún no has confirmado) no se cancela por ti: confirma la transferencia o usa **Cancelar sin reembolso**. Un pedido que solo está **Pendiente** no la aplaza.
- Una reserva **no la cancela el sistema** cuando se ha modificado sin que el cliente lo pidiera (cambiaste la recogida, le recalculaste el precio o la reabriste tras una cancelación). Se avisa al cliente por correo electrónico y dispone de al menos 24 horas para pagar o cancelar sin coste. Después, la decisión es tuya.
- Una reserva cuyos pagos no se pueden distinguir (un pedido que también contiene otros artículos, pagos en más de una moneda o registros que no coinciden) se deja retenida para ti en lugar de cancelarse, y no se hace ningún reembolso automáticamente. Resuélvelo en WooCommerce.
- **Un pago que llega después de la cancelación no se aplica** y no reabre la reserva. Verás una advertencia en la reserva con **Reembolsar este pago** y **Reabrir la reserva**, y al cliente se le informa por correo electrónico de que el pago se está revisando.

### Se paga por separado

Una reserva cuyo importe restante se paga en línea se paga sola:

- No se puede añadir a un carrito que contenga otros artículos, y no se puede añadir nada más junto a ella. El cliente ve «Esta reserva se paga por separado. Completa o elimina primero los demás artículos de tu carrito y vuelve a añadir esta reserva.»
- **Por ahora no se pueden usar cupones** con ella: «No se pueden usar cupones con una reserva cuyo resto se paga en línea antes de un plazo.»

### Correos electrónicos

Cuatro correos para el cliente forman parte de este flujo. Cada uno tiene su propio interruptor **Activado** en **MHM Rentiva > Ajustes > Plantillas de aviso** (su texto no se edita ahí): **Recordatorio del pago restante (cliente)**, **Cancelada: pago restante no recibido (cliente)**, **Reserva modificada: pago restante (cliente)** y **Pago recibido después de la cancelación (cliente)**. El correo del enlace de pago, **Enlace de pago del importe restante (cliente)**, se envía cuando pulsas **Enviar enlace de pago**. Consulta [Plantillas de aviso](./notification-templates.md).

:::info MHM Rentiva Pro
Con MHM Rentiva Pro 6.7.0, el vehículo de un vendedor siempre cobra el importe restante en línea, diga lo que diga este ajuste. Consulta las páginas de vendedores para ver qué ven los vendedores y sus clientes.
:::

---

## 🤝 Pago en la recogida: sin pago en el sitio {#pay-at-pickup}

Desde la 6.9.0. Si cobras el importe completo al entregar el vehículo, elige **Pago en la recogida**. El sitio no pide entonces tarjeta, transferencia bancaria ni anticipo. El visitante envía una **solicitud de alquiler**, tú la apruebas o la rechazas, y la reserva es definitiva cuando la apruebas. El ajuste está desactivado por defecto.

:::warning Antes de activarlo
- **Si usas MHM Rentiva Pro, actualiza primero Pro a su última versión** y activa después este ajuste. Una versión anterior de Pro cuenta como ingresos las solicitudes sin pagar.
- Consulta los ingresos en **los informes propios de MHM Rentiva**. WooCommerce Analytics cuenta también las solicitudes que aún no se han pagado.
:::

### Cómo activarlo

1. Ve a **MHM Rentiva > Ajustes > pestaña Pago** y pon **Tipo de pago del alquiler** en **Pago en la recogida**.
2. Indica el **Plazo para aprobar una solicitud (horas)**: 24 por defecto, de 1 a 720. La solicitud que no apruebes en este plazo se cancela, el vehículo puede volver a alquilarse y el cliente recibe un correo electrónico. Si la recogida es antes, el plazo termina en la recogida.
3. Guarda. Si la pantalla dice que falta tu página de finalizar compra, pulsa **Crear la página de finalizar compra**. Si dice que la página no está publicada, ábrela con **Editar la página** y publícala. Sin esta página los visitantes no pueden enviar solicitudes.

Aparece un segundo aviso cuando alguno de los tres correos al cliente de una solicitud está desactivado, porque entonces los clientes no sabrían nada de ti.

![Pago en la recogida en los ajustes de pago](/img/docs/screens/pickup-settings-es.webp)

*Ajustes > pestaña Pago con «Pago en la recogida»*

Mientras está activo, los porcentajes de anticipo de cada vehículo, el ajuste **Pago restante** y el **Aviso de pago anticipado** no se usan para tus propios vehículos. No se borra nada: vuelven a funcionar cuando eliges otro tipo de pago.

### Dónde se aplica

Se aplica a los alquileres de **tus propios vehículos**. Lo siguiente se paga como antes, elijas lo que elijas aquí:

- los vehículos de vendedores (Pro),
- los traslados,
- los demás productos de tu tienda.

No pueden compartir carrito con una solicitud de alquiler. Se le indica al cliente que envíe o quite antes la solicitud.

### Qué ve el visitante

- **Página de finalizar compra:** el vehículo, las fechas y el precio, los datos del cliente y el cuadro **Pago en la recogida** en lugar de los métodos de pago. **A pagar ahora** es 0 y el importe completo aparece en **A pagar en la recogida**. El botón dice **Enviar solicitud de alquiler**.
- **Página de agradecimiento:** «Hemos recibido tu solicitud», con el número de solicitud, las fechas y el momento límite de tu respuesta.
- **Mi cuenta:** la reserva está **Pendiente**, con **A pagar en la recogida** bajo el importe. No hay botón de pago.
- **Varios vehículos** pueden pedirse en una sola solicitud. Cada uno es su propia reserva: apruebas, rechazas y marcas el pago de cada uno por separado.

![Página de finalizar compra de una solicitud](/img/docs/screens/pickup-checkout-es.webp)

*Página de finalizar compra: la solicitud se envía sin pago*

### Responder a una solicitud

La solicitud espera en la lista de reservas como **Pendiente**, con el momento límite de respuesta bajo su estado. Usa **Aprobar** o **Rechazar** en la fila, o **Aprobar solicitud** y **Rechazar solicitud** en el cuadro **Gestión de pagos** de la reserva.

- **Aprobar** confirma la reserva. Si las fechas se ocuparon entretanto, se deniega indicando el motivo: mueve antes la reserva a otras fechas u otro vehículo.
- **Rechazar** cancela la reserva. El vehículo puede volver a alquilarse.
- **Sin respuesta a tiempo:** la solicitud se cancela sola. Funciona también con la cancelación automática desactivada.

El cliente recibe un correo en cada uno de estos casos. Los textos están en [Plantillas de aviso](./notification-templates.md).

![Cuadro Gestión de pagos de una solicitud](/img/docs/screens/pickup-box-es.webp)

*Pantalla de edición de la reserva: la solicitud espera tu respuesta*

### Marcar el pago

Cobra el importe al entregar el vehículo y pulsa después **Marcar como pagado** en el cuadro **Gestión de pagos**. Desde ese momento la reserva cuenta como ingreso.

- Una reserva aprobada **no se cancela por no estar pagada**. Cuando pasa la hora de recogida, la lista y el cuadro dicen **Pago sin marcar** hasta que lo marques.
- **¿Lo marcaste por error?** Pulsa **Retirar la marca de pago**. El estado de la reserva no cambia y sale de los ingresos. Se puede hacer mientras no haya un reembolso registrado.
- El precio de una reserva pagada no se puede cambiar. Retira antes la marca.
- **El reembolso se hace manualmente.** Lo registras en la reserva; no se mueve dinero automáticamente, porque el sitio no cobró nada.

### Protección contra solicitudes falsas

Enviar una solicitud no cuesta nada y retiene el vehículo hasta que respondes. Por eso hay un límite de solicitudes sin responder:

- 5 para la misma dirección de correo o cuenta, 10 para la misma dirección de internet,
- 10 vehículos en una solicitud.

Las solicitudes que vencieron sin respuesta en los últimos 7 días también cuentan. Si en los últimos 7 días se rechazaron solicitudes por este límite, su número aparece bajo el ajuste.

Esto frena el abuso, pero no es una protección completa. Para más protección, desactiva la compra como invitado en **WooCommerce > Ajustes > Cuentas y privacidad**.

:::note Sitios detrás de un proxy o CDN
Si tu sitio está detrás de un proxy como Cloudflare, puede parecer que todos los visitantes vienen de la dirección del proxy. La red de un hotel o de una oficina también comparte una dirección. Los desarrolladores pueden indicar las cabeceras de proxy de confianza con el filtro `mhmrentiva_trusted_proxy_ip_headers` y cambiar los límites con `mhmrentiva_pickup_request_limits`; 0 desactiva un límite.
:::

### Antes de volver a una versión anterior

MHM Rentiva 6.8.x no conoce las solicitudes: las contaría como ingresos y podría cancelar las que no están pagadas. Antes de volver, elige otro tipo de pago, guarda, responde a las solicitudes que esperan y marca los pagos que hayas recibido.

---

## 🧾 Aviso de pago anticipado en el pago {#-prepayment-notice-checkout}

Desde la 6.6.0 puedes mostrar al cliente el importe que acepta pagar por adelantado antes de hacer la reserva. Está desactivado de forma predeterminada; actívalo, y elige texto o casilla, en **Aviso de pago anticipado** en [Ajustes de reservas](./booking-settings.md#-prepayment-notice).

- El aviso aparece encima del botón que confirma la reserva en el pago, y en la página de pago de una reserva que se paga más tarde. El importe es el que se debe ahora: el anticipo en una reserva con anticipo y, en caso contrario, el precio total.
- No se muestra cuando el cliente paga el importe restante.
- Con **El cliente marca una casilla**, no se puede hacer la reserva hasta que se marque la casilla.
- Cada vez que se muestra se guarda con la reserva y aparece en su cuadro **Documentos** (consulta [Documentos de alquiler](../03-features-usage/rental-documents.md)). Si tu tema elimina el aviso de la página, el registro indica «no verificado».
- El pago sigue en la página clásica cuando hay un alquiler en el carrito, así que el aviso aparece ahí. Un pago enviado directamente a la API Store de WooCommerce, sin la página, tiene que confirmar el pago anticipado en la solicitud cuando el modo de casilla está activado.

---

## 🔎 Pedidos pagados cancelados y revisión de reembolso {#-cancelled-paid-orders-and-refund-review}

Cuando cancelas un pedido pagado en WooCommerce, la reserva se cancela con él y, si el pedido aún contiene dinero que se puede reembolsar, la reserva pasa a **revisión de reembolso**. Desde la 6.6.0.

- Recibes un correo electrónico, el pedido recibe una nota y el historial de la reserva lo registra. La revisión es la misma que se describe en **Requiere revisión** en [Reservas](../03-features-usage/bookings.md#cancellation-and-refund): reembolsa el pedido (en un pedido compartido, solo la línea de esta reserva) o cierra la revisión con **No corresponde ningún reembolso** y un motivo.
- Una revisión que ya cerraste con «No corresponde ningún reembolso» no se reabre; en su lugar, el pedido recibe una nota y el registro una línea.
- Si el pedido se reabre mientras la revisión está abierta, la revisión sigue abierta.
- **Comprobación cada hora.** Una vez por hora, el plugin busca pedidos cancelados que aún contienen dinero pagado, incluidos los pedidos cancelados antes de esta versión. Nunca cambia el estado de una reserva. Tras actualizar a la 6.6.0, las primeras comprobaciones también recorren los pedidos cancelados más antiguos, por lo que puedes recibir un correo de revisión por cada uno.
- **Aviso.** Mientras hay reservas en espera, la lista de reservas y el escritorio muestran un aviso permanente, por ejemplo «1 reserva espera una revisión de reembolso: tiene dinero pagado que necesita tu decisión», con un enlace a la lista filtrada.

### Un pedido con varias reservas o productos

Desde la 6.10.0, cancelar una reserva de un pedido así **reembolsa solo su parte**, a través del método de pago del pedido. Las demás reservas y productos no se tocan. Cuando la parte no se puede calcular con seguridad, no se reembolsa nada por sí solo: la reserva espera en **Requiere revisión** y su caja **Reembolsar** indica qué hacer. Los pasos están en [Reservas](../03-features-usage/bookings.md#shared-orders).

### Un reembolso que se envió pero no consta en el pedido {#refund-without-record}

Puede ocurrir que el método de pago envíe un reembolso, pero WooCommerce no pueda guardarlo en el pedido. Desde la 6.10.0, la caja **Reembolsar** de la reserva dice entonces **El reembolso se envió, pero el pedido no tiene constancia de él**, y MHM Rentiva no inicia ningún otro reembolso en ese pedido.

**No lo reembolses de nuevo.** Comprueba el reembolso en tu método de pago y luego regístralo manualmente en el pedido de WooCommerce.

---

## ⏱️ Plazo de pago y método de pago

- **El plazo de pago se cuenta desde la hora de la reserva** y se guarda con la reserva. La cancelación automática lee esa hora guardada. Un cliente cuya tarjeta falla y que cambia después a transferencia bancaria recibe un plazo más largo, nunca más corto. Las transferencias bancarias usan **Plazo de pago por transferencia bancaria (minutos)** cuando lo has configurado (consulta [Ajustes de reservas](./booking-settings.md)).
- **Una transferencia bancaria nunca espera más allá de la recogida** (desde la 6.10.0). Cuando la recogida llega antes que el plazo de pago, el tiempo termina en la recogida.
- **Se muestra el método de pago real.** El cuadro **Gestión de pagos** y la lista de reservas muestran el método de pago del pedido de WooCommerce, por ejemplo el título de tu pasarela de transferencia bancaria, en lugar de un genérico «En línea».
- **La pantalla de pedido de WooCommerce** ya no muestra las claves internas de MHM Rentiva entre los campos personalizados; un enlace **Reserva: #N** te lleva a la reserva.

:::note Actualización desde una versión anterior
Las reservas abiertas antes de la actualización pueden cancelarse una vez unos minutos antes de lo esperado, porque el plazo ahora se cuenta desde la hora de la reserva.
:::

---

## 🔄 Cambios de precio y pagos repetidos {#price-changes-and-retries}

Desde la versión 6.7.0:

- **Un carrito abierto sigue el precio actual.** Si cambias el [calendario de precios](../03-features-usage/pricing-calendar.md) mientras un alquiler espera en un carrito, el carrito pasa al precio nuevo. Si el total ha cambiado, o ya no es posible el anticipo, el pedido se rechaza una vez con «El precio de tu alquiler ha cambiado. Revisa el nuevo total.» y el cliente ve el nuevo total antes de pagar. Si no se puede calcular el precio de un vehículo, se indica su nombre.
- **Los límites de días de alquiler también se aplican en el carrito y en el pago.** Si aumentas el mínimo después de que se haya añadido un alquiler, su línea se elimina del carrito con un mensaje. Un pedido pagado nunca se rechaza y los traslados están exentos.
- **Tras un pago rechazado,** el cliente puede volver a intentarlo con el mismo anticipo o cambiar entre **Anticipo** y **Pago completo**. El nuevo pedido recibe su propia reserva. La primera reserva, sin pagar, se cancela, su historial anota el número del nuevo pedido y el cliente no recibe un correo de cancelación.
- **Ya no se cobra un anticipo** cuando falta menos de una hora para la fecha en que vence el importe restante, tampoco en la página de pago del pedido. En ese caso el cliente paga el importe completo.
- **El botón del pedido espera** después de que el cliente cambie entre anticipo y pago completo, hasta que el nuevo total aparece en la página. En un carrito con otros productos, **Anticipo** sigue seleccionado.
- **Un alquiler pagado por completo** se registra sin un resto de anticipo, en la pantalla de la reserva y en el contrato de alquiler.
- **Cuando un pedido falla o queda en espera,** un alquiler en curso conserva su estado, una reserva cancelada sigue cancelada y se conserva el pago que registraste a mano. El pedido recibe una nota.

---

## 🔁 Detalles de pago que conviene conocer

- **Una tarjeta rechazada no cancela la reserva.** La reserva queda a la espera del pago y el cliente puede volver a pagar con el enlace **Pagar** de WooCommerce. Solo se cancela automáticamente si no llega ningún pago dentro del **Plazo de pago (minutos)** (consulta [Ajustes de reservas](./booking-settings.md)).
- **Una transferencia reservada demasiado tarde para un anticipo** (Pro): cuando el importe restante del vehículo se paga en línea, una transferencia cuyo inicio está a menos de las horas de cancelación gratuita más 24 horas se paga por completo, igual que un alquiler. Esto incluye el vehículo de un vendedor, que siempre cobra el importe restante en línea.
- **Mover una reserva a otro vehículo** mientras el pago de su anticipo sigue en curso (por ejemplo, una transferencia bancaria en espera) conserva las condiciones de pago de la reserva, y el importe restante no se pierde. Un cambio entre tus propios vehículos y vehículos de vendedores espera hasta que el pago se completa o su pedido se cancela.
- **Un pedido de pago restante solo salda el saldo con dinero nuevo.** Un pago a través del enlace actual de la reserva, por el importe total adeudado, salda el saldo. Un enlace caducado, o un pedido que se vuelve a pagar después de un pago anterior, deja el saldo como está y muestra una advertencia en la reserva hasta que haces clic en **Lo he comprobado**.
- **Tiendas que introducen los precios sin impuestos:** cuando se recalcula el precio de una reserva después de pagar su anticipo, el importe restante tiene en cuenta el impuesto del anticipo, y los reembolsos se cuentan sin su impuesto cuando MHM Rentiva calcula cuánto dinero ha conservado.
- **Una transferencia en el carrito** muestra su ruta y la hora de recogida, y ninguna fecha de devolución.
- **La página de agradecimiento de un alquiler cancelado o reembolsado** ya no dice que se ha recibido la reserva ni muestra los datos bancarios para pagarla.

---

## 🛠️ Métodos de pago compatibles

Todos los plugins compatibles con WooCommerce funcionan con MHM Rentiva. Los más utilizados:
- **Globales:** Stripe, PayPal, Square.
- **Locales (Turquía):** iyzico, PayTR, Param.

---

![Ajustes > pestaña Ajustes de pago](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Ajustes > pestaña Pago — pantalla del anticipo y otros ajustes*

---

---

### Resumen de la sección
- **WooCommerce es obligatorio** para los pagos en la parte pública.
- Los alquileres usan las páginas de carrito y de pago clásicas; el **contra reembolso** no se ofrece para alquileres.
- La función **Anticipo** te permite cobrar pagos por adelantado.
- Hay soporte para pagos **Fuera de línea** en las reservas creadas manualmente.
- **Pago en la recogida** acepta solicitudes de alquiler sin pago en el sitio.
- El ajuste **Pago restante** te permite cobrar el resto de un anticipo en línea, antes de que termine la cancelación gratuita.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Reserva en una sola página; una reserva cancelada reembolsa su parte de un pedido compartido; reembolsos sin constancia; datos bancarios en el correo y en Mi cuenta; el plazo de la transferencia termina en la recogida. |
| 29.12.2026 | 6.9.0 | **Pago en la recogida**: solicitudes de alquiler sin pago en el sitio. |
| 27.12.2026 | 6.8.0 | Varias reservas o productos en un pedido: cancelar una nunca reembolsa el pedido; reembolsa la línea de la reserva. |
| 23.12.2026 | 6.7.0 | Cambios de precio en un carrito abierto, límites de días de alquiler en el pago, repetir un pago rechazado, anticipos tardíos y pedidos fallidos o en espera. |
| 14.12.2026 | 6.6.0 | Aviso de pago anticipado, revisión de reembolso de pedidos pagados cancelados, comprobación cada hora y aviso, plazo de pago contado desde la hora de la reserva, método de pago real y pantalla de pedido de WooCommerce más limpia. |
| 03.12.2026 | 6.5.2 | Hora límite de pago en la tarjeta de transferencia y en el correo de la reserva; límite de tamaño del comprobante. |
| 02.12.2026 | 6.5.1 | En un carrito mixto, las opciones de pago usan el color de acento de la tarjeta del anticipo. |
| 01.12.2026 | 6.5.0 | Se han añadido el ajuste de pago restante (En la recogida o En línea), qué ocurre al vencer el plazo, la regla de pago por separado y notas sobre tarjetas rechazadas, cambio de vehículo e impuestos. |
| 18.11.2026 | 6.4.0 | Se han añadido el ajuste de página de carrito clásica, las etiquetas de la página de pago, la regla del contra reembolso, la oferta de cuenta para invitados y la tarjeta de transferencia bancaria. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 18.03.2026 | 4.21.2 | Contenido actualizado al modelo híbrido. |
| 26.02.2026 | 4.21.0 | Versión inicial creada. |
