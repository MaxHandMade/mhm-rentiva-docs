---
id: commission-bridge
title: "Puente de comisiones de WooCommerce"
sidebar_label: "Puente de comisiones"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe cómo el componente `CommissionBridge` gestiona el flujo de datos entre los pedidos de WooCommerce y el núcleo financiero de MHM Rentiva (Ledger).
:::

# 🌉 Puente de comisiones de WooCommerce

`CommissionBridge` actúa como traductor entre la capa de comercio electrónico (WooCommerce) y la capa de registro financiero (Ledger). Escucha los eventos de los pedidos y los convierte en asientos financieros del Ledger.

## 🚀 Eventos desencadenantes (hooks)

El puente funciona supervisando los siguientes eventos críticos de WooCommerce:

- **`woocommerce_payment_complete`**: se dispara cuando el pago se completa correctamente.
- **`woocommerce_order_status_processing`**: se dispara cuando un pedido pasa a Procesando. La comisión se registra aquí, en cuanto el dinero está disponible.
- **`woocommerce_order_status_completed`**: se dispara cuando un pedido se marca como completado, de forma manual o automática.
- **`woocommerce_order_status_changed`**: se usa para retener un abono cuando un pedido pagado deja de estar pagado.
- **`woocommerce_order_refunded`**: se usa para crear un asiento inverso en las operaciones de reembolso.

### Cuándo se registra la comisión

Se registra un abono por **cada pedido pagado** de una reserva de un vehículo de un vendedor (anticipo, importe restante, cambio de precio), cada uno con su propio UUID, cuando el pedido está en Procesando, Completado o Reembolsado. Los métodos de pago incluidos en el filtro `mhmrentiva_pro_unpaid_processing_methods` (por defecto `array( 'cod' )`, contra reembolso) llegan a Procesando antes de que se cobre el dinero, por lo que su comisión solo se registra cuando el pedido está **Completado**.

### Abonos retenidos

Si un pedido pagado pasa a `cancelled`, `on-hold`, `pending` o `failed` sin un reembolso total, no se registra ninguna fila de reversión. El estado del abono en el Ledger pasa a ser `held`, que no cuenta en ningún saldo, cifra pendiente, total de ganancias ni pago al proveedor, y que el proceso de liquidación omite. Un aviso para el administrador (**Liberar la comisión**, **Reembolsar el pedido**, **Abrir el pedido**) decide qué hacer; un reembolso total a través de WooCommerce libera la retención en cuanto sus filas de reembolso anulan el abono. Un pedido que contiene una reserva pagada en línea junto con otros artículos no puede atribuirse: no se registra ningún abono y el aviso ofrece **Cerrar sin comisión**.

---

## 🔄 Flujo de procesamiento financiero

Cuando se paga un pedido, el sistema sigue estos pasos:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Características y lógica principales

### 1. Idempotencia (prevención de asientos duplicados)
Se genera un **UUID** único con el formato `pay_cmp_{order_id}_{booking_id}` para cada asiento. Aunque WooCommerce dispare el mismo evento varias veces, la clase `Ledger` evita los asientos duplicados gracias a este UUID.

### 2. Gestión de reembolsos y asientos inversos
Cuando se reembolsa un pedido (`on_order_refunded`), en lugar de eliminar el asiento existente, el sistema crea un nuevo **asiento de reembolso** con valores opuestos (saldo `-`). Esto es necesario para mantener la integridad del registro de auditoría financiera.

### 3. Sincronización de métricas
En cuanto se escribe un asiento financiero en el Ledger, se dispara `MetricCacheManager` para que los gráficos de rendimiento por vendedor y por vehículo se actualicen de inmediato.

---

## 📋 Correspondencia de datos

| Campo de WooCommerce | Campo del Ledger | Descripción |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Indica que el origen es un pedido de WC. |
| `order_total` | `gross_amount` | Importe total con impuestos incluidos. |
| `currency` | `currency` | Moneda del pedido. |
| `_mhmrentiva_booking_id` | `reference_id` | Referencia de la reserva de MHM Rentiva. |

## Resumen de la sección
- `CommissionBridge` convierte los eventos de WooCommerce en estructuras financieras de transacción.
- La **lógica de asientos inversos** evita la eliminación de datos.
- El uso de **UUID** garantiza la coherencia de los datos (idempotencia).

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Comisión registrada en Procesando para cada pedido pagado; abonos retenidos. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Página actualizada con la lógica de reembolsos y los detalles de idempotencia. |
