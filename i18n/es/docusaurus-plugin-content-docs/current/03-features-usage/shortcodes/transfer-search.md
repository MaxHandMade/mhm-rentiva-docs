---
title: "Formulario de búsqueda de transferencias"
description: "Guía de uso y referencia técnica del módulo Formulario de búsqueda de transferencias."
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe el módulo Formulario de búsqueda de transferencias como referencia estándar y abarca tanto los aspectos técnicos como los operativos.
:::

# 🚗 Formulario de búsqueda de transferencias

## Contenido
- Uso
- Características
- Notas para desarrolladores

El Formulario de búsqueda de transferencias es la barra de búsqueda que usan los visitantes para buscar una **transferencia**. Eligen dónde empieza y termina la transferencia, cuándo, y cuántas personas y maletas van, y la página de [resultados](./transfer-results.md) muestra los vehículos que pueden realizarla.

## Uso

:::tip IMAGEN PRÓXIMAMENTE
Aquí se añadirá una captura de pantalla que muestre el aspecto en el frontend (el que ven los visitantes) de este módulo.
:::

Para añadir este módulo a cualquier página o entrada, usa el siguiente shortcode:

```shortcode
[rentiva_transfer_search]
```

También puedes insertarlo de forma visual desde el editor de bloques Gutenberg seleccionando **"MHM Rentiva → Formulario de búsqueda de transferencias"**.

### Parámetros

Los siguientes parámetros están disponibles dentro del shortcode:

| Parámetro | Predeterminado | Descripción |
| :--- | :--- | :--- |
| `button_text` | vacío | Texto del botón de búsqueda. Si está vacío, se muestra "Buscar traslado". |
| `show_pickup` | `1` | `0` oculta el campo **Desde**. |
| `show_dropoff` | `1` | `0` oculta el campo **Punto de destino**. |

## Qué contiene la barra

- **Desde** y **Punto de destino:** Listas de las ubicaciones disponibles para transferencias. Un botón situado entre ellas las intercambia. No se permite elegir el mismo lugar para ambas, ni tampoco un par sin ruta entre ellos.
- **Fecha** y **Hora.**
- **Pasajeros y equipaje:** Un único botón que muestra un breve resumen, por ejemplo "2 pasajeros · 1 maleta". Abre contadores para **Adultos** (12 años o más, al menos 1), **Niños** (hasta 11 años), **Maletas grandes** y **Maletas pequeñas**, con **Listo** para cerrarlo.
- **Buscar traslado:** Abre la página de resultados.

Un enlace de la sección de [rutas populares](./popular-routes.md) abre la barra con **Desde** y **Punto de destino** ya seleccionados (los parámetros de consulta `origin_id` y `destination_id`).

## Características

### 📱 Diseño adaptable
- **Móvil:** Diseño de una sola columna.
- **Tableta (menos de 782px):** Vista optimizada.
- **Escritorio:** Vista completa con el número de columnas o el ancho configurados.

### 🚀 Centrado en el rendimiento
- **Caché inteligente:** El sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** Los recursos estáticos solo se ponen en cola en las páginas donde se usa el módulo.

## Notas para desarrolladores

- **Estructura HTML:** La barra está envuelta en un elemento con la clase `.rvs-transfer-search`.
- **Personalización:** Las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.

## Resumen de la sección
- La barra de búsqueda recoge una ruta, una fecha, una hora y un único control combinado de pasajeros y equipaje.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Barra de búsqueda rediseñada: botón de intercambio y un único control de pasajeros y equipaje; parámetros enumerados. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de imagen añadido. |
