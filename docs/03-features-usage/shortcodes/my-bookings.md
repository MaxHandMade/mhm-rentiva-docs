---
title: Account bookings
description: Usage guide and technical reference for the Account Bookings module.
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page describes the Account Bookings module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Account Bookings

## Contents
- Usage
- Features
- Developer Notes

The Account Bookings module is designed to manage and present **account** booking processes to visitors on the MHM Rentiva platform.

## Usage

:::tip IMAGE COMING SOON
A screenshot showing the frontend (visitor-facing) appearance of this module will be added here.
:::

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_my_bookings limit="10"]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Account Bookings"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `limit` | `10` | Maximum number of items to display. |
| `status` | `(empty)` | Controls the module's **workflow** behavior. |
| `order` | `DESC` | Controls the module's **general** sorting direction. |
| `hide_nav` | `false` | Visibility toggle. `1` (on) or `0` (off). |

The **Hide navigation** and **Show vehicle image** options are no longer offered in the editors. With WooCommerce active (MHM Rentiva requires it) they never had an effect, so pages that still carry them render the same.


## The My Account Page {#my-account-page}

The bookings, favorites, payments and messages screens sit inside WooCommerce's **My Account** page. The menu is a **single row of tabs above the content**. Tabs that do not fit under the page width go into a **More** menu, and on a phone the row scrolls sideways. A tab shows a count when there is something to count, for example "My bookings (2)" for upcoming bookings.

### Booking detail

Open a booking to see its vehicle, dates, amounts and timeline.

Remaining-payment orders appear in the timeline as **Balance paid** (since 6.6.1).

- **Pickup** and **Return** show the date and time, with the location under each.
- For a **transfer** booking the second row reads **Arrival**: the pickup row shows the departure point and the arrival row shows the destination, and the timeline uses the same two places. The printable summary shows **Route** (origin → destination). A rental keeps showing the vehicle's location.
- When the booking has a remaining amount, a **Pay Remaining Amount** button opens a payment for it. If the remaining amount is paid online, the booking also shows when to pay by and what happens if it is not paid (see [Remaining Payment](../../02-core-configuration/payments.md#remaining-payment)). A receipt upload is not offered for such a booking.
- When the remaining amount is paid at pickup and the deposit has not been taken yet, **Pay Remaining Amount** is not shown. The booking reads "Your deposit has not been received yet. We will contact you about the payment."
- A bank transfer receipt can be a JPG, PNG or PDF of up to 5 MB (or the server's upload limit, if that is lower).

![My Account booking detail](/img/docs/screens/account-booking-remaining.webp)

*My Account > booking detail of a deposit booking whose remainder is paid online*

## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Developer Notes

- **HTML Structure:** All containers start with the `.mhm-rentiva-my-bookings-wrapper` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The Account Bookings page has been aligned to the standard documentation structure with consistent reference headings.

## Changelog
| Date | Version | Note |
|---|---|---|
| 15.12.2026 | 6.6.1 | Remaining-payment orders show as **Balance paid** in the booking timeline. |
| 03.12.2026 | 6.5.2 | No Pay Remaining Amount before the deposit is taken; receipt size limit. |
| 02.12.2026 | 6.5.1 | Hide navigation and Show vehicle image removed from the editors (no effect). |
| 01.12.2026 | 6.5.0 | My Account menu as a row of tabs with a More menu; transfer origin and destination in the booking detail; remaining payment lines. |
| 11.10.2026 | 6.2.0 | `orderby` removed: 6.2.0 no longer reads it. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
