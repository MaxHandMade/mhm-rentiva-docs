---
id: bookings
title: "Gestión de reservas"
sidebar_label: "Reservas"
sidebar_position: 6
slug: /features-usage/bookings
---

![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentación](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Las reservas son el núcleo operativo y financiero del sistema MHM Rentiva. Usa **MHM Rentiva > Reservas** para supervisar todo el tráfico de reservas, crear nuevos registros y gestionar los flujos financieros.

Para las páginas de carrito y de pago que ve el cliente (las etiquetas «Pagar ahora» y de anticipo, las cuentas de invitado, por qué no se puede pagar un pedido no pagado), consulta [Pagos](../02-core-configuration/payments.md).

---

## 📊 Lista de reservas y filtros

En la parte superior de la página, cuatro tarjetas muestran el estado actual de tu flota:
- **Total de reservas:** todas las reservas que no están en la papelera, con cuántas se crearon este mes.
- **Pendiente:** reservas que siguen esperando aprobación o pago, con cuántas se crearon esta semana.
- **Completado:** alquileres que han finalizado, con cuántos este mes.
- **Valor de reservas este mes:** el precio reservado (no el dinero cobrado) de las reservas confirmadas, en curso y completadas creadas este mes, y la variación respecto al mes anterior.

Debajo de las tarjetas, una fila de chips de estado filtra la lista: **Todos**, **Pendiente**, **Confirmado**, **En curso**, **Completado** y **Cancelado** se muestran siempre, cada uno con su recuento. Los demás estados (por ejemplo, Reembolsado) solo aparecen cuando al menos una reserva lo tiene.

Junto a los chips, los desplegables **Todos los pagos** y **Todos los métodos de pago**, además de las casillas **ID de reserva** y **Matrícula**, acotan aún más la lista.
- El filtro de pago ofrece los mismos estados que muestra la columna **Pago**: No pagado, Pendiente, Pagado, Pagado parcialmente, Reembolsado parcialmente, Reembolsado, Cancelado, etc. Solo se listan los estados que tiene al menos una reserva.
- **Pagado** no devuelve las reservas con anticipo que aún deben un saldo; esas están en **Pagado parcialmente**.
- El filtro de pago se combina con el chip de estado y también funciona en la vista de la papelera.

**Columnas de la lista:** Cliente, ID de reserva, Vehículo, Fechas, Total, Importe del anticipo, Importe restante, Pago, Estado y Tipo de reserva. Una pequeña **M** junto al tipo indica una reserva introducida a mano. La columna **Pago** también indica el método de pago real del pedido, como tu pasarela de transferencia bancaria (desde la 6.6.0). En la columna Pago, la insignia indica No pagado o Pendiente (amarillo), Pagado (verde), Pagado parcialmente (azul) o Reembolsado / Fallido / Cancelado (rojo). Las columnas **ID de reserva**, **Tipo de reserva** e **Importe del anticipo** están ocultas de forma predeterminada; puedes mostrarlas en **Opciones de pantalla**, en la parte superior de la página. El **Importe restante** de una reserva cancelada o reembolsada se muestra tachado.

En una reserva **Pendiente**, la fila tiene un enlace **Aprobar** que la confirma sin abrir la reserva.

Mientras hay un plazo de conservación configurado, las acciones en lote **Mover a la papelera**, **Borrar permanentemente** y **Vaciar la papelera** omiten las reservas que se conservan, y la lista indica cuántas se han conservado y la fecha más próxima en que podrán eliminarse (consulta [Documentos de alquiler](../03-features-usage/rental-documents.md)).

(Pro) Cuando tu licencia incluye la exportación, los administradores también ven un botón **Exportar** en la barra de herramientas de la lista. Abre la pantalla de exportación. Los editores, y los sitios sin la función de exportación, no lo ven.

### Vista de calendario

El conmutador **Lista** / **Calendario** situado sobre la tabla muestra las mismas reservas como un calendario de la flota: una fila por vehículo y una columna por día del mes seleccionado. Usa las flechas de mes para moverte entre meses; los chips de estado y los filtros también se aplican al calendario. Los vehículos se ordenan por su próxima recogida (reservas pendientes o confirmadas, traslados incluidos), la más cercana primero, en todas las páginas; a continuación van los vehículos sin nada próximo, por nombre.

**Colores de las celdas (leyenda):**
- <span style={{color: '#f0c33c'}}>●</span> **Pendiente**
- <span style={{color: '#2f80c4'}}>●</span> **Confirmado**
- <span style={{color: '#37a24a'}}>●</span> **En curso**
- <span style={{color: '#b8bbc0'}}>●</span> **Completado** (gris claro)
- Rayas diagonales rojas: **Día bloqueado** (un día cerrado en la pantalla de edición del vehículo)
- Blanco: **Disponible**

Las reservas canceladas y reembolsadas no ocupan un vehículo, por lo que no se colorean. Si eliges el chip **Cancelado** en el calendario, la página te indica que cambies a la vista de lista.

Haz clic en una celda coloreada para abrir un resumen con el cliente, el vehículo, la matrícula, las horas de recogida y devolución, el precio total y un botón **Editar reserva**. Cuando varias reservas coinciden en el mismo día, se listan todas.

![Reservas > Vista de calendario, calendario mensual de ocupación](/img/docs/screens/bookings-calendar.webp)

![Resumen de la reserva abierto desde un día reservado: cliente, vehículo, recogida y devolución con horas, total y fecha de creación](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Nueva reserva

Usa **Añadir nueva reserva** para introducir solicitudes recibidas por teléfono o en persona. El encabezado de la página indica «← Reservas · Nuevo registro · añadido por un administrador». El formulario tiene estas secciones:

1.  **Vehículo y cliente:** selecciona el vehículo y, a continuación, un cliente existente, o elige **+ Crear nuevo cliente** y rellena el nombre, los apellidos, el correo electrónico y el teléfono.
2.  **Fechas y duración:** fecha y hora de recogida y de devolución. La devolución debe ser posterior a la recogida.
3.  **Servicios adicionales:** marca los servicios adicionales que ha pedido el cliente y establece las cantidades. Un servicio con precio por día se muestra multiplicado por el número de días de alquiler.
4.  **Pago y notas:** elige el **Tipo de pago** (**Pago completo** o **Anticipo**; Anticipo está preseleccionado), el **Método de pago** (**Fuera de línea** está preseleccionado, o **En línea**), el **Estado** (**Pendiente** o **Confirmado**; Confirmado está preseleccionado) y las notas que quieras. Con **En línea**, una nota indica que el enlace de pago se envía por separado.

Haz clic en **Calcular precio**. El panel de precios muestra el total del vehículo, los servicios adicionales y el total general; con anticipo, también muestra las líneas **Anticipo** y **Restante**. Después, haz clic en **Crear reserva**. No hay campo para el número de personas.

**País y provincia de un cliente nuevo.** La tarjeta de nuevo cliente tiene los campos opcionales **País** y provincia. La lista de países procede de WooCommerce (los países a los que vende tu tienda, con el país de la propia tienda preseleccionado). Para un país con lista de provincias, eliges de ella; para un país sin lista, escribes la región; para un país que no usa provincias, o cuyo proceso de pago oculta el campo de provincia (por ejemplo, Chipre, Bosnia y Herzegovina, Botsuana), el campo no se muestra. Los valores se guardan en el país y la provincia de facturación de WooCommerce del cliente.

**Cuenta del cliente.** Cuando se crea un cliente nuevo aquí, el cliente recibe un correo electrónico para establecer su propia contraseña, y el mensaje de éxito lo indica.

### Reservas que se pagan fuera del sitio

Una reserva que introduces a mano con el método de pago **Fuera de línea** (efectivo o tarjeta en la recogida, una transferencia que compruebas tú mismo) no tiene plazo de pago. No se cancela automáticamente cuando vence el plazo de pago o pasa el día de recogida, y al cliente no se le envía un correo electrónico de «plazo de pago vencido». Una reserva introducida a mano con el método **En línea**, y cualquier reserva realizada en la web, mantiene su plazo de pago (**Plazo de pago (minutos)** en **Ajustes › Reserva**, usado junto con **Activar cancelación automática**).

:::info Cambiado en la 6.4.0
Las reservas fuera de línea introducidas a mano solían cancelarse con la limpieza automática. Al actualizar, las antiguas que se habían cancelado de esa forma vuelven a reservar su vehículo. Si otro cliente ha ocupado esas fechas mientras tanto, la reserva se deja como está y aparece en **Registros** un aviso vinculado a esa reserva.
:::

### Límites de días de alquiler y panel de precio {#rental-day-limits}

Desde la versión 6.7.0, la duración mínima y máxima del alquiler (**Ajustes › Gestión de vehículos** y, con MHM Rentiva Pro, los **Días mínimos** de un periodo del [calendario de precios](./pricing-calendar.md)) también se aplican a las reservas que introduce el personal:

- **Calcular precio** muestra un aviso cuando las fechas están fuera de los límites, y **Crear reserva** se rechaza.
- Si lo has acordado con el cliente, marca **Guardar fuera de las reglas de alquiler** debajo de las fechas y guarda de nuevo. El historial de la reserva anota quién la guardó y qué regla no se cumplía.
- En una reserva existente, la misma comprobación se hace al cambiar el vehículo, las fechas o las horas. Una actualización que solo cambia una nota o el estado no se ve afectada.

El panel de precio muestra la línea **Diferencia por día** cuando una temporada, un periodo especial o el multiplicador de un día de la semana cambia el precio diario. Sustituye a la antigua línea de fin de semana.

---

## 📝 Editar reserva (estructura de la pantalla)

Abre una reserva desde la lista para editarla. El encabezado indica «← Reservas · Datos del cliente, del vehículo y del pago». La disposición predeterminada es:

**Columna derecha**
- **Estado de la reserva:** un breve resumen (vehículo, días, total), el botón **Cancelar reserva** con la nota «Al cancelar se inicia el reembolso del importe pagado y se envía una notificación al cliente.», y los habituales botones **Actualizar** y **Mover a la papelera**. Si el pedido también contiene otras reservas o productos, solo se reembolsa la parte de esta reserva (consulta [más abajo](#shared-orders)).
- **Cuenta del cliente:** el nombre del cliente, el correo electrónico, un enlace **Ver perfil del cliente** y una línea **País / provincia** (el país y la provincia de facturación de WooCommerce del cliente). Si no hay ninguna cuenta vinculada y la reserva tiene un correo electrónico, **Crear cuenta de cliente** crea una y el cliente recibe un correo electrónico para establecer su contraseña. La caja también muestra la línea **Contrato de alquiler**: **Aceptado** con la fecha y la versión del texto, o «Sin aceptación (reserva del administrador)» para una reserva que introdujiste a mano.
- **Recibo de pago:** solo se muestra cuando el cliente ha subido un comprobante de transferencia bancaria. Consulta [Comprobante del cliente](#customer-receipt).
- **Reembolso:** el estado del reembolso y las acciones de reembolso. Consulta [Cancelación y reembolso](#cancellation-and-refund).
- **Enviar correo electrónico al cliente:** consulta [Enviar correo electrónico al cliente](#send-email-to-customer).

**Columna izquierda**
- **Editar detalles de la reserva:** referencia y tipo de la reserva, vehículo, fecha y hora de recogida y devolución, estado, servicios adicionales con cantidades y notas especiales. No hay campo para el número de personas (se conserva un valor ya guardado).
- **Gestión de pagos:** importes, estado del pago, plazos, historial de pagos, historial de la reserva y entrada de notas (ver más abajo).
- **Documentos** y **Entrega y devolución** (desde la 6.6.0): el contrato de alquiler de la reserva, los registros del aviso de pago anticipado, las actas de entrega y devolución y el bloqueo de conservación. Consulta [Documentos de alquiler](../03-features-usage/rental-documents.md). No están disponibles en una reserva que aún no se ha guardado.

Las cajas se pueden arrastrar y la disposición se recuerda por usuario; el orden anterior se aplica hasta que las reorganices.

**Insignias de estado del pago** en la caja Gestión de pagos: Pagado es verde; Pagado parcialmente, Pendiente y Pendiente de verificación son amarillos; No pagado, Fallido y Cancelado son rojos; Reembolsado y Reembolsado parcialmente son azules.

### El vehículo está en la papelera

Si el vehículo de la reserva se ha movido a la papelera o ya no está publicado, la lista de vehículos lo sigue mostrando como seleccionado con «— En la papelera» junto a su nombre, y una nota debajo indica que los clientes ya no pueden abrir su página y que puedes restaurarlo desde la lista de vehículos o elegir otro vehículo. Al elegir otro vehículo, la nota se oculta.

### Cambiar el vehículo

Puedes pasar una reserva a otro vehículo con **Actualizar**. Lo que ocurre depende del dinero:

- **Aún no se ha pagado nada:** la reserva se trata como hecha con el nuevo vehículo y adopta las condiciones de pago restante de ese vehículo. En un vehículo cuyo importe restante se paga en línea, pasa a ser una reserva de pago completo abonada mediante enlace de pago.
- **Un pago cobrado o en curso** (por ejemplo, una transferencia bancaria en espera, un proceso de pago aún no terminado o un pago con tarjeta que se puede reintentar): la reserva mantiene las condiciones con las que se pagó y el importe restante no se pierde. Puedes pasarla a otro vehículo del mismo tipo: tus propios vehículos entre sí, o los vehículos de vendedores entre sí. Con MHM Rentiva Pro 6.7.2, la reserva de un vendedor solo se mueve a vehículos del mismo vendedor; el traslado al vehículo de otro vendedor se rechaza con «Una reserva pagada no se puede mover al vehículo de otro vendedor. Cancélala y crea una reserva nueva.» (o, si hay un pago en curso, con un aviso para esperar el pago o cancelar su pedido).
- **Entre tus propios vehículos y los de vendedores**, una reserva con dinero cobrado o en camino no se cambia. El vehículo se queda como estaba, el resto del formulario se guarda y un aviso indica que esperes al pago o canceles su pedido o, en el caso de una reserva pagada, que la canceles y crees una nueva.

### Fechas y días cerrados

La fecha y la hora de devolución deben ser posteriores a la recogida. Si no lo son, el navegador impide guardar y, si un rango incorrecto llega aun así al servidor, no se guarda y las fechas no cambian. Si el vehículo tiene días cerrados en el periodo, la reserva se guarda y un aviso los indica.

### Comprobante del cliente {#customer-receipt}

Cuando el cliente ha subido un comprobante de transferencia bancaria, la caja **Recibo de pago** muestra el archivo (**Ver / Descargar**), su estado (Enviado, Aprobado o Rechazado), una **Nota del administrador** y los botones **Aprobar recibo** y **Rechazar recibo**.

---

## 🔄 Cuándo se recalcula el precio

**Actualizar** recalcula el precio solo cuando ha cambiado algo que le afecta: el vehículo, la fecha u hora de recogida o devolución, o los servicios adicionales y sus cantidades. Si solo cambias el estado o una nota de una reserva pagada, su total y sus líneas de servicios adicionales se quedan como están.

Cuando el precio sí cambia:
- **Se conserva el importe ya cobrado.** Si amplías una reserva pagada o la encareces, pasa a ser una reserva con anticipo: lo pagado es el anticipo, la diferencia es el **Importe restante** y lo cobras con **Procesar importe restante** o enviando un enlace de pago.
- **No se guarda un nuevo total inferior a lo cobrado.** El vehículo, las fechas y los servicios adicionales se quedan como estaban guardados (las notas y los demás campos sí se guardan) y un mensaje te indica que canceles la reserva, reembolses el pago y crees una nueva reserva.
- **El total no se puede cambiar** mientras exista un enlace de pago restante para la reserva, cuando una reserva reembolsada pasaría a tener un total mayor, cuando la reserva se pagó en más de una moneda o en una moneda distinta de la de la tienda, o cuando se pagó en un pedido que también contiene otras reservas o productos. El mensaje indica qué caso se aplica; para cambiar el precio en estos casos, cancela la reserva y crea una nueva.

En una reserva con anticipo que no se ha pagado en absoluto (sin pago cobrado ni pedido de WooCommerce), un anticipo porcentual sigue al nuevo total con el porcentaje con el que se hizo la reserva: un anticipo del 10 % sigue siendo el 10 % del nuevo total, y el importe restante se registra en consecuencia. El porcentaje de anticipo actual de los ajustes no se aplica a una reserva existente.

**Tiendas que introducen los precios sin impuestos.** Cuando una reserva de este tipo se recalcula después de pagarse su anticipo, el importe restante tiene en cuenta el impuesto del anticipo, y la pantalla de edición acepta cualquier nuevo total válido. Cuando MHM Rentiva calcula cuánto dinero ha conservado después de un reembolso, cuenta el reembolso sin su impuesto. Un anticipo de importe fijo, una reserva vinculada a un pedido o una reserva con un pago mantiene su anticipo tal cual; solo el importe restante sigue al nuevo total.

---

## 💰 Anticipo y pago restante

La caja **Gestión de pagos** muestra el **Tipo de pago** (Anticipo o Pago completo), el **Método de pago** (En línea o Fuera de línea), el **Importe total**, el **Importe del anticipo**, el **Importe restante**, los **Días de alquiler** y el **Tipo de anticipo**, seguidos del estado del pago, la **Política de cancelación** (el plazo y si la reserva todavía se puede cancelar) y el **Plazo de pago**.

Una reserva con anticipo cuyo anticipo está pagado pero que todavía debe un saldo muestra **Pagado parcialmente** en la caja y en la lista. Una reserva realizada antes de que existiera el sistema de anticipos muestra una nota que indica que la información del anticipo no está disponible.

**Botones:**
- **Marcar como pagado:** para una reserva Pendiente o Confirmada que aún no se ha pagado (por ejemplo, una transferencia bancaria que has comprobado). Marca el pago como recibido y confirma la reserva.
- **Procesar importe restante:** para una reserva con anticipo cuyo anticipo está pagado y queda un saldo. Registra el saldo como cobrado; la reserva pasa a Confirmado, o a Completado si el alquiler ya ha terminado.
- **Enviar enlace de pago:** envía al cliente por correo electrónico un enlace de pago para el importe restante. No se ofrece cuando el anticipo se pagó fuera de WooCommerce; en ese caso usa **Procesar importe restante**.
- **Cancelar sin reembolso:** solo en una reserva cuyo importe restante se paga en línea (consulta [Pago restante](../02-core-configuration/payments.md#remaining-payment)), una vez que ha vencido el plazo del cliente para pagar. Debes introducir un motivo para el historial de la reserva. Lo que pagó el cliente se conserva y el cliente recibe el correo electrónico de cancelación. Una solicitud sin motivo también se rechaza en el servidor («Primero indica el motivo para el historial de la reserva.»).

En una reserva cuyo importe restante se paga en línea, **Marcar como pagado** y **Procesar importe restante** no se muestran, y el cliente no puede subir un comprobante: todos los pagos pasan por un pedido de WooCommerce. Si todavía se debe dinero después de entregar el vehículo, la caja muestra una línea **Deuda pendiente**; envía al cliente un enlace de pago.

**Reservas canceladas y cerradas** (desde la 6.6.1)

- **Procesar importe restante** y **Marcar como pagado** no aparecen en una reserva cancelada, reembolsada, de cliente no presentado o en la papelera, y una petición enviada igualmente se rechaza. Reabre primero la reserva.
- Cuando **Procesar importe restante** registra el importe restante, una reserva ya entregada (en curso) o completada mantiene su estado; una reserva pendiente o confirmada pasa a confirmada, o a completada si el alquiler ya ha terminado. Una reserva pendiente solo se confirma mientras el vehículo siga libre en esas fechas.
- **Marcar como pagado** también aparece mientras una reserva espera el pago y mientras un comprobante de pago espera verificación. Deja de aparecer cuando la reserva se entrega o se cierra.

### Solicitudes de alquiler: pago en la recogida {#rental-requests}

Con [Pago en la recogida](../02-core-configuration/payments.md#pay-at-pickup), una reserva del sitio llega como solicitud y no se paga nada en línea.

| En la lista | Significado |
| :--- | :--- |
| **Pendiente**, con «hasta: …» debajo | La solicitud espera tu respuesta. La fila tiene **Aprobar** y **Rechazar**. |
| **A pagar en la recogida** | Aún no se ha pagado nada. El importe completo está en **Importe restante**. |
| **Pago sin marcar** | La hora de recogida ha pasado y nadie ha marcado el pago. |
| **Pagado** | Has marcado el pago como recibido. |

El cuadro **Gestión de pagos** muestra solo el siguiente paso: **Aprobar solicitud** y **Rechazar solicitud**, después **Marcar como pagado** y después **Retirar la marca de pago**.

- **Las reservas que introduces a mano** para tus propios vehículos siguen las mismas reglas mientras este tipo de pago está elegido: el importe completo se paga en la recogida y no se ofrece anticipo ni enlace de pago. No tienen plazo; una reserva pendiente retiene el vehículo hasta que la cambies.
- **Solicitud pagada que no se pudo aprobar.** Si marcas el pedido como pagado en WooCommerce cuando las fechas ya están ocupadas, la reserva sigue pendiente y el cuadro explica el motivo. Cambia las fechas o el vehículo por el mismo precio y apruébala, o recházala y devuelve el dinero manualmente.
- **Un vehículo de varios:** rechazar o cancelar una reserva de una solicitud no afecta a las demás.

### El cliente paga el importe restante

En una reserva con anticipo, el cliente puede hacer clic en **Pagar el importe restante** en **Mi cuenta**, en el detalle de la reserva. Se crea un pequeño pedido de WooCommerce por el importe pendiente y el cliente lo paga con cualquier método de pago activo en tu sitio. Si el anticipo se pagó fuera de la web, la página indica que te pondrás en contacto con el cliente para cobrar el saldo. Si el importe restante se paga en la recogida y aún no se ha cobrado el anticipo (no hay pago registrado ni pedido de WooCommerce pagado), el botón no se muestra y el cliente lee «Aún no hemos recibido tu anticipo. Nos pondremos en contacto contigo para el pago.»; puedes seguir enviando un enlace de pago desde la caja del anticipo.

- Solo el enlace de pago actual de la reserva admite un pago. Un enlace más antiguo indica que el importe ya no está vigente y que el cliente debe pedir uno nuevo. Una tarjeta rechazada se puede reintentar con el mismo enlace.
- Si el pedido del pago restante falla o se cancela, la reserva no se cancela. Si más tarde se cancela un pedido restante pagado, el dinero permanece en ese pedido; reembolsarlo o restaurarlo depende de ti.
- Un pago a través del enlace actual solo salda el saldo cuando cubre el importe total adeudado. Un pedido que se pagó antes y luego vuelve a pagado (por ejemplo, desde En espera o Cancelado) nunca borra una deuda añadida después; un aviso indica que su pago se cobró antes del cambio de estado. Un enlace creado con la 6.3 o anterior sigue la misma regla; en una tienda con impuestos, un enlace antiguo de este tipo puede mostrar este aviso.
- Si llega un pago por un importe que ya no está vigente, el importe restante no se pone a cero. Un aviso permanece en la pantalla de edición de la reserva con el número de pedido, el importe cobrado y el importe restante, hasta que hagas clic en **Lo he comprobado**; corrige el saldo a mano.

:::info Cambiado en la 6.4.0
Un enlace de pago restante creado antes de la actualización puede rechazarse en el proceso de pago por diferencias de impuestos o de moneda. En ese caso, el cliente pide un enlace nuevo.
:::

**Dinero de un enlace de pago sustituido** (desde la 6.6.1)

- Cuando se recalcula el precio de una reserva cuyo importe restante se paga en la entrega, se crea un nuevo enlace de pago y el anterior no se cancela. Un pago por el enlace antiguo se sigue rechazando, pero si un pago ya había empezado y se completa después, ese dinero cuenta en el importe pagado y reembolsable de la reserva.
- El personal ve un aviso que nombra el pedido («ha llegado un pago por el pedido n.º N, que ya no tiene enlace de pago; compruébalo»). Un pedido pagado así sustituye a un pago registrado a mano, así que revísalo cuando veas el aviso.
- Mientras ese pedido siga pagado, el dinero que registraste a mano en la reserva ya no se cuenta, y un reembolso hecho en el pedido sustituye a un reembolso registrado a mano. El aviso lo indica.
- Reembolsar los dos pedidos en WooCommerce registra el total en el registro de reembolso de la reserva.
- Un enlace antiguo sin pagar y abandonado ya no impide cambiar el vehículo o el vendedor. Un pedido antiguo que espera una transferencia bancaria sí lo impide: cancela ese pedido si la transferencia no va a llegar.
- En **Mi cuenta**, la cronología de la reserva muestra los pedidos del pago restante como **Importe restante pagado**, también cuando el primero fue el pedido pagado.

---

## 🧾 Historial de la reserva

La caja **Gestión de pagos** termina con el **Historial de la reserva**.

- **Añadir nota:** escribe una nota, elige el **Tipo** (**Nota** o **Contacto con el cliente**) y haz clic en **Añadir nota**. Una nota vacía se rechaza sin bloquear **Actualizar**, y el resultado se muestra dentro de la caja. MHM Rentiva escribe por sí mismo las filas de estado, pago y sistema.
- **Historial:** de más reciente a más antiguo, cada fila con su tipo (Nota, Cambio de estado, Actualización de pago, Contacto con el cliente, Sistema), fecha y nombre en «Por». Las filas escritas por las tareas automáticas muestran **Sistema**. Solo las cinco últimas están abiertas; el resto queda tras «+ N entradas más».
- Cada cambio de pago es una fila, por ejemplo «Pago: Pendiente → Pagado parcialmente». La aprobación del anticipo, el pago restante, un pedido de WooCommerce, un reembolso, una cancelación automática, un recálculo del precio al pulsar **Actualizar** y un cambio de tipo de pago escriben una fila de este tipo.
- Otras filas: el cierre de la transferencia manual de un reembolso, el motivo cuando no corresponde ningún reembolso, un correo electrónico enviado al cliente y la creación o el envío por correo electrónico del enlace de pago restante.
- Las notas se incluyen en la exportación de datos personales del cliente. La cronología de Mi cuenta del cliente no muestra las filas de pago.

---

## ❌ Cancelación y reembolso {#cancellation-and-refund}

**Cancelar reserva** en la caja **Estado de la reserva** cancela una reserva Pendiente o Confirmada. Inicia el reembolso de lo pagado (salvo en un [pedido compartido](#shared-orders)) y envía una notificación al cliente y al administrador. Un alquiler que ya ha comenzado no se puede cancelar aquí.

Elegir **Cancelado** en la lista **Estado** y pulsar **Actualizar** hace exactamente lo mismo. Los demás cambios realizados en el formulario al mismo tiempo no se guardan, y la pantalla lo indica («edita primero la reserva y después cancélala»). Un usuario sin permisos sobre el dinero no ve **Cancelado** en la lista de estados.

**Plazo de cancelación.** El plazo se cuenta hacia atrás desde la recogida (**Ajustes › Reserva › Plazo de cancelación (horas)**). Un cliente no puede cancelar una vez vencido. La cancelación del administrador ignora el plazo y reembolsa todo el saldo reembolsable, salvo en un [pedido compartido](#shared-orders). En la caja Gestión de pagos, las frases «Esta reserva se puede cancelar.» y «El plazo de cancelación ha vencido.» solo aparecen en las reservas abiertas; las canceladas, completadas y reembolsadas solo conservan las líneas del plazo.

**Caja de reembolso.** Su primera línea es **Estado del reembolso:** (por ejemplo, Reembolso en curso, Pendiente de transferencia manual, Transferencia manual confirmada, Reembolsado a través de la pasarela de pago, No correspondía ningún reembolso).
- **Tramitar reembolso** aparece en una reserva cancelada con saldo reembolsable; completa el reembolso o lo reintenta. Si parte del dinero ya se ha devuelto, ofrece el resto.
- Una reserva de WooCommerce pagada que no está cancelada muestra «Se puede reembolsar desde la pantalla del pedido de WooCommerce.»
- Para el dinero fuera de línea, la caja muestra **Canal**, **Pagado**, **Ya reembolsado** e **Importe restante reembolsable**.

**Transferencia manual (efectivo, transferencia bancaria).** Cuando el reembolso se devuelve a mano, el estado indica **Pendiente de transferencia manual**. Una vez que hayas entregado el dinero, escribe, si quieres, una **Referencia del pago (opcional)** y haz clic en **Confirmar transferencia manual**. El historial de la reserva lo registra y, cuando se introduce una referencia, el cliente recibe un correo electrónico que indica que el reembolso se ha transferido con esa referencia. En un reembolso devuelto a mano, el cliente recibe el correo electrónico de MHM Rentiva «el reembolso se te transferirá manualmente» y no el correo electrónico «pedido reembolsado» de WooCommerce; cuando el correo electrónico de MHM Rentiva está desactivado o no hay dirección, se mantiene el de WooCommerce. Un reembolso devuelto a través de la pasarela de pago mantiene el correo electrónico de WooCommerce.

**Requiere revisión.** Cuando una cancelación automática encuentra un pedido pagado y no se ha movido dinero, el estado indica **Requiere revisión**. **Cancelar e iniciar el reembolso** cancela e inicia el reembolso. **No corresponde ningún reembolso** cierra la revisión; debes escribir el motivo en **¿Por qué no corresponde ningún reembolso?**, y se registra en el historial. Si la reserva ya está cancelada, reembolsa primero el pedido pagado desde la pantalla del pedido de WooCommerce. En un [pedido compartido](#shared-orders), reembolsa solo la línea de esta reserva.

Desde la 6.6.0, una reserva también pasa a **Requiere revisión** cuando cancelas su pedido pagado en WooCommerce (consulta [Pedidos pagados cancelados y revisión de reembolso](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Mientras hay reservas en espera, la lista de reservas muestra un aviso permanente con el número de reservas pendientes, por ejemplo «1 reserva espera una revisión de reembolso: tiene dinero pagado que necesita tu decisión», y un enlace a la lista filtrada.

### Un pedido con varias reservas o productos {#shared-orders}

Un cliente puede pagar dos alquileres, o un alquiler y un producto de la tienda, en un solo pedido. Desde la 6.10.0, **cancelar una de esas reservas reembolsa solo su parte**, a través del método de pago del pedido, y no toca las demás reservas. La caja **Reembolsar** muestra el importe antes de que canceles. Un método de pago que no puede devolver el dinero por sí solo, como una transferencia bancaria, deja la parte como **Pendiente de transferencia manual**.

**Cuando decide una persona.** Si la parte no se puede calcular con seguridad, no se reembolsa nada por sí solo. Con Pro, esto también ocurre cuando el pedido contiene la reserva de otro vendedor. La reserva cancelada te espera entonces en **Requiere revisión**:

1. Abre la reserva. La caja **Reembolso** nombra cada pedido y el importe que corresponde a esta reserva, por ejemplo «Pedido n.º 123, solo la línea de esta reserva: …».
2. Sigue el enlace a la pantalla del pedido de WooCommerce y reembolsa **la línea de esta reserva** con ese importe. No reembolses el pedido entero.
3. Vuelve a la reserva. Lo que indica la caja depende de quién envió el dinero:
   - Lo devolvió el método de pago: **Requiere revisión: el pago de esta reserva se ha reembolsado**. No queda nada por pagar.
   - WooCommerce solo registró el reembolso (botón de reembolso manual, transferencia bancaria): **Requiere revisión: el reembolso está registrado; comprueba que el dinero se haya enviado**. Comprueba que el importe haya llegado al cliente; si no ha llegado, transfiérelo manualmente. No registres el reembolso otra vez.
4. Escribe una nota breve y pulsa **Cerrar la revisión**. El historial de la reserva lo registra.

**Reembolsa siempre una línea.** Un importe introducido sin elegir una línea no se anota en ninguna reserva, y las reservas de ese pedido pasan a revisión de reembolso. El pedido recibe una nota. Si el dinero era para una sola reserva, borra ese reembolso y vuelve a introducirlo en la línea de esa reserva con el botón de reembolso manual: no envía dinero por segunda vez.

Mi cuenta, los correos y las pantallas de reserva muestran lo pagado y reembolsado de esa reserva, no del pedido entero.

**El reembolso se envió, pero el pedido no tiene constancia de él.** Lo ves cuando el método de pago envió el dinero y WooCommerce no pudo guardar el reembolso. No lo reembolses de nuevo: compruébalo en el método de pago y luego regístralo manualmente en el pedido. Hasta entonces, MHM Rentiva no inicia ningún otro reembolso en ese pedido.

**Reembolso desde la pantalla del pedido de WooCommerce.** Si allí se reembolsa un pedido por completo:
- Una reserva que no ha comenzado (Pendiente, Pendiente de pago, Confirmado) se cancela y sus fechas quedan libres; el estado del pago pasa a Reembolsado.
- Un alquiler completado se queda como **Reembolsado**.
- Un alquiler en curso mantiene sus fechas, porque el vehículo está con el cliente; lo cierras tú mismo.
- El cliente recibe un único correo electrónico de reembolso, y ningún correo electrónico aparte de «reserva cancelada».

**Un reembolso que solo se completa en parte** (desde la 6.6.1). Cuando un reembolso repartido entre varios pedidos solo se completa en parte, la pantalla muestra un aviso amarillo con el importe devuelto, en lugar de un fallo en rojo, y la página no se recarga sola. Consulta el cuadro de reembolso para ver lo que aún falta.

**Un pedido que aún no está pagado.** Desde la 6.9.0, cancelar una reserva de un pedido así quita solo su línea; el cliente paga el resto. El pedido recibe una nota. Si el cliente ya había empezado a pagar en ese momento, el pago puede llegar todavía por el importe anterior: compara el total del pedido con tu proveedor de pago. WooCommerce no reembolsa más que el total del pedido; devuelve la diferencia desde el panel de tu proveedor de pago.

---

## ✉️ Enviar correo electrónico al cliente {#send-email-to-customer}

La caja **Enviar correo electrónico al cliente** muestra el nombre y el correo electrónico del cliente y, a continuación:
1.  **Tipo de correo electrónico:** **Confirmación de reserva**, **Recordatorio de reserva**, **Cancelación de reserva** o **Mensaje personalizado**.
2.  **Asunto** y **Mensaje:** al elegir un tipo, ambos se rellenan a partir de la plantilla correspondiente de **Ajustes → Plantillas de correo electrónico**; puedes editarlos antes de enviar (si vuelves a cambiar el tipo, se te pregunta antes de sustituir tus cambios). **Mensaje personalizado** empieza vacío y necesita tanto un asunto como un mensaje.
3.  **Enviar correo electrónico.**

El tipo **Cancelación de reserva** rellena el asunto y el mensaje y los envía. Si el cliente ha desactivado las notificaciones automáticas, la caja lo indica; un correo electrónico que envíes aquí se envía igualmente. Un correo electrónico enviado se registra en el historial de la reserva.

---

## 🆔 ID mostrado

Las listas y los widgets de reservas muestran el número de pedido de WooCommerce cuando la integración con WooCommerce está activa; si no, muestran el número propio de la reserva. Así, el número que ve el cliente coincide con el del panel de administración.

---

### Resumen de la sección
- Filtra la **lista** por estado, pago, método, ID de reserva o matrícula, o cambia al **Calendario**.
- **Nueva reserva** registra las solicitudes por teléfono y presenciales; las reservas fuera de línea que introduces nunca se cancelan automáticamente.
- **Actualizar** recalcula el precio solo cuando cambia un dato que afecta al precio y nunca reduce el importe cobrado.
- Controla los anticipos y saldos en **Gestión de pagos**; usa **Procesar importe restante** o **Enviar enlace de pago**.
- **Cancelar reserva** y **Cancelado + Actualizar** hacen lo mismo e inician el reembolso, salvo en un pedido compartido con otras reservas o productos.
- El **Historial de la reserva** registra cada cambio de pago, de estado y de correo electrónico.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Una reserva cancelada reembolsa su parte de un pedido compartido; un reembolso que se envió pero no consta en el pedido se indica y no se envía otra vez. |
| 29.12.2026 | 6.9.0 | Solicitudes de alquiler: aprobar o rechazar, marcar el pago y retirar la marca. |
| 27.12.2026 | 6.8.0 | Cancelar una reserva de un pedido compartido ya no reembolsa el pedido: reembolsa su línea y cierra la revisión. |
| 23.12.2026 | 6.7.0 | Límites de días de alquiler en las reservas que introduce o cambia el personal, **Guardar fuera de las reglas de alquiler** y la línea Diferencia por día. |
| 15.12.2026 | 6.6.2 | El aviso de un pago por un enlace de pago restante sustituido indica también que el pedido pagado sustituye al dinero y a los reembolsos registrados a mano. |
| 15.12.2026 | 6.6.1 | Botones de pago ocultos en reservas canceladas, reembolsadas, de cliente no presentado y en la papelera; registrar el importe restante mantiene el estado de una reserva entregada o completada; **Marcar como pagado** también en reservas que esperan el pago; reembolso parcial mostrado como aviso; el dinero de un enlace de pago restante sustituido se cuenta y se reembolsa; **Importe restante pagado** en la cronología de Mi cuenta. |
| 14.12.2026 | 6.6.0 | Aviso de revisión de reembolso y lista filtrada, método de pago real en la lista, cuadros Documentos y Entrega y devolución, reservas conservadas omitidas por las acciones en lote de papelera y borrado. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Cancelar sin reembolso también exige motivo en el servidor; sin Pagar el importe restante antes del anticipo; una reserva pagada se queda con su vendedor (Pro). |
| 02.12.2026 | 6.5.1 | El calendario ordena por la próxima recogida; las columnas ID, Tipo y Anticipo están ocultas de forma predeterminada; importe restante tachado. |
| 01.12.2026 | 6.5.0 | Pago restante en línea en la pantalla de edición (Cancelar sin reembolso, botones ocultos), cambio de vehículo con un pago en curso, recálculo de precios sin impuestos, regla del pedido de pago restante y botón Exportar (Pro). |
| 18.11.2026 | 6.4.0 | Tarjetas, filtros y calendario de la flota en la lista de reservas; estructura de las pantallas de nueva reserva y de edición; caja Gestión de pagos con historial; reglas de recálculo de precios; cancelación y reembolso desde la pantalla de edición; confirmación de transferencia manual; las reservas manuales fuera de línea ya no se cancelan automáticamente. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 27.03.2026 | 4.23.0 | Documentados la información horaria de la ventana emergente del calendario, el ID mostrado y los hooks de estado. |
| 19.03.2026 | 4.21.2 | Lista de reservas, calendario, entrada manual y gestión de pagos reescritos según la interfaz real. |
| 18.03.2026 | 4.21.0 | Versión inicial creada. |
