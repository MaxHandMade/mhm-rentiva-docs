---
id: customers
title: Customer Management
sidebar_label: Customers
sidebar_position: 10
slug: /features-usage/customers
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info React SPA (since v4.39.0)
The Customers page was fully migrated to a **React SPA** backed by REST API in v4.39.0. Legacy `CustomersListTable.php`, `CustomersListPage.php`, `customers.js`, and related CSS files were deleted. The page now loads instantly with live search, sortable columns, a slide-in detail panel, and bulk delete — all without page reloads.
:::

Customer Management is the central section for building a loyal customer base and tracking booking history. Access the full customer database via **MHM Rentiva > Customers**.

---

## 📊 Customer Analytics (Top Metrics)

At the top of the page, four cards display the growth and activity of your customer base:

:::info No customer cap
Lite has no limit on the number of customers, so there is no limit notice on this screen.
:::

- **Total Customers:** The number of all customers in the system.
- **New This Month:** The number of customers who registered in the last 30 days.
- **Active Customers:** Customers with a booking in the last 90 days.
- **Avg. Spend:** The average amount spent per customer.

---

![Customers list with summary cards](/img/docs/screens/customers.webp)

---

## 👥 Customer List and Financial Summary

The customer table lets you measure the value (LTV - Lifetime Value) each user brings to your business:

The columns are **Customer** (name and email), **Phone**, **Bookings**, **Total Spent** and **Status** (VIP, New or Active). Use the **All / Active / New / VIP** filter above the table to narrow the list.

On a phone the page fits the screen and the table scrolls sideways inside its own box, so every column can be reached.

- **Bookings:** Total number of rental/transfer transactions completed by the customer.
- **Total Spent:** Total revenue generated from all of the customer's transactions (with currency symbol).

---

## ➕ Adding a New Customer

The manual customer registration screen is streamlined for operational speed. Click **"Add Customer"** to open the **Add New Customer** screen (an **All customers** link at the top takes you back to the list) and enter the following data:

- **Customer Name:** (Required)
- **Email:** (Required) — the unique identifier in the system.
- **Phone:** For communication purposes.
- **Address:** Basic address information for billing or delivery point identification.

---

## 🖱️ Customer Detail Slide Panel (v4.39.0+)

Click any row in the customer table to open a **slide-in detail panel** without a page reload:

- **Name, Email, Phone, Address**
- **Registered date**
- **Total Bookings** and **Total Spent**
- **First / Last Booking** dates
- Quick links: **Edit Customer**, **View Bookings**

The full customer screens (**Customer Details**, **Edit Customer** and **Add New Customer**) start with a back link: **All customers** on the details and add screens, **Back to customer details** on the edit screen.

Press **Escape** or click outside the panel to close it.

The customer name in a row opens the same panel from the keyboard: focus it with **Tab** and press **Enter** (since 6.6.1).

---

## 🔍 Live Search and Column Sorting (v4.39.0+)

- **Live search:** 300 ms debounce — no page reload.
- **Sortable columns:** **Customer**, **Bookings** and **Total Spent**. Use the button in the column header: the first click sorts largest first (descending), a second click on the same column reverses it. The sorted column is announced to screen readers.
- **Select all:** The select-all checkbox shows a dashed (mixed) mark when only some rows are selected, and selected rows are tinted light blue. Changing the sort clears the selection.
- **Bulk delete:** Select rows via checkbox, click "Delete Selected". A browser confirm guard prevents accidental deletion.
- **CSV Export:** Downloads all customers (paged) or only selected IDs. Action is processed server-side via admin-post.php. **Bookings** and **Total Spent** are written as numbers, so a spreadsheet can add them up. Any text a spreadsheet could run as a formula (it starts with =, +, - or @, also after invisible characters, full-width signs, or after a ;, ,, tab, | or line break inside the cell) gets a ' in front, so it opens as plain text. A quote can therefore appear inside a cell, for example in a phone-number list.


---

## React Components (v4.39.0+)

| Component | Purpose |
| :--- | :--- |
| `StatsCards` | Four KPI gradient cards at page top |
| `SearchBar` | Debounced live search input |
| `FilterBar` | Status / segment filter controls |
| `CustomerTable` | Sortable paginated table |
| `CustomerPanel` | Slide-in detail panel |
| `Pagination` | Page navigation controls |

**REST Endpoints:**
- `GET /wp-json/mhm-rentiva/v1/customers` — paginated, search, sort
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — detail
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — bulk delete

All endpoints require `manage_options` capability.

---

### Section Summary
- Monitor customer growth with **Analytics Cards**.
- Identify your VIP customers with the **Total Spent** column.
- View customer details instantly with the **Slide Panel** (no page reload).
- Associate all bookings with customers via the **Central Database**.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Customer rows open the detail panel from the keyboard. |
| 01.12.2026 | 6.5.0 | Customer CSV escapes formulas after separators and line breaks, with invisible leading characters and full-width signs; Bookings and Total Spent stay numbers. The details, edit and add screens have a back link. On a phone the Customers table scrolls inside its box. |
| 18.11.2026 | 6.4.0 | Customers table sorting from the column header with screen-reader announcement, mixed select-all mark and tinted selected rows documented; cards, columns and filter corrected to the current screen. |
| 09.11.2026 | 6.3.1 | Correction: the "Lite limit notice" box was removed. Lite has no customer cap and shows no limit notice. |
| 11.05.2026 | 4.39.0 | Full React SPA migration. Live search, sortable columns, slide panel, bulk delete, CSV export. Legacy PHP list table + jQuery removed. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 27.03.2026 | 4.23.0 | Lite notice position (below KPI cards) documented. |
| 19.03.2026 | 4.21.2 | Customer list, analytics cards, and registration form updated against the real interface. |
| 26.02.2026 | 4.21.0 | Initial version created. |
