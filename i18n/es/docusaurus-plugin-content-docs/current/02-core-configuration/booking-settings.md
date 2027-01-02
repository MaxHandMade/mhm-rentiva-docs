---
id: booking-settings
title: "Gestión de reservas (Ajustes)"
sidebar_label: "Gestión de reservas"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentación](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La pestaña Gestión de reservas es donde configuras las reglas de tiempo del proceso de alquiler, los mecanismos de cancelación automática y las preferencias de notificación por correo electrónico. Accede a ella desde **MHM Rentiva > Ajustes > Gestión de reservas**.

---

## 📋 Ajustes básicos de reserva

- **Días de alquiler predeterminados:** La duración de alquiler predeterminada que aparece preseleccionada en el formulario de reserva de la web antes de elegir una fecha (p. ej., 1 día). La barra de búsqueda también se abre con este valor (nunca por debajo del alquiler mínimo); antes se abría siempre con 3 días fijos. La tarjeta de reserva de la página del vehículo lo sigue. El valor se mantiene entre los días mínimos y máximos de alquiler.

---

## ⏳ Ajustes de gestión del tiempo

Aquí se gestionan el ciclo de vida y los plazos operativos de las reservas.

- **Plazo de cancelación (horas):** Define con cuántas horas de antelación respecto al inicio de la reserva conserva el cliente el derecho a cancelar (p. ej., 24 horas).
- **Plazo de pago (minutos):** El tiempo permitido para completar el pago después de crear una reserva, contado desde el momento en que se hace la reserva. Mínimo 5 minutos. Para que las reservas no se cancelen por retraso en el pago, desactiva **Activar cancelación automática** en lugar de introducir un número.
- **Plazo de pago por transferencia bancaria (minutos):** El tiempo que se concede al cliente que paga por transferencia bancaria para que el pago quede confirmado (de 5 a 10080 minutos). Si lo dejas vacío, sigue el plazo de pago. El vehículo queda reservado durante ese tiempo y la reserva se cancela automáticamente si el pago no se confirma (mientras la cancelación automática esté activada). Si confirmas las transferencias durante la jornada laboral, alárgalo (por ejemplo, 1440 = 24 horas); de lo contrario, los pagos que lleguen por la noche se cancelan. Un plazo más largo también significa que quien no paga puede retener el vehículo durante más tiempo. Desde la 6.6.0. Consulta [Pagos](./payments.md).
    - Desde la 6.10.0, una **primera instalación** empieza con 1440 minutos (24 horas). Un sitio que ya usa MHM Rentiva conserva su propio valor; mientras sea inferior a un día, el escritorio pregunta una vez, con los botones **Dar 24 horas a las transferencias** y **Mantener … minutos**.
    - Cuando la recogida llega antes, el tiempo termina en la recogida.
- **Activar cancelación automática:** Pasa automáticamente al estado «Cancelado» las reservas cuyo periodo de pago ha vencido. Mientras está activa, el cliente que paga por transferencia bancaria ve la hora límite para enviarla (la hora de la reserva más el **Plazo de pago (minutos)**) en la página de agradecimiento y al final del correo de la reserva. Consulta [Pagos](./payments.md).
- **Pago restante:** Cómo se cobra el resto de una reserva con anticipo. **En la recogida** (predeterminado) funciona como hasta ahora. **En línea, antes de que termine el periodo de cancelación gratuita** hace que el cliente pague el resto mediante un enlace de pago antes de que finalice la cancelación gratuita; una reserva que siga sin pagar en ese plazo se cancela y el anticipo no se reembolsa. Al guardar el ajuste como En línea se muestra un aviso que explica qué cambia. Las reservas ya existentes mantienen las condiciones con las que se hicieron. Consulta [Pago restante](./payments.md#remaining-payment).
- **Tiempo de margen (minutos):** Un intervalo de «preparación y limpieza» que se inserta entre dos reservas. Durante este periodo, el vehículo aparece como ocupado en el calendario.

---

![Ajustes > pestaña Gestión de reservas](/img/docs/screens/settings-booking.webp)

*Ajustes > pestaña Gestión de reservas, plazos y el campo Pago restante en En línea*

---

## 🔔 Ajustes de notificaciones

Controla las notificaciones automáticas por correo electrónico que se envían en los pasos clave del proceso.

- **Enviar correos de confirmación:** Envía al cliente una notificación automática cuando se confirma una reserva.
- **Enviar correos de recordatorio:** Envía al cliente un correo de recordatorio antes del inicio de la reserva.
- **Notificaciones al administrador:** Envía al administrador del sitio una notificación por correo electrónico cuando se crea una nueva reserva.
- **Enviar correo de cancelación automática:** Avisa al cliente cuando una reserva se cancela automáticamente por haber vencido el plazo de pago.

Los cuatro correos del flujo de pago restante en línea tienen sus propios interruptores **Activado** en la página [Plantillas de notificación](./notification-templates.md).

---

## 📜 Contrato de alquiler

Un contrato que el cliente lee y acepta en el formulario de reserva antes de reservar.

- **Exigir contrato de alquiler:** Si está activado, los clientes deben aceptar el contrato antes de reservar. La hora y la versión del texto que aceptaron se guardan con la reserva. Está desactivado de forma predeterminada, para que un sitio que se actualiza conserve su formulario de reserva tal como estaba.
- **Texto del contrato:** Déjalo vacío para usar la plantilla integrada (siete secciones, traducida para sitios en turco). La plantilla es un punto de partida, no asesoramiento jurídico: revísala y adáptala a tu negocio y a la legislación local. Formato: `# Heading`, `**bold**`, `- list item`, línea `---`.

Qué ocurre cuando está activado:

- El formulario de reserva muestra un cuadro desplazable **Contrato de alquiler** debajo de los servicios adicionales, con una casilla «He leído y acepto el contrato de alquiler.». Una reserva sin la casilla marcada se rechaza, tanto en el navegador como en el servidor. Consulta [Formulario de reserva](../03-features-usage/shortcodes/booking-form.md).
- Si cambias el texto, a un cliente cuya página estuviera abierta o en caché antes del cambio se le pide que recargue la página y revise el nuevo texto.
- En la pantalla de edición de la reserva, el cuadro **Cuenta del cliente** muestra «Contrato de alquiler: Aceptado» con la fecha y la versión. Una reserva que hayas introducido manualmente muestra «Sin aceptación (reserva del administrador)».
- La aceptación se incluye en la exportación de datos personales (como «Contrato de alquiler aceptado»).
- El contrato no se muestra en las reservas de transferencia.
- Desde la 6.6.0, el texto que aceptó el cliente se sella como documento al hacer la reserva, de modo que más adelante puedes entregar al arrendatario una copia exacta. Si el sellado falla, la reserva y su pago se completan igualmente, y el cuadro **Documentos** de la reserva ofrece un botón para sellarlo después. Consulta [Documentos de alquiler](../03-features-usage/rental-documents.md).

---

## 🧾 Aviso de pago anticipado {#-prepayment-notice}

![Ajustes > Gestión de reservas: aviso de pago anticipado](/img/docs/screens/settings-prepayment-notice.webp)

Informa al cliente, antes de hacer la reserva, del importe que acepta pagar por adelantado. Cada confirmación se guarda con la reserva. Está desactivado de forma predeterminada, para que un sitio que se actualiza conserve su pago tal como estaba. Desde la 6.6.0.

- **Mostrar el aviso de pago anticipado:** Muestra el aviso encima del botón que confirma la reserva en el pago y en la página de pago cuando una reserva se paga más tarde. No se muestra cuando se paga el importe restante.
- **Cómo se confirma:** **Se muestra como texto** (el cliente solo lo lee) o **El cliente marca una casilla** (no se puede hacer la reserva hasta que se marque la casilla).
- **Texto del aviso:** Déjalo vacío para usar la frase predeterminada. `{prepayment_amount}` se sustituye por el importe a pagar al hacer la reserva (el anticipo, cuando se cobra un anticipo).

Cada vez que se muestra se guarda con la reserva: dónde se mostró, el texto, el importe, la confirmación y si la página mostró realmente el aviso. Si tu tema elimina el aviso de la página de pago, el registro indica «no verificado». Consulta [Pagos](./payments.md) y el cuadro **Documentos** de la reserva en [Documentos de alquiler](../03-features-usage/rental-documents.md).

---

## 🏢 Datos de la empresa y registros de reservas

![Ajustes > Gestión de reservas: datos de la empresa y registros de reservas](/img/docs/screens/settings-business-details.webp)

La empresa de alquiler tal como la nombran los documentos de reserva, y cuánto tiempo se conservan esos documentos. Desde la 6.6.0. Todo empieza vacío o desactivado, así que la actualización no cambia nada hasta que lo rellenes.

- **Razón social:** El nombre registrado de la empresa que alquila los vehículos.
- **Dirección de la empresa:** Se admiten varias líneas.
- **Número de identificación fiscal**, **Número de registro mercantil**, **Teléfono de la empresa**, **Correo electrónico de la empresa**.
- **Contacto para averías y accidentes:** A quién llama el arrendatario tras una avería o un accidente, por ejemplo, un teléfono disponible a cualquier hora.
- **Conservar los documentos de reserva (años):** De 0 a 10. El valor predeterminado, **0**, desactiva el bloqueo de conservación. Por encima de 0, una reserva con documentos no se puede eliminar ni anonimizar durante ese número de años. Reducir el número no acorta la fecha ya fijada para los documentos existentes. Cómo funciona el bloqueo y cómo lo levanta un administrador se explica en [Documentos de alquiler](../03-features-usage/rental-documents.md).
- **Perfil de país:** Solo aparece cuando un plugin registra un perfil. Añade los campos de documento de un país y muestra los ajustes que sugiere; nada cambia hasta que los apliques. Si el plugin de un perfil que has seleccionado está desactivado, la selección se mantiene y se muestra como «(plugin no activo)».

---

## 💡 Notas técnicas

:::important Dependencia de Cron
Las funciones de «Cancelación automática» y «Correos de recordatorio» requieren que el sistema Cron de WordPress esté activo. Puedes supervisar estas tareas desde la pestaña **Ajustes > Monitor de tareas Cron**.
:::

---

### Resumen de la sección
- Usa **Gestión del tiempo** para dejar claras las reglas de pago y cancelación.
- Usa **Tiempo de margen** para disponer de tiempo para la preparación operativa.
- Usa **Notificaciones automáticas** para automatizar la comunicación entre clientes y administradores.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Las transferencias bancarias tienen 24 horas en una primera instalación; el plazo termina como muy tarde en la recogida. |
| 14.12.2026 | 6.6.0 | Se han añadido el aviso de pago anticipado, los datos de la empresa y registros de reservas (con el plazo de conservación) y el plazo de pago por transferencia bancaria; el contrato aceptado se sella; el plazo de pago ya no admite 0. |
| 03.12.2026 | 6.5.2 | Los días de alquiler predeterminados se mantienen entre el mínimo y el máximo; con la cancelación automática activa, el cliente de transferencia ve la hora límite de pago. |
| 02.12.2026 | 6.5.1 | Los días de alquiler predeterminados también rigen la barra de búsqueda y la tarjeta de reserva del vehículo. |
| 01.12.2026 | 6.5.0 | Se ha añadido el ajuste de pago restante. |
| 18.11.2026 | 6.4.0 | Se ha añadido la sección de contrato de alquiler. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Documentación de Gestión de reservas actualizada a partir de la captura del panel y del análisis del código. |
