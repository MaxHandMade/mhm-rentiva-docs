---
id: vendor-management
title: "Ecosistema de vendedores (Gestión de vendedores)"
sidebar_label: "Gestión de vendedores"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición
Lite gratuita de WordPress.org y requiere Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
MHM Rentiva puede convertir un sitio de alquiler individual en un mercado de varios vendedores. Esta página explica el mercado desde ambos lados: lo que ve un vendedor en el **panel del vendedor** y lo que haces tú como administrador en la pantalla **Gestión de vendedores**.
:::

# 🤝 Gestión de vendedores

La gestión de vendedores se encuentra en **MHM Rentiva > Gestión de vendedores**. La página es una aplicación de una sola página (React): las pestañas siguientes se cargan sin recargar la página completa.

---

## 🏗️ 1. Rol y autorización del vendedor

### Rol `rentiva_vendor`
A cada vendedor aprobado se le asigna este rol, que incluye las siguientes capacidades:
- `edit_posts`: puede añadir sus propios vehículos.
- `upload_files`: puede subir imágenes de vehículos.
- `read`: puede abrir el panel del vendedor.

### Estados del vendedor
Una cuenta de vendedor se encuentra en uno de estos estados:

| Estado | Qué significa |
| :--- | :--- |
| **Activo** | Normal. El panel está abierto y los anuncios están publicados. |
| **Suspendido** | Lo estableces tú. Los anuncios se ocultan, los clientes no pueden escribir al vendedor y el panel muestra un breve aviso en lugar de sus secciones. |
| **Cancelado y bloqueado** | Lo estableces tú con **Cancelar y bloquear**. El rol de vendedor desaparece y la cuenta no puede volver a presentar una solicitud. La cuenta sigue siendo una cuenta de cliente. |
| **Cancelada, bloqueo levantado** | Una cuenta bloqueada cuyo bloqueo has levantado. Puede volver a presentar una solicitud; el rol no vuelve por sí solo. |

### 🛡️ Control de propiedad (`VendorOwnershipEnforcer`)
Los vendedores no pueden acceder a los vehículos ni a las reservas de otros vendedores:
- Un vendedor solo puede editar los vehículos que le pertenecen.
- La lista de vehículos en wp-admin se filtra para mostrar solo los registros del propio vendedor.
- En la biblioteca de medios, un vendedor solo ve los archivos que ha subido.

---

## 📋 2. Solicitudes

Los datos de los solicitantes se guardan como registros `mhmrentiva_vendor_app`: `Pending` → `Approved` / `Rejected`. El formulario, los documentos y el acuerdo se describen en [Alta de vendedores](/docs/vendor/onboarding).

Pestaña **Solicitudes pendientes**: abre una solicitud para leerla, ver los documentos (cada apertura queda registrada) y aprobarla o rechazarla. Al aprobarla, el usuario recibe el rol `rentiva_vendor`, los datos de la solicitud se copian a su perfil y se envía un correo electrónico de bienvenida. La aprobación también da al vendedor su dirección de perfil público, de modo que la tarjeta del directorio enlaza con su página. Un vendedor que has aprobado o reactivado conserva el rol de vendedor cuando un administrador guarda su perfil de usuario.

---

## 🖥️ El panel del vendedor (lo que ve el vendedor) {#vendor-panel}

El panel del vendedor es la página llamada **Panel del vendedor**. MHM Rentiva la crea por sí solo; su dirección predeterminada es `/satici-panel/`. Un vendedor accede a ella desde la pestaña **Panel del vendedor** de Mi cuenta. Los visitantes que no han iniciado sesión se envían a la página de acceso, y un cliente con sesión iniciada que no es vendedor se envía al formulario de solicitud (o a Mi cuenta mientras las solicitudes estén cerradas). Un vendedor cuya solicitud sigue pendiente, o cuya cuenta está suspendida, ve un breve aviso en lugar de las secciones. Tú, como administrador, también puedes abrir el panel; no muestra datos de ningún vendedor y así lo indica.

### Diseño
- **Línea superior:** el nombre del vendedor y un resumen como `★ 4.8 · 214 reviews · 38 listings · 31 active` (o *Aún no hay reseñas*).
- **Botones:** **+ Nuevo anuncio** y **Salir**.
- **Menú:** una fila de pestañas encima del contenido, como en Mi cuenta. Las pestañas que no caben pasan a **Más**; en un móvil, la fila se desplaza lateralmente.
- **Título de la página:** el nombre de la sección que se muestra.

### Secciones

| Pestaña | Qué muestra |
| :--- | :--- |
| **Panel** (título **Resumen**) | El **aviso del sitio** no leído más reciente y, a continuación, las tarjetas: **Anuncios activos**, **Reservas, últimos 30 días**, **Ingresos, últimos 30 días**, **Saldo disponible** (con **Solicitar pago**) y la **Puntuación de confianza** (con **¿Qué afecta a la puntuación?**). Debajo: una lista de **Tareas pendientes** (oculta cuando está vacía) y las **Reservas recientes** con **Todas las reservas**. |
| **Mis anuncios** | Una fila por anuncio, 50 por página. |
| **Reservas** | Todas las reservas de los vehículos del vendedor. |
| **Ganancias y pagos** | Tarjetas de saldo, solicitud de pago, historial de pagos y movimientos de la cuenta. |
| **Reseñas** | La valoración media y todas las reseñas que han recibido los vehículos del vendedor. |
| **Puntuación de confianza** | Cómo se calcula la puntuación, la insignia de vendedor verificado, los avisos del sitio, las normas y el historial. |
| **Mensajes** | Conversaciones con clientes y con el sitio (solo se muestra cuando los mensajes tienen licencia). |
| **Mi perfil** | Datos del perfil público y la cuenta de cobro. |

Los números junto al nombre de una pestaña son el número de anuncios (**Mis anuncios**), la puntuación de confianza (**Puntuación de confianza**) y las conversaciones que esperan al vendedor (**Mensajes**).

#### Resumen: tareas pendientes
La lista de **Tareas pendientes** contiene hasta cinco elementos, los más urgentes primero: un anuncio caducado que todavía se puede renovar (**Renovar**), un anuncio que **Caduca pronto**, una **Tarifa del anuncio pendiente** (**Completar el pago**), un motivo de penalización que está **En revisión**, un cliente que **Espera tu respuesta** (**Responder**) y una nueva respuesta de la administración del sitio.

![Panel del vendedor, Resumen](/img/docs/screens/vendor-panel-overview.webp)

*Panel del vendedor > Resumen: tarjetas, tareas pendientes y reservas recientes*

#### Mis anuncios
Columnas: **Vehículo** (nombre, matrícula y año), **Categoría**, **Precio diario**, **Plazo**, **Estado**, **Acciones**. La columna **Plazo** muestra cuánto tiempo le queda al anuncio, con el color correspondiente a su urgencia.

| Estado del anuncio | Botones |
| :--- | :--- |
| Activo | **Pausar**, **Retirar**, **Informar de un problema** |
| En pausa | **Reactivar**, **Retirar** |
| Caducado | **Renovar** (dentro del periodo de renovación; después, el anuncio se retira automáticamente) |
| Retirado | **Volver a publicar** (tras el periodo de espera; un anuncio publicado de nuevo vuelve a revisarse) |
| Pendiente de pago | **Completar el pago** (la tarifa del anuncio aún no se ha pagado) |
| Rechazado | El motivo que indicaste |

La categoría, el precio y las fotos de un anuncio no se pueden editar desde el panel; el vendedor usa **Informar de un problema** para pedirte un cambio.

**Retirar** y **Pausar** abren una ventana que primero muestra el coste: el número de retiradas en los últimos 12 meses, la penalización, la puntuación de confianza antes y después, y el periodo de espera antes de volver a publicar. El motivo es opcional. Déjalo vacío para continuar y aceptar la penalización, o escribe al menos 20 caracteres para recurrirla: la penalización queda entonces pendiente de tu decisión. Pausar cuesta puntos de confianza, pero no dinero; la ventana y la fila del anuncio muestran cuántas pausas quedan este mes.

![Panel del vendedor, Mis anuncios](/img/docs/screens/vendor-panel-listings.webp)

*Panel del vendedor > Mis anuncios: tabla de anuncios con Pausar, Retirar e Informar de un problema*

![Ventana Retirar vehículo](/img/docs/screens/vendor-panel-withdraw.webp)

*Ventana Retirar vehículo: retiradas en los últimos 12 meses, penalización, puntuación de confianza y nueva publicación*

#### Nuevo anuncio
**+ Nuevo anuncio** abre el formulario del anuncio dentro del panel (la pestaña **Mis anuncios** sigue resaltada). El mismo formulario también está disponible en su propia página con el shortcode `[rentiva_vehicle_submit]`: consulta [Envío de vehículos por parte del vendedor](../03-features-usage/shortcodes/vehicle-submit.md). En un móvil, el formulario se abre sin la línea superior ni el menú, con un enlace **Mis anuncios** para volver.

#### Reservas
Pestañas **Todos**, **Próximas**, **Pasado** y **Cancelado**, cada una con un contador, 20 reservas por página. Columnas: **N.º**, **Vehículo**, **Cliente**, **Fechas**, **Total**, **Estado**, **Acciones** (**Detalles** e **Informar de un problema**). Un pedido pagado confirma la reserva por sí solo, así que el vendedor no tiene nada que aprobar. Un vendedor no puede cancelar la reserva de un cliente; si una reserva no se puede cumplir, el vendedor te escribe con **Informar de un problema**.

La página **Detalles** muestra el número de reserva, el tipo de servicio, el vehículo, la recogida y la devolución, el total, el **Estado del pago** y el cliente. El bloque del cliente muestra siempre el nombre. El teléfono, la ciudad y el país aparecen cuando la reserva está confirmada (hasta entonces indica *Se muestra cuando la reserva esté confirmada*); la dirección de correo electrónico nunca se muestra. Las reservas de transferencia añaden la ruta, los pasajeros y el equipaje.

Cuando el resto de la reserva se paga en línea (siempre es así en el vehículo de un vendedor; consulta [La comisión y el resto](#commission-and-the-remainder)), una línea **Resto** muestra en qué situación se encuentra:

| Línea | Significado |
| :--- | :--- |
| *Resto pendiente hasta (fecha y hora)* | El cliente tiene de plazo hasta entonces. |
| *Transferencia bancaria del resto pendiente — plazo vencido (decide el sitio)* | Se espera una transferencia bancaria y el plazo ha vencido; decides tú. |
| *En espera — decide el sitio* | Has puesto la reserva en espera o sus registros no se pueden leer automáticamente. |
| *Deuda impagada* | El alquiler ha empezado o terminado y el resto sigue sin pagarse. |
| *Pagado* | No queda nada por pagar. |

En una reserva cuyo resto se paga en la recogida, la página muestra **A pagar en la recogida** en su lugar.

#### Ganancias y pagos
- **Tarjetas de saldo:** **Saldo disponible**, **Pendiente (en compensación)** y **Total abonado**. Un saldo negativo se explica en la tarjeta: los reembolsos o las penalizaciones han superado las ganancias compensadas, y las próximas ganancias cubren la diferencia antes de que se pueda solicitar un pago. Los importes en otra moneda se muestran por separado y no forman parte de las solicitudes de pago. Una comisión pendiente se libera 7 días después del pago («Se libera 7 días después del pago.»), no al terminar el alquiler.
- **Solicitar un pago:** el vendedor introduce un importe. El formulario muestra el importe mínimo de pago, el IBAN enmascarado al que se envía el pago y un enlace **Cambiar el IBAN**. Cuando no hay un IBAN utilizable o el saldo está por debajo del mínimo, el formulario se sustituye por el motivo. Mientras haya una solicitud abierta, la tarjeta **Solicitud de pago pendiente** sustituye al formulario: un vendedor solo puede tener una solicitud abierta a la vez.
- **Tus solicitudes de pago:** solicitud, último cambio, importe, estado y **Recibo**, con tu motivo de rechazo cuando se ha rechazado una solicitud. Un recibo no es una factura.
- **Movimientos de la cuenta:** 20 por página, con fecha, descripción (pedido, vehículo, tipo), **Bruto**, **Comisión**, **Neto** y estado. Un abono cuyo pedido ya no está pagado aparece como **En espera** (consulta [La comisión y el resto](#commission-and-the-remainder)). La columna **Estado** se muestra en el idioma del sitio.

#### Puntuación de confianza
La puntuación va de 0 a 100 y se recalcula cada día. La página muestra la **Insignia de vendedor verificado** (con cada condición marcada como *cumplida* o *aún no cumplida*), una tabla que explica la puntuación línea por línea, los **Avisos del sitio** que se descuentan de ella, las normas para pausar, retirar y cancelar, y el **Historial de puntuación y penalizaciones**. En el historial, una penalización cobrada tiene un botón **Recurrir la penalización**; un recurso abierto muestra su estado. **Escribir al administrador** abre un mensaje libre dirigido a ti.

#### Mi perfil
- **Se muestra en el directorio y en tu perfil:** foto de perfil (JPG o PNG, hasta 2 MB), dirección del perfil público (una dirección antigua redirige a la nueva; no se puede usar una dirección que haya dejado otro vendedor), teléfono (no se muestra en el perfil público), ciudad (los anuncios nuevos toman su ciudad de aquí) y **Acerca de**. **Ver mi perfil** abre la página pública.
- **Cuenta de cobro:** el IBAN enmascarado. Para cambiarlo, el vendedor introduce el nuevo IBAN, recibe por correo electrónico un código de 6 dígitos (válido durante 15 minutos, de un solo uso) y envía la solicitud; tú la apruebas en **Solicitudes de IBAN**. Hasta entonces, los pagos siguen enviándose al IBAN registrado. Un vendedor sin IBAN registrado introduce el primero de la misma forma. Si la dirección de correo electrónico de la cuenta se ha cambiado en las últimas 72 horas, no se acepta ninguna solicitud de cambio.

#### Avisos del sitio en el panel
Cuando avisas a un vendedor (consulta más abajo), el **Resumen** muestra un recuadro en la parte superior: el motivo, la fecha, un enlace a la conversación, tu nota, los puntos de confianza descontados y lo cerca que está la cuenta de la suspensión. **Lo he leído** cierra el recuadro y **Escribir a la administración** abre un mensaje dirigido a ti; los demás avisos no leídos se contabilizan. La página **Puntuación de confianza** enumera todos los avisos contabilizados en **Avisos del sitio**. Tu nombre nunca se muestra. Un aviso retirado o caducado no se muestra al vendedor.

#### Mensajes
La pestaña **Mensajes** muestra las conversaciones del vendedor en dos columnas en una pantalla ancha (la lista y la conversación) y de una en una en un móvil. Filtros: **Esperando respuesta**, **Todos** y **Administración del sitio**. El número junto a la pestaña y los elementos de **Tareas pendientes** cuentan las conversaciones que esperan al vendedor. Después de al menos 3 respuestas, la página indica *Sueles responder en (tiempo)* y recuerda al vendedor que una pregunta sin responder durante 24 horas se notifica a la administración del sitio. **Escribir a la administración** inicia una conversación contigo. Antes de que se confirme una reserva, los números de teléfono, las direcciones de correo electrónico y los enlaces de los mensajes de un cliente se ocultan. La parte del cliente y tu propia pantalla de mensajes se describen en [Mensajes](../03-features-usage/messages.md).

![Panel del vendedor, Mensajes](/img/docs/screens/vendor-panel-messages.webp)

*Panel del vendedor > Mensajes: una pregunta de cliente pendiente de respuesta, con el cuadro de respuesta*

#### Correo electrónico al vendedor sobre las reservas
Un vendedor recibe un correo electrónico cuando se hace una reserva en uno de sus vehículos y cuando cambia su estado (plantillas **Nueva reserva (vendedor)** y **Cambio de estado de la reserva (vendedor)**). El correo incluye el nombre del cliente, el número de reserva, las fechas, el total en la moneda de la tienda y el **Estado del pago** tal como lo denomina la lista de reservas. Nunca incluye la dirección de correo electrónico del cliente, su número de teléfono ni un motivo de cancelación. No se envía nada por los vehículos propios del sitio, ni a un vendedor suspendido o bloqueado. El botón abre la pestaña **Reservas**.

---

## 🛠️ La pantalla Gestión de vendedores (lo que haces tú) {#vendor-management-screen}

Pestañas: **Vendedores activos**, **Solicitudes pendientes**, **Solicitudes de IBAN**, **Comisión** y **Bloqueados**, con contadores en las que esperan tu intervención. Los enlaces **Solicitudes de pago** y **Ajustes de vendedores** están en la cabecera de la página.

### Vendedores activos
Una tabla con búsqueda (filtro por estado: **Activo**, **Suspendido**, **Cancelada, bloqueo levantado** o todos) con la ciudad, el número de vehículos, la tasa de comisión y la valoración. **Detalles** abre la página del vendedor.

La página del vendedor muestra:
- **Cifras clave:** saldo disponible, reservas pagadas, reembolsos y la puntuación de fiabilidad.
- **Comisión:** la tasa vigente y su origen, y el campo **Tasa del vendedor** (consulta [Tasas de comisión](/docs/vendor/commission-rates)).
- **Estado:** el estado, **Suspender vendedor** / **Reactivar vendedor** y **Avisar al vendedor**.
- **Contacto** y **Ciudad de servicio** (puedes cambiar la ciudad), **Datos de pago y fiscales** (el IBAN aparece enmascarado; **Mostrar** lo revela y la consulta queda registrada; **Restablecer el IBAN** lo elimina para que el vendedor introduzca uno nuevo).
- **Solicitud:** fechas, quién la aprobó, la aceptación del acuerdo y los **Documentos** (cada apertura queda registrada). **Acuerdo aceptado** muestra la hora en la zona horaria del sitio.
- **Avisos**, **Historial de fiabilidad y penalizaciones**, **Historial de pagos al vendedor** y la lista de **Vehículos**.

### Suspender y reactivar
**Suspender vendedor** solo funciona con un vendedor activo, y **Reactivar vendedor** solo con uno suspendido; cualquier otra petición se rechaza. La suspensión retira el rol de vendedor, pasa a borrador los vehículos publicados y pendientes del vendedor (de modo que desaparecen del sitio), impide que los clientes escriban al vendedor y le envía un correo electrónico. **Reactivar vendedor** devuelve el rol y pone los vehículos en revisión: vuelven a publicarse en cuanto los apruebas.

### Avisar a un vendedor
**Avisar al vendedor** está en la página del vendedor y, en el caso de una conversación con un vendedor, en la pantalla **Mensajes**. La ventana ofrece un motivo (*Desviar al cliente fuera del sitio*, *Compartir datos de contacto*, *Lenguaje grosero o irrespetuoso*, *Información engañosa* u *Otro*), una nota para el vendedor (hasta 500 caracteres) y, desde una conversación, **Cerrar también el reporte del cliente**. Solo el vendedor ve un aviso: en el panel y por correo electrónico (plantilla **Aviso del sitio (vendedor)**).

Un aviso cuenta para la puntuación de fiabilidad y para la suspensión durante un número de meses y después permanece en el registro como una fila atenuada. Puedes **Retirar** un aviso dado por error; sus puntos se recuperan. Cuando el número de avisos vigentes alcanza el umbral, la página sugiere suspender al vendedor; no ocurre nada automáticamente. Los tres valores están en **Ajustes > Mercado de vendedores > Ponderaciones de la puntuación de fiabilidad**:

| Ajuste | Predeterminado |
| :--- | :--- |
| Puntos descontados por aviso del sitio | 10 |
| Meses que cuenta un aviso | 12 |
| Avisos antes de sugerir la suspensión | 3 |

### Para desarrolladores: avisos
- REST (espacio de nombres `mhm-rentiva/v1`, solo administradores): `GET` y `POST /vendors/vendors/{id}/warnings` enumeran y crean un aviso; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` retira uno.
- La acción `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` se ejecuta después de guardar un aviso (el correo electrónico al vendedor depende de ella).

### Cancelar y bloquear
En la parte inferior de la página del vendedor, **Cancelar y bloquear…** pone fin a la relación con el vendedor. Indicas un motivo (que queda registrado y se envía por correo electrónico al vendedor) y marcas *Entiendo que esto no se puede deshacer*. Entonces:
- se elimina el rol de vendedor y se cierra el panel;
- los anuncios se retiran del sitio;
- las conversaciones abiertas se cierran y quedan registradas;
- todo el saldo restante pasa a una única solicitud de pago (sin importe mínimo);
- el vendedor recibe un correo electrónico (**Condición de vendedor cancelada (vendedor)**);
- la cuenta y su dirección de correo electrónico no pueden volver a presentar una solicitud nunca, hasta que levantes el bloqueo.

Las reservas ya realizadas siguen adelante; tú las gestionas con los clientes. La cuenta sigue siendo una cuenta de cliente y puede seguir alquilando. La página de una cuenta bloqueada muestra una tarjeta **Saldo restante** (**Crear solicitud de pago por el saldo restante** si no se abrió) y una tarjeta **Datos bancarios**: una cuenta cancelada no puede introducir su propio IBAN, así que tú introduces ahí el IBAN y el titular de la cuenta (se guardan cifrados; el vendedor recibe un correo electrónico con los cuatro últimos dígitos).

### Bloqueados
La pestaña **Bloqueados** enumera las cuentas bloqueadas: cuenta, correo electrónico, fecha, motivo, número de avisos y saldo. **Levantar bloqueo** permite que la cuenta vuelva a presentar una solicitud; no devuelve el rol de vendedor, los anuncios ni las conversaciones, y el levantamiento queda registrado.

### Solicitudes de IBAN y Comisión
**Solicitudes de IBAN** enumera los cambios de IBAN que han pedido los vendedores (IBAN actual enmascarado, IBAN solicitado); aprueba o rechaza cada uno. Una fila muestra la fecha del último cambio de la dirección de correo electrónico del vendedor; si la solicitud ha cambiado mientras decidías, la decisión se rechaza y tienes que volver a decidir. La pestaña **Comisión** contiene la tasa global y los tramos por volumen: consulta [Tasas de comisión](/docs/vendor/commission-rates).

### Vehículos de vendedores en los documentos de reserva {#vendor-documents}

Desde MHM Rentiva Pro 6.8.0 (necesita MHM Rentiva 6.6.0 o posterior). Los datos de empresa de los documentos de una reserva son los del propio sitio (**Ajustes > Gestión de reservas**). Para un vehículo que pertenece a un vendedor, eso es solo la mitad de la verdad: el sitio intermedió el alquiler y el vendedor alquila el vehículo. Por eso, en una reserva del vehículo de un vendedor:

- **Aviso para el personal.** En la caja **Documentos** de la reserva ves «Este vehículo pertenece a un proveedor. Los datos de empresa de sus documentos son los del propio sitio.»
- **Encabezado.** El contrato de alquiler y las actas de entrega y devolución encabezan tu bloque con «Plataforma intermediaria».
- **Propietario del vehículo.** Los documentos añaden una línea **Propietario del vehículo** con los datos del vendedor, tomados cuando se sella el documento, de modo que todas las copias (correo electrónico, impresión, exportación de datos personales) los llevan: el nombre del titular de la cuenta (el nombre visible si no lo hay), la ciudad, y la oficina tributaria con un número fiscal de 10 dígitos. Un número de 11 dígitos es un número de identidad personal y nunca se imprime. Cada dato es una línea de texto sin formato, de 120 caracteres como máximo.

Los datos proceden del perfil del vendedor y son una declaración del propio vendedor; el sitio no los verifica. El nombre del titular de la cuenta es un campo de pago, así que si un vendedor introdujo ahí el nombre de otra persona, se imprime ese nombre. Comprueba los datos en el perfil del vendedor antes de entregar documentos de un vendedor nuevo. Esto funciona incluso cuando la licencia Pro ha caducado, de modo que el vehículo de un vendedor nunca aparece como uno que el sitio alquila por sí mismo. Un sitio sin vendedores no ve ningún cambio. Consulta [Documentos de alquiler](../03-features-usage/rental-documents.md).

### Pantallas relacionadas
- **MHM Rentiva > Solicitudes de pago**: aprobar y rechazar pagos; consulta [Solicitudes de pago](/docs/vendor/payout-requests).
- **MHM Rentiva > Informes de vendedores**: lo que los vendedores notifican o recurren; consulta [Informes de vendedores](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Ajustes > Mercado de vendedores**: pagos (**Congelar todos los pagos a vendedores**, **Importe mínimo de pago**), normas de anuncios y de retirada, ponderaciones de la puntuación de fiabilidad, **Cuota de publicación**, **Acuerdo de vendedor** y **Extracto de pago**.

:::note Clave de cifrado para IBAN y documentos de identidad
Los IBAN y los documentos de identidad se guardan cifrados. Para obtener la máxima protección, añade una clave propia a `wp-config.php`. Mientras no haya ninguna definida, la página Gestión de vendedores muestra un aviso con una línea ya preparada; copia la línea en `wp-config.php` encima de "That's all, stop editing!" una sola vez. No la elimines después: los datos guardados con ella no se pueden leer sin ella, y una clave distinta o ausente los deja ilegibles. Traslada la línea junto con las claves de WordPress cuando migres el sitio. **Entendido, no volver a mostrar esto** oculta el aviso para ti; la recomendación sigue disponible en **Herramientas > Salud del sitio**. Consulta [Seguridad y privacidad](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Gestión de ubicaciones y rutas de transferencia del vendedor (v4.23.0)

Los vendedores pueden seleccionar ubicaciones y rutas para los servicios de transferencia.

### Filtrado por ciudad
En el formulario de vehículos del vendedor (`[rentiva_vehicle_submit]`) solo se muestran las **ubicaciones** y **rutas** de la ciudad del perfil del vendedor. La ciudad del vendedor se toma de **Mi perfil**, y el servidor también limita a ella la ciudad, la ubicación y la ruta de un anuncio.

### Precio por ruta
- El vendedor selecciona las rutas que quiere cubrir.
- Para cada ruta, introduce su propio precio dentro del mínimo y el máximo que tú establezcas.
- Los datos de capacidad (pasajeros, equipaje) se definen a nivel de vehículo.

### Vista del administrador
En la pantalla de edición del vehículo se muestran la ciudad del vendedor y las ubicaciones y rutas que ha seleccionado.

---

## 🔄 Gestión del ciclo de vida de los vehículos (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Función | Detalle |
|---------|-------|
| **Estados** | Activo / En pausa / Retirado / Caducado / Pendiente de revisión |
| **Periodo del anuncio** | Se establece en **Ajustes > Mercado de vendedores > Ajustes de anuncios y duración**; el vendedor puede renovarlo |
| **Penalización por retirada** | Escalonada: 1.ª, 2.ª y 3.ª y posteriores retiradas en un periodo móvil, como porcentaje de los ingresos mensuales medios del vendedor (por defecto 10 %, 25 %, 50 %), en **Ajustes de penalización por retirada** |
| **Puntuación de fiabilidad** | Valoración del rendimiento de 0 a 100 |
| **Pausas** | Limitadas por mes y por pausa; cuestan puntos de confianza, no dinero |
| **Periodo de espera** | Tras una retirada, el vendedor espera antes de volver a publicar; un anuncio publicado de nuevo vuelve a revisarse |

El vendedor ve todo esto en **Mis anuncios** y **Puntuación de confianza**, como se ha descrito más arriba.

---

## 💰 Sistema de anuncios de pago (v4.24.1) {#-paid-listing-system-v4241}

Puede exigirse a los vendedores que paguen a través de WooCommerce para publicar el anuncio de un vehículo. Puedes activarlo o desactivarlo.

### Ajustes del administrador (Ajustes → Mercado de vendedores → Cuota de publicación)

| Ajuste | Tipo | Predeterminado | Descripción |
|------|-----|-----------|----------|
| Activar la cuota de publicación | Casilla | Desactivado | Activa o desactiva el sistema de anuncios de pago |
| Modelo de cuota | Desplegable | Pago único | `one_time` o `per_period` (cada periodo del anuncio) |
| Importe de la cuota de publicación | Número | 0 | Importe de la cuota en la moneda de la tienda |

### Flujo de pago

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

En el panel, un anuncio sin pagar muestra **Pendiente de pago** con un botón **Completar el pago**, y la lista de **Tareas pendientes** del Resumen se lo recuerda al vendedor.

### Puntos de activación

| Acción | Flujo gratuito | Flujo de pago |
|-------|---------------|-------------|
| **Vehículo nuevo** | Formulario → Pendiente de revisión | Formulario → Borrador → Pago en WC → Pendiente de revisión |
| **Renovación** (caducado) | AJAX → Renovación del ciclo de vida | AJAX → Pago en WC → Renovación del ciclo de vida |
| **Volver a publicar** (retirado) | AJAX → Nueva publicación del ciclo de vida | AJAX → Pago en WC → Nueva publicación del ciclo de vida |

### Producto de WooCommerce

- **Tipo:** `WC_Product_Simple` (virtual, oculto)
- **SKU:** `mhm-rentiva-listing-fee`
- **Visibilidad:** oculto en la tienda (no aparece en la tienda ni en los resultados de búsqueda)
- **Precio:** se lee dinámicamente de los ajustes del administrador
- **Metadatos del carrito:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Creación automática:** se crea automáticamente la primera vez que se activa la función

### Regla de derechos adquiridos

- Los vehículos activos existentes no se ven afectados al activar la función
- Se exige el pago de la renovación cuando caduca el periodo del anuncio
- No se aplican cuotas con carácter retroactivo

### Relación con la comisión

La cuota de publicación y la comisión son **independientes entre sí:**
- El vendedor paga la cuota de publicación (por adelantado, por anuncio)
- El vendedor paga la comisión (porcentaje, por reserva)
- No hay descuento ni compensación entre ambas

### Clase técnica

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Comprueba si la función está activa
- `requires_payment(string $action)` — Determina si se requiere pago para la acción indicada
- `get_or_create_product()` — Crea o devuelve el producto de WC existente
- `add_to_cart(int $vehicle_id, string $action)` — Lo añade al carrito y devuelve la URL de pago
- `on_order_completed()` — Publica el vehículo cuando se completa el pedido

---

## 💵 La comisión y el resto {#commission-and-the-remainder}

Estas normas se aplican a los vehículos que pertenecen a un vendedor. Los vehículos propios del sitio siguen el ajuste **Pago restante** de Lite y no generan comisión.

- **El resto siempre se paga en línea.** En el vehículo de un vendedor, el cliente paga el resto de una reserva con anticipo mediante un enlace de pago antes de que termine la cancelación gratuita. El ajuste **Ajustes > Reserva > Pago restante** de Lite solo se aplica a los vehículos propios del sitio. Una transferencia de un vendedor reservada demasiado tarde para cobrar un anticipo se paga íntegramente. Si el resto no se ha pagado al vencer el plazo, la reserva se cancela sin reembolso, como describe Lite.
- **La comisión se genera por cada pedido pagado de una reserva:** el anticipo, el resto y cualquier cambio de precio, cada uno como un abono independiente, en el momento en que el pedido pasa a **En proceso**. El contra reembolso se genera cuando el pedido pasa a **Completado**. Si devuelves un pedido así de Completado a **Procesando**, su comisión se retiene (el pago cuenta como no cobrado) y una nota del pedido indica que la liberes solo cuando se reciba el pago. Al completar de nuevo el pedido se libera.
- **Si un pedido deja de estar pagado** (cancelado, en espera, pendiente o fallido) sin un reembolso completo, su comisión queda **retenida**: sale del saldo del vendedor, de las cifras pendientes y de los pagos, y aparece como **En espera** en los movimientos de la cuenta del vendedor. Un aviso para el administrador indica el pedido y ofrece **Liberar la comisión**, **Reembolsar el pedido** (en WooCommerce) o **Abrir el pedido**. Un reembolso completo libera la retención por sí solo. Una reserva pagada en línea junto con otros artículos en un mismo pedido no se puede abonar; en ese caso, el aviso ofrece **Cerrar sin comisión**.
- **Una reserva con dinero comprometido no se puede trasladar entre los vehículos del sitio y los de un vendedor.** Dentro del mismo lado, la reserva mantiene sus condiciones.
  Desde MHM Rentiva Pro 6.7.2 la misma regla vale para el vehículo de otro vendedor: la reserva solo puede moverse a los demás vehículos del mismo vendedor.
- **La comisión se registra con la licencia caducada.** Mientras Pro está activo, los abonos, reembolsos y retenciones se registran aunque la licencia haya caducado o se esté renovando, de modo que las ganancias del vendedor están completas cuando vuelve la licencia. Los pagos (solicitudes de pago, extractos, liberación del saldo, el panel del vendedor) siguen necesitando la licencia. El vehículo de un vendedor sigue cobrando el resto en línea. Los pedidos pagados mientras Pro está desactivado no se registran.

Consulta [Pagos y libro de cuentas](/docs/vendor/payouts-ledger) y [Tasas de comisión](/docs/vendor/commission-rates) para conocer las cifras.

---

## 🔗 Mi cuenta de WooCommerce — Pestaña Panel del vendedor {#my-account-vendor-panel-tab}

Un vendedor ve una pestaña **Panel del vendedor** en Mi cuenta; abre la página del panel del vendedor. Los demás ven **Hazte vendedor** (la solicitud), y un solicitante ve **Mi solicitud de vendedor**. La antigua dirección del panel del vendedor en Mi cuenta redirige a la página del panel.

---

## Resumen de la sección
- Gestionas las solicitudes, los vendedores, los cambios de IBAN, la comisión y los bloqueos en una sola pantalla, **MHM Rentiva > Gestión de vendedores**.
- Los vendedores trabajan en el panel del vendedor: resumen, anuncios, reservas, ganancias y pagos, reseñas, puntuación de confianza, mensajes y perfil.
- Los avisos, la suspensión y **Cancelar y bloquear** son tus herramientas frente al incumplimiento de las normas; el vendedor ve los avisos en el panel.
- La comisión se genera por cada pedido pagado y se retiene cuando un pedido deja de estar pagado.
- Los documentos del vehículo de un vendedor nombran al sitio como plataforma intermediaria e imprimen al vendedor como propietario del vehículo.

## Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Los documentos de reserva del vehículo de un vendedor nombran al sitio como plataforma intermediaria e imprimen los datos del vendedor como propietario del vehículo. |
| 03.12.2026 | Pro 6.7.2 | La comisión se registra con la licencia caducada; un pedido contra reembolso devuelto a Procesando se retiene; una reserva pagada se queda con su vendedor; la comisión pendiente se libera 7 días después del pago. |
| 02.12.2026 | Pro 6.7.1 | La aprobación da la dirección de perfil; el rol de vendedor sobrevive al guardar el perfil; columna Estado y hora del acuerdo localizadas. |
| 01.12.2026 | Pro 6.7.0 | Panel del vendedor rediseñado (resumen, anuncios, reservas, ganancias y pagos, puntuación de confianza, mensajes, perfil), avisos del sitio, Cancelar y bloquear y la pestaña Bloqueados, normas de suspensión y reactivación, resto siempre en línea en los vehículos de vendedores, comisión retenida. |
| 07.05.2026 | 4.43.0 | Acción para levantar la suspensión. |
| 06.05.2026 | 4.40.0 | Pantalla Gestión de vendedores de una sola página en React. |
| 01.04.2026 | 4.24.1 | Sistema de anuncios de pago, visualización del tiempo restante, enlace en el menú de Mi cuenta. |
| 29.03.2026 | 4.24.0 | Sistema de ciclo de vida de los vehículos. |
| 26.03.2026 | 4.23.0 | Gestión de ubicaciones y rutas de transferencia del vendedor y precio por ruta. |
| 19.03.2026 | 4.21.2 | Roles, control de propiedad y detalles del alta. |
