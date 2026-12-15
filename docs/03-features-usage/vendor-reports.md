---
id: vendor-reports
title: Vendor Reports & Appeals
sidebar_label: Vendor Reports
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info React SPA (since v4.40.0)
The Vendor Reports admin page was migrated to a **React SPA** in v4.40.0 (Faz 6). Data is fetched via `/wp-json/mhm-rentiva/v1/vendor-reports/*` REST endpoints. Components: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Flash messages use the `window.mhmRentivaVendorReports.flash` pattern (PHP `enqueue_assets()` reads `$_GET['updated']`/`$_GET['error']` before `history.replaceState` strips params).
:::

The Vendor Report system gives vendors a structured channel to escalate issues to the platform administrator and to appeal automated actions (like withdrawal penalties). One custom table, one shared modal, one admin page — five different contexts trigger it. **Requires a Pro license.**

Introduced in [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## What is a vendor report?

A vendor report is a structured message from a vendor to you, the administrator. It is **not** a customer-facing message and **not** a public review. The system supports five contexts:

| Context | Used for | Where the vendor starts it (vendor panel) |
| :--- | :--- | :--- |
| `booking` | Customer issues (no-show, damage, dispute), or a booking the vendor cannot honour | **Report a problem** on a booking row and on the booking's **Details** page |
| `mhmrentiva_vehicle` | A change to a listing the panel cannot edit (category, price, photos), or a problem with a paused listing | **Report a problem** on a listing row, and on a paused row in the **Trust score** history |
| `vehicle_action` | Reason given while withdrawing or pausing: it suspends the penalty | The window that opens when the vendor clicks **Withdraw** or **Pause** |
| `penalty` | Appeal an already charged penalty | **Appeal the penalty** in the **Trust score** history |
| `general` | A free message to you | **Write to the administrator** on **Trust score** and **My profile** |

All five share one data structure (one row in `wp_mhmrentiva_vendor_reports`) and the same admin screen. A vendor can only report their own listing, a booking on their own vehicle, or a penalty written to them.

---

## Vendor flow — submitting a report

### From a booking
1. The vendor opens **Bookings** in the vendor panel.
2. Each row has **Report a problem** (the booking's **Details** page has it too).
3. A window opens with a title and a description (at least 20 characters).
4. Submitting saves the report as `open` and e-mails you.

### Withdrawing or pausing a listing
By default withdrawing a listing costs trust points and writes a penalty to the ledger: a share of the vendor's average monthly revenue that grows with the number of withdrawals in the last 12 months (defaults 10%, 25% and 50%, under **Settings > Vendor Marketplace > Withdrawal Penalty Settings**). The vendor can explain why:

1. In **My listings** the vendor clicks **Withdraw** (or **Pause**).
2. The window shows the cost: withdrawals so far, the penalty, the trust score before and after, and the waiting period before relisting.
3. The reason is optional. **Empty:** the vendor accepts the penalty. **At least 20 characters:** it is an appeal, saved as a `vehicle_action` report, and the penalty waits for your decision.
4. The listing is withdrawn (or paused) at once either way.
5. While the appeal is open or in review the penalty is on hold. If you reject it the penalty is charged; if you accept it the penalty is taken back and the withdrawal does not count.

A vendor who withdraws again while an appeal is open adds the new reason to the same report; the amounts add up and your decision covers all of them. A decision is made once: a closed report cannot be reopened. A listing the vendor cannot withdraw gets no appeal. **Pause** costs trust points but no money, so there is no penalty to appeal.

### Appealing a charged penalty
In **Trust score > Score and penalty history** a charged penalty has **Appeal the penalty**. The vendor writes the reason and the report is saved as `penalty`. The row then shows the state of the appeal (**Open**, **In Review**, **Resolved**, **Rejected**). An accepted appeal returns the penalty and the history shows *Appeal upheld*.

### Contacting the administrator
**Write to the administrator** (on **Trust score** and **My profile**) opens the window with the `general` context for a free-form message: suggestions, account questions, or anything that fits none of the other four. For conversations with the site, the vendor can also use **Messages > Write to the site management**.

---

## Admin flow — resolving a report

### List page

**MHM Rentiva > Vendor Reports** opens a paginated list filtered by status (default: `open`) and context. Columns:

- Report ID
- Vendor name + ID
- Context label (Booking / Vehicle / Vehicle action / Penalty appeal / General)
- Title (link to detail)
- Status pill
- Created date
- Action button (Open detail)

### Detail page

Clicking a report opens the detail view with:

- Report title (heading)
- Status, vendor, context (with context_id link if applicable)
- Submitted timestamp
- Full description in a styled block
- Existing admin note (if any)
- Action form (only for non-terminal reports):
  - Optional admin note textarea
  - Three submit buttons: **Mark as Resolved**, **Reject**, **Mark In Review**

### Resolution side-effects

| Context | "Mark as Resolved" | "Reject" |
| :--- | :--- | :--- |
| `booking` | Status update + email to vendor | Same |
| `mhmrentiva_vehicle` | Same | Same |
| `vehicle_action` | The withdrawal does not count and the held penalty is taken back | The held penalty is charged: the score drops and the ledger debit is written |
| `penalty` | The penalty is taken back (a compensating ledger entry) and the history shows *Appeal upheld* | The penalty stays; the appeal is closed |
| `general` | Status update + email | Same |

Both resolutions send the vendor an email (`vendor_report_resolved` template) with the admin note and the new status.

### Mark In Review

Sets `status=in_review`. Penalty suspension stays active (in_review counts as "open" for the filter callback). No vendor email — this is an internal flag for triage.

---

## The penalty filter — `mhmrentiva_before_apply_penalty`

Two filter hook points wrap the score deduction and the ledger entry. Plugins or themes can hook this filter to introduce additional suspension reasons beyond vendor reports:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

The plugin's own `PenaltySuspensionHook` registers at priority 10. Any filter callback that returns `false` blocks the penalty for that hook fire; an open vendor_action report is just one of multiple possible reasons.

---

## Database

New custom table `{prefix}mhmrentiva_vendor_reports`:

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Primary key |
| `vendor_id` | BIGINT UNSIGNED | Indexed |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | Integer ID, ledger UUID, or NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Min 20 chars enforced at service layer |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL until first admin action |
| `admin_user_id` | BIGINT UNSIGNED | NULL until first admin action |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Set when status transitions to terminal (resolved/rejected) |

Indexes: `vendor_id`, `context_type`, `context_id`, `status`, composite `(vendor_id, status)`, composite `(context_type, context_id, status)` (the open-report lookup hot path), `created_at`.

Migration class: `src/Core/Database/Migrations/VendorReportsMigration.php`. Registered in `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` bumped 3.5.0 → 3.6.0 to trigger the migration on existing installs.

---

## Lite vs Pro

The entire vendor report system is gated by `Mode::canUseVendorMarketplace()`. On Lite plans:

- The admin **Vendor Reports** submenu is not registered.
- The AJAX handler returns 403.
- The shared modal is not enqueued.
- The penalty filter callback is still registered but always returns `apply` unchanged (no open reports because vendors can't file any).

In effect, Lite vendors withdraw vehicles the old way — direct penalty, no reason capture, no appeal path. Pro upgrade unlocks the full system.

To exercise this locally, activate a real license on the local site — as of 5.0.0 there is no constant or setting that unlocks Pro without a verified license token.

---

## Developer extension points

| Hook / Class | Purpose |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filter — gate the score deduction and ledger entry. 5-arg signature. |
| `mhmrentiva_vendor_report_created` | Action — fires after a report is persisted. Email subsystem listens. 3 args. |
| `mhmrentiva_vendor_report_resolved` | Action — fires after status changes to terminal. 3 args (report_id, vendor_id, new_status). |
| `VendorReportRepository` | Public API: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | Public API: `create_report()`, `resolve_report()`, `reject_report()` |

---

## React Components (v4.40.0+)

| Component | Purpose |
| :--- | :--- |
| `VendorReportsPage` | Root — list view + detail view orchestration |
| `FilterBar` | Status and context filter controls |
| `ReportTable` | Paginated, filterable report list |
| `DetailView` | Full report detail with vendor info and description |
| `ActionForm` | Resolve / Reject / Mark In Review form with admin note |
| `StatusBadge` | Color-coded status pill (open / in_review / resolved / rejected) |

**REST Endpoints:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — paginated list, filterable by status and context
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — single report detail

All endpoints require `manage_options` capability.

---

### Changelog

| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Counts before a noun (days, bookings, vehicles) and the minimum length message use singular and plural forms in every bundled language. |
| 01.12.2026 | Pro 6.7.0 | Vendor side rewritten for the rebuilt vendor panel: where each report starts, the withdraw and pause window, appeals, accepted and rejected decisions. |
| 06.05.2026 | 4.40.0 | Full React SPA migration. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Flash flag pattern via `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 05.04.2026 | 4.35.0 | Initial version — vendor report system introduced. 5 contexts (booking, vehicle, vehicle_action, penalty, general), penalty suspension filter, custom DB table. |

---

## See also

- [v4.35.0 release notes](/blog/rentiva-v4.35.0-release) — feature introduction
- [Vehicle Lifecycle](./vehicle-lifecycle) — pause/withdraw/expire flow that the `vehicle_action` context integrates with
- [Vendor Apply](./shortcodes/vendor-apply) — how vendors join the marketplace in the first place
