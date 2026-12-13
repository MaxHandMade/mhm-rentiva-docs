---
id: transfer-admin-panels
title: "Paneles de administración de transferencias (interfaz y paneles)"
sidebar_label: "Paneles de transferencias"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe la arquitectura técnica y las reglas de introducción de datos de las interfaces de administración que gestionan las operaciones de transferencia de vehículos de MHM Rentiva (VIP de aeropuerto, interurbanas, etc.).
:::

# 🛣️ Paneles de administración de transferencias

El módulo de transferencias funciona sobre una estructura de red basada en ubicaciones, distinta del alquiler de vehículos estándar. La clase `TransferAdmin` controla la única pantalla donde se gestiona esta red: **MHM Rentiva > Ubicaciones**, con una pestaña **Ubicaciones** y una pestaña **Rutas**. Para la vista del propietario del sitio, consulta [Gestión de ubicaciones](../../03-features-usage/locations.md) y [Rutas de transferencia](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Componentes de la arquitectura

- **Página:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). La página PHP solo imprime el título, el marcador de avisos y una raíz de React. La pantalla es el punto de entrada de React `transfer-places` (`src-react/admin/transfer-places`).
- **Pestañas:** La pestaña (`tab=routes`) y el filtro de ubicación de las rutas (`location=<id>`) se guardan en la URL, de modo que al recargar, al usar un marcador y con Atrás/Adelante vuelves a donde estabas. `TransferAdmin::screen_url( $tab )` construye la dirección.
- **Datos:** La pantalla lee y escribe a través del controlador REST `Places\PlacesRestController`; consulta [REST de ubicaciones](../../08-api/v1/locations-rest.md). Las mismas reglas y el mismo almacenamiento respaldan las rutas REST y los antiguos gestores de formularios: `Places\PlaceRules` (reglas de entrada), `Places\PlaceStore` (guardar y borrar), `Places\PlaceUsage` (qué utiliza un registro), `Places\PlaceView` (qué lee la pantalla).
- **Dirección antigua:** La página `mhm-rentiva-transfer-routes` ya no aparece en el menú. Sigue registrada y `TransferAdmin::redirect_old_routes_page()` la redirige a la pestaña Rutas. Solo se conserva la pestaña; un enlace antiguo con `action=edit&id=` abre la pestaña sin filtros.

---

## 📊 Tarjetas

Cada pestaña muestra tres tarjetas encima de su lista.

- **Pestaña Ubicaciones:** el número de ubicaciones (con el recuento de las abiertas para alquiler y para transferencias), el número de rutas y la última reserva de transferencia.
- **Pestaña Rutas:** el número de rutas (con el recuento de las que están en el escaparate), las rutas que tienen vehículos (con el recuento de vehículos) y las rutas con precio por kilómetro (con el recuento de las de precio fijo).

---

## Tipos de ubicación

`TransferAdmin::get_location_types()` devuelve los tipos integrados más los personalizados de **Ajustes de transferencias**, y los pasa por el filtro `mhmrentiva_location_types`:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Campos del formulario de ubicación

| Campo | Tipo | Descripción |
|---|---|---|
| `name` | VARCHAR(255) | Nombre de la ubicación |
| `city` | VARCHAR(100) | Ciudad, elegida de la lista de ciudades; los vendedores solo ven las ubicaciones de su ciudad |
| `type` | VARCHAR(50) | Una de las claves de tipo anteriores |
| `priority` | INT | Orden en las listas, los valores más bajos primero |
| `allow_rental` | TINYINT | Disponible para búsquedas de alquiler de coches |
| `allow_transfer` | TINYINT | Disponible para búsquedas de transferencias |

---

## Campos del formulario de ruta y de precios

| Campo | Tipo | Descripción |
|---|---|---|
| `origin_id` | BIGINT | Ubicación de salida (debe admitir transferencias) |
| `destination_id` | BIGINT | Ubicación de llegada (debe admitir transferencias) |
| `distance_km` | FLOAT | Distancia (km), mayor que cero |
| `duration_min` | INT | Duración estimada (min), mayor que cero |
| `pricing_method` | ENUM | `fixed` o `calculated` (por kilómetro) |
| `base_price` | DECIMAL(10,2) | El precio, o el precio por km. Obligatorio: se rechaza un valor vacío |
| `min_price` | DECIMAL(10,2) | Precio mínimo del vendedor (el precio total más bajo en una ruta por km) |
| `max_price` | DECIMAL(10,2) | Precio máximo del vendedor, 0 si no hay |
| `is_featured` | TINYINT | Se muestra primero en la sección de rutas populares |

En el marketplace de vendedores, los vendedores fijan sus propios precios dentro del rango `min_price`/`max_price`.

### Reglas en `PlaceRules`

- La salida y la llegada deben ser distintas; se rechaza una segunda ruta con la misma salida y llegada (el trayecto de vuelta es una ruta independiente).
- `max_price` no puede ser inferior a `min_price` ni, en una ruta de precio fijo, inferior a `base_price`.
- Una ruta nueva puede llevar `with_reverse`: se crea el sentido contrario con la misma distancia, duración y precios. Ambas se validan primero; si alguna fuera rechazada, no se escribe ninguna.

### Protección contra el borrado

`PlaceStore::delete_location()` y `delete_route()` rechazan la operación con un error 409 `in_use` mientras algo utilice el registro. Una ubicación está en uso si es el extremo de una ruta, la ubicación de alquiler de un vehículo (`_mhmrentiva_location_id`), una ubicación de transferencia de un vehículo (`_mhmrentiva_transfer_locations`), una ubicación de vendedor (`_mhmrentiva_vendor_location_id`), una reserva de transferencia de cualquier antigüedad (`_mhmrentiva_transfer_origin_id` / `_destination_id`) o el ajuste `mhmrentiva_default_rental_location`. Una ruta está en uso por cada vehículo que la incluye (`_mhmrentiva_transfer_routes`) o le asigna precio (`_mhmrentiva_transfer_route_prices`). La pantalla desactiva **Borrar** a partir de los mismos recuentos.

---

## Caja meta de vehículo del vendedor (`VehicleTransferMetaBox.php`)

Al editar el vehículo de un vendedor en el panel de administración, `VehicleTransferMetaBox` muestra la información de la ciudad del vendedor. Esto permite al administrador ver a qué rutas de qué ciudad puede acceder el vendedor.

---

## Guardado de datos y seguridad

Las rutas REST de la pantalla requieren `manage_options` y un nonce REST. Los antiguos gestores `admin_post` siguen registrados durante una versión más, para formularios guardados en marcadores y externos; mantienen sus comprobaciones de capacidad y nonce y llaman a los mismos `PlaceStore`:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Guardar o borrar una ubicación vacía la caché `LocationProvider`, y un cambio en una ruta vacía la caché `TransferRouteProvider`.

---

## 📦 Compatibilidad con versiones anteriores de la base de datos (DB Fallback)

Las tablas de transferencias funcionan con el prefijo moderno `rentiva_`. `PlaceTables` también detecta las tablas heredadas `mhm_rentiva_transfer_*` de sitios antiguos y usa el nombre actual cuando existen ambas.

## Resumen de la sección
- La administración de transferencias es una única pantalla de React con una pestaña **Ubicaciones** y otra **Rutas**.
- La pantalla se comunica con `Places\PlacesRestController`; las reglas están en `PlaceRules` y `PlaceStore`.
- Un registro en uso no se puede borrar, ni en la pantalla ni en el servidor.
- Los campos **min_price/max_price** definen el rango de precios del vendedor.
- `VehicleTransferMetaBox` muestra la información de la ciudad al editar un vehículo de un vendedor.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Ubicaciones y Rutas de transferencia pasaron a ser una única pantalla de React con dos pestañas sobre rutas REST; se añadieron la protección contra el borrado y las reglas de rutas; la antigua página de Rutas de transferencia redirige a la pestaña Rutas. |
| 23.04.2026 | 4.27.2 | Se añadió la traducción al inglés. |
| 27.03.2026 | 4.23.0 | Se añadió el campo de ciudad al formulario de ubicación, el campo max_price al formulario de ruta y la información de la ciudad del vendedor en VehicleTransferMetaBox. |
| 19.03.2026 | 4.21.2 | Página actualizada para reflejar las tarjetas de estadísticas de TransferAdmin y la estructura moderna de ubicaciones. |
