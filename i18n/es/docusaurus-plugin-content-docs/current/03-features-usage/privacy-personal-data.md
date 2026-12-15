---
id: privacy-personal-data
title: "Privacidad y datos personales"
sidebar_label: "Privacidad y datos personales"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva se integra con las herramientas de datos personales propias de WordPress. Cuando un cliente pregunta qué datos guardas sobre él, o te pide que los borres, gestionas la solicitud desde **Herramientas > Exportar datos personales** y **Herramientas > Borrar datos personales**, y MHM Rentiva añade sus datos a ambas. También añade una sección ya preparada a tu guía de la política de privacidad.

> Las partes marcadas con **(Pro)** necesitan **MHM Rentiva Pro**. Siguen funcionando cuando caduca la licencia, porque los datos y los derechos del cliente sobre ellos se mantienen.

---

## Exportar datos personales

Introduce la dirección de correo electrónico del cliente; la exportación reúne lo siguiente (las herramientas propias de WordPress exportan la cuenta de WordPress y las de WooCommerce, los campos de facturación). Las conversaciones de mensajes no forman parte del archivo de contenido de **Herramientas > Exportar**; solo se exportan aquí:

| Grupo | Qué se incluye |
| :--- | :--- |
| **Reservas de MHM Rentiva** | Todas las reservas de la persona, incluidas las reservas como invitado (localizadas por la dirección de correo electrónico): número, estado, vehículo, fechas de recogida y devolución, nombre, correo electrónico, teléfono, notas, total, estado del pago, datos de cancelación y reembolso, enlace y nota del comprobante de pago, la línea **Contrato de alquiler aceptado** (fecha y versión del texto) y las notas del historial de la reserva, incluidas las notas del personal. Se excluyen quién la canceló y el registro interno de acciones. |
| **Mensajes de contacto de MHM Rentiva** | Fecha, tipo, nombre, correo electrónico, teléfono, empresa, mensaje, consentimiento, dirección IP, navegador y nombre del archivo adjunto. |
| **Documentos de reserva de MHM Rentiva** | Cada documento de las reservas de la persona en su propia línea, por ejemplo «Documento de la reserva: Acta de entrega del vehículo (versión 1)»: cuándo se selló, su huella (sha256) y su contenido, y una línea de entrega por cada forma en que se entregó (enviado por correo electrónico, entregado en papel, no se pudo enviar o enviado en modo de prueba; la dirección de prueba no se escribe). Si la reserva se desbloqueó, se incluyen la fecha y el motivo del desbloqueo. «Conservado hasta» solo aparece mientras se conserva la reserva; una reserva desbloqueada no muestra esa fecha. No se exportan el personal que emitió o entregó un documento ni los conductores adicionales. |
| **Registro de correos electrónicos de MHM Rentiva** | Fecha y asunto de los correos electrónicos enviados. |
| **Datos de la cuenta de MHM Rentiva** | Teléfono, dirección, vehículos favoritos, vehículos para comparar, último inicio de sesión y última actividad, y las preferencias de notificación (correo de bienvenida, notificaciones de reservas, correos de marketing). |
| **Mensajes de MHM Rentiva Pro (Pro)** | Las conversaciones de mensajes de la persona: asunto, número de reserva y cada mensaje, con quién lo escribió (la persona, el vendedor o el sitio), y la denuncia de la persona al sitio, si la hay. Una conversación se localiza por la dirección de la cuenta y también por la última dirección de una cuenta que se haya eliminado después. |
| **Mensajes a clientes de MHM Rentiva Pro (Pro)** | Lo que un vendedor escribió a los clientes, con la fecha, y las propias denuncias del vendedor al sitio. |
| **Datos del vendedor de MHM Rentiva Pro (Pro)** | Perfil del vendedor, cada solicitud, cada liquidación (incluidas las rechazadas, con su estado) y los informes, página a página. La cuenta bancaria (IBAN) aparece **solo con sus 4 últimos dígitos**. |
| **Advertencias y bloqueo del vendedor de MHM Rentiva Pro (Pro)** | Las advertencias del sitio a un vendedor (motivo, nota, fecha, la conversación de la que proceden, cuándo la leyó el vendedor y cuándo se retiró) y el registro de bloqueo si el vendedor fue dado de baja y vetado (fecha, motivo). Una vez levantado el bloqueo, el registro se localiza por la dirección y ya no muestra la dirección en texto plano. |
| **Registros de consentimiento de MHM Rentiva Pro (Pro)** | Cuándo se dio o se retiró el consentimiento de privacidad. |

---

## Borrar datos personales

El borrado sigue estas reglas:

- **Reservas:** las reservas completadas, canceladas, reembolsadas y no presentadas se **anonimizan**: se eliminan el nombre, los datos de contacto y las notas; la fecha, el vehículo y el importe se conservan para tu contabilidad, y la copia en la línea del pedido de WooCommerce vinculado también se anonimiza. Los documentos de la reserva y sus registros de entrega se eliminan con ella. Las reservas pendientes, confirmadas o en curso se **conservan** y aparecen en el resultado, porque un alquiler en curso sigue necesitando a alguien con quien contactar. Vuelve a ejecutar el borrado cuando terminen.
- **Reservas con bloqueo de conservación:** una reserva que se conserva íntegra por el plazo de conservación que has fijado (consulta [Documentos de alquiler](./rental-documents.md)) no se anonimiza. El resultado indica «La reserva #N se conserva íntegra hasta que termine el plazo de conservación que has fijado (fecha). Vuelve a solicitarlo después de esa fecha para que se anonimice.» y la solicitud se cierra. Después de esa fecha, o tras levantar el bloqueo un administrador, una nueva solicitud la anonimiza. Los documentos son registros sellados, así que el borrado nunca edita uno; solo los elimina junto con una reserva anonimizada. Si una reserva no se puede anonimizar por completo, el resultado lo indica; vuelve a ejecutarlo dentro de 15 minutos.
- **Mensajes de contacto, registro de correos electrónicos y registro de solicitudes:** se eliminan. Las entradas del registro de correos electrónicos de una reserva que se conserva también se **conservan**, y el resultado indica «N entradas del registro de correo se conservan hasta que termine el plazo de conservación de su reserva». Esto abarca los correos de documentos y los correos ordinarios de confirmación y de estado.
- **Tratamiento programado:** si la reserva está en proceso cuando llega la solicitud (por ejemplo, se está enviando un documento), la reserva espera unos dos minutos y el borrado se ejecuta de nuevo; el resultado te indica que lo vuelvas a intentar.
- **Datos de la cuenta:** se eliminan los datos de la cuenta de MHM Rentiva. La cuenta de usuario de WordPress **no** se elimina; elimínala desde **Usuarios** si lo necesitas. Si el cliente había **desactivado** una notificación por correo electrónico, esa preferencia se conserva para que la cuenta eliminada no vuelva a recibir correos.
- **Los pedidos de WooCommerce vinculados** conservan sus datos de facturación según tu ajuste de privacidad de WooCommerce.
- **Mensajes (Pro):** las conversaciones de la persona se eliminan por completo, incluidas tus respuestas. Una conversación con una denuncia abierta se mantiene hasta que cierres la denuncia, y el resultado lo indica. Una conversación cuyo primer mensaje o cualquier respuesta pertenece a una reserva que se conserva por el plazo de conservación que has fijado **no** se elimina: el resultado indica «N conversaciones se conservan hasta que termine el plazo de conservación de su reserva» (no es un fallo). Cuando termina el plazo, o se levanta el bloqueo, una nueva solicitud la elimina. Si no se puede comprobar la reserva, la conversación tampoco se elimina y el resultado indica «no se pudo comprobar su reserva».
- **Vaciado automático de la papelera (Pro):** una conversación de mensajes en la papelera que pertenece a una reserva conservada no se elimina con el vaciado automático de la papelera de WordPress (30 días); permanece en la papelera hasta que termine el bloqueo. Eliminarla a mano con **Borrar permanentemente** es una acción deliberada y no se bloquea.
- **Limpieza automática de cuentas (Pro):** la limpieza de cuentas de clientes inactivos conserva a un cliente cuya reserva está dentro del plazo de conservación que has fijado (incluidas las reservas en la papelera) o cuyas reservas no se pueden leer. No elimina ni anonimiza esa cuenta, tampoco cuando el anonimizado está activado.
- **Mensajes a clientes (Pro):** las conversaciones de un vendedor se quedan con los clientes, cerradas, sin el nombre ni los datos de contacto del vendedor.
- **Datos del vendedor (Pro):** las solicitudes, las liquidaciones, el libro de cuentas y los informes se **conservan** por obligación legal de conservación, y el resultado lo indica.
- **Advertencias y bloqueo del vendedor (Pro):** las advertencias se eliminan y se recalcula la puntuación de confianza del vendedor. El registro de bloqueo se **conserva** para evitar abusos, de modo que una dirección vetada no pueda volver a solicitarlo, y el resultado lo indica. Si las advertencias no se pueden borrar en ese momento, el resultado te pide que vuelvas a ejecutar el borrado.
- **Registros de consentimiento (Pro):** se borran. El resultado también te recuerda que las copias en las cachés de informes se actualizan en un plazo de 24 horas.

- **Qué hace anonimizar una cuenta (Pro 6.8.1):** la limpieza automática de cuentas sustituye el nombre de usuario por `anonymous_<id>`, el correo por `anonymous_<id>@anonymized.invalid` y el nombre visible por «Anonymous User». Borra el perfil (nombre, apellidos, apodo, descripción, sitio web), el teléfono y la dirección de MHM Rentiva, los campos de facturación y envío de WooCommerce y las tarjetas de pago guardadas, las contraseñas de aplicación, las sesiones y el carrito persistente, y cambia la contraseña. No se envía ningún mensaje de «tu correo ha cambiado» a la dirección anterior. Se conserva la opción «no me envíes correos». En multisitio, solo se anonimiza una cuenta que pertenece únicamente a este sitio y no es superadministrador.
- **Si falla un paso:** si WordPress rechaza la actualización o un paso no se completa, la cuenta no se marca como anonimizada, el registro de errores dice «User anonymization failed» y la siguiente limpieza lo intenta de nuevo.
- **Vendedores:** una cuenta de vendedor suspendida o bloqueada (aunque su rol haya vuelto a cliente) no se elimina ni se anonimiza en la limpieza; el registro del vendedor está bajo conservación legal.
- **Cuentas conservadas en el registro:** una cuenta conservada por obligación legal se anota en el nivel de registro predeterminado («User retained…», una vez al día por usuario).

---

## Texto de la guía de la política

En **Ajustes > Privacidad** (la guía de la política), MHM Rentiva añade dos sugerencias que puedes copiar en tu propia política de privacidad. Conserva lo que se aplique a tu sitio y ajusta los plazos de conservación:

- **MHM Rentiva:** secciones para **Reservas**, **Formulario de contacto**, **Correos electrónicos y registros** y **Tu cuenta**, además de un recordatorio de que las copias de seguridad de la base de datos realizadas con las herramientas de base de datos de MHM Rentiva contienen estos datos y no se modifican con una solicitud de borrado: elimina tú mismo las copias de seguridad antiguas.
- **Párrafo de conservación:** mientras **Conservar los documentos de reserva (años)** sea superior a 0, la sección **Reservas** añade un párrafo: una reserva que se llevó a cabo se conserva íntegra hasta que termina el plazo de conservación, y una solicitud de borrado hecha antes se cierra con la reserva marcada como conservada; vuelve a solicitarlo después del plazo.
- **MHM Rentiva Pro (Pro):** secciones para **Mensajes** (incluido que un vendedor ve el nombre y la inicial del apellido del cliente, y que los datos de contacto permanecen ocultos hasta que se confirma una reserva), **Vendedores** (incluidas las advertencias y el registro de bloqueo) y **Consentimiento**, además de un recordatorio de que las cachés de informes guardan copias de los nombres y las direcciones de correo electrónico de los clientes durante un máximo de 24 horas, de que los archivos CSV de informes guardados en `uploads/mhm-rentiva-exports/` no se eliminan automáticamente (elimínalos cuando ya no los necesites) y de que se conserva el registro de auditoría de administradores, que registra qué miembro del personal consultó los datos bancarios o de documentos.

---

## Controles de privacidad en Mi cuenta (Pro)

Los clientes ven esto en **Mi cuenta**:

- **Tarjeta de consentimiento de privacidad:** mientras el cliente no haya dado su consentimiento, aparece una tarjeta con **Aceptar** y **Rechazar** en la parte superior del escritorio de Mi cuenta, dentro de la página. Ya no es una ventana emergente sobre otras páginas.
- Sección **Controles de privacidad**: **Solicitar exportación de datos**, **Solicitar borrado de datos** y, solo después de que el cliente haya dado su consentimiento, **Retirar el consentimiento**.

**Solicitar exportación de datos** y **Solicitar borrado de datos** abren una solicitud estándar de WordPress que el cliente confirma por correo electrónico (se puede enviar un nuevo correo de confirmación cada 10 minutos). Una vez confirmada, procesas la solicitud desde las pantallas de **Herramientas** indicadas arriba. El consentimiento que muestra la tarjeta es la misma respuesta que lee la comprobación de consentimiento del formulario de reserva.

:::info Cambiado en 6.4.0
La exportación y el borrado de datos personales, el texto de la guía de la política y las solicitudes desde Mi cuenta son nuevos en la 6.4.0. **Retirar el consentimiento** ahora solo aparece después de que el cliente haya dado su consentimiento, y la tarjeta de consentimiento se sitúa en la parte superior del escritorio de Mi cuenta en lugar de abrirse en un cuadro sobre la página.
:::

---

### Párrafo de política sugerido

Adáptalo a tu sitio y a tu plazo de conservación:

> Si se fija un plazo de conservación, una reserva que se llevó a cabo (de la que se te entregó un documento, o que se pagó y confirmó) se conserva íntegra hasta que termina ese plazo. Una solicitud de borrado hecha antes se cierra con la reserva marcada como conservada; vuelve a solicitarlo después del plazo para que se anonimice.

---

## Limpieza del registro de correos y reservas conservadas

Con **Conservación de registros (días)** en los ajustes de correo electrónico, el registro de correos elimina las entradas antiguas pasado el número de días que fijes. Esa limpieza diaria omite las entradas de una reserva que se conserva por el plazo de conservación que has fijado; las revisa de nuevo cada 30 días y las elimina cuando termina el bloqueo. Consulta [Configuración del correo electrónico](../02-core-configuration/email-configuration.md).

:::info Desde la 6.6.0
La exportación de documentos de reserva, el bloqueo de conservación en el borrado y las entradas conservadas del registro de correos son novedades de la 6.6.0; las conversaciones de mensajes conservadas y la limpieza de cuentas son novedades de MHM Rentiva Pro 6.8.0.
:::

### Resumen de la sección
- Usa **Herramientas > Exportar / Borrar datos personales**; MHM Rentiva añade reservas, mensajes de contacto, registro de correos electrónicos, datos de la cuenta y el registro de solicitudes (solo borrado). Pro añade mensajes, datos del vendedor, advertencias y registros de bloqueo de vendedores, y registros de consentimiento.
- Las reservas cerradas se anonimizan; las que están en curso se conservan, igual que las reservas dentro del plazo de conservación que has fijado (con sus entradas del registro de correos y, con Pro, sus conversaciones de mensajes).
- Copia las secciones de la guía de la política en tu política de privacidad.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | La anonimización de la limpieza automática de cuentas sustituye el nombre de usuario, el correo y el nombre visible y borra el perfil y los datos de MHM Rentiva, WooCommerce y tarjetas guardadas; un paso fallido no se da por hecho y se reintenta; los vendedores suspendidos o bloqueados ya no se eliminan ni se anonimizan; las cuentas conservadas se anotan en el registro. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Documentos de reserva en la exportación; el borrado, la limpieza del registro de correos, las conversaciones de mensajes y la limpieza de cuentas respetan el plazo de conservación que has fijado. |
| 01.12.2026 | Pro 6.7.0 | Las conversaciones no están en el archivo de **Herramientas > Exportar** y se localizan por la última dirección de una cuenta eliminada; exportadores y borradores para las advertencias de vendedores, el registro de bloqueo y los mensajes a clientes. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Página creada: exportación y borrado de datos personales, texto de la guía de la política, controles de privacidad en Mi cuenta. |
