---
id: payout-csv-exporter
title: Payout CSV Exporter (Reporting)
sidebar_label: Payout CSV Exporter
sidebar_position: 13
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the technical operation and data security rules of the `PayoutCsvExporter` component, which enables bulk export of financial Payout records.
:::

# 📊 Payout CSV Exporter

`PayoutCsvExporter` is a utility class used by administrators to audit Payout history or retrieve bulk data for bank integrations. It streams data directly to the browser without loading it into memory, ensuring high performance.

---

## 🛠️ Technical Operation

### 1. Access and Security
The export operation runs through a standard WordPress `admin_post` hook:
- **Endpoint:** `/wp-admin/admin-post.php?action=mhmrentiva_export_payouts`
- **Capability Check:** Only users with `manage_options` (Administrator) capability can access this.
- **Nonce Verification:** The validity of the request is verified via a **WP Nonce** keyed with `mhmrentiva_export_payouts`.

### 2. Data Format (Excel Compatibility)
The system uses **UTF-8 with BOM (Byte Order Mark)** to ensure CSV files open correctly in Excel:
- **BOM:** The `\xEF\xBB\xBF` character sequence is prepended to the file.
- **Delimiter:** Standard comma (`,`) is used as the delimiter.
- **Formula escape:** Every cell goes through the same rule as the other Pro exports (`CsvCell`). A cell that starts with `=`, `+`, `-` or `@` (also after invisible characters, or after a `;`, `,`, tab, `|` or line break inside the cell) gets a `'` in front, so a spreadsheet opens it as text. Vendor names are the kind of value this protects.

---

## 📋 CSV Column Structure (Mapping)

The columns in the exported file and their sources are as follows:

| Column Name | Data Source | Description |
| :--- | :--- | :--- |
| `Payout ID` | `Post ID` | System-assigned unique identifier. |
| `Vendor Name` | `WP_User` Display Name | Full name of the vendor being paid. |
| `Amount` | `_mhmrentiva_payout_amount` | Payout amount (Decimal format). |
| `Currency` | WC Currency | WooCommerce base currency. |
| `CPT Status` | `post_status` | WordPress-side status (Pending, Approved, etc.). |
| `Processor Status`| `_mhmrentiva_payout_status` | Status code returned from the payment processor (n/a if pending). |
| `Requested At` | `post_date_gmt` | UTC timestamp of the request. |

---

## 🔒 Security Protocols

### PII (Personal Data) Masking
Since CSV outputs are designed for financial auditing, sensitive vendor information (IBAN, Tax ID) is not included in this export by default. This data is only accessible through the encrypted meta layer within the Payout record.

### Logging
Every export operation is recorded in the `mhmrentiva_payout_audit` table with an "export_triggered" action. Who downloaded data, and when, is traceable in the forensics system.

---

## 💡 Developer Notes

Use the following method on the PHP side to dynamically generate the export link:

```php
// Get a secure (Nonce-protected) Export URL
$export_url = \MHMRentiva\Admin\PostTypes\Payouts\PayoutCsvExporter::get_export_url();
```

## Section Summary
- `PayoutCsvExporter` uses the **Streaming** method for high data volumes.
- The entire operation is protected by **Nonce** and **Capability** checks.
- Outputs are in **Excel-Ready (UTF-8 BOM)** format.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Formula escape in every cell documented. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Page updated to reflect streaming logic and Excel BOM structure in PayoutCsvExporter. |
