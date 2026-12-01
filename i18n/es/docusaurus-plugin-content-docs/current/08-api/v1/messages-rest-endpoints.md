---
id: messages-rest-endpoints
title: "API de mensajería y comunicación (Messages REST)"
sidebar_label: "Mensajería REST"
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
La API de mensajería describe las rutas REST que hay detrás de la pantalla de Mensajes del administrador. Los clientes y los vendedores no usan REST: sus pantallas (Mi cuenta y el panel del vendedor) se generan en el servidor.
:::

# 💬 API de mensajería y comunicación

Las rutas necesitan **MHM Rentiva Pro** con una licencia que incluya la mensajería; sin ella no se registran. Se encuentran en el espacio de nombres `mhm-rentiva/v1` y todas las rutas requieren la capacidad `manage_options` (un administrador con sesión iniciada y un nonce de REST).

---

## 🏗️ 1. Conversaciones e ID

Una conversación es un mensaje raíz con respuestas debajo. Todas las rutas reciben el ID de una conversación y trabajan sobre su raíz: si das el ID de una respuesta, se trabaja sobre su conversación, y el ID de cualquier otra entrada (una reserva, por ejemplo) responde 404.

Punto de registro: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Rutas del administrador

| Endpoint | Método | Función |
|---|---|---|
| `/messages` | `GET` | Lista las conversaciones, 20 por página de forma predeterminada. |
| `/messages/{id}` | `GET` | Devuelve una conversación con todos sus mensajes. |
| `/messages/{id}` | `DELETE` | Mueve la conversación a la papelera. Responde `200` con `trashed: false` cuando no se ha podido mover. |
| `/messages/{id}/reply` | `POST` | Envía la respuesta del administrador; `close_thread` cierra la conversación al mismo tiempo. |
| `/messages/{id}/status` | `POST` | Establece el estado (`pending`, `answered`, `closed`) o, con `reopen: true`, vuelve a abrir una conversación cerrada. |
| `/messages/{id}/meta` | `POST` | Establece `priority` y/o `category`. Un valor desconocido responde `400`. |
| `/messages/{id}/read` | `POST` | Marca la conversación como leída para el sitio. |
| `/messages/{id}/report/close` | `POST` | Cierra un informe abierto del cliente o del vendedor; la conversación en sí se queda como está. |
| `/messages/bulk` | `POST` | Aplica una acción a un máximo de 100 conversaciones: `status:pending`, `status:answered`, `status:closed` o `trash`. |

### Filtros de la lista

`GET /messages` acepta estos parámetros:

| Parámetro | Valores |
|---|---|
| `status` | vacío, `pending`, `answered` o `closed` |
| `box` | vacío (todas), `own`, `general`, `vendor`, `reported`, `waiting` (24 horas sin respuesta) |
| `category`, `priority` | una clave de los ajustes de Mensajes |
| `search` | texto sin formato |
| `page`, `per_page` | `per_page` de 1 a 100 |

La respuesta incluye `items`, `total`, `pages`, `page`, `counts` (por estado), `box_counts` (por bandeja) y `stats` (`pending`, `unread`, `answered`, `total`).

### Respuesta de las acciones en lote

Cada ID obtiene su propio resultado: `{ "id": 45, "ok": true }`, o `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Una conversación alcanzada mediante dos ID se modifica una sola vez. Las acciones en lote no envían ningún correo electrónico.

---

## 👤 3. Rutas del cliente y del vendedor — eliminadas

Las versiones anteriores incluían rutas `/customer/messages*` y `/customer/bookings` para las pantallas del cliente. Ya no existen. Una petición a ellas responde 404; las pantallas leen los datos en el servidor. Si una integración las usaba, lee las conversaciones a través de las rutas del administrador anteriores, o bien apóyate en la acción de PHP `mhmrentiva_message_created` y `mhmrentiva_message_reported` (el ID de la conversación y la parte que hizo el informe).

---

## 🛡️ 4. Permisos y seguridad

1. **Comprobación de rol:** todas las rutas están abiertas solo a usuarios con `manage_options`.
2. **Texto sin formato:** un mensaje se guarda y se devuelve como texto sin formato; el marcado se elimina al entrar.
3. **Ocultación de datos de contacto:** de lo que un cliente y un vendedor se escriben entre sí se eliminan los números de teléfono, las direcciones de correo electrónico y los enlaces hasta que se confirma una reserva. Las rutas del administrador también devuelven lo que se ha ocultado, para que puedas leer ambas cosas.

---

## 📤 5. Ejemplo de respuesta (una conversación)

```json
{
  "id": 45,
  "subject": "Regarding Vehicle Booking",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Is a child seat available in the vehicle?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

La respuesta real también incluye la prioridad y la categoría, la ficha del cliente, la reserva relacionada, el vehículo, el vendedor (en una conversación con un vendedor, con el número de advertencias activas) y el estado del informe.

## Resumen de la sección
- La mensajería REST es solo para la pantalla de Mensajes del administrador.
- Las rutas del cliente y del vendedor se han eliminado; sus pantallas funcionan en el servidor.
- Todas las rutas necesitan `manage_options` y Pro.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Página reescrita según las rutas reales (`/messages…`); `/customer/messages*` y `/customer/bookings` eliminadas; añadidos el filtro `box` y las rutas de informes. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Añadidos la arquitectura de hilos, el control de propiedad y la estructura de respuesta con formato. |
