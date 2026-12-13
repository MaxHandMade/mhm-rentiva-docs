---
title: "Envío de vehículos por vendedores"
description: "Guía de uso y referencia técnica del módulo de envío de vehículos por vendedores."
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página describe el módulo de envío de vehículos por vendedores como referencia estándar, abarcando tanto los aspectos técnicos como los operativos.
:::

# 🚗 Envío de vehículos por vendedores

## Contenido
- Uso
- Características
- Notas para desarrolladores

El módulo de envío de vehículos por vendedores está diseñado para gestionar y presentar a los visitantes los procesos de envío de vehículos de los **vendedores** en la plataforma MHM Rentiva.

## Uso

:::tip IMAGEN PRÓXIMAMENTE
Aquí se añadirá una captura de pantalla que muestre el aspecto en el frontend (de cara al visitante) de este módulo.
:::

Para añadir este módulo a cualquier página o entrada, usa el siguiente shortcode:

```shortcode
[rentiva_vehicle_submit]
```

También puedes insertarlo de forma visual desde el editor de bloques de Gutenberg seleccionando **"MHM Rentiva → Envío de vehículos por vendedores"**.

### Parámetros

Los siguientes parámetros están disponibles dentro del shortcode:

| Parámetro | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| - | - | Este shortcode no acepta parámetros. |


## Características

### 📱 Diseño adaptable
- **Móvil:** diseño de una sola columna.
- **Tableta (menos de 782px):** vista optimizada.
- **Escritorio:** vista completa con el número de columnas o el ancho configurados.

### 🚀 Orientado al rendimiento
- **Caché inteligente:** el sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** los recursos estáticos solo se cargan en las páginas donde se usa el módulo.

### 🚗 Selección de ubicaciones y rutas de transferencia (v4.23.0)

Desde la v4.23.0, el formulario de envío de vehículos incluye campos específicos del módulo de transferencias.

#### Selección de ubicaciones filtradas por ciudad
Las ubicaciones de transferencia se filtran automáticamente según el valor meta `_vendor_city` del vendedor. Se consultan mediante `LocationProvider::get_by_city()`. Los vendedores solo pueden ver y seleccionar ubicaciones de su propia ciudad.

- **Clave meta:** `_mhmrentiva_transfer_locations` (array)
- **Clave meta:** `_mhmrentiva_transfer_routes` (array)

#### Introducción de precios por ruta
Para cada ruta seleccionada, el vendedor puede introducir su propio precio dentro del rango `min_price` / `max_price` establecido por el administrador. Los precios fuera del rango se rechazan.

- **Clave meta:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Alternativa:** si el vendedor no ha establecido un precio, se usa el valor `base_price` de la ruta.

#### Capacidad de pasajeros y equipaje
- **Capacidad de pasajeros:** número máximo de pasajeros que puede llevar el vehículo.
- **Equipaje grande:** capacidad máxima de maletas grandes.
- **Equipaje pequeño:** capacidad máxima de bolsos pequeños/equipaje de mano.

#### Subida del documento del vehículo (permiso de circulación)
El vendedor puede subir el permiso de circulación del vehículo a través del formulario. El administrador revisa el documento para su verificación.

### 🖥️ En el panel del vendedor (6.7.0)

**+ Nuevo anuncio** en el panel del vendedor abre este formulario dentro del panel ([Gestión de vendedores](/docs/vendor/vendor-management#vendor-panel)). Secciones: **Detalles del vehículo**, **Descripción breve**, **Precio y detalles técnicos**, **Tipo de servicio**, **Características y equipamiento del vehículo** y **Documentos y fotos**.

- **Ciudad:** procede de **Mi perfil** del vendedor y es de solo lectura (un enlace lleva al perfil). El servidor también limita la ciudad, la ubicación y la ruta a ella.
- **Lugar de recogida:** se pide cuando el vendedor tiene ubicaciones de alquiler entre las que elegir; los vehículos solo de transferencia no lo tienen. El color y el kilometraje son opcionales. **Cilindrada (L)** no se pide para un vehículo eléctrico.
- **Fotos:** se van acumulando a medida que el vendedor las añade; la primera es la imagen principal, cada una se puede eliminar y un contador muestra cuántas hay (entre el mínimo y el máximo establecidos en **Ajustes > Mercado de vendedores**; 4 y 8 por defecto).
- **Documentos:** el **Permiso de circulación del vehículo** y el **Seguro del vehículo** solo los ve el administrador del sitio.
- **Tras el envío:** si hay una tarifa de publicación, el vendedor va a la página de pago y el anuncio pasa a revisión una vez pagado; si no, pasa a revisión de inmediato. Una vez aprobado, permanece publicado durante el periodo de publicación. **Ir a mis anuncios** vuelve al panel.

## Notas para desarrolladores

- **Estructura HTML:** todos los contenedores empiezan con la clase `.mhm-rentiva-vehicle-submit-wrapper`.
- **Personalización:** las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.
- **Campos de transferencia:** se muestran u ocultan mediante un conmutador JS cuando el tipo de servicio se establece en "Transferencia" o "Ambos".

## Resumen de la sección
- El formulario de envío de vehículos por vendedores incluye, además de la información básica del vehículo, la selección de ubicaciones/rutas de transferencia, precios por ruta y campos de capacidad.
- El filtrado por ciudad garantiza que los vendedores solo puedan ver ubicaciones de su propia región.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentado el formulario dentro del panel del vendedor. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 27.03.2026 | 4.23.0 | Documentadas la selección de ubicaciones/rutas de transferencia filtradas por ciudad, los precios por ruta, los campos de capacidad y la subida del permiso de circulación. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y añadido marcador de posición de imagen. |
