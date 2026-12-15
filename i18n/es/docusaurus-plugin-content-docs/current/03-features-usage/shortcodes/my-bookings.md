---
title: "Reservas de la cuenta"
description: "Guía de uso y referencia técnica del módulo Reservas de la cuenta."
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página describe el módulo Reservas de la cuenta como referencia estándar y abarca tanto los aspectos técnicos como los operativos.
:::

# 🚗 Reservas de la cuenta

## Contenido
- Uso
- Características
- Notas para desarrolladores

El módulo Reservas de la cuenta está diseñado para gestionar y presentar a los visitantes los procesos de reserva de la **cuenta** en la plataforma MHM Rentiva.

## Uso

:::tip IMAGEN PRÓXIMAMENTE
Aquí se añadirá una captura de pantalla que muestre el aspecto en el frontend (de cara al visitante) de este módulo.
:::

Para añadir este módulo a cualquier página o entrada, usa el siguiente shortcode:

```shortcode
[rentiva_my_bookings limit="10"]
```

También puedes insertarlo de forma visual desde el editor de bloques de Gutenberg seleccionando **"MHM Rentiva → Account Bookings"**.

### Parámetros

Los siguientes parámetros están disponibles dentro del shortcode:

| Parámetro | Predeterminado | Descripción |
| :--- | :--- | :--- |
| `limit` | `10` | Número máximo de elementos que se muestran. |
| `status` | `(empty)` | Controla el comportamiento del **flujo de trabajo** del módulo. |
| `order` | `DESC` | Controla la dirección de ordenación **general** del módulo. |
| `hide_nav` | `false` | Interruptor de visibilidad. `1` (activado) o `0` (desactivado). |

Las opciones **Ocultar navegación** y **Mostrar imagen del vehículo** ya no se ofrecen en los editores. Con WooCommerce activo (MHM Rentiva lo requiere) nunca tuvieron efecto, así que las páginas que aún las conservan se muestran igual.


## La página Mi cuenta {#my-account-page}

Las pantallas de reservas, favoritos, pagos y mensajes se encuentran dentro de la página **Mi cuenta** de WooCommerce. El menú es una **única fila de pestañas sobre el contenido**. Las pestañas que no caben en el ancho de la página pasan a un menú **Más**, y en un móvil la fila se desplaza lateralmente. Una pestaña muestra un contador cuando hay algo que contar, por ejemplo "Mis reservas (2)" para las reservas próximas.

### Detalle de la reserva

Abre una reserva para ver su vehículo, fechas, importes y cronología.

Los pedidos del pago restante aparecen en la cronología como **Importe restante pagado** (desde la 6.6.1).

- **Recogida** y **Devolución** muestran la fecha y la hora, con la ubicación debajo de cada una.
- En una reserva de **transferencia**, la segunda fila indica **Llegada**: la fila de recogida muestra el punto de salida y la fila de llegada muestra el destino, y la cronología usa esos mismos dos lugares. El resumen imprimible muestra **Ruta** (origen → destino). Un alquiler sigue mostrando la ubicación del vehículo.
- Cuando la reserva tiene un importe restante, un botón **Pagar el importe restante** abre un pago para dicho importe. Si el importe restante se paga en línea, la reserva también muestra la fecha límite de pago y lo que ocurre si no se paga (consulta [Pago restante](../../02-core-configuration/payments.md#remaining-payment)). En este tipo de reservas no se ofrece la subida de comprobantes.
- Cuando el importe restante se paga en la recogida y aún no se ha cobrado el anticipo, **Pagar el importe restante** no se muestra. La reserva indica «Aún no hemos recibido tu anticipo. Nos pondremos en contacto contigo para el pago.»
- Un comprobante de transferencia puede ser un JPG, PNG o PDF de hasta 5 MB (o el límite de subida del servidor, si es menor).

![Detalle de reserva en Mi cuenta](/img/docs/screens/account-booking-remaining.webp)

*Mi cuenta > detalle de una reserva con depósito cuyo resto se paga en línea*

## Características

### 📱 Diseño adaptable
- **Móvil:** diseño de una sola columna.
- **Tableta (menos de 782px):** vista optimizada.
- **Escritorio:** vista completa con el número de columnas o el ancho configurados.

### 🚀 Orientado al rendimiento
- **Caché inteligente:** el sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** los recursos estáticos solo se cargan en las páginas donde se usa el módulo.

## Notas para desarrolladores

- **Estructura HTML:** todos los contenedores empiezan con la clase `.mhm-rentiva-my-bookings-wrapper`.
- **Personalización:** las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.

## Resumen de la sección
- La página Reservas de la cuenta se ha adaptado a la estructura de documentación estándar con encabezados de referencia coherentes.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 15.12.2026 | 6.6.1 | Los pedidos del pago restante aparecen como **Importe restante pagado** en la cronología de la reserva. |
| 03.12.2026 | 6.5.2 | Sin Pagar el importe restante antes de cobrar el anticipo; límite de tamaño del comprobante. |
| 02.12.2026 | 6.5.1 | Ocultar navegación y Mostrar imagen del vehículo se quitan de los editores (no tenían efecto). |
| 01.12.2026 | 6.5.0 | Menú de Mi cuenta como fila de pestañas con un menú Más; origen y destino de la transferencia en el detalle de la reserva; líneas del pago restante. |
| 11.10.2026 | 6.2.0 | `orderby` eliminado: la versión 6.2.0 ya no lo lee. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de imagen añadido. |
