---
id: export
title: Export
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

The Export screen writes your rental data to a file for analysis, accounting or backup. Open it from **MHM Rentiva > Export**, or from the **Export** button at the top right of the bookings list.

:::info Who can export
Only users with the **manage options** permission (administrators) can open the screen, download a file or use its REST routes. A role that has only the WordPress "export" permission is refused with a 403 error.
:::

---

## Choose what to export

Three tabs, each with the number of records it holds:

1. **Bookings:** the booking records with customer, vehicle and payment details.
2. **Vehicles:** the vehicle inventory, its specifications and prices.
3. **App logs:** the application log records.

The tab you choose is kept in the page address.

![Export screen](/img/docs/screens/export-screen.webp)

*Export: tabs, filters, preview, the file box and the export history*

---

## Filters

The **Which bookings / Which vehicles / Which records** box narrows the file. An empty filter takes every record.

| Tab | Filters |
| :--- | :--- |
| **Bookings** | **Created in** (Any time, Today, Yesterday, Last 7 days, Last 30 days, This month, Last month, This year, Last year, or Custom range with a start and an end date), **Booking status**, **Payment status**, **Payment method** |
| **Vehicles** | **Category**, **Publication status** (Published or Any status), **Owner** (All owners, This site or Vendors) |
| **App logs** | **Created in** |

The date filter works on the day the record was created, in your site's time zone. A start date after the end date is refused before anything is sent. On a phone the filter box can be folded.

## Preview

**Preview** shows how many records match and a sample of five rows (a booking sample carries no contact details). Changing any filter clears the preview, so an old count never sits next to new filters.

If nothing matches, the screen says so (for bookings it also tells you when the first confirmed booking was made) and the download button reads **Nothing to download**. An empty file is never downloaded; if you submit an empty selection anyway, you return to the screen with a notice.

## The file box

- **Format:** **CSV** (opens in Excel, Numbers and Google Sheets) or **JSON** (for moving the data into another system).
- **Columns in the file:** the list of columns the file will have.
- **Download:** the button shows how many records the file holds, once you have a preview.

### CSV files

- UTF-8 with a byte order mark, so Excel reads accented letters correctly.
- **Headers are in the site language.** Dates and times are in your **site's time**, written like `2026-11-30 14:30`. Amounts have two decimals; IDs and amounts stay numbers.
- Booking files contain: ID, Created, Status, Payment status, Gateway, Vehicle, Pick-up, Return, Pick-up place, Return place, Vehicle location (today), Total, Paid amount, Currency, Customer name, Customer email and Customer phone. The pick-up and return **places** are filled for transfer bookings only. **Vehicle location (today)** is the vehicle's rental location today, not at the time of the booking, and is empty for transfers.
- **Formula escape:** a cell a spreadsheet could run as a formula (it starts with `=`, `+`, `-` or `@`, with or without invisible characters before it) gets a `'` in front, so it opens as plain text. The same check runs after a `;`, `,`, tab, `|` or line break inside a cell, because spreadsheets in some languages (such as Turkish and German) split a CSV file at `;`. This applies to every CSV and XLS file Pro writes: exports, report files and the payout CSV.

### JSON files

- Field names are English and fixed. Dates are ISO 8601 with your site's offset; numbers are numbers.
- A JSON export is not cut at 50 rows, and its record count equals the preview.

:::caution Deprecated JSON keys, removed in 7.0
Booking and log JSON files still carry the old `date` key (and, for bookings, the old `contact` block) next to the new `created` and `customer_name`, `customer_email`, `customer_phone` keys. The old keys are removed in 7.0; read the new ones.
:::

---

## History

Every file you download is added to the **History** table: its date, the record type, the format, the number of rows and the user. The table keeps the **last 50** exports. **Delete** removes an entry from the history only; the file itself is not deleted.

---

## For developers

Routes under `/wp-json/mhm-rentiva/v1/admin/export/` (all require `manage_options`):

- `GET history` returns the history.
- `DELETE {id}` removes one history entry.
- `POST preview` returns the record count and a five-row sample for the selected type and filters.

The file itself is a plain form POST to `admin-post.php` (action `mhmrentiva_export`) with a nonce.

---

### Section Summary
- Export Bookings, Vehicles or App logs as CSV or JSON, with filters and a preview.
- Only administrators (manage options) can export; every spreadsheet file escapes formulas.
- Empty selections download nothing; the history keeps the last 50 exports.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Export rebuilt: Bookings, Vehicles and App logs tabs, filters, preview, file box, history of the last 50 exports. Manage options permission required. CSV dates in site time, new booking columns, headers in the site language, JSON fixes, formula escape in every CSV and XLS file. Export button on the bookings list. |
| 12.05.2026 | 4.52.0 | Full React SPA migration. Live record preview, REST-backed export history with per-entry delete, preserved admin-post.php CSV download. ~780 lines of legacy PHP render removed. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 26.03.2026 | 4.23.0 | 4 critical export bugs fixed (post_type, record count, history deletion, PHP 8 type error). |
| 19.03.2026 | 4.21.2 | Export modules, filter options, and export history explained against the real interface. |
| 26.02.2026 | 4.21.0 | Initial version created. |