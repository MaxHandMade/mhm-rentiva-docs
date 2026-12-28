---
id: notification-templates
title: "Plantillas de aviso"
sidebar_label: "Plantillas de aviso"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La pestaña Plantillas de aviso es el centro desde el que puedes personalizar, probar y restaurar todo el contenido de los correos electrónicos (HTML) que se envían a clientes y administradores, incluida la vuelta al diseño «Gold Standard». Accede a ella desde **MHM Rentiva > Ajustes > Plantillas de aviso**. Si un campo está vacío, el sistema usa el diseño Gold Standard.

---

## 🛠️ Herramientas de gestión

En la parte superior derecha de la página aparecen dos botones fundamentales:
- **Ajustes de correo electrónico:** ofrece acceso rápido a los ajustes globales, como el nombre del remitente y el color.
- **Restaurar Gold Standard:** sirve para corregir errores en las plantillas o volver al diseño profesional original.

---

## 📂 Categorías de plantillas

Los avisos se agrupan en pestañas:

### 1. Avisos de reserva
Mensajes principales relacionados con el proceso de alquiler del cliente. Cada uno tiene su propio interruptor **Activado** (cuando procede), **Asunto** y **Contenido (HTML)**:
- **Correo de nueva reserva:** se envía al cliente cuando se crea una reserva. Su asunto predeterminado es «Reserva recibida: #…»: la reserva se ha recibido, pero aún no está confirmada; la confirmación llega al cliente mediante el correo de estado cuando se recibe el pago.
- **Correo de cambio de estado de la reserva:** actualizaciones de estado como Confirmada o Pendiente.
- **Correo de aviso al administrador:** la alerta que recibes cuando llega una nueva reserva (tú eliges la dirección del destinatario).
- **Correo de cancelación automática:** se envía cuando vence el plazo de pago.
- **Correo de cancelación manual:** se envía cuando el personal cancela una reserva.
- **Correo de cancelación para ti:** la copia del correo de cancelación que recibe el administrador tiene su propio texto, redactado para ti y no con las palabras dirigidas al cliente.
- **Un solo aviso por cancelación** (desde la 6.6.1): cuando una reserva se cancela por el flujo de cancelación de MHM Rentiva (una cancelación desde Mi cuenta, la pantalla del anticipo o la revisión de reembolsos), recibes solo el aviso de cancelación, no también **Cambio de estado (administrador)**. Un cambio de estado desde la pantalla de edición, una cancelación automática y un pedido de WooCommerce cancelado siguen enviando **Cambio de estado (administrador)**.
- **Correo de recordatorio de recogida:** se envía poco antes de la recogida; indica la recogida y la devolución.
- **Correo de bienvenida al cliente:** se envía después de la primera reserva del cliente.
- **Correos del pago restante:** cuatro correos al cliente para el pago en línea del importe restante (consulta [Pago restante](./payments.md#remaining-payment)). Cada uno solo tiene un interruptor **Activado**; su texto no se edita aquí.
  - **Recordatorio del pago restante (cliente):** se envía 24 horas antes del vencimiento del pago.
  - **Cancelada: pago restante no recibido (cliente):** se envía cuando un importe restante sin pagar cancela la reserva.
  - **Reserva modificada: pago restante (cliente):** se envía cuando un cambio realizado por tu equipo mueve el plazo de pago; la reserva no se cancela automáticamente.
  - **Pago recibido tras la cancelación (cliente):** se envía cuando llega un pago después de que la reserva se haya cancelado.
  El propio enlace de pago se envía con **Enlace de pago del importe restante (cliente)** cuando pulsas **Enviar enlace de pago** en una reserva.
- **Correos de documentos de alquiler** (desde la 6.6.0): tres correos al cliente que incluyen un documento de la reserva, enviados cuando entregas el documento al arrendatario desde el cuadro **Documentos** o **Entrega y devolución** de la reserva (consulta [Documentos de alquiler](../03-features-usage/rental-documents.md)):
  - **Copia del contrato de alquiler (Cliente):** la copia del contrato que aceptó el arrendatario.
  - **Acta de entrega del vehículo (Cliente):** el acta del estado del vehículo en la entrega.
  - **Acta de devolución del vehículo (Cliente):** el acta del estado del vehículo en la devolución.
- **Correos de solicitudes de alquiler** (desde la 6.9.0): tres correos al cliente para [Pago en la recogida](./payments.md#pay-at-pickup). Aparecen mientras ese tipo de pago está elegido y puedes cambiar su asunto y su texto. Las solicitudes que aún esperan cuando eliges otro tipo de pago también los reciben.
  - **Solicitud de alquiler recibida (cliente):** se envía en lugar del correo de nueva reserva cuando un cliente envía una solicitud.
  - **Solicitud de alquiler aprobada (cliente):** se envía cuando apruebas la solicitud.
  - **Solicitud de alquiler rechazada (cliente):** se envía cuando rechazas la solicitud o no la respondes a tiempo.

El asunto y el contenido que ves en estos campos son exactamente lo que se envía. Si guardaste la pantalla de ajustes con un asunto predeterminado anterior, se muestra y se usa el nuevo asunto predeterminado; un asunto que hayas escrito tú se conserva.

### 2. Correos de reembolso
Plantillas específicas para los procesos de reembolso:
- **Correo de reembolso al cliente:** el importe reembolsado, el número de reserva y cómo llega el dinero al cliente.
- **Correo de reembolso al administrador:** información enviada al administrador para la contabilidad y el seguimiento operativo.

Cuando un reembolso se devuelve a mano (transferencia bancaria, efectivo), el cliente recibe el correo de MHM Rentiva «el reembolso se te transferirá manualmente» en lugar del correo de WooCommerce «tu pedido ha sido reembolsado». Si el correo de MHM Rentiva está desactivado o la reserva no tiene una dirección válida, se envía el correo de WooCommerce como antes. Para un reembolso que devuelve la propia pasarela de pago, el correo de WooCommerce no cambia. Cuando confirmas la transferencia manual de un reembolso, el cliente recibe un segundo correo: «…se te ha transferido el reembolso», con la referencia de la transferencia si la has introducido.

### 3. Avisos de mensajes y de vendedores (Pro)
> Estas pestañas aparecen cuando **MHM Rentiva Pro** está activo.

- **Avisos de mensajes:** alerta de nuevo mensaje para el personal, el correo de respuesta al cliente y el acuse de recibo automático.
- **Avisos de vendedores:** correos del marketplace de vendedores. Su parte **Avisos de reserva** (**Nueva reserva (vendedor)** y **Cambio de estado de la reserva (vendedor)**) admite estos marcadores: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (el tipo de servicio, **Alquiler de coches** o **Transferencia**), `{{booking.payment_status_label}}` y `{{status_change.new_status_label}}`. Un cuerpo que escribas tú no incluye la tabla de ruta de la transferencia; la plantilla predeterminada la muestra en las transferencias.
- Un cambio de estado que haya hecho el propio vendedor no se le notifica por correo. Un cambio que hace el sistema (la cancelación de una reserva vencida, una finalización) siempre llega al vendedor.
- Plantillas de **Cuenta del vendedor** (edítalas con **Asunto** y **Contenido (HTML)**; no tienen interruptor **Activado**): **Vendedor aprobado**, **Vendedor rechazado**, **Vendedor suspendido**, **Aviso del sitio** (se envía solo al vendedor cuando el sitio le advierte), **Condición de vendedor cancelada** (se envía una vez cuando el sitio cancela la condición de vendedor y bloquea la cuenta), **Datos bancarios guardados por el sitio** (se envía a un vendedor cuya condición se ha cancelado cada vez que el sitio guarda sus datos bancarios), **Solicitud recibida** y **Nueva solicitud (administrador)**.
- **Correos de transferencia (Pro).** Los envía el flujo de transferencia. No tienen interruptor **Activado** y su texto no se edita en esta página: **Solapamiento por retraso de vuelo (vendedor)** y **Solapamiento por retraso de vuelo (administrador)** (un retraso de vuelo comunicado se solapa con la siguiente reserva del vehículo), **Cambio de vehículo (cliente)** (pregunta al cliente por el vehículo de sustitución), **Cambio de vehículo (vendedor y administrador)** (la respuesta del cliente o la confirmación del equipo) y **Llamar al cliente (vendedor y administrador)** (faltan menos de dos horas para la entrega y el cliente no ha dado su conformidad).

### 4. Vista previa del correo electrónico
Consulta más abajo.

---

## 🔍 Vista previa y pruebas de correo electrónico

Usa la pestaña **Vista previa del correo electrónico** para comprobar el estado real de las plantillas:
- **Vista previa en directo:** muestra cómo aparecerá el correo en la bandeja de entrada del cliente.
- **Enviar prueba:** selecciona una plantilla concreta y envía un «Correo electrónico de prueba» a cualquier dirección para verificar la entrega.

---

## 🎨 Cajas y botones en las plantillas

El contenido de las plantillas puede usar cajas (`div`), enlaces con estilo de botón (la clase `cta-button`) y letra pequeña. Conservan su clase y su estilo en el correo, de modo que un botón o una caja de información se muestran tal como se diseñaron y no como un simple enlace. Los scripts, los manejadores de eventos y las direcciones de scripts se siguen eliminando. Los desarrolladores pueden ampliar el HTML permitido con el filtro `mhmrentiva_email_layout_allowed_html` (consulta [Hooks y filtros](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Etiquetas dinámicas disponibles (marcadores)

Añade los siguientes códigos entre corchetes `{}` en el contenido de la plantilla para que los datos se rellenen automáticamente. La lista de etiquetas también se muestra encima de cada pestaña. La lista completa está en la página [Correos electrónicos y avisos](./emails.md):
- `{booking_id}`: número de reserva.
- `{vehicle_title}`: nombre del vehículo.
- `{pickup_date}` / `{dropoff_date}`: fechas.
- `{pickup_time}` / `{return_time}`: horas.
- `{pickup_datetime}` / `{return_datetime}`: fecha y hora juntas (solo la fecha si no hay hora guardada).
- `{total_price}`: importe total.
- `{contact_name}` / `{salutation_name}`: nombre del cliente; el segundo está pensado para saludos y muestra «estimado cliente» cuando no hay nombre.
- `{site_name}`: el nombre de tu sitio.
- Solo en los tres correos de solicitudes de alquiler: `{request_reference}` (el número de reserva, con el nombre del vehículo cuando se solicitaron varios a la vez), `{request_deadline}` (el momento límite de respuesta), `{request_due_label}` y `{request_due}` (la etiqueta y el importe a pagar en la recogida), y `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (una frase que cambia según el pago, por ejemplo «Ahora no tienes que pagar nada.»).

**Los valores se imprimen como texto.** Lo que una etiqueta pone en el cuerpo del correo (el nombre de un cliente, el título de un vehículo, un mensaje) se imprime como texto, no como HTML, de modo que un enlace o una marca escritos en un nombre no se convierten en un enlace en el correo. Las etiquetas cuyo nombre termina en `url` (por ejemplo, `{my_account_url}`) se limpian como dirección de enlace. La línea de asunto no cambia. Los cuerpos de correo guardados de MHM Rentiva Pro (correos de vendedores, mensajes, pagos y vehículos) funcionan igual a partir de Pro 6.7.2.

**Plazo de la transferencia.** Mientras la cancelación automática está activa, el correo de la reserva del cliente de un pedido por transferencia bancaria termina con la hora límite para enviar la transferencia. Se añade después del cuerpo, así que un cuerpo editado lo conserva (consulta [Pagos](./payments.md)).

![Correo de reserva con el plazo de la transferencia](/img/docs/screens/email-transfer-deadline.webp)

*Correo de una reserva por transferencia, que termina con el plazo para enviarla*

---

## ✉️ Enviar un correo electrónico a un cliente desde una reserva

En la pantalla de edición de una reserva, la caja **Enviar correo electrónico al cliente** te permite elegir un tipo: confirmación de reserva, recordatorio de reserva, cancelación de reserva o mensaje personalizado. El asunto y el cuerpo se rellenan aquí a partir de la plantilla y puedes cambiarlos antes de enviarlo. Una plantilla sin cambios se envía exactamente igual que el correo automático; si cambias el asunto, ese pasa a ser el título del correo. Si el envío está desactivado o el modo de prueba está activado, la caja te lo indica; si el cliente ha desactivado los avisos, se añade una nota. El envío queda registrado en el historial de la reserva.

---

![Ajustes > pestaña Plantillas de aviso](/img/docs/screens/settings-email-templates.webp)

*Ajustes > pestaña Plantillas de aviso, lista de plantillas y herramienta de vista previa*

---

### Resumen de la sección
- Empieza con un diseño de correo profesional usando el **Gold Standard**.
- Personaliza los mensajes con **etiquetas dinámicas**.
- Usa la **herramienta de vista previa** para corregir errores antes de publicar.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 29.12.2026 | 6.9.0 | Tres correos de una solicitud de alquiler y sus etiquetas. |
| 15.12.2026 | 6.6.1 | Una cancelación por el flujo de cancelación de MHM Rentiva envía al administrador un aviso en lugar de dos. |
| 14.12.2026 | 6.6.0 | Se añaden tres correos de documentos de alquiler: Copia del contrato de alquiler, Acta de entrega del vehículo y Acta de devolución del vehículo (Cliente). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Los valores de las etiquetas se imprimen como texto; plazo de la transferencia al final del correo de la reserva. |
| 02.12.2026 | 6.5.1 | La copia del correo de cancelación para el administrador tiene su propio texto. |
| 01.12.2026 | 6.5.0 | Se añaden los cuatro correos del pago restante, las cajas y botones en las plantillas y la lista de marcadores para vendedores. |
| 18.11.2026 | 6.4.0 | Se documentan los tipos de plantilla, las etiquetas de fecha y hora, `{salutation_name}`, el asunto «Reserva recibida» de las nuevas reservas, los correos de reembolso para reembolsos a mano y la caja «Enviar correo electrónico al cliente». |
| 23.04.2026 | 4.27.2 | Se añade la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se crea la documentación de Plantillas de aviso con 4 pestañas y los detalles de la herramienta de vista previa. |
