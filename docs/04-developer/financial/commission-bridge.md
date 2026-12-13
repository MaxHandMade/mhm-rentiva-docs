---
id: commission-bridge
title: WooCommerce Commission Bridge
sidebar_label: Commission Bridge
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes how the `CommissionBridge` component manages the data flow between WooCommerce orders and the MHM Rentiva financial core (Ledger).
:::

# 🌉 WooCommerce Commission Bridge

`CommissionBridge` acts as a translator between the e-commerce layer (WooCommerce) and the financial recording layer (Ledger). It listens to order events and converts them into financial Ledger entries.

## 🚀 Trigger Events (Hooks)

The bridge operates by monitoring the following critical WooCommerce events:

- **`woocommerce_payment_complete`**: Fired when payment is successfully completed.
- **`woocommerce_order_status_processing`**: Fired when an order moves to Processing. The commission is written here, as soon as the money is there.
- **`woocommerce_order_status_completed`**: Fired when an order is marked complete, manually or automatically.
- **`woocommerce_order_status_changed`**: Used to hold a credit when a paid order stops being paid.
- **`woocommerce_order_refunded`**: Used to create a Reverse Entry for refund operations.

### When the commission is written

A credit is written for **every paid order** of a booking on a vendor's vehicle (deposit, remainder, price change), each with its own UUID, when the order is Processing, Completed or Refunded. Payment methods listed in the filter `mhmrentiva_pro_unpaid_processing_methods` (default `array( 'cod' )`, cash on delivery) reach Processing before the money is taken, so their commission is written only when the order is **Completed**.

### Held credits

If a paid order moves to `cancelled`, `on-hold`, `pending` or `failed` without a full refund, no reversal row is written. The credit's ledger status becomes `held`, which no balance, pending figure, earnings total or payout counts, and the clearing job skips. An administrator notice (**Release the commission**, **Refund the order**, **Open the order**) decides it; a full refund through WooCommerce releases the hold once its refund rows cancel the credit. An order that holds a booking paid online together with other items cannot be attributed: no credit is written and the notice offers **Close without commission**.

---

## 🔄 Financial Processing Flow

When an order is paid, the system follows these steps:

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

## 🛠️ Key Features and Logic

### 1. Idempotency (Duplicate Entry Prevention)
A unique **UUID** in the format `pay_cmp_{order_id}_{booking_id}` is generated for each entry. Even if WooCommerce fires the same event multiple times, the `Ledger` class prevents duplicate entries thanks to this UUID.

### 2. Refund and Reverse Entry Handling
When an order is refunded (`on_order_refunded`), instead of deleting the existing entry, the system creates a new **Refund Entry** with opposite values (`-` balance). This is required for financial audit trail integrity.

### 3. Metric Synchronization
As soon as a financial entry is written to the Ledger, `MetricCacheManager` is triggered so that Vendor- and Vehicle-based performance charts are updated immediately.

---

## 📋 Data Mapping

| WooCommerce Field | Ledger Field | Description |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Indicates the source is a WC order. |
| `order_total` | `gross_amount` | Total amount including tax. |
| `currency` | `currency` | Currency of the order. |
| `_mhmrentiva_booking_id` | `reference_id` | MHM Rentiva booking reference. |

## Section Summary
- `CommissionBridge` converts WooCommerce events into financial Transaction structures.
- **Reverse entry logic** prevents data deletion.
- **UUID** usage ensures data consistency (idempotency).

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Commission written at Processing for every paid order; held credits. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Page updated with Refund logic and Idempotency details. |
