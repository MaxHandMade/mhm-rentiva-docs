---
title: "Formulario de reserva"
description: "Guía de uso y referencia técnica del módulo Formulario de reserva."
sidebar_position: 8
---
![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentación](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página describe el módulo Formulario de reserva como referencia estándar y abarca tanto los aspectos técnicos como los operativos.
:::

# 🚗 Formulario de reserva

## Contenido
- Uso
- Características
- Notas para desarrolladores

El módulo Formulario de reserva está diseñado para gestionar y presentar los procesos de **reserva** a los visitantes en la plataforma MHM Rentiva.

## Uso

![Vista en el front-end de este shortcode](/img/docs/screens/sc-booking-form.webp)

Para añadir este módulo a cualquier página o entrada, utiliza el siguiente shortcode:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

También puedes insertarlo de forma visual desde el editor de bloques de Gutenberg seleccionando **"MHM Rentiva → Formulario de reserva"**.

### Parámetros

Los siguientes parámetros están disponibles dentro del shortcode:

| Parámetro | Valor predeterminado | Descripción |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controla el comportamiento del filtro de **características** del módulo. |
| `start_date` | `(empty)` | Controla el comportamiento de visualización **general** del módulo. |
| `end_date` | `(empty)` | Controla el comportamiento del **flujo de trabajo** del módulo. |
| `show_vehicle_selector` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `default_days` | `(from settings)` | Controla el comportamiento del **flujo de trabajo** del módulo. |
| `show_addons` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |
| `class` | `(empty)` | Controla el comportamiento del diseño **general** del módulo. |
| `redirect_url` | `(empty)` | Controla el comportamiento del **flujo de trabajo** del módulo. |
| `enable_deposit` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |
| `form_title` | `(empty)` | Controla el comportamiento del **contenido** del módulo. |
| `show_vehicle_info` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |
| `show_time_select` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |

### Anticipo y pago restante

Cuando **Pago restante** está configurado como **En línea, antes de que termine el periodo de cancelación gratuita** (consulta [Pago restante](../../02-core-configuration/payments.md#remaining-payment)), la opción de anticipo indica "Paga ahora el anticipo y el importe restante en línea antes de que termine el periodo de cancelación gratuita". La opción de anticipo no se ofrece cuando la recogida está más cerca que las horas de cancelación gratuita más 24 horas; en ese caso, el cliente paga el importe total. Una reserva realizada de esta forma se paga por separado: no puede compartir el carrito con otros artículos y no se pueden usar cupones.


## Características

### 📱 Diseño adaptable
- **Móvil:** diseño de una sola columna.
- **Tablet (menos de 782px):** vista optimizada.
- **Escritorio:** vista completa con el número de columnas o el ancho configurados.

### 🚀 Orientado al rendimiento
- **Caché inteligente:** el sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** los recursos estáticos solo se cargan en las páginas donde se utiliza el módulo.

## Conviene saber

### Contrato de alquiler
Si activas **Exigir acuerdo de alquiler** (consulta [Ajustes de reserva](../../02-core-configuration/booking-settings.md)), el formulario muestra una sección **Contrato de alquiler** debajo de los servicios adicionales: un cuadro de texto desplazable y una casilla **He leído y acepto el contrato de alquiler.**. Si un cliente no la marca, ve el mensaje "Para completar tu reserva, acepta el contrato de alquiler." y la reserva se rechaza, tanto en el navegador como de nuevo en el servidor. La fecha y la hora de aceptación y la versión del texto se guardan con la reserva. El mensaje aparece una sola vez, debajo del cuadro, y el foco del teclado pasa a él.

Si editas el texto mientras un cliente ya tiene la página abierta (o una copia de ella en caché), su envío se rechaza con el mensaje "El contrato de alquiler ha cambiado. Recarga la página y revísalo antes de reservar." y el cliente revisa el nuevo texto. El contrato no se muestra en las reservas de transferencia.

### Fechas de devolución y recogida
- Si la devolución es anterior (o igual) a la recogida, el formulario indica "La fecha de devolución debe ser posterior a la fecha de recogida." y mantiene bloqueado **Realizar reserva** hasta que se corrijan las fechas.
- Un cliente no puede obtener precio ni reservar con una hora de recogida que ya ha pasado: "La hora de recogida ya ha pasado. Elige una fecha u hora posterior." Un administrador sigue pudiendo introducir manualmente una reserva pasada.

### Horas y fechas que admite el formulario
- Las horas de recogida y devolución se ofrecen de media en media hora; una recogida a las 10:30 elegida en la página del vehículo se conserva.
- Si el formulario se abre con una fecha de recogida que no se puede reservar (pasada, el mismo día cuando está desactivado o demasiado lejana), dice el motivo y empieza con las fechas vacías.
- La fecha de devolución puede superar el límite de antelación hasta en el máximo de días de alquiler. Un alquiler largo que empieza dentro del límite no se acorta.
- Los visitantes no pueden elegir un [vehículo de ejemplo](../setup-wizard.md#sample-vehicles).

### Días que retiene el vehículo
Una vez elegido el vehículo, los calendarios de recogida y devolución muestran lo mismo que el calendario de la página del vehículo. Los días retenidos por otra reserva y los días que cerraste a mano aparecen en rojo, tachados y no se pueden seleccionar.

- **Recogida:** el día en que empieza otro alquiler no se puede seleccionar. El día en que termina un alquiler («libre desde las \<hora>») sí.
- **Devolución:** una vez elegida la recogida, el intervalo no puede cruzar el primer día retenido. Los días libres más allá son grises: no están reservados, solo fuera de alcance con esta recogida.
- El día en que empieza otro alquiler puede ser el último día de devolución si la hora de devolución no es posterior a la hora hasta la que el calendario muestra ese día como libre: el inicio de ese alquiler, o antes si definiste un margen entre alquileres.
- Un día con solo una retención corta en su interior (unas horas, por ejemplo una reserva introducida por el personal) sigue abierto para una devolución antes de esa retención y una recogida después de ella.

La comprobación de conflictos del servidor no cambia.

### Cuando el vehículo está ocupado
Si el vehículo elegido está reservado para esas fechas, el formulario indica "El vehículo seleccionado no está disponible, pero podemos sugerirte vehículos similares:" y muestra los vehículos libres para las mismas fechas, cada uno con un botón **Seleccionar este vehículo** que conserva las fechas.

:::info Caché de página tras actualizar a la 6.4.0
Vacía la caché de página una vez después de actualizar. Consulta [Rendimiento y caché](../../06-faq/performance-cache.md).
:::

## Notas para desarrolladores

- **Estructura HTML:** todos los contenedores empiezan con la clase `.mhm-rentiva-booking-form-wrapper`.
- **Personalización:** las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.

## Resumen de la sección
- La página Formulario de reserva se ha adaptado a la estructura estándar de la documentación con encabezados de referencia coherentes.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Medias horas; una fecha no admitida abre el formulario vacío con el motivo; devolución más allá del límite de antelación; vehículos de ejemplo. |
| 15.12.2026 | 6.6.2 | Los calendarios de recogida y devolución muestran los días retenidos por otra reserva y los cerrados a mano. |
| 02.12.2026 | 6.5.1 | El mensaje del contrato aparece una vez bajo el cuadro y recibe el foco. |
| 18.11.2026 | 6.4.0 | Se documentan el contrato de alquiler, las comprobaciones de fechas y las sugerencias de vehículos similares. |
| 01.12.2026 | 6.5.0 | Texto y reglas de la opción de anticipo con pago restante en línea. |
| 11.10.2026 | 6.2.0 | Se eliminan `min_days`, `max_days`, `show_payment_options` y `default_payment`: la 6.2.0 ya no los lee; los ajustes globales siguen aplicándose. |
| 23.04.2026 | 4.27.2 | Se añade la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de posición de imagen añadido. |
