---
id: transfer-routes
title: "Rutas de transferencia y gestión de rutas"
sidebar_label: "Rutas de transferencia"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto con Lite, además de una licencia válida.
Consulta [Ediciones — Lite vs Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Las rutas son las conexiones entre dos lugares, con el precio de recorrerlas. Las gestionas en la pestaña **Rutas** de la pantalla de ubicaciones: **MHM Rentiva > Ubicaciones** y, después, **Rutas**.

Ya no existe una entrada de menú independiente para las rutas de transferencia. Un marcador antiguo que apunte a ella abre la pestaña Rutas. Los lugares que conecta una ruta se definen en la otra pestaña; consulta [Gestión de ubicaciones](./locations.md).

---

## La pestaña Rutas

Encima de la lista hay tres tarjetas: el número de rutas (y cuántas están en el escaparate), cuántas rutas tienen vehículos asignados (y cuántos vehículos) y cuántas rutas tienen precio por kilómetro (y cuántas tienen un precio fijo).

Puedes buscar en la lista y filtrarla por ubicación o por escaparate. Un filtro de ubicación elegido desde la pestaña Ubicaciones aparece como «Ubicación: …» con un enlace para quitarlo. Cada fila muestra la ruta, su distancia y duración, el precio, el tope del vendedor y el número de vehículos. Selecciona el recuento de vehículos para ver la lista de vehículos que ofrecen la ruta.

Una ruta cuya ubicación de salida o de llegada se haya cerrado después a las transferencias permanece en la lista, marcada como «Ubicación cerrada a traslados», y no aparece en las búsquedas.

---

## Añadir o editar una ruta

Usa el formulario que hay junto a la lista. Una ruta tiene estos campos:

- **Salida** y **Llegada:** Solo se muestran las ubicaciones abiertas a transferencias.
- **Distancia (km)** y **Duración (min):** Ambos deben ser mayores que cero.
- **Tarificación:** **Precio fijo** o **Por kilómetro**.
- **Precio:** El precio fijo o el precio por km.
- **Mínimo del vendedor** (precio fijo) o **Precio mínimo** (por kilómetro): El precio más bajo que puede pedir un vendedor. Déjalo vacío para no fijar mínimo. En una ruta por kilómetro, también es lo mínimo que paga un cliente.
- **Tope del vendedor:** El precio más alto que puede pedir un vendedor en esta ruta. Déjalo vacío para no fijar tope. No puede ser inferior al precio ni al mínimo.
- **Escaparate:** Muestra la ruta en primer lugar en la sección de [rutas populares](./shortcodes/popular-routes.md).
- **Añadir también la vuelta** (solo rutas nuevas): Crea también la ruta de la llegada a la salida con la misma distancia, duración y precios. No está disponible cuando ya existe una ruta de vuelta. Si no se puede añadir la vuelta, no se guarda ninguna de las dos rutas.

En una ruta por kilómetro, el formulario muestra una vista previa, como «12 km × 1.50 = 18.00. El cliente ve 18.00.», y te avisa cuando se aplica en su lugar el precio mínimo.

Una ruta debe tener un precio. Un precio vacío se rechaza, así que una ruta ya no puede quedar gratuita por accidente. Un precio de 0 que escribas tú mismo se conserva.

### Reglas que aplica el formulario

- La salida y la llegada deben ser lugares distintos.
- Se rechaza una segunda ruta entre los mismos dos lugares en el mismo sentido. La vuelta es una ruta independiente.
- El tope del vendedor no puede ser inferior al precio ni al precio mínimo.

---

![Pestaña Rutas](/img/docs/screens/routes-tab.webp)

*Pestaña Rutas: formulario de ruta con precio por kilómetro, su vista previa y "Añadir también la vuelta"*

![Pestaña Rutas con la lista de vehículos abierta](/img/docs/screens/routes-vehicle-list.webp)

*Pestaña Rutas: lista de vehículos de una ruta abierta desde la columna Vehículo*

---

## Borrar una ruta

No se puede borrar una ruta que algunos vehículos todavía ofrecen o tarifican. **Borrar** está desactivado y el servidor rechaza la solicitud. Quita primero la ruta de las rutas de transferencia del vehículo; el recuento de vehículos de la fila muestra la lista de vehículos.

---

## Precios del vendedor

En una configuración multivendedor, cada vendedor fija su propio precio para las rutas que cubre, dentro del rango que hayas definido:

- Tú fijas el precio, el **Mínimo del vendedor** y el **Tope del vendedor** al crear la ruta.
- El vendedor introduce un precio dentro de ese rango en el formulario de envío de vehículos.
- La búsqueda de transferencias usa el precio del vendedor. Si el vendedor no ha fijado ninguno, usa el precio de la ruta.

---

## Búsqueda de transferencias

Cuando un cliente realiza una búsqueda, se localizan las rutas que coinciden con la salida y la llegada elegidas, y los vehículos asignados a esas rutas se filtran por capacidad de pasajeros y de equipaje. Se pueden comparar los precios de distintos vendedores para la misma ruta. La búsqueda en sí se describe en [Transferencia VIP](./vip-transfer.md).

---

### Resumen de la sección
- Define **rutas** entre lugares abiertos a transferencias.
- Elige un **precio fijo** o un **precio por kilómetro**, y un rango para el vendedor.
- Usa **Añadir también la vuelta** para crear ambos sentidos a la vez.
- No se puede borrar una ruta que ofrece un vehículo.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Las rutas se trasladan a la pestaña Rutas de la pantalla de ubicaciones; se añaden la vuelta, la vista previa por kilómetro y la lista de vehículos; no se puede borrar una ruta en uso; se rechazan las rutas con el mismo lugar y las duplicadas; se rechaza un precio vacío. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 26.03.2026 | 4.23.0 | Se añaden el modelo de precios del vendedor, max_price, el motor de búsqueda basado en rutas y la jerarquía Ciudad-a-Punto. |
| 19.03.2026 | 4.21.2 | Se crea la guía de uso de las rutas de transferencia (gestión de rutas). |
