---
title: "Resultados de transferencias"
description: "Guía de uso y referencia técnica del módulo Resultados de transferencias."
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto con Lite, además de una licencia válida.
Consulta [Ediciones — Lite vs Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe el módulo Resultados de transferencias como referencia estándar, abarcando tanto los aspectos técnicos como los operativos.
:::

# 🚗 Resultados de transferencias

## Contenido
- Uso
- Características
- Notas para desarrolladores

El módulo Resultados de transferencias muestra los vehículos que pueden realizar la transferencia que un visitante ha buscado con el [formulario de búsqueda](./transfer-search.md).

## Uso

:::tip IMAGEN PRÓXIMAMENTE
Aquí se añadirá una captura de pantalla que muestra el aspecto en el frontend (de cara al visitante) de este módulo.
:::

Para añadir este módulo a cualquier página o entrada, utiliza el siguiente shortcode:

```shortcode
[rentiva_transfer_results]
```

También puedes insertarlo de forma visual desde el editor de bloques de Gutenberg seleccionando **"MHM Rentiva → Resultados de transferencias"**.

### Parámetros

Los siguientes parámetros están disponibles dentro del shortcode:

| Parámetro | Valor predeterminado | Descripción |
| :--- | :--- | :--- |
| `layout` | `list` | `list` muestra una tarjeta ancha por fila, `grid` muestra varias. Los visitantes pueden cambiar con los botones **Lista** y **Cuadrícula**. |
| `columns` | `2` | Tarjetas por fila en la vista de cuadrícula (de 1 a 4). |
| `order` | `asc` | `asc` muestra primero los más baratos, `desc` primero los más caros. La página se abre en este orden y no se vuelve a ordenar al cargar. |
| `show_price` | `1` | El precio en cada tarjeta. |
| `show_booking_button` | `1` | El botón **Seleccionar**. |
| `show_passenger_count` | `1` | «Hasta N pasajeros» en cada tarjeta. |
| `show_luggage_info` | `1` | La capacidad de equipaje en cada tarjeta. |
| `show_route_info` | `1` | La distancia en cada tarjeta. |
| `show_vehicle_details` | `1` | La duración en cada tarjeta. |
| `show_favorite_button`, `show_compare_button` | `1` | Los botones de favoritos y de comparar. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | La ruta, la fecha y la hora, y las personas y el equipaje en el resumen de la búsqueda. |

## Qué muestra la página

- **Tu búsqueda:** La ruta, la fecha y la hora, y el número de personas y de maletas, con un enlace **Cambiar búsqueda** que vuelve al formulario de búsqueda.
- **Tipo de vehículo:** Una fila de filtros (**Todos** y cada tipo de vehículo), con el número de vehículos disponibles en la ruta.
- **Ordenar:** **Precio: de menor a mayor**, **Precio: de mayor a menor** o **Capacidad: mayor primero**.
- **Lista o cuadrícula:** Cada vehículo tiene su propia tarjeta con su foto, tipo, capacidad, equipaje y duración, y el precio **Total**. Cuando viajan varias personas, también se muestra el precio por persona. En un móvil, la tarjeta muestra el precio, el botón de favoritos y **Seleccionar** en una sola fila.
- **Línea del vendedor:** Un vehículo que pertenece a un vendedor lleva la etiqueta **Concesionario**, el nombre del vendedor (un enlace a su perfil) y su valoración, si la tiene.
- **Seleccionar:** Abre el diálogo **Completa tu viaje** (número de vuelo para una recogida en el aeropuerto, servicios adicionales y el total) y, a continuación, añade la transferencia al carrito. Consulta [Transferencia VIP](../vip-transfer.md).
- **Sin resultados:** «No se han encontrado traslados» con un botón **Cambiar búsqueda**.

## Características

### 📱 Diseño adaptable
- **Móvil:** Diseño de una sola columna.
- **Tableta (menos de 782px):** Vista optimizada.
- **Escritorio:** Vista completa con el número de columnas o el ancho configurados.

### 🚀 Orientado al rendimiento
- **Caché inteligente:** El sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** Los recursos estáticos solo se cargan en las páginas donde se utiliza el módulo.

## Notas para desarrolladores

- **Estructura HTML:** La página está envuelta en un elemento con la clase `.rvs-transfer-results`; cada tarjeta de vehículo usa `.rvs-transfer-card`.
- **Personalización:** Las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.

## Resumen de la sección
- La página de resultados muestra una tarjeta por vehículo, con un filtro por tipo, ordenación, una vista de lista o de cuadrícula y la línea del vendedor.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Página de resultados rediseñada: resumen de la ruta, filtro por tipo, ordenación, lista y cuadrícula, línea del vendedor; parámetros enumerados. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de imagen añadido. |
