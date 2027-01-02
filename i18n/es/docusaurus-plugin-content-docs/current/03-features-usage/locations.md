---
id: locations
title: "Gestión de ubicaciones"
sidebar_label: "Gestión de ubicaciones"
sidebar_position: 7
slug: /features-usage/locations
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La pantalla Ubicaciones es donde defines los lugares (aeropuerto, hotel, centro de la ciudad, etc.) desde los que funciona tu servicio de alquiler de vehículos y de transferencia, así como las rutas de transferencia entre ellos. Ábrela desde **MHM Rentiva > Ubicaciones**.

La pantalla tiene dos pestañas: **Ubicaciones** y **Rutas**. Esta página trata la pestaña Ubicaciones. La pestaña Rutas se describe en [Rutas de traslado](./transfer-routes.md).

:::note Actualización
La entrada de menú independiente **Rutas de traslado** ya no existe. Un marcador o enlace antiguo a ella abre la pestaña **Rutas** de esta pantalla.
:::

---

## 📍 La pestaña Ubicaciones

Encima de la lista hay tres tarjetas: el número de ubicaciones (con cuántas están abiertas al alquiler y cuántas a transferencias), el número de rutas y la fecha de la última reserva de transferencia.

Puedes buscar en la lista por nombre y filtrarla por tipo, ciudad y servicio (alquiler o transferencia). Cada fila muestra la ciudad de la ubicación, su tipo, los servicios para los que está abierta, el número de rutas que empiezan o terminan en ella y su orden. Selecciona el recuento de rutas para abrir la pestaña Rutas filtrada por esa ubicación.

---

## ➕ Añadir o editar una ubicación

Usa el formulario situado junto a la lista (en un móvil se pliega encima de la lista). Tiene estos campos:

- **Nombre:** Lo que ve el cliente, por ejemplo "Aeropuerto de Dalaman".
- **Ciudad:** Elige la ciudad de la lista. Los vendedores solo ven las ubicaciones y rutas de su propia ciudad.
- **Tipo:** Aeropuerto, Hotel, Puerto / Crucero, Estación de tren / autobús, Centro urbano, Hospital / Clínica, o uno de tus propios tipos (consulta [Ajustes de transferencia](../02-core-configuration/transfer-settings.md)). Una transferencia que empieza en una ubicación de tipo **Aeropuerto** obtiene las funciones de [recogida en el aeropuerto](./vip-transfer.md#airport-pickup).
- **Orden:** Los números más bajos aparecen primero en las listas.
- **Dónde se muestra:** Marca **Búsquedas de alquiler de coches** si el lugar puede ser un punto de recogida y devolución para alquileres, y **Búsquedas de traslado** si puede ser la salida o la llegada de una ruta de transferencia. Una ubicación con la transferencia desactivada no puede usarse en una ruta nueva. Una ruta que ya la utiliza se mantiene, se marca como "Ubicación cerrada a traslados" y deja de mostrarse en las búsquedas.
- **Información para los visitantes (opcional)** (desde Pro 6.10.0): **Dirección**, **Teléfono**, **Horario** y **Posición en el mapa**. Para la posición, haz clic con el botón derecho sobre el lugar en un mapa, copia los dos números y pégalos. Un tema que lo admita muestra esta información a los visitantes.

Una ubicación nueva no aparece en las búsquedas de transferencia hasta que la vinculas a una ruta.

---

![Pestaña Ubicaciones](/img/docs/screens/locations-tab.webp)

*Ubicaciones > pestaña Ubicaciones: tarjetas, filtros, lista de ubicaciones y formulario*

---

## 🗑️ Borrar una ubicación

Una ubicación que todavía está en uso no se puede borrar: su botón **Borrar** está desactivado y el servidor también rechaza la solicitud. Una ubicación está en uso cuando cualquiera de estos elementos apunta a ella:

- una ruta (como salida o llegada),
- la ubicación de alquiler de un vehículo,
- las ubicaciones de transferencia de un vehículo,
- la ubicación de un vendedor,
- una reserva de transferencia, incluidas las pasadas,
- el ajuste de ubicación de alquiler predeterminada.

Si se rechaza un borrado, el mensaje indica qué está usando la ubicación. Si ya no necesitas el lugar, desactiva en su lugar **Búsquedas de alquiler de coches** y **Búsquedas de traslado** para él.

---

## 🚘 Asignación de vehículos

Un vehículo está vinculado a una ubicación mediante su ubicación de alquiler. Cuando un cliente elige una ubicación, solo se muestran los vehículos que dan servicio en ella.

---

## 🗺️ Conexión con transferencias

Las ubicaciones son los puntos de salida y llegada de las rutas de transferencia VIP. No se puede crear una ruta hasta que sus lugares existan aquí y estén abiertos a transferencias.

### Jerarquía ciudad → punto

Cada ubicación tiene una **ciudad**. Esto mantiene a los vendedores en su propia zona:
- **Administrador:** Ve y edita todas las ubicaciones y rutas.
- **Vendedor:** Solo ve las ubicaciones de su propia ciudad. El formulario de envío de vehículos solo muestra ubicaciones y rutas de esa ciudad.
- **Búsqueda:** La búsqueda por rutas muestra al cliente solo los vehículos activos de la ciudad correspondiente.

---

### Resumen de la sección
- **Define tus puntos** en la pestaña Ubicaciones y luego conéctalos con rutas en la pestaña Rutas.
- **Dónde se muestra** decide si un lugar se usa para alquileres, transferencias o ambos.
- **Una ubicación en uso no se puede borrar;** desactívala en su lugar.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Dirección, teléfono, horario y posición en el mapa para los visitantes. |
| 01.12.2026 | Pro 6.7.0 | Ubicaciones y Rutas forman una sola pantalla con dos pestañas; una ubicación en uso no se puede borrar; se han eliminado de esta página los campos que el formulario no tiene. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 26.03.2026 | 4.23.0 | Se ha añadido la documentación del campo Ciudad y de la jerarquía Ciudad→Punto. |
| 19.03.2026 | 4.21.2 | Se ha creado la guía de uso de la gestión de ubicaciones. |
