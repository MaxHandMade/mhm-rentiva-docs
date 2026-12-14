---
id: additional-services-usage
title: "Gestión de servicios adicionales"
sidebar_label: "Servicios adicionales"
sidebar_position: 9
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Los servicios adicionales son el área de gestión en la que defines productos que aportan un valor extra a las reservas de alquiler de vehículos (silla de bebé, GPS, seguro a todo riesgo, equipaje en puerto, etc.). Accede a esta sección desde **MHM Rentiva > Servicios adicionales**.

Estos servicios se suman al total de la reserva y mejoran la eficiencia operativa.

---

## 🧺 Crear un nuevo servicio adicional

Al añadir un producto o servicio, se configuran los siguientes parámetros:

- **Nombre del servicio:** el nombre que ve el cliente en el carrito (p. ej., Silla de bebé).
- **Descripción:** información detallada sobre el producto y sus condiciones de uso.
- **Precios:**
    - **Precio diario:** se cobra por cada día de alquiler (p. ej., 50 $ / día).
    - **Precio fijo:** se cobra una sola vez por reserva (p. ej., paquete de seguro de 500 $).
- **Servicio obligatorio:** si está marcado, el cliente no puede completar una reserva sin este servicio (p. ej., seguro estándar).
- **Cantidad máxima:** cuántas unidades se pueden seleccionar para un mismo vehículo (p. ej., máx. 2 sillas de bebé). También se aplica a los servicios adicionales de transferencia: el selector de transferencia permite al cliente elegir hasta esa cantidad.

---

### 🖼️ IMAGEN: GESTIÓN DE SERVICIOS ADICIONALES
*(Lista de servicios adicionales y ajustes de precios)*

---

## 🚘 Compatibilidad con vehículos (asignación)

Puede que no todos los servicios sean adecuados para todos los vehículos.
- **Específico del vehículo:** puedes definir un servicio de equipaje para 8–9 personas exclusivamente para el grupo «Minibús».
- **Asignación global:** algunos servicios (p. ej., permiso de salida internacional) se aplican automáticamente a toda la flota.

---

## 🛒 Selección del cliente y gestión del carrito

El cliente ve estos servicios como una lista en la página de detalles del vehículo o en el paso de pago.
- **Cálculo en tiempo real:** al seleccionar un servicio adicional, el importe total se actualiza al instante mediante Ajax.
- **Resumen:** los servicios adicionales seleccionados se desglosan tanto en el correo electrónico del cliente como en el registro de la reserva en el panel de administración.

---

---

## 🆕 v4.36.0 — Contexto y tipo de precio

A partir de la v4.36.0, cada servicio adicional tiene dos campos nuevos en la pantalla de edición:

### Contexto (taxonomía `mhmrentiva_addon_context`)

Una metabox de botones de opción en el panel lateral con tres opciones:

| Contexto | Significado |
| :--- | :--- |
| **Solo alquiler** | Se muestra solo en el flujo de reserva de alquiler |
| **Solo traslado** | Se muestra solo en el flujo de reserva de transferencia (selector modal) |
| **Ambos** | Se muestra en ambos flujos |

(Pro) Bajo el cuadro **Contextos**, la pantalla de edición del servicio adicional también incluye la opción **Silla infantil: en un traslado con niños, viene marcada de antemano**. Cuando está activada, el servicio adicional aparece marcado de antemano en una transferencia con niños y el cliente puede desmarcarlo. **Nota para el cliente** es el texto que se muestra junto a ella; déjalo vacío para mostrar la nota predeterminada sobre sillas infantiles.

- **Predeterminado:** `Rental only` (los servicios adicionales existentes se migran automáticamente a este valor al actualizar)
- **Dónde lo ve el cliente:**
    - Alquiler: las casillas existentes en el formulario de reserva. En un móvil, un servicio adicional con cantidad (una silla infantil, por ejemplo) mantiene su nombre en una sola línea, y el selector de cantidad pasa a una segunda línea cuando la fila es estrecha.
    - Transferencia: un aviso «+ N servicios adicionales disponibles» sobre el botón «Añadir al carrito» en cada tarjeta de resultados de búsqueda; al hacer clic en el botón se abre un selector modal

La **Nota para el cliente** de la silla infantil conserva las barras invertidas al guardarse; por ejemplo, `Isofix\Grupo 1` queda tal como se escribe (desde Pro 6.8.1).

### Tipo de precio (post meta `_mhmrentiva_addon_pricing_type`)

Un campo desplegable en la metabox principal con tres opciones:

| Tipo | Cálculo | Válido en |
| :--- | :--- | :--- |
| **Por reserva (importe fijo)** | `mhmrentiva_addon_price` (tarifa plana) | Ambos contextos |
| **Por día** | `addon_price × rental_days` | Alquiler |
| **Por pasajero** | `addon_price × (adults + children)` | Transferencia |

- **Predeterminado:** `Per booking (fixed)` (los servicios adicionales existentes se migran automáticamente)
- **Interfaz de administración dinámica:** al cambiar el botón de opción de Contexto, el desplegable de Tipo de precio desactiva las opciones incompatibles con el sufijo `(incompatible with context)`. Funciona con JS, así que no hace falta guardar para ver la vista previa.
- **Protección en el servidor:** si, por algún motivo, se elude el JS y se guarda una combinación no válida (p. ej., `Rental only` + `Per passenger`), el servidor restablece el tipo de precio a `Per booking` y muestra un aviso en la administración.

### Vista previa del modal de transferencia

Cuando un cliente hace clic en «Añadir al carrito» en un resultado de búsqueda de transferencia y existe al menos un servicio adicional con contexto de transferencia:

```
┌─ Modal ──────────────────────────────────┐
│ Add-ons for your VIP transfer            │
│ İstanbul Havalimanı ➝ Taksim Ofis        │
├──────────────────────────────────────────┤
│ ☑ Welcome Banner (required)  +30 ₺       │
│ ☐ Child Seat                  +25 ₺      │
│ ☐ VIP Assistant   +15 ₺ × 3 yolcu = 45 ₺ │
├──────────────────────────────────────────┤
│ Vehicle 280 ₺ + add-ons 95 ₺ = 375 ₺     │
│           [ Cancel ]   [ Add to cart ]   │
└──────────────────────────────────────────┘
```

- Los servicios adicionales obligatorios aparecen arriba, marcados de antemano y bloqueados.
- El total se actualiza en directo a medida que el cliente marca o desmarca casillas.
- «Cancelar» cierra sin enviar nada; «Añadir al carrito» envía la selección junto con los datos de transferencia existentes.
- Si no hay ningún servicio adicional configurado con contexto de transferencia, el modal no se muestra y el comportamiento existente de añadir directamente se mantiene intacto.

### Migración

En el primer `init` tras actualizar a la v4.36.0, a cada registro `vehicle_addon` heredado se le asigna automáticamente:
- `addon_context = rental`
- `_mhmrentiva_addon_pricing_type = per_booking`

Esto es **idempotente**: un cambio manual del operador (cambiar el contexto a `transfer` o el tipo de precio a `per_day`) nunca se sobrescribe en los arranques posteriores. La migración está controlada por un indicador de opción interno.

### Sin límite de servicios adicionales

Lite **no tiene límite en el número de servicios adicionales**. Publica tantos como necesites; Pro no cambia esto.

---

### Resumen de la sección
- Ofrece una amplia variedad de servicios para crear **canales de ingresos adicionales**.
- Cubre tus costes con **estrategias de precios** (diario / fijo / por reserva / por pasajero).
- Usa la **presentación específica por vehículo** y la **segmentación por contexto** para mostrar los servicios adicionales adecuados en el flujo adecuado.
- Los clientes de transferencia ven un **selector modal** centrado, con totales en directo que tienen en cuenta los multiplicadores.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | La nota de la silla infantil conserva las barras invertidas al guardarse. |
| 01.12.2026 | 6.5.0 | Diseño en móvil de un servicio adicional con cantidad. |
| 09.11.2026 | 6.3.1 | Corrección: se eliminó la nota «Lite limita a 4 servicios adicionales publicados». Lite no tiene límite de servicios adicionales. |
| 29.04.2026 | 4.36.0 | Se añadieron la taxonomía `mhmrentiva_addon_context` (alquiler / transferencia / ambos) y `_mhmrentiva_addon_pricing_type` (per_booking / per_day / per_passenger). Selector modal de transferencia con total en directo. Migración idempotente de datos. |
| 19.03.2026 | 4.21.2 | Se creó la guía de uso de servicios adicionales. |
