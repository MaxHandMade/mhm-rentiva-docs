---
id: transfer-settings
title: Transfer Settings (Global Config)
sidebar_label: Transfer Settings
sidebar_position: 8
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the `TransferSettings` class, which defines the global behavior of the transfer module (payment rules, deposit rates, custom location types and airport pick-up rules).
:::

# ⚙️ Transfer Settings

`TransferSettings` is the central class that defines the financial and structural rules for transfer operations. It is fully integrated with MHM Rentiva's modern `SettingsHelper` and `SettingsCore` architecture.

---

## 🏗️ Setting Groups and Fields

The class manages the following settings in the admin panel under the `mhmrentiva_transfer_section` ID:

### 1. Payment Behavior (Payment Type)
Determines the payment model the customer uses when making a transfer booking:
- **Full Payment Required:** The full amount is collected at the time of booking.
- **Deposit (Percentage):** Only a specified percentage (deposit) is collected. A vehicle with its own deposit rate uses that rate instead.

### 2. Deposit Rate
The rate applied when the payment model is set to "Percentage".
- **Default:** 20%
- **Range:** 1% – 100% (type-safe `number_field` validation).

### 3. Custom Location Types
Types entered manually to meet operational needs, in addition to default location types (Airport, Hotel, etc.).
- **Format:** Entered via a `textarea_field`, one category per line.
- **Example:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Airport pickup
A second section, `mhmrentiva_transfer_airport_section`, holds the rules for transfers that start at a location of the `airport` type. A custom type named "Airport" does not count; only the built-in key does.
- `mhmrentiva_transfer_free_wait_min`: free waiting minutes after the landing time. Default 60, clamped to 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: an amount per 15 minutes in the site currency, shown for information and paid to the driver. Empty by default. It is read with `CurrencyHelper::to_amount()` (so "12,5" is 12.5), and a value that is not above 0 or is above 100000 is stored empty.
- `mhmrentiva_transfer_ask_flight`: whether the optional flight number field is shown. On by default.

`WaitPolicy::current()` reads these live. `WaitPolicy::for_booking( $id )` returns the values a booking was created with (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), so a later settings change does not rewrite what an existing customer was shown.

---

## 🛠️ Technical Integration

### Registration
Settings fields are registered with type safety via `SettingsHelper`:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Accessors
Static methods are available for safe access to these settings from other parts of the code:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` and `WaitPolicy::ask_flight()` for the airport values

---

## 🛡️ Validation Rules

- **Sanitization:** String values are filtered via `sanitize_text_field`; textarea values via `sanitize_textarea_field`.
- **Validation:** Numeric fields are coerced to integers via `absint` and cannot exceed the specified min/max values.

## Section Summary
- All global rules for the transfer module are managed by this class.
- Settings are presented as an integrated section on MHM Rentiva's general settings page.
- Payment rules are referenced directly by `TransferBookingHandler`.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Airport pickup settings added; deposit rate range corrected to 1–100. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | TransferSettings class updated to reflect payment models and location types. |
