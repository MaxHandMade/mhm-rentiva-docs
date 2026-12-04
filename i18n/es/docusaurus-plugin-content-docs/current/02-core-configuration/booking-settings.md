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
- **Plazo de pago (minutos):** El tiempo permitido para completar el pago después de crear una reserva. Si introduces `0`, se desactiva el límite de tiempo.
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
| 03.12.2026 | 6.5.2 | Los días de alquiler predeterminados se mantienen entre el mínimo y el máximo; con la cancelación automática activa, el cliente de transferencia ve la hora límite de pago. |
| 02.12.2026 | 6.5.1 | Los días de alquiler predeterminados también rigen la barra de búsqueda y la tarjeta de reserva del vehículo. |
| 01.12.2026 | 6.5.0 | Se ha añadido el ajuste de pago restante. |
| 18.11.2026 | 6.4.0 | Se ha añadido la sección de contrato de alquiler. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Documentación de Gestión de reservas actualizada a partir de la captura del panel y del análisis del código. |
