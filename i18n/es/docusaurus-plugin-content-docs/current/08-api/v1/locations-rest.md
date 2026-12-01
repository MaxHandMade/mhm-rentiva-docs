---
id: locations-rest
title: "Servicios de ubicaciones (REST de ubicaciones)"
sidebar_label: "REST de ubicaciones"
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página describe los endpoints que listan las ubicaciones de alquiler y de transferencia definidas en el sistema (aeropuertos, hoteles, centros urbanos, etc.), y los endpoints de administración que utiliza la pantalla de Ubicaciones para gestionar ubicaciones y rutas.
:::

:::note Pro
Ambos grupos de endpoints pertenecen a MHM Rentiva Pro. El endpoint de listado necesita una licencia Pro activa.
:::

# 📍 Endpoint de servicios de ubicaciones

Los datos de ubicaciones se obtienen de una fuente central tanto para el módulo "Rent-a-Car" (Alquiler) como para el de "Transferencia". La clase `LocationProvider` procesa los datos devueltos por este endpoint para rellenar los componentes de la interfaz.

---

## 📍 Detalles del endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Método:** `GET`
- **Permiso:** Un nonce REST válido (cabecera `X-WP-Nonce`, tal como lo envían las propias páginas del plugin) o un administrador con la sesión iniciada (`manage_options`). Las peticiones tienen un límite de frecuencia por dirección IP.

---

## 🔍 1. Parámetros de consulta

| Parámetro | Tipo | Valores | Descripción |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Qué ubicaciones devolver: las disponibles para alquileres, las disponibles para transferencias o todas las activas (Por defecto: `both`). |

Solo se devuelven las ubicaciones activas, ordenadas por su número de orden y después por nombre.

---

## 📤 2. Ejemplo de estructura de respuesta

La respuesta es un array JSON simple:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Los valores proceden directamente de la base de datos, por lo que los números llegan como cadenas. `type` es la clave del tipo (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` o una clave personalizada).

---

## ⚡ 3. Rendimiento y caché

Como los datos de la lista de ubicaciones cambian con poca frecuencia, `LocationProvider` guarda la lista en caché durante una hora, por cada `service_type`. Al guardar o eliminar una ubicación en la pantalla de Ubicaciones se vacía la caché.

---

## 🛠️ 4. Endpoints de administración (pantalla de Ubicaciones)

La pantalla de Ubicaciones lee y escribe a través de estas rutas. Todas ellas necesitan la capacidad `manage_options` y un nonce REST. Sustituyen a los antiguos gestores de formularios, que se mantienen durante una versión más.

| Método y ruta | Propósito |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Todas las ubicaciones con lo que las utiliza, los recuentos de las tarjetas, la lista de tipos y la lista de ciudades. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Añadir una ubicación (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Actualizar una ubicación. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Eliminar una ubicación (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Todas las rutas con sus vehículos y los recuentos de las tarjetas. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Añadir una ruta (201). Con `with_reverse` activado, también se añade el trayecto de vuelta y la respuesta incluye `item` y `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Actualizar una ruta. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Eliminar una ruta (204). |

**Cuerpo de ubicación:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Cuerpo de ruta:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` o `calculated`), `base_price`, `min_price`, `max_price`, `is_featured`, y `with_reverse` en una ruta nueva.

### Errores

- **422:** Se ha incumplido una regla. Los datos del error incluyen el `field` al que corresponde, por ejemplo una ruta con la misma salida y llegada, una segunda ruta para el mismo par, un `base_price` vacío o un `max_price` inferior al precio. Si el trayecto de vuelta de una ruta nueva fuera rechazado, no se guarda ninguna de las dos rutas.
- **409 `in_use`:** La ubicación o la ruta todavía está en uso (rutas, vehículos, vendedores, reservas de transferencia o el ajuste de ubicación de alquiler por defecto en el caso de una ubicación; vehículos en el caso de una ruta). El mensaje indica qué la utiliza y los datos del error incluyen los recuentos.
- **404:** La ubicación o la ruta no existe.

---

## 🚀 5. Notas operativas
- **Integración con transferencias:** Los cálculos de distancia y precio de las transferencias se realizan con los ID devueltos por este endpoint.
- **Formularios de búsqueda:** Los campos `name` y `city` alimentan las listas de ubicaciones de los formularios de búsqueda.

## Resumen de la sección
- El endpoint de Ubicaciones es la base de todos los módulos basados en ubicaciones.
- Filtra por tipo de servicio (`rental`, `transfer`, `both`) y se guarda en caché durante una hora.
- Las rutas de administración de lugares permiten a la pantalla de Ubicaciones añadir, modificar y eliminar ubicaciones y rutas, y rechazar una eliminación mientras algo siga utilizando el registro.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parámetros, permiso y respuesta corregidos según el código; añadidas las rutas de administración de lugares. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Añadidos el soporte de coordenadas, los filtros por tipo de servicio y los detalles de la caché. |
