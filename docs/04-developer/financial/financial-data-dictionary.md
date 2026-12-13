---
id: financial-data-dictionary
title: Financial Data Dictionary
sidebar_label: Financial Data Dictionary
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page is the standard reference documentation for all keywords, database fields, and technical definitions used in the MHM Rentiva financial module.
:::

# 📖 Financial Data Dictionary

Financial data in the MHM Rentiva ecosystem is stored across three main layers: **Global Settings (Options)**, **User Information (User Meta)**, and **Transaction Details (Payout/Booking Meta)**.

## ⚙️ Global Settings (Options)
System-wide financial configurations stored in the `wp_options` table:

| Key | Type | Description |
| :--- | :--- | :--- |
| `mhmrentiva_min_payout_amount` | `float` | Minimum balance a vendor must have to request a Payout. |
| `mhmrentiva_global_payout_freeze` | `bool` | Emergency switch that halts all Payouts system-wide. |
| `mhmrentiva_payout_webhook_secret`| `string` | HMAC-signed secret key used for Payout notifications. |
| `mhmrentiva_commission_tiers` | `json` | Threshold values that determine discount rates based on sales volume. |

---

## 👤 Vendor Financial Data (User Meta)
Data stored per vendor in the `wp_usermeta` table:

| Key | Type | Description |
| :--- | :--- | :--- |
| `_mhmrentiva_vendor_commission_rate` | `float` | Fixed commission rate defined specifically for this vendor (Override). |
| `_mhmrentiva_vendor_payout_freeze` | `bool` | Block status that prevents only this vendor from receiving Payouts. |
| `_mhmrentiva_vendor_tier_id` | `string` | The performance tier the vendor currently belongs to. |

---

## 💰 Payout Data (Post Meta)
Metadata stored under the `mhmrentiva_payout` post type:

| Key | Type | Description |
| :--- | :--- | :--- |
| `_mhmrentiva_payout_amount` | `float` | Net amount requested or paid. |
| `_mhmrentiva_payout_status` | `string` | Status: `pending`, `processing`, `completed`, `rejected`. |
| `_mhmrentiva_payout_external_ref` | `string` | Reference number from the bank or payment gateway (Stripe, etc.). |
| `_mhmrentiva_payout_rejection_reason` | `string` | Explanation text entered for rejected requests. |

---

## 🔑 Capabilities
WordPress capabilities required to manage financial operations:

- **`mhmrentiva_approve_payout`**: Permission to approve Payout requests.
- **`mhmrentiva_freeze_payout`**: Permission to freeze/block Payouts.
- **`mhmrentiva_view_financial_audit`**: Permission to view audit logs and Ledger details.

---

## 🔄 Data Relationship Map

```mermaid
graph LR
    U[User Meta] -- overrides --> P[Policy]
    O[Options] -- defines --> P
    P -- resolves --> C[Commission]
    C -- records --> L[Ledger]
    L -- sums to --> PM[Payout Meta]
```

## Section Summary
- All financial keys are stored with the `_mhmrentiva_` prefix (private meta).
- Critical operations (e.g., `payout_status`) can only be changed by authorized (Capabilities) users.
- For fields in the Ledger table, see the [Ledger Model](./financial-ledger-model) page.

## Changelog
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Page updated to reflect the plugin's current Meta and Option keys. |
