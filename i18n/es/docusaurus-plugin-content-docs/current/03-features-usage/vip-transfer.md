---
id: vip-transfer
title: "Módulo de transferencias VIP"
sidebar_label: "Transferencias VIP"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

El módulo de transferencias VIP está diseñado para gestionar los servicios de transporte con conductor (transferencias al aeropuerto, viajes interurbanos, etc.) por separado del alquiler estándar de vehículos. Este módulo se basa en precios por ruta y en el control de capacidad.

---

## Lugares y rutas

Usa **MHM Rentiva > Ubicaciones** para definir los puntos a los que das servicio y los precios entre ellos. La pantalla tiene dos pestañas:

1. **Ubicaciones:** los lugares donde empiezan o terminan las transferencias (aeropuerto, hotel, centro de la ciudad, etc.); consulta [Gestión de ubicaciones](./locations.md).
2. **Rutas:** la conexión entre dos lugares con un precio fijo o un precio por kilómetro, un rango de precios para vendedores y la opción de añadir el trayecto de vuelta en un solo paso; consulta [Rutas de transferencia](./transfer-routes.md).

No se puede eliminar una ubicación que esté en uso ni una ruta que ofrezca un vehículo.

---

## Capacidad y compatibilidad de vehículos

El factor más importante en las reservas de transferencias es el número de pasajeros y de equipaje.
- **Número de pasajeros:** el filtrado se basa en la capacidad de asientos indicada en el registro del vehículo.
- **Capacidad de equipaje:** el número de maletas indicado en el formulario de reserva se compara con el volumen de equipaje del vehículo.

:::warning Importante
Si un vehículo es un «Minibús VIP» con capacidad para 8 personas, no aparecerá en los resultados cuando busque un grupo de 10 personas.
:::

---

## Búsqueda por rutas

- Los vehículos se filtran según las rutas que coinciden con los puntos de recogida y de destino seleccionados.
- Si existe un precio del vendedor, se usa ese; si no, se aplica el precio de la ruta.
- La capacidad de pasajeros y de equipaje se comprueba automáticamente.

---

## Lo que ve el cliente

1. **Búsqueda:** la [barra de búsqueda](./shortcodes/transfer-search.md) tiene **Desde** y **Punto de destino** (con un botón para intercambiarlos), **Fecha**, **Hora** y un botón **Pasajeros y equipaje** que abre los contadores de adultos, niños, maletas grandes y maletas pequeñas.
2. **Resultados:** la [página de resultados](./shortcodes/transfer-results.md) muestra la ruta y la búsqueda, con **Cambiar búsqueda**, un filtro por tipo de vehículo, ordenación por precio o capacidad y vista de lista o de cuadrícula. Cada vehículo tiene su propia tarjeta con el precio total y, si hay varios pasajeros, el precio por persona. Un vehículo de un vendedor lleva una etiqueta **Concesionario** con el nombre del vendedor (un enlace a su perfil) y su valoración.
3. **Servicios adicionales y vuelo:** **Seleccionar** abre el diálogo **Completa tu viaje**. En una recogida en el aeropuerto, primero pide el número de vuelo; debajo se muestran los servicios adicionales para transferencias con sus precios y un total acumulado. **Continuar sin servicios adicionales** omite los opcionales; los servicios adicionales obligatorios se añaden igualmente.
4. **Pago:** el vehículo y sus servicios adicionales van al carrito de WooCommerce. El anticipo se muestra en el carrito y en la página de pago.
5. **Confirmación:** aparece una reserva de tipo «Transferencia» en el panel de administración.

Las tarjetas de [rutas populares](./shortcodes/popular-routes.md) de tu página de inicio llevan a esta búsqueda con la ruta ya elegida.

### Servicios adicionales de transferencia

Un servicio adicional de transferencia es un servicio adicional normal cuyo tipo es **Solo traslado** o **Ambos**.

- **Cantidad máxima:** cuando la **Cantidad máxima** de un servicio adicional es mayor que 1, el diálogo muestra un selector de cantidad y el precio se multiplica por ella. La línea del carrito y del pedido muestra, por ejemplo, «Silla infantil × 2».
- **Silla infantil:** en la pantalla de edición del servicio adicional, marca **Silla infantil: en un traslado con niños, viene marcada de antemano**. Cuando la búsqueda incluye niños, ese servicio adicional ya aparece marcado, con una silla por niño hasta su cantidad máxima, incluso si es obligatorio. El cliente puede desmarcarlo. La **Nota para el cliente** que hay debajo se muestra junto al servicio adicional; si la dejas vacía, se muestra una nota sobre la norma legal (los niños de menos de 150 cm y 36 kg necesitan silla infantil, y los de más de 135 cm pueden usar el cinturón de seguridad en los asientos traseros).

---

## ✈️ Recogida en el aeropuerto {#airport-pickup}

Cuando una transferencia empieza en una ubicación de tipo **Aeropuerto**, la reserva puede incluir un número de vuelo y un margen de espera gratuito, y un retraso de vuelo notificado desplaza la recogida.

### Ajustes

En **MHM Rentiva > Ajustes > Ajustes de transferencias**, la sección **Recogida en el aeropuerto** contiene:

- **Tiempo de espera gratuito (minutos):** cuánto tiempo espera el conductor sin coste después de la hora de aterrizaje. 0 significa que no hay espera gratuita. El máximo que puedes establecer es 240.
- **Tarifa de espera tras el tiempo gratuito:** un importe por cada 15 minutos, en la moneda del sitio. Se muestra solo a título informativo y se paga al conductor; el sitio no lo cobra. Déjalo vacío para ocultar la línea de la tarifa.
- **Pedir el número de vuelo:** muestra un campo opcional para el número de vuelo.

Los cambios solo se aplican a las reservas nuevas. Cada reserva conserva las condiciones de espera que se mostraron al cliente.

### Lo que ve el cliente

En el diálogo **Completa tu viaje**, una recogida en el aeropuerto muestra **Su vuelo** con el campo opcional **Número de vuelo** (código de la aerolínea y número, por ejemplo TK 1984). Debajo, el cliente lee que un vuelo retrasado desplaza la recogida sin coste, cuántos minutos gratuitos se incluyen y la tarifa por la espera adicional. El número de vuelo se guarda en la reserva. Si desactivas **Pedir el número de vuelo**, no se pide ni se guarda ninguno.

El tiempo de espera se reserva en el calendario del vehículo, pero al cliente se le muestra la hora de finalización de la reserva sin él.

### Notificar un retraso

Un administrador notifica un retraso desde el cuadro **Notificar retraso** de la pantalla de la reserva. El cuadro aparece en las recogidas en el aeropuerto pendientes o confirmadas, hasta que hayan pasado la hora de recogida prevista más la espera gratuita. El vendedor del vehículo puede hacer lo mismo con **Notificar retraso** en la página de la reserva del panel del vendedor; un vendedor cuya cuenta no esté activa no puede hacerlo.

1. Introduce la **Nueva hora estimada de aterrizaje** (fecha y hora). La fecha empieza en el día previsto; cámbiala si el aterrizaje es después de medianoche. No puede ser anterior a la prevista.
2. Opcionalmente, añade una nota.
3. El cuadro muestra una vista previa de la nueva hora de recogida y de si se **solapa** con la siguiente reserva del vehículo, incluido el margen.
4. **Guardar retraso.** La reserva se guarda aunque se solape. **Quitar retraso** devuelve la reserva a su estado anterior.

La recogida y la devolución se desplazan juntas dentro de la reserva. No se envía ningún correo electrónico al cliente; **Mi cuenta** muestra la hora de recogida prevista y la nueva. Si editas a mano las fechas de la reserva o le asignas otro vehículo, se elimina el registro del retraso.

### Solapamientos con la siguiente reserva

Cuando un retraso se solapa con la siguiente reserva del mismo vehículo:

- el administrador y el vendedor reciben un correo electrónico («Un retraso de vuelo se solapa con la reserva n.º…»),
- la lista de reservas muestra un cuadro, y la entrada del menú **Reservas** un contador,
- el cuadro **Operaciones de traslado** del escritorio de WordPress muestra los solapamientos y las recogidas en el aeropuerto de las próximas 24 horas.

También se notifica un nuevo solapamiento cuando lo provoca un cambio en el margen.

:::tip Usa un cron del sistema
Las comprobaciones de solapamientos y los recordatorios que se describen a continuación funcionan con WP-Cron, que solo se ejecuta cuando el sitio recibe visitas. En un sitio con poco tráfico, configura un cron real del sistema (por ejemplo, `wp cron event run --due-now` cada minuto).
:::

### Asignar otro vehículo a la siguiente reserva

Un solapamiento se puede resolver pasando la siguiente reserva a otro vehículo. Abre la reserva que se solapa (desde la pantalla de la reserva, la lista o el cuadro del escritorio) y elige **Asignar un vehículo**. Puede hacerlo el administrador, o el vendedor activo propietario del vehículo, en una reserva pendiente o confirmada que no haya empezado.

- El diálogo muestra los vehículos adecuados, marcados como **Misma clase** o **Clase superior**. Los vehículos no adecuados aparecen en **No listados** con el motivo. Un vehículo es adecuado cuando pertenece a la misma flota (el mismo vendedor o la del propio sitio), está en la misma ciudad, tiene la misma transmisión y al menos el mismo número de asientos, es de la misma clase o superior (ningún vehículo con un precio diario más bajo) y está libre en las fechas de la reserva, margen incluido.
- El pago del cliente y las ganancias del vendedor no cambian.
- El cliente recibe un correo electrónico con **Apruebo** y **No apruebo**. Los botones abren una página de aprobación (sin necesidad de iniciar sesión) en la que el cliente da su respuesta; la misma respuesta puede darse en Mi cuenta. El enlace funciona hasta la hora de recogida.
- La reserva sigue como **Confirmado**, con una insignia al lado: **Cambio de vehículo pendiente de aprobación**, **Cliente aprobó**, **Cliente no aprobó** o **Sin respuesta, el nuevo vehículo se mantiene**.
- Si el cliente lo rechaza, el solapamiento sigue abierto: asigna otro vehículo o cancela con un reembolso completo a mano. No se cancela ni se reembolsa nada automáticamente. Si el cliente no responde antes de la hora de recogida, se mantiene el nuevo vehículo.
- Dos horas antes de la recogida, si el cliente lo rechazó o no se pudo enviar el correo electrónico, el equipo recibe un correo electrónico «Llama al cliente».
- Si el cliente no tiene dirección de correo electrónico, confirma que has hablado con él por teléfono y marca esa casilla; la reserva se marca como «Confirmado por teléfono (indicado)».

Los tres correos electrónicos (al cliente, al vendedor y al administrador, y el recordatorio de llamada) se pueden editar en la pantalla de plantillas de correo electrónico.

Si el complemento que responde a un enlace de aprobación no está activo (Pro desactivado o con la licencia caducada), el enlace abre una página sencilla con el texto «Este enlace ya no es válido.».

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGEN PRÓXIMAMENTE: Formulario de búsqueda de transferencias</strong><br/>
  <em>Vista del buscador de transferencias en la parte pública.</em>
</div>

---

### Resumen de la sección
- **Transferencia** es un módulo centrado en rutas y capacidad.
- Los **Precios** pueden ser fijos o basados en la distancia.
- El sistema aplica automáticamente los **límites de capacidad** (pasajeros/equipaje).
- Las **recogidas en el aeropuerto** admiten un número de vuelo, un margen de espera gratuito y la notificación de retrasos de vuelo; un solapamiento se puede resolver asignando otro vehículo a la siguiente reserva.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Rediseño de la búsqueda, los resultados y el diálogo de servicios adicionales; cantidad de servicios adicionales y ajuste de silla infantil; recogida en el aeropuerto con número de vuelo, margen de espera, notificación de retrasos, avisos de solapamiento y cambio de vehículo; Ubicaciones y Rutas en una sola pantalla. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 26.03.2026 | 4.23.0 | Se añaden el buscador por rutas, los precios de vendedores, max_price y la jerarquía Ciudad-Punto. |
| 18.03.2026 | 4.21.2 | Contenido actualizado al modelo híbrido. |
| 26.02.2026 | 4.21.0 | Creación de la versión inicial. |
