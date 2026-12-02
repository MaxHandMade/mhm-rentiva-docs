---
title: Vendor ledger
description: Usage guide and technical reference for the vendor-side financial ledger shortcode — paginated transaction history with filtering.
sidebar_position: 29
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page documents the `[rentiva_vendor_ledger]` shortcode — the vendor-side financial ledger that lists every transaction (booking commission credits, refunds, payouts) on the current vendor's account. Not for public placement; the vendor panel has its own **Earnings & payouts** tab.
:::

# 📊 Vendor Ledger (financial transactions)

## Contents
- What this shortcode is
- Authentication & role gate
- Transaction kinds rendered
- Frontend usage (URL filters)
- Pagination
- Empty states
- Where this fits in the vendor panel

## What this shortcode is

`[rentiva_vendor_ledger]` renders the vendor's financial transaction history — credits earned per booking, refunds reversed, and payouts disbursed — backed by the central `Ledger` service. Each row shows transaction type, related booking (when applicable), amount (formatted via WooCommerce currency settings), and timestamp. The **Status** column is shown in the site's language.

This is the **transparent record** behind the vendor's earnings number on the dashboard. When a customer books and pays for one of the vendor's vehicles, a credit entry lands here automatically; the credit always goes to the vendor who owns the vehicle. When admin processes a payout, a corresponding debit lands here. When a booking is refunded, a reverse entry is written against the vendor whose credit it reverses, so the ledger never goes out of balance. A refund of an order that was never paid writes nothing until the order is paid (then the credit and the refund are written together), and the site's own vehicles write no rows.

## Authentication & role gate

The shortcode runs two checks:

1. `is_user_logged_in()` — anonymous visitors get an empty string.
2. The current user must have the `rentiva_vendor` role — non-vendor users see an "Access Denied. Only vendors can view the financial ledger." notice.

Pro gate is **inherited from the page** — a typical placement is a page for vendors, which requires the `vendor_marketplace` Pro feature.

## Transaction kinds rendered

| Kind | Source | Direction |
| :--- | :--- | :--- |
| Booking commission | Written for each paid order of the booking (deposit, remainder, price change) when the order is Processing (cash on delivery: Completed), to the owner of the rented vehicle. A credit whose order stops being paid is **On hold** and counts nowhere until you release it | Credit (+) |
| Refund | Written when the order is refunded, against the credit it reverses | Debit (−) |
| Payout | Admin payout dispatch writes via `Ledger::debit()` | Debit (−) |
| Manual adjustment | Admin-side manual ledger entries (rare) | Either |

The running balance shown on the vendor dashboard is `SUM(credits) - SUM(debits)` over the vendor's ledger.

## Frontend usage

```shortcode
[rentiva_vendor_ledger]
```

No shortcode attributes — the shortcode reads filters from the URL query string instead, which keeps every filter combination shareable / bookmarkable / linkable from a vendor pagination control:

| Query param | Purpose |
| :--- | :--- |
| `paged` | Page number (server-side, default 1) |
| Other filter args | Type, date range, booking ID — handled inside `Ledger::query()` |

The shortcode validates each query parameter via dedicated `get_query_int()` / `get_query_string()` helpers; the docblock notes "complex shortcode wrappers limiting inputs securely via GET processing."

## Pagination

Server-side. Default page size is **15 entries** per page; `?paged=N` advances. The pagination control at the bottom of the rendered grid carries any active URL filters forward, so navigating to page 2 keeps the date range or type filter the user had applied on page 1.

## Empty states

| State | Render |
| :--- | :--- |
| Vendor with no transactions yet | "No transactions yet" placeholder (e.g. brand-new vendor) |
| Filter excludes all rows | "No transactions match these filters" with a "Clear filters" link |
| Non-vendor user | "Access Denied. Only vendors can view the financial ledger." notice |
| Logged-out user | Empty string (silent) |

## Where this fits in the vendor panel

The vendor panel no longer builds its money screen from this shortcode: its **Earnings & payouts** tab has balance cards, a payout request form, payout history with receipts and the account movements, described in [Vendor Management](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` stays available as a plain transaction list for a custom vendor page.

The customer-side equivalent for transaction history is `[rentiva_payment_history]` ([reference](./payment-history)), which surfaces the customer's payments rather than the vendor's earnings.

## Related architecture

- **`Ledger` service** (`MHMRentiva\Core\Financial\Ledger`) — the single source of truth for vendor transactions. All ledger writes go through this class so the running balance never drifts.
- **`CommissionBridge`** — listens to WooCommerce payment, completion and refund events and writes the credit and the reverse-direction refund entries, so the audit trail stays bidirectional.

## See also

- [Vendor bookings shortcode](./vendor-bookings) — vendor-side booking inbox
- [Customer payment history shortcode](./payment-history) — the customer-side counterpart
- [Vendor onboarding](/docs/vendor/onboarding) — operational guide
- [Payouts ledger documentation](/docs/vendor/payouts-ledger) — admin-side payout flow + accounting model


## Changelog
| Date | Version | Note |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | The Status column is translated. |
| 01.12.2026 | Pro 6.7.0 | Commission written per paid order at Processing; held credits; the shortcode is no longer part of the vendor panel. |
| 18.11.2026 | Pro 6.5.0 | Credit goes to the owner of the rented vehicle; refunds follow the original credit; sources corrected. |