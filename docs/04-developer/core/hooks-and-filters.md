---
id: hooks-and-filters
title: Hooks and Filters
sidebar_label: Hooks and Filters
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page lists the extension points of MHM Rentiva (Lite) that add-on and theme developers use on the customer-facing screens, e-mails and the remaining-payment flow. They are available from 6.5.0; the booking document, retention and payment hooks marked "Since 6.6.0" below are new in MHM Rentiva 6.6.0.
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

### `mhmrentiva_legal_doc_sealed`

Since 6.6.0. Fires after a legal document (a rental agreement, a handover or return record) was sealed on a booking.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` is the sealed envelope.

### `mhmrentiva_agreement_frozen`

Since 6.6.0. Fires after the agreement the renter accepted was sealed on a booking.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` is the sealed `rental_agreement` envelope.

### `mhmrentiva_handover_sealed`

Since 6.6.0. Fires after a handover or return record was sealed, before it is given to the renter.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` is `'handover_pickup'` or `'handover_return'`; `$doc` is the sealed envelope.

### `mhmrentiva_handover_delivered`

Since 6.6.0. Fires after a delivery of a handover or return record was recorded.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` is the delivery: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` and `handed_by`.

### `mhmrentiva_setup_finished`

Fires after **Complete Setup** in the setup wizard, before the browser is sent to the dashboard. Since 6.8.0. No arguments.

### `mhmrentiva_setup_skipped`

Fires after **Skip wizard**, before the browser is sent to the dashboard. Since 6.8.0. No arguments.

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

### Prices and rental days

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Since 6.7.0. | When the rule of one day is chosen from the pricing calendar. See [Pricing Calendar](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Since 6.7.0. | When the minimum rental days are checked, on every booking path. Never below 1. |

### Vehicle cards

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Empty by default. | While a rental vehicle card is drawn, in both card templates. The markup is printed under the vehicle's title after it has passed through `wp_kses_post()`. |

### Business details and country profiles

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Since 6.6.0. Keys: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (array), `source`, `warnings` (string[]). | When the business details a booking's documents carry are read, before a document is sealed. A `source` other than `'site'` heads the block "Intermediary platform"; `extra['vendor_note']` (plain text) is printed as the vehicle owner's details. MHM Rentiva Pro uses it for a vendor's vehicle. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, keyed by the profile's `id()`. Since 6.6.0. | When the available country profiles are collected. An entry that is not a `CountryProfile`, or sits under a key other than its own `id()`, is left out. The **Country profile** selector shows only when a profile is registered. |

A `CountryProfile` implements `id()`, `label()`, `recommended()`, `fields()` and `register()`.

### Booking documents and records

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` or `'print'`). Since 6.6.0. | When a document's HTML is built. The result passes through `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, document type => name. Since 6.6.0. | When the name of a document type is needed. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Since 6.6.0. | When a document goes into the personal data export. `$payload` is the document's payload without staff and additional drivers. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (empty to start with), `string $type`, `array $payload`, `int $booking_id`. Since 6.6.0. | Before a handover or return record is sealed. Add one error per missing item, its message naming the item; the staff member can go on with a written reason. |
| `mhmrentiva_handover_notice` | `string $text` (plain text), `string $key`, `int $booking_id`. Since 6.6.0. | When a note of the **Handover and return** box is shown. `$key` is `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` or `'found_items'`. |

Document types are `rental_agreement`, `agreement_addendum`, `handover_pickup` and `handover_return`.

### Retention lock

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (default `false`), `int $booking_id`, `string $until` (the first day the booking is no longer kept). Since 6.6.0. | When a booking under the retention period you set is about to be trashed, deleted or anonymised. Return `true` to let it go before its date, for example from your own clean-up tool. |

### Prepayment notice and bank transfer window

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (plain text, the amount filled in), `array $context`: `surface` (`'checkout'` or `'order_pay'`), `amount`, `currency` and, on order-pay, `order_id`. Since 6.6.0. | When the prepayment notice text is built. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, WooCommerce gateway IDs, default `array( 'bacs' )`. Since 6.6.0. | When the payment methods that get the **Bank transfer payment window (minutes)** are decided. |

### Setup wizard

| Filter | Value and arguments | When it runs |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps`, keyed by step id, `int $api_version` (`SetupSteps::API_VERSION`, 1). Since 6.8.0. | When the steps of the setup wizard are read. A theme can put its own steps in place of the plugin's. |

Each step holds `label`, `render` (callable), `is_complete` (callable), `capability`, and optionally `save` (the `admin_post_*` handler of the step's form) and `enqueue` (assets, only while the step is open). The id must be what `sanitize_key()` leaves and not a number. A step without a label, capability, callable `render` or callable `is_complete` is left out. If nothing valid remains, the plugin's own steps are used.

---

## 🚙 Sample vehicles (for theme packages) {#sample-vehicles-api}

Since 6.8.0. The classes are in `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** makes one published sample vehicle and returns its ID or a `WP_Error`. `$record` keys: `token` (ID of the run), `key` and `title` (both required), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. The first image is the cover, the rest the gallery.

- A second call with the same `key` returns the existing vehicle and **does not take the pictures you pass**. Check that the vehicle exists before you upload pictures.
- The vehicle is marked with the meta key in `SampleVehicles::META` (`_mhmrentiva_sample`). Do not mark vehicles any other way.
- `SampleVehicles::is_sample( $vehicle_id )` and `SampleVehicles::count()` answer what is on the site.

**`SampleGate::refuses( $vehicle_id )`** is true when the current user may not rent the vehicle because it is a sample. Only users with `manage_options` may. **`SampleGate::message()`** returns the sentence shown to visitors. Ask it wherever your own code lets a visitor rent.

**REST** (administrators, `manage_options`):

| Method and route | What it does |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Returns `groups` (`deletable`, `changed`, `booked`), `count` and `own` (vehicles you added). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Deletes untouched samples, plus the changed ones listed in `also` (array of IDs). At most 5 per request; call again while `remaining` is above 0. Also returns `deleted`, `kept`, `failed`, `kept_media` and the new list. |

---

## 📐 Changes to Know About

- **Theme overrides.** These templates changed: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` and `templates/account/booking-detail.php`. A theme that overrides one keeps its old copy, without the remaining-payment lines and the new hooks: update the override.
- **Refunds.** `Payment\Refunds\Service::process()` and `processFullRefund()` can return a `WP_Error` when the booking is busy.
- **Removed.** `RemainingPaymentHandler::is_stamped()`. The Customers sub-pages no longer print the `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` and `rv-cust-detail-page` wrappers.
- **Page cache.** Clear your page cache after updating, so pages cached by 6.4.x pick up the new booking card and My Account markup.

---

### Section Summary
- The actions and filters above are the supported extension points of the booking card, the booking detail, the My Account menu, e-mail layout, remaining payment, booking documents, the retention lock and the prepayment notice.
- Output printed through `mhmrentiva_booking_detail_notice` and e-mail bodies is filtered; widen the lists with the matching `*_allowed_html` filters.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Setup wizard filter and actions; sample vehicle classes and REST route. |
| 23.12.2026 | 6.7.0 | New filters `mhmrentiva_pricing_rule_for_date` and `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | New actions `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` and `mhmrentiva_handover_delivered`; new filters `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` and `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | New filters `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` and `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | New filter `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Page created with the booking box, booking detail, My Account, answer link, e-mail layout, remaining payment and booking lock hooks. |
