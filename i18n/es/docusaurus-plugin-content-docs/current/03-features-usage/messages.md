---
id: messages
title: "Sistema de mensajería"
sidebar_position: 12
slug: /features-usage/messages
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Los mensajes son las conversaciones entre tus clientes, tus vendedores y tú. Un cliente escribe desde **Mi cuenta > Mensajes**, un vendedor desde la pestaña **Mensajes** del panel del vendedor, y tú lees y respondes todo en **MHM Rentiva > Mensajes**. Un número en el elemento del menú muestra cuántas conversaciones no se han leído.

:::note Mensajes del formulario de contacto
Los mensajes que los visitantes envían a través del [formulario de contacto](./shortcodes/contact.md) del sitio web forman una lista distinta: **MHM Rentiva > Mensajes de contacto**. Allí se muestra en el mensaje la reserva seleccionada, el filtro de tipo coincide con los tipos del formulario y se encuentran la protección contra spam del formulario y el filtro **Spam**. Esta página trata sobre las conversaciones de clientes y vendedores que han iniciado sesión.
:::

---

## Quién recibe la pregunta de un cliente {#who-gets-a-customers-question}

Un cliente nunca elige a qué persona escribir. Lo decide el sitio:

- Una pregunta sobre **el vehículo de un vendedor** o **el perfil de un vendedor** va a ese vendedor. Tú sigues viendo la conversación y puedes escribir en ella.
- Una pregunta sobre **un vehículo propio del sitio** y una **pregunta general** te llegan a ti.
- Una pregunta sobre una **reserva** va al vendedor del vehículo reservado, o a ti si el vehículo es propio del sitio.

En su lugar, puedes hacer que todas las preguntas te lleguen a ti: abre **MHM Rentiva > Mensajes**, elige **Ajustes de mensajes** y, en la pestaña **Preguntas de clientes**, selecciona **A la administración del sitio**. Consulta [Ajustes de mensajes](../02-core-configuration/message-settings.md#customer-questions). Sin el marketplace de vendedores, todas las preguntas te llegan a ti.

Cuando se actualiza un sitio que ya usaba mensajes, un aviso te indica una sola vez que las preguntas de los clientes ahora van al vendedor; **Configurar** abre el ajuste y **Descartar** cierra el aviso.

---

## La pantalla Mensajes

En la parte superior, tres cifras muestran **Pendiente de respuesta**, **No leídos** y **Total de conversaciones**. Debajo, la lista se acota de dos maneras.

Las **bandejas** (visibles mientras el marketplace de vendedores está activado) ordenan las conversaciones según con quién son:

| Bandeja | Qué contiene |
| :--- | :--- |
| **Todos** | Todas las conversaciones. |
| **Vehículos propios** | Preguntas sobre tus propios vehículos y reservas. |
| **Preguntas generales** | Preguntas que no tratan sobre un vehículo. |
| **Conversaciones con vendedores** | Conversaciones entre un cliente y un vendedor. |
| **Denunciadas** | Conversaciones que un cliente o un vendedor te ha denunciado. |
| **Sin respuesta en 24 horas** | Conversaciones con vendedores que nadie ha respondido en 24 horas. |

Una línea encima de la lista te indica adónde van ahora las preguntas de los clientes, con un enlace **Cambio** al ajuste.

Las **pestañas de estado** (**Todos**, **Pendiente**, **Respondido**, **Cerrado**) acotan aún más la lista, y el cuadro de búsqueda y los filtros de categoría y prioridad funcionan sobre ambas. Las columnas son **Asunto**, **Cliente**, una columna que depende de la bandeja (a quién se dirigió, el vehículo, la reserva, la categoría o el vendedor), **Estado**, **Prioridad** y **Última actividad**. Marca varias filas para cambiar su estado a la vez o moverlas a la papelera con **Acciones en lote**.

En una pantalla de 782 px de ancho o menos, cada fila se convierte en una tarjeta.

---

## Leer y responder una conversación

Abre una conversación para ver todo el hilo, los datos del cliente y la reserva relacionada. En la parte inferior escribes tu respuesta; **Responder y cerrar** responde y cierra en un solo paso. En la columna lateral puedes cambiar el **Estado**, la **Prioridad** y la **Categoría**; los cambios se guardan al instante. Una conversación cerrada puede volver a abrirse con **Reabrir conversación**.

Lo que escribes en una conversación con un vendedor lo ven ambas partes.

### Sobre una conversación con un vendedor

Una conversación entre un cliente y un vendedor tiene un cuadro **Sobre esta conversación** que indica el cliente, el vendedor, el vehículo y la reserva.

- **Los datos de contacto se ocultan.** Hasta que un cliente tenga una reserva confirmada, en curso o completada con ese vendedor, los números de teléfono, las direcciones de correo electrónico y los enlaces se eliminan de sus mensajes para la otra parte. Tú siempre ves el original: **Mostrar lo oculto** resalta lo que se ha eliminado, y el asunto se muestra tal como se escribió.
- **Denuncias.** Cualquiera de las dos partes puede denunciarte una conversación. El cuadro muestra lo que ha denunciado cada parte; **Cerrar la denuncia** indica que la has revisado. La conversación en sí se queda tal cual.

### Avisar a un vendedor

Si un vendedor incumple las normas en una conversación, elige **Avisar al vendedor** en el mismo cuadro. Un diálogo te pide un **Motivo** (desviar al cliente fuera del sitio, compartir datos de contacto, lenguaje grosero o irrespetuoso, información engañosa u otro) y una **Nota para el vendedor** de hasta 500 caracteres, y te indica cuántos avisos tiene ya el vendedor y a partir de qué número se sugiere suspenderlo. Puedes cerrar la denuncia del cliente en el mismo paso. Solo el vendedor ve el aviso, en el panel del vendedor y por correo electrónico; el cliente no. El botón está desactivado para un vendedor que no esté activo.

Los avisos, la puntuación de confianza y la suspensión de un vendedor se tratan en [Gestión de vendedores](../05-vendor/vendor-management.md).

---

## El recordatorio de 24 horas

Cuando el mensaje de un cliente a un vendedor lleva 24 horas sin respuesta, el sitio envía un correo electrónico sobre esa conversación al vendedor (si todavía se le puede escribir) y otro a ti. La espera termina con cualquier respuesta, incluida la tuya, o cuando se cierra la conversación. Esas mismas conversaciones llenan la bandeja **Sin respuesta en 24 horas**.

---

## Conversaciones sobre una reserva y el plazo de conservación que has fijado {#retention}

Desde MHM Rentiva Pro 6.8.0 (necesita MHM Rentiva 6.6.0 o posterior). Si fijas un plazo de conservación para los documentos de reserva (consulta [Ajustes de reservas](../02-core-configuration/booking-settings.md) y [Documentos de alquiler](./rental-documents.md)), una reserva que se conserva durante ese plazo conserva también sus conversaciones. Una conversación se considera vinculada a la reserva cuando su primer mensaje o cualquier respuesta trata de esa reserva.

- **Borrado de datos personales.** La conversación no se elimina. El resultado del borrado indica «N conversaciones se conservan hasta que termine el plazo de conservación de su reserva». No es un fallo, así que no hace falta volver a ejecutarlo al cabo de un cuarto de hora. Cuando termina el plazo, o un administrador levanta el bloqueo de la reserva, una nueva solicitud de borrado elimina la conversación.
- **Si no se puede comprobar la reserva** (por ejemplo, porque no se pudo leer en ese momento), la conversación tampoco se elimina y el resultado indica el motivo «no se pudo comprobar su reserva». Vuelve a ejecutar el borrado más tarde.
- **Vaciado automático de la papelera de WordPress.** Una conversación (o una de sus respuestas) que esté en la papelera permanece allí mientras se conserva su reserva, en lugar de eliminarse a los 30 días. Se elimina cuando termina el plazo o se levanta el bloqueo.
- **Borrar permanentemente.** Eliminar una conversación a mano con **Borrar permanentemente** es una acción deliberada y no se bloquea.
- **Con una versión anterior de MHM Rentiva** (anterior a la 6.6.0) no hay bloqueo de conservación, así que las conversaciones se eliminan como antes.

---

## Lo que ven los clientes y los vendedores

- **Clientes:** **Mi cuenta > Mensajes** muestra la lista de conversaciones y la conversación abierta una al lado de la otra (de una en una en un móvil), un botón **Nuevo mensaje** y los filtros **Todos**, **Vendedores** y **Administración del sitio**. Dentro de una conversación, un cliente puede responder, usar **Denunciar a la administración** y cerrar la conversación. Consulta [Mensajes de la cuenta](./shortcodes/messages.md).
- **Vendedores:** el panel del vendedor tiene una pestaña **Mensajes** con los filtros **Esperando respuesta**, **Todos** y **Administración del sitio**, y un botón **Escribir a la administración**. Tras al menos tres respuestas, muestra lo rápido que suele responder el vendedor.
- **Preguntar por este vehículo:** debajo del cuadro de reserva de la página de un vehículo, una línea indica quién responde (el nombre del vendedor, su valoración y su tiempo habitual de respuesta, o "Responde la administración del sitio") y **Preguntar por este vehículo** abre el formulario de pregunta en Mi cuenta. A un visitante que no ha iniciado sesión se le pide que la inicie y vuelve al formulario. Si el cliente ya tiene una conversación abierta sobre ese vehículo, se abre esa en lugar de un formulario nuevo.

### Límites

| Regla | Valor |
| :--- | :--- |
| Conversaciones nuevas por cliente | 5 por hora |
| Mensajes por cliente (respuestas incluidas) | 30 por hora |
| Longitud de un mensaje | 2.000 caracteres |
| Longitud de una denuncia | 500 caracteres |

Una segunda pregunta sobre el mismo vehículo o la misma reserva se añade a la conversación abierta. Las respuestas de un vendedor no cuentan para el límite.

---

## Correos electrónicos

- Un mensaje nuevo en una conversación se envía por correo electrónico a la otra parte, el vendedor o el cliente. Se envía un solo correo hasta que esa parte lee la conversación o pasa un día. El correo incluye el texto pero ninguna dirección, y la respuesta se escribe en el sitio, no respondiendo al correo.
- Una denuncia te llega cada vez.
- El recordatorio de 24 horas va al vendedor y a ti.

Puedes editar el texto de estos correos en **MHM Rentiva > Ajustes > Plantillas de aviso**; consulta [Plantillas de aviso](../02-core-configuration/notification-templates.md).

---

### Resumen de la sección
- Los clientes y los vendedores escriben desde Mi cuenta y el panel del vendedor; tú lees todo en **MHM Rentiva > Mensajes**.
- Elige adónde van las preguntas de los clientes en **Ajustes de mensajes > Preguntas de clientes**.
- Los datos de contacto permanecen ocultos hasta que se confirma una reserva; puedes avisar a un vendedor desde la conversación.
- Un cliente puede abrir 5 conversaciones nuevas y enviar 30 mensajes por hora.
- Una conversación sobre una reserva que se conserva durante el plazo de conservación que has fijado se conserva con ella, también en el borrado de datos personales y en la papelera (Pro 6.8.0).

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 13.12.2026 | Pro 6.8.0 | Las conversaciones sobre una reserva conservada durante el plazo de conservación que has fijado se conservan en el borrado de datos personales y en el vaciado automático de la papelera. |
| 01.12.2026 | Pro 6.7.0 | Pantallas de mensajería para clientes y vendedores, seis bandejas de administración, enrutamiento de preguntas, denuncias, avisos, límites y recordatorio de 24 horas. |
| 11.05.2026 | 4.48.0 | Diseño apilado para móviles en la tabla de mensajes (≤782px). |
| 11.05.2026 | 4.40.0 | Migración completa de la pantalla Mensajes a una SPA en React. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 19.03.2026 | 4.21.2 | Documentación de mensajes actualizada con el flujo de respuesta y la asociación con reservas, comprobada con la interfaz real. |
| 26.02.2026 | 4.21.0 | Versión inicial creada. |
