---
id: reports
title: Reports
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Reports turns your bookings into figures and charts. Open it from **MHM Rentiva > Reports**. It has five tabs (Overview, Revenue, Bookings, Vehicles, Customers) and one **Period** control that applies to all of them.

:::caution Lite / Pro Difference
The **Reports** screen comes with MHM Rentiva Pro and opens when your license includes the advanced reports feature. Lite has no Reports screen; the Lite dashboard has its own stat cards, revenue chart and upcoming operations.
:::

:::info Figures can differ from 6.6.0
Several figures are now computed differently (see [How each figure is computed](#how-figures-are-computed)). For the same period, the daily average, average occupancy, rented days, vehicle revenue and new customers can differ from what 6.6.0 showed. The new figures are the correct ones.
:::

---

## The period

The **Period** control sits next to the tabs. Choose **Last 7 days**, **Last 30 days**, **Last 90 days**, **This year**, or **Custom range…** (pick **From** and **To**, then **Apply**). The screen opens on the last 90 days.

- A period is a run of calendar days of your site, **with both the first and the last day included**.
- The chosen tab and period are kept in the page address, so you can bookmark a view or share its link.
- The first card of most tabs shows the change against the **previous period**: the period of the same length just before. If nothing counted as revenue in that earlier period, the card says there is nothing to compare with instead of showing a percentage.
- If no booking was made in the period, the Overview says so, tells you when the first booking was made and offers **Back to the last 90 days**.

## The tabs

- **Overview:** Revenue, Bookings (with the completed and cancelled counts), Average occupancy and Customers cards; monthly revenue, booking status, the five best-earning vehicles and revenue by payment method. Links lead to the full report of each part.
- **Revenue:** Total revenue, Daily average, Per booking and Cancelled cards. A revenue chart you can group by **Day**, **Week** or **Month**, revenue by payment method (with each method's share) and a table of cancelled revenue by day.
- **Bookings:** Bookings, Cancellation rate, Average rental and Awaiting approval cards; bookings by status (each count opens the bookings with that status), by day of the week and by hour of the day.
- **Vehicles:** Vehicles, Average occupancy, Revenue per earning vehicle and Top earner cards; a sortable, searchable vehicle table (filter by category; bookings, rented days, occupancy, revenue) and a table by category.
- **Customers:** Customers, Rented again, Average spend and New customers cards; the biggest spenders, two groups by spend and a New / Rented again summary. The screen shows customer names only: e-mail addresses are no longer sent to the browser, and the Reports REST route does not return them.

![Reports, Overview tab](/img/docs/screens/reports-overview.webp)

*Reports > Overview: period control, summary cards and charts*

![Reports, Revenue tab](/img/docs/screens/reports-revenue.webp)

*Reports > Revenue: daily average, revenue per booking, cancelled revenue and the payment-method table*

### Charts and tables

Every chart has a text summary for screen readers, and **Show as table** under it opens the same figures as a table.

![Reports, Vehicles tab](/img/docs/screens/reports-vehicles-table.webp)

*Reports > Vehicles: the vehicle table with bookings, rented days, occupancy and revenue*

---

## How each figure is computed {#how-figures-are-computed}

Short definitions, as the plugin calculates them now.

**What counts as revenue:** the total price of bookings with the status **Confirmed** or **Completed**. Cancelled, refunded, pending and unpaid bookings are not revenue. Revenue is placed on the day the **booking was made**, not on the pick-up day.

| Figure | Definition |
| :--- | :--- |
| **Total revenue** | The sum of revenue bookings made in the period. |
| **Daily average** | Total revenue divided by **all days of the period**, including days with no revenue. (6.6.0 divided only by the days that earned.) |
| **Per booking** | Total revenue divided by the number of revenue bookings. |
| **Cancelled** | The price of cancelled bookings made in the period. It is not counted as revenue. |
| **Payment method** | The method recorded on the booking. A booking confirmed without a recorded payment path shows as **Not recorded**. |
| **Bookings** | Bookings **made** in the period, whatever their status. |
| **Cancellation rate** | Cancelled bookings divided by all bookings made in the period. |
| **Average rental** | The average length, in days, from pick-up to return. |
| **Awaiting approval** | Bookings that are Pending: waiting for your confirmation. |
| **Rented days** (per vehicle) | The days of the period during which a booking that is pending, confirmed, in progress or completed holds the vehicle. A stay is cut to the period and each started day counts, so the **last day of the period is counted**. Cancelled and refunded bookings do not hold a vehicle. |
| **Occupancy** (per vehicle) | Rented days divided by the days of the period. |
| **Average occupancy** | The average occupancy of **all published vehicles**, including those that were never rented in the period. (6.6.0 left those out.) |
| **Vehicle revenue** | Revenue of the bookings made in the period for that vehicle. The total covers every vehicle; it no longer stops at 20. |
| **Revenue per earning vehicle** | Vehicle revenue divided by the number of vehicles that earned something in the period. |
| **Top earner** | The vehicle with the most revenue in the period. |
| **Customers** | Customers, counted by e-mail address, with a revenue booking made in the period. |
| **Rented again** | The share of those customers who made **more than one** revenue booking in the period. |
| **Average spend** | Total spend divided by the number of customers. Cancelled bookings are not spend. |
| **New customers** | Customers whose **first** revenue booking ever falls in the period. (6.6.0 also counted returning customers.) One customer can be both new and rented again. |
| **Groups by spend** | **High spenders** spent 5,000 or more in the period; **Regular** spent from 1,000 up to 5,000. The amounts are in your currency and are fixed for now. |

:::note Customers tab
The totals, groups and new / rented-again counts cover every customer of the period (before Pro 6.7.2 only the 100 who spent the most). The list shows the first 50.
:::

:::info Removed
The "regional distribution" figure was always empty. It is no longer shown, and it is removed from the report data in 7.0.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGE: REPORTING AND ANALYTICS PANELS</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Section Summary
- One **Period** control drives every tab; the first card of most tabs compares with the previous period.
- Revenue means Confirmed and Completed bookings, placed on the day they were made.
- Charts have a screen-reader summary and a table form.

## For developers

The screen is a React page. Its data comes from `GET /wp-json/mhm-rentiva/v1/reports` (parameters `tab`, `start_date`, `end_date`; `manage_options` required). Each tab's `kpis` block carries the value of every card and the same figure for the `previous` period (`null` when there is nothing to compare with). The route does not return customer e-mail addresses.

---

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Counts before a noun (days, bookings, vehicles) and the minimum length message use singular and plural forms in every bundled language. |
| 03.12.2026 | Pro 6.7.2 | Customers tab figures cover every customer of the period. |
| 01.12.2026 | Pro 6.7.0 | Reports rebuilt: one period control, comparison with the previous period, charts with a table form. The definition of each figure documented; the daily average, average occupancy, last day, vehicle revenue total and new customers corrected. |
| 09.11.2026 | 6.3.1 | Correction: the Lite / Pro note now says what is true: the Reports screen is a Pro module; the dashboard's revenue chart and upcoming operations are in Lite. |
| 12.05.2026 | 4.49.0 | Date filter vertical stack mobile fix (782px breakpoint). |
| 11.05.2026 | 4.48.0 | Stats grid 2-column mobile layout. |
| 06.05.2026 | 4.37.x | Full React SPA migration with Chart.js. 9 legacy PHP/JS files removed. ReportsRestController + 5 tab components. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 27.03.2026 | 4.23.0 | Lite/Pro gating (Revenue Chart + Upcoming Ops), stats widget 2x2 grid design, timezone fixes (`wp_date`), cancellation dataset, and cache key prefix fix documented. |
| 19.03.2026 | 4.21.2 | Reports page updated against the real interface with 5 tabs and all chart details. |
| 26.02.2026 | 4.21.0 | Initial version created. |