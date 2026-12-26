---
title: "Detalles del vehículo"
description: "Guía de uso y referencia técnica del módulo Detalles del vehículo."
sidebar_position: 20
---
![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentación](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página describe el módulo Detalles del vehículo como referencia estándar y abarca tanto los aspectos técnicos como los operativos.
:::

# 🚗 Detalles del vehículo

## Contenido
- Uso
- Características
- Notas para desarrolladores

El módulo Detalles del vehículo está diseñado para gestionar y mostrar a los visitantes la información detallada del **vehículo** en la plataforma MHM Rentiva.

## Uso

![Vista en el front-end de este shortcode](/img/docs/screens/sc-vehicle-details.webp)

Para añadir este módulo a cualquier página o entrada, utiliza el siguiente shortcode:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

También puedes insertarlo de forma visual desde el editor de bloques de Gutenberg seleccionando **"MHM Rentiva → Detalles del vehículo"**.

### Parámetros

Dentro del shortcode están disponibles los siguientes parámetros:

| Parámetro | Predeterminado | Descripción |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controla el comportamiento del filtro de **características** del módulo. |
| `show_gallery` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |
| `show_features` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `show_pricing` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `show_booking` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |
| `show_calendar` | `1` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |
| `show_price` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `show_booking_button` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `show_favorite_button` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `show_compare_button` | `1` | Controla el comportamiento de visualización **general** del módulo. |
| `class` | `(empty)` | Controla el comportamiento de diseño **general** del módulo. |


## Características

### 📱 Diseño adaptable
- **Móvil:** diseño de una sola columna.
- **Tableta (menos de 782px):** vista optimizada.
- **Escritorio:** vista completa con el número de columnas o el ancho configurados.

### 🚀 Centrado en el rendimiento
- **Caché inteligente:** el sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** los recursos estáticos solo se cargan en las páginas en las que se utiliza el módulo.

## Conviene saber

- **Galería:** las fotos se colocan en una cuadrícula de dos filas. Con cinco o más fotos, la primera es grande y a su lado aparecen cuatro pequeñas; si hay más de cinco, el último recuadro muestra "Todas las fotos (N)". Con entre una y cuatro fotos, la cuadrícula mantiene las mismas dos filas (una sola foto ocupa todo el ancho; con cuatro hay una foto grande, dos recuadros a su lado y una foto ancha debajo), de modo que el cuadro de reserva no se desplaza hacia abajo. Al hacer clic se abre el visor a pantalla completa. En el móvil, las fotos se desplazan lateralmente con un contador como "1 / 4".
- **Título del navegador:** la pestaña del navegador, los resultados de búsqueda y los enlaces compartidos muestran el nombre del vehículo seguido del nombre del sitio. Cuando la dirección no indica ningún vehículo, la página conserva su propio título, y si un plugin de SEO establece el título por su cuenta, sigue teniendo el control.
- **Fechas ocupadas:** si la página se abre con fechas que ya están reservadas (por ejemplo, desde una búsqueda), la tarjeta de reserva muestra el precio diario en lugar del total o del anticipo, y en "Vehículos alternativos" sugiere hasta dos vehículos similares que estén libres en esas fechas. Cada uno tiene un botón **Seleccionar este vehículo** que abre la página de ese vehículo con las mismas fechas. Cuando el cliente cambia las fechas, la disponibilidad y el precio se actualizan al instante.
- **Días retenidos en los calendarios:** los calendarios de recogida y devolución de la tarjeta marcan los días que retiene otra reserva y los días cerrados a mano como el [formulario de reserva](./booking-form.md): en rojo, tachados y no seleccionables; el intervalo de devolución no puede cruzar un día retenido; el día en que empieza otro alquiler es el último día de devolución posible, hasta la hora de inicio de ese alquiler; un día con solo una retención corta sigue abierto antes y después de ella.
- **Días de alquiler:** la tarjeta de reserva sigue los **Días de alquiler predeterminados** de los ajustes de reserva (nunca por debajo del alquiler mínimo), igual que la barra de búsqueda.
- **Fechas pasadas o no válidas:** no se calcula el precio para una hora de recogida que ya ha pasado ni para una devolución anterior a la recogida; la tarjeta muestra el motivo ("La hora de recogida ya ha pasado. Elige una fecha u hora posterior." / "La fecha de devolución debe ser posterior a la fecha de recogida.").
- **Móvil:** la leyenda de disponibilidad (Seleccionado, Parcialmente disponible, Reservado, Cerrado) pasa a una segunda línea en lugar de desbordarse.
- **Formato de números:** el kilometraje y la cilindrada siguen el idioma de la página ("18,500 km" y "1.6 L" en inglés, "18.500 km" y "1,6 L" en turco).
- **Preguntar por este vehículo (Pro):** debajo del cuadro de reserva, una línea indica quién responde: el vendedor (nombre, valoración y "Suele responder en 2 horas" una vez que el vendedor ha respondido al menos tres veces) o "¿Tienes una pregunta? Responde la administración del sitio.". El botón **Preguntar por este vehículo** abre el formulario de pregunta en Mi cuenta > Mensajes; un visitante que no ha iniciado sesión primero inicia sesión y después vuelve al formulario. La línea no se muestra en tu propio anuncio ni para un vendedor al que no se le puede escribir. Consulta [Sistema de mensajería](../messages.md).
- **Varios idiomas:** en un sitio con Polylang o WPML, el mensaje de disponibilidad aparece en el idioma de cada visitante.
- **Sin fechas:** la tarjeta de reserva empieza en fechas en las que el vehículo está libre.
- **Vehículo desconocido:** la dirección de un vehículo que no existe o no está publicado muestra la página «no encontrada» de tu sitio (404).
- **Vehículo de ejemplo:** los visitantes ven **Este es un vehículo de ejemplo y no se puede alquilar.** en lugar de la tarjeta de reserva. Consulta [Vehículos de ejemplo](../setup-wizard.md#sample-vehicles).

## Notas para desarrolladores

- **Estructura HTML:** todos los contenedores empiezan con la clase `.mhm-rentiva-vehicle-details-wrapper`.
- **Personalización:** las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.

## Resumen de la sección
- La página Detalles del vehículo se ha adaptado a la estructura estándar de la documentación con encabezados de referencia coherentes.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Se abre en fechas libres; un vehículo desconocido responde 404; aviso en el vehículo de ejemplo. |
| 15.12.2026 | 6.6.2 | Los calendarios de la tarjeta marcan los días retenidos por otra reserva y los cerrados a mano. |
| 02.12.2026 | 6.5.1 | La tarjeta de reserva sigue los Días de alquiler predeterminados. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galería con entre una y cuatro fotos, nombre del vehículo en el título del navegador, "Preguntar por este vehículo" debajo del cuadro de reserva. |
| 18.11.2026 | 6.4.0 | Sugerencias para fechas ocupadas, mensajes de fechas, formato de números y mensaje de disponibilidad multilingüe. |
| 23.04.2026 | 4.27.2 | Se añadió la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de imagen añadido. |
