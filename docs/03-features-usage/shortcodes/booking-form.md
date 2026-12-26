---
title: Booking form
description: Usage guide and technical reference for the Booking Form module.
sidebar_position: 8
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page describes the Booking Form module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Booking Form

## Contents
- Usage
- Features
- Developer Notes

The Booking Form module is designed to manage and present **booking** processes to visitors on the MHM Rentiva platform.

## Usage

![Frontend view of this shortcode](/img/docs/screens/sc-booking-form.webp)

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Booking Form"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controls the module's **feature** filter behavior. |
| `start_date` | `(empty)` | Controls the module's **general** display behavior. |
| `end_date` | `(empty)` | Controls the module's **workflow** behavior. |
| `show_vehicle_selector` | `1` | Controls the module's **general** display behavior. |
| `default_days` | `(from settings)` | Controls the module's **workflow** behavior. |
| `show_addons` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `class` | `(empty)` | Controls the module's **general** layout behavior. |
| `redirect_url` | `(empty)` | Controls the module's **workflow** behavior. |
| `enable_deposit` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `form_title` | `(empty)` | Controls the module's **content** behavior. |
| `show_vehicle_info` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `show_time_select` | `1` | Visibility toggle. `1` (on) or `0` (off). |

### Deposit and remaining payment

When **Remaining payment** is set to **Online, by the end of the free cancellation period** (see [Remaining Payment](../../02-core-configuration/payments.md#remaining-payment)), the deposit option reads "Pay the deposit now and the remaining amount online before the free cancellation period ends". The deposit option is not offered when pickup is closer than the free cancellation hours plus 24 hours; the customer pays the full amount. A booking made this way is paid on its own: it cannot share a cart with other items, and coupons cannot be used.


## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Good to know

### Rental agreement
If you turn on **Require rental agreement** (see [Booking settings](../../02-core-configuration/booking-settings.md)), the form shows a **Rental agreement** section below the additional services: a scrollable text box and an **I have read and accept the rental agreement.** checkbox. A customer who does not tick it sees "To complete your booking, accept the rental agreement." and the booking is refused, in the browser and again on the server. The date and time of acceptance and the version of the text are saved with the booking. The message appears once, under the box, and the keyboard focus moves to it.

If you edit the text while a customer already has the page open (or a cached copy of it), their submission is refused with "The rental agreement has changed. Reload the page and review it before booking." and they review the new text. The agreement is not shown for transfer bookings.

### Return and pickup dates
- If the return is before (or the same as) the pickup, the form says "Return date must be after pickup date." and keeps **Make Booking** locked until the dates are fixed.
- A pickup time that has already passed cannot be priced or booked by a customer: "The pickup time has already passed. Please choose a later date or time." An administrator can still enter a past booking manually.

### Times and dates the form accepts
- Pickup and return times are listed in half hours, so a 10:30 pickup chosen on the vehicle page is kept.
- If the form is opened with a pickup date that cannot be booked (past, same day while that is off, or too far ahead), it says why and starts with empty dates.
- The return date may be later than the advance booking limit, by up to the maximum rental days. A long rental that starts inside the limit is not shortened.
- Visitors cannot choose a [sample vehicle](../setup-wizard.md#sample-vehicles).

### Days the vehicle holds
Once a vehicle is chosen, the pickup and return calendars show what the vehicle page's calendar shows. Days held by another booking and days you closed by hand are red, struck through and cannot be selected.

- **Pickup:** the day another rental starts cannot be selected. The day a rental ends ("free after \<time>") can.
- **Return:** once the pickup is chosen, the range cannot cross the first held day. Free days beyond it are grey: they are not booked, just out of reach with this pickup.
- The day another rental starts can be the last return day if the return time is no later than the time the calendar shows that day as free until: that rental's start, or earlier if you set a buffer between rentals.
- A day with only a short hold inside it (a few hours, for example a booking entered by staff) stays open for a return before that hold and a pickup after it.

The server's conflict check is unchanged.

### When the vehicle is taken
If the chosen vehicle is booked for those dates, the form says "Selected vehicle is not available, but we can suggest similar vehicles:" and lists free vehicles for the same dates, each with a **Select This Vehicle** button that keeps the dates.

:::info Page cache after updating to 6.4.0
Clear your page cache once after updating. See [Performance & Cache](../../06-faq/performance-cache.md).
:::

## Developer Notes

- **HTML Structure:** All containers start with the `.mhm-rentiva-booking-form-wrapper` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The Booking Form page has been aligned to the standard documentation structure with consistent reference headings.

## Changelog
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Half-hour times; refused pickup date opens an empty form with the reason; return date past the advance limit; sample vehicles. |
| 15.12.2026 | 6.6.2 | The pickup and return calendars show days held by another booking and days closed by hand. |
| 02.12.2026 | 6.5.1 | The agreement message is shown once under the box and takes the focus. |
| 18.11.2026 | 6.4.0 | Rental agreement, date checks and similar-vehicle suggestions documented. |
| 01.12.2026 | 6.5.0 | Deposit option wording and rules with online remaining payment. |
| 11.10.2026 | 6.2.0 | `min_days`, `max_days`, `show_payment_options` and `default_payment` removed: 6.2.0 no longer reads them; the global settings still apply. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
