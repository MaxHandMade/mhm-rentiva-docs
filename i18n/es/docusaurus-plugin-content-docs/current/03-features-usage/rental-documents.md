---
id: rental-documents
title: Documentos de alquiler
sidebar_label: Documentos de alquiler
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Desde la 6.6.0
Los documentos de alquiler son una novedad de la 6.6.0. Todo lo que se describe aquí está desactivado o vacío de forma predeterminada; actualizar no cambia nada hasta que lo actives.
:::

:::caution Aviso legal
MHM Rentiva es un software. Registra y emite documentos, pero tus obligaciones legales siguen siendo tuyas. Pide a tu abogado que revise el texto del contrato y los avisos que utilices.
:::

MHM Rentiva puede conservar un registro sellado de lo que se le dijo al cliente y de lo que aceptó, y del estado en que se entregó y se devolvió el vehículo. Trabajas con estos registros en la pantalla de la reserva, en dos cajas: **Documentos** y **Entrega y devolución**.

Configura primero los datos de tu empresa y el plazo de conservación: consulta [Ajustes de reservas](../02-core-configuration/booking-settings.md), sección **Datos de la empresa y registros de reservas**. Los documentos nombran a tu empresa con esos datos. Para la normativa turca de alquiler de 2027, consulta [Normativa turca de alquiler 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Qué se guarda

Un documento se **sella** cuando se crea: su contenido queda fijado y recibe una huella, de modo que no puede modificarse después. Una corrección nunca sobrescribe un documento; abre una versión nueva y la versión anterior permanece en el registro.

| Documento | Cuándo se crea |
| :--- | :--- |
| **Aviso de pago anticipado** | Cada vez que se muestra el aviso en el pago (cuando el aviso de pago anticipado está activado). El registro conserva la versión del texto, el importe, el modo, si el cliente marcó la casilla y si la página llegó a mostrarlo. |
| **Contrato de alquiler** | Cuando el cliente acepta el texto del contrato en el pago (con **Exigir acuerdo de alquiler** activado). El texto que aceptó el cliente se sella junto con la empresa, el arrendatario, el vehículo, las fechas, los lugares de recogida y devolución, los servicios adicionales, los totales y las condiciones de cancelación. |
| **Acta de entrega del vehículo** | Cuando la emites desde **Entrega y devolución**. |
| **Acta de devolución del vehículo** | Cuando la emites desde **Entrega y devolución**. |

:::note Reservas sin guardar
Una reserva que aún no se ha guardado no tiene documentos. La caja **Documentos** indica «Guarda primero la reserva: los documentos se emiten para una reserva guardada». Guarda la reserva y después emite los documentos.
:::

## La caja Documentos

![La caja Documentos de una reserva: aviso de pago anticipado, contrato de alquiler, acta de entrega del vehículo y la fila de conservación](/img/docs/screens/booking-documents-box.webp)

La caja **Documentos** está en la columna lateral de la pantalla de la reserva. Muestra:

- **Aviso de pago anticipado:** cada vez que se mostró, con la versión del texto y si se mostró en la página de pago («Mostrado en la página de pago») o se confirmó sin que se verificara que la página lo mostraba («Confirmado; no se verificó que se mostrara en la página»). La página no se verifica cuando tu tema elimina el gancho del aviso del pago.
- **Contrato de alquiler:** la versión, cuándo lo aceptó el cliente, si se aceptó en línea («Aceptado en línea») o se firmó en papel, el estado de la entrega, la huella y la fila **Conservación**.
- **Actas de entrega y devolución,** con sus versiones y el estado de la entrega.

### Sellar el contrato

El texto del contrato aceptado se sella automáticamente al hacer la reserva. Si el sellado falla, el pago se completa igualmente y la caja muestra un botón **Sellar**; púlsalo para sellar el texto que aceptó el cliente. Una reserva sin registro de aceptación (el contrato estaba desactivado, o el personal introdujo la reserva) no tiene copia que entregar, y la caja explica el motivo.

### Entregar la copia al arrendatario

- **Entregar copia** envía el contrato sellado al arrendatario por correo electrónico (plantilla de correo **Copia del contrato de alquiler (Cliente)**).
- **Imprimir** abre una vista impresa. Cuando la hayas entregado, pulsa **Marcar como entregada** para registrarlo.
- Una reserva sin dirección de correo electrónico solo puede entregarse en papel.
- Si el vehículo, las fechas o el total cambiaron después de que el arrendatario aceptara, la copia lleva un anexo, **Cambios tras la aceptación**, con ambos valores. El mismo cambio se añade una sola vez.

Cada entrega queda registrada: «Enviada por correo», «Entregada en papel», o que el correo no se pudo enviar.

- Si el vehículo, las fechas o el total cambiaron después de que el arrendatario aceptara y la lista de cambios aún no está guardada, abrir **Imprimir** ya no la guarda por sí solo. La página avisa «No entregues esta copia» y ofrece **Guardar e imprimir**, que guarda la lista y vuelve a abrir el contrato con ella.
- Una copia en papel se confirma (**Marcar el contrato y el acta impresos como entregados** en la caja **Entrega y devolución**, **Marcar como entregada** en la caja **Documentos**) solo si la lista de cambios está guardada y la copia se imprimió después del último cambio. Si no, se te indica que abras Imprimir, elijas **Guardar e imprimir**, entregues esa copia y luego confirmes; si la copia se imprimió antes del cambio, imprímela de nuevo. Una copia enviada por correo electrónico guarda la lista por sí misma, como antes.
- Una reserva en la papelera no admite acta de entrega o devolución, copia del contrato ni registro de entrega. Restáurala primero; después se puede volver a editar.

### Modo de prueba

Cuando el modo de prueba del correo electrónico está activado (consulta [Configuración del correo electrónico](../02-core-configuration/email-configuration.md)), una copia enviada desde la caja va solo a tu dirección de prueba. La caja muestra «Enviado en modo de prueba: no llegó al arrendatario». Una copia enviada en modo de prueba no cuenta como entregada: cuando desactivas el modo de prueba, el arrendatario sigue recibiendo una copia real. Una entrega hecha en modo de prueba deja una nota en el historial de la reserva.

## La caja Entrega y devolución

![La pestaña Entrega de la caja Entrega y devolución, antes de emitir el acta](/img/docs/screens/booking-handover-form.webp)

![La pestaña Devolución, con los valores de la entrega junto a los de la devolución](/img/docs/screens/booking-return-tab.webp)

La caja **Entrega y devolución** tiene las pestañas **Entrega** y **Devolución**. Funciona sin volver a guardar la reserva, y cada pestaña muestra cómo recibirá el arrendatario el acta.

**Acta de entrega.** Introduce la hora y el lugar, el kilometraje, el nivel de combustible o de carga, los daños y averías que el vehículo ya tiene, el control del equipamiento (un elemento sin marcar se registra como faltante), los conductores (nombre y si se vio el permiso de conducir y si corresponde al vehículo; los números de permiso no se registran), el miembro del personal y una nota. Una sola acción entrega primero al arrendatario la copia del contrato y después el acta. Si la reserva no tiene registro de aceptación, indicas un motivo para continuar y queda escrito en el acta. También puedes poner la reserva en curso al emitirla. Las notas de daños y averías son de varias líneas: los saltos de línea se conservan en el acta y en la copia impresa («Dónde en el vehículo» sigue siendo una sola línea).

**Acta de devolución.** Muestra los valores de la entrega junto a los valores de la devolución. Los daños de la entrega aparecen como «en la entrega» y se añaden los daños nuevos. Una **Devolución sin contacto (el arrendatario dejó el vehículo)** registra cuándo lo dejó el arrendatario; si el acta no se envía por correo, la caja te avisa. Puedes registrar los objetos encontrados en el vehículo y poner la reserva como completada. Un acta de devolución necesita un acta de entrega que el arrendatario haya recibido; si no la hay, indicas un motivo y queda escrito en el acta.

**Entrega.** Elige correo electrónico, una copia impresa o ambos. En la vía impresa, el contrato, el anexo y el acta se imprimen en una sola página, y **Marcar el contrato y el acta impresos como entregados** los registra juntos. Hasta que se confirma la entrega, la caja muestra «Sellado, aún no entregado al arrendatario», con **Enviar por correo electrónico** e **Imprimir**.

**Correcciones.** Un acta que ya se entregó no se puede editar. **Hacer una corrección (abre la versión N)** abre una versión nueva; los motivos de la versión anterior se trasladan, y la versión anterior sigue siendo válida hasta que se emita la nueva. A una reserva cancelada o reembolsada no se le puede añadir un acta nueva.

Las plantillas de correo son **Acta de entrega del vehículo (Cliente)** y **Acta de devolución del vehículo (Cliente)**; incluyen el canal de reclamaciones que hayas fijado como contacto para averías y accidentes.

En pantallas estrechas, los accesos directos del nivel de combustible (un cuarto, la mitad, tres cuartos y lleno) pasan juntos a la línea siguiente (desde la 6.6.1).

## Vehículos de vendedores (Pro)

Cuando un vehículo pertenece a un vendedor de **MHM Rentiva Pro**, los datos de empresa de sus documentos siguen siendo los del propio sitio. Los documentos encabezan el bloque del sitio con **Plataforma intermediaria** y añaden una línea **Propietario del vehículo** con los datos del vendedor: el nombre del titular de la cuenta (o el nombre visible), la ciudad, y la oficina tributaria y el número fiscal de 10 dígitos. Un número de 11 dígitos es un número de identidad personal y nunca entra en el documento del arrendatario. Los datos son una declaración del propio vendedor y no se verifican; el titular de la cuenta es el campo de pago, de modo que el nombre que se muestra es el que introdujo el vendedor. La línea queda fijada cuando se sella el documento.

En la caja **Documentos**, el personal ve un aviso: «Este vehículo pertenece a un proveedor. Los datos de empresa de sus documentos son los del propio sitio.» Los sitios sin vendedores no ven ningún cambio. Esto sigue funcionando cuando caduca una licencia.

## Bloqueo de conservación

Con **Conservar los documentos de reserva (años)** por encima de 0, una reserva que se llevó a cabo se conserva íntegra hasta que termina el plazo de conservación que has fijado. Una reserva se lleva a cabo cuando se entregó un documento al arrendatario, o cuando se pagó y después se confirmó, está en curso o se completó.

**Qué hace el bloqueo:**

- La reserva no se puede mover a la papelera ni eliminar; los enlaces de papelera y eliminación no se muestran.
- Una solicitud de borrado de datos personales no la anonimiza. La solicitud se cierra indicando que la reserva se conserva hasta una fecha; vuelve a solicitarlo después de esa fecha.
- Las acciones en lote **Mover a la papelera**, **Borrar permanentemente** y **Vaciar la papelera** omiten las reservas bloqueadas y un aviso indica cuántas se conservaron: «N reservas conservadas hasta que termine el plazo de conservación que has configurado (la primera: fecha)».
- Las entradas del registro de correos electrónicos de la reserva también se conservan (consulta [Privacidad y datos personales](./privacy-personal-data.md)).

**Cuándo empieza y termina.** El plazo se cuenta desde el último documento, o desde el momento en que la reserva cumplió por primera vez los requisitos (para una reserva anterior a la actualización, desde el final del alquiler). Reducir el número de años no acorta una fecha existente; aumentarlo la amplía desde el último documento. Una vez iniciado, el bloqueo permanece aunque el estado o el pago se reviertan más tarde.

**La fila Conservación.** La caja **Documentos** muestra la fecha: «se conserva hasta el» la fecha. Solo la muestra mientras la reserva está bloqueada; una reserva desbloqueada no muestra ninguna fecha de conservación.

### Desbloquear con un motivo

Un administrador puede pulsar **Levantar el bloqueo de conservación**, escribir el **Motivo** y confirmar con **Levantar el bloqueo**. Úsalo solo cuando los documentos ya no necesiten conservarse, por ejemplo, por una decisión judicial o de una autoridad, o cuando una reserva se marcó como pagada por error. El levantamiento queda registrado con tu nombre, la hora y el motivo, y se añade una nota al historial de la reserva. No se puede hacer mientras el alquiler está en curso; hazlo después de que se devuelva el vehículo. Si más adelante se sella un documento nuevo, el bloqueo vuelve.

:::caution Eliminar el plugin
Si eliminas MHM Rentiva con **ELIMINAR TODOS LOS DATOS AL DESINSTALAR** activado, las reservas que aún están dentro del plazo de conservación que has fijado se conservan junto con sus registros. El informe de desinstalación te indica cuántas. El resto de los datos se elimina como de costumbre. Consulta [Mantenimiento](../02-core-configuration/maintenance.md).
:::

Abrir la página de impresión de un contrato no devuelve un bloqueo levantado; solo lo hace guardar. Cuando guardar la lista de cambios devolvería el bloqueo, el texto sobre el botón **Guardar e imprimir** lo indica (desde la 6.6.1).

## Reservas cuyos datos personales se han borrado

Cuando se han borrado los datos personales de una reserva, sus cajas no tienen botones y dicen: «Los datos personales de esta reserva se han eliminado; no se puede emitir ningún documento nuevo.» Si se estaba enviando una copia en ese momento y el borrado llegó primero, el correo se envía pero no se registra ninguna entrega, y un aviso lo indica. Una solicitud de borrado que llega mientras se envía un documento retiene la reserva unos dos minutos («Esta solicitud aún se está procesando. Inténtalo de nuevo en unos segundos.») y después se ejecuta de nuevo.

### Resumen de la sección
- Los documentos se crean desde la pantalla de la reserva (**Documentos**, **Entrega y devolución**); un documento sellado nunca se edita, solo se corrige con una versión nueva.
- Entrega cada registro por correo electrónico o en papel; el modo de prueba nunca cuenta como entregado.
- Con **Conservar los documentos de reserva (años)** por encima de 0, las reservas que se llevaron a cabo no se pueden eliminar ni anonimizar hasta que termine el plazo de conservación que has fijado. Levanta el bloqueo con un motivo si es imprescindible.
- Las reservas sin guardar y las reservas cuyos datos personales se han borrado no reciben documentos nuevos.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Las notas de daños y averías de las actas de entrega y devolución son de varias líneas. |
| 15.12.2026 | 6.6.1 | La página de impresión del contrato no guarda nada y no devuelve un bloqueo de conservación levantado; **Guardar e imprimir** guarda la lista de cambios; una copia en papel solo se confirma con sus cambios actuales; una reserva en la papelera no admite documentos ni registros de entrega; los accesos directos de combustible pasan juntos a la línea siguiente en pantallas estrechas. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Página creada: caja Documentos, actas de entrega y devolución, vehículos de vendedores, bloqueo de conservación. |
