---
id: hooks-and-filters
title: Hooks and Filters
sidebar_label: Hooks and Filters
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page lists the extension points of MHM Rentiva (Lite) that add-on and theme developers use on the customer-facing screens, e-mails and the remaining-payment flow. They are available from 6.5.0.
:::

---

## 🧩 Actions

### `mhmrentiva_vehicle_booking_box_after`

Fires at the end of the vehicle page's booking box, under the assurances.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Print your own block (for example a "Ask the owner" link). `$vehicle_id` is the vehicle post ID.

### `mhmrentiva_booking_detail_notice`

Fires above the vehicle section of the booking detail in My Account. A listener prints one complete notice block (its own wrapper and markup), or nothing. The output is collected first, and the notice gets its own row only when something printed, so a page nobody adds to keeps its layout.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

What is printed is filtered with `wp_kses()` against the list returned by the `mhmrentiva_booking_detail_notice_allowed_html` filter below.

### `mhmrentiva_booking_detail_rows`

Fires after the pickup and return rows of the booking detail, inside the rows list. A listener prints complete rows.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

---

## 🎚️ Filters

### My Account

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Menu slug => count. A count of 0 shows nothing. | While the My Account menu is drawn on the front end. Lite counts upcoming bookings and favorites itself; use this to add a count to an item your extension registers, for example "Messages (3)". |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Endpoint slugs and shortcode tags. | When MHM Rentiva decides which stylesheets a My Account screen needs. Name the screens your extension draws with MHM Rentiva's redesigned account layer, so they get the new styles instead of the old ones. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, in `wp_kses()` form. | When the output of `mhmrentiva_booking_detail_notice` is cleaned. Return the tags and attributes your notice needs. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, default `5242880` (5 MB). | When a customer uploads a bank transfer receipt. The limit never goes above WordPress's own upload limit. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. A Unix timestamp. | When a return date is printed to the customer: My Account, the printable summary and the booking e-mails. The calendar and availability keep the booking's own end. |

`mhmrentiva_booking_shown_end` may replace the end, not hide it: anything but a positive integer keeps the booking's own end. The booking detail and the e-mails pass the booking's `_mhmrentiva_end_ts`; the timeline passes the return date and time it reads from the drop-off data. If you move the end, return your own instant, not an offset of `$end_ts`, so every screen prints the same moment.

### Answer links

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, default `false`. | On a request that carries the `mhmrentiva_answer` query variable (a sign-in-free answer link that an add-on sends). Return `true` once your add-on has answered the request. |

When nothing answers such a link (the add-on is switched off, its licence lapsed), the visitor gets one plain sentence, "This link is no longer valid.", with HTTP status 410 and `Referrer-Policy: no-referrer`, instead of the site's front page.

### E-mails

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Default: the tags and attributes of `wp_kses_allowed_html( 'post' )`. | When the body of an e-mail template is cleaned before it is wrapped in the layout. |

E-mail templates are built from boxes (`div`), button-style links and small print, which need `class` and `style`. The default list keeps them; scripts, event handlers and script addresses are removed, and style values pass core's safe-CSS filter. A callback returns e-mail body markup: never add `script` tags or event-handler attributes.

### Remaining payment

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` or `'online'`), `int $vehicle_id`. | When MHM Rentiva needs the remaining-payment policy of a vehicle for a new booking. The default is the **Remaining payment** setting. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` or `'vendor'`, default `'site'`), `int $vehicle_id`. | When MHM Rentiva needs to know who rents a vehicle out. A booking that has been paid stays on its side, so it cannot be moved to a vehicle on the other side. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (default `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | When an administrator moves a booking with money committed (collected, or an order on its way) to another vehicle on the same side. Return a message to refuse the move: the vehicle stays, the rest of the Update is saved and the message is shown. MHM Rentiva Pro uses it to keep a paid booking with its vendor. |

A booking records the policy it was created under, so a later change of the setting (or of these filters) never reinterprets an existing booking. MHM Rentiva Pro uses both filters: a vendor's vehicle collects the remaining amount online and sits on the vendor side.

### Vendor commission (MHM Rentiva Pro)

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (default `['cod']`), `WC_Order $order`. | When Pro decides whether an order in **Processing** is paid. For these payment methods, Processing means the money is not taken yet: the commission is written at **Completed**, and an order taken back from Completed to Processing holds its commission. |

### Booking lock

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (default 10), `int $booking_id`. | Before a decision on a booking waits for the booking's lock (a cancellation, a refund or the settlement of a remaining payment). The value is kept between 1 and 50 seconds. |

If the lock cannot be had in time, the booking is reported as busy.

### Vehicle cards

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Empty by default. | While a rental vehicle card is drawn, in both card templates. The markup is printed under the vehicle's title after it has passed through `wp_kses_post()`. |

---

## 📐 Changes to Know About

- **Theme overrides.** These templates changed: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` and `templates/account/booking-detail.php`. A theme that overrides one keeps its old copy, without the remaining-payment lines and the new hooks: update the override.
- **Refunds.** `Payment\Refunds\Service::process()` and `processFullRefund()` can return a `WP_Error` when the booking is busy.
- **Removed.** `RemainingPaymentHandler::is_stamped()`. The Customers sub-pages no longer print the `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` and `rv-cust-detail-page` wrappers.
- **Page cache.** Clear your page cache after updating, so pages cached by 6.4.x pick up the new booking card and My Account markup.

---

### Section Summary
- Three actions and the filters above are the supported extension points of the booking card, the booking detail, the My Account menu, e-mail layout and remaining payment.
- Output printed through `mhmrentiva_booking_detail_notice` and e-mail bodies is filtered; widen the lists with the matching `*_allowed_html` filters.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | New filters `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` and `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | New filter `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Page created with the booking box, booking detail, My Account, answer link, e-mail layout, remaining payment and booking lock hooks. |
