---
title: Vehicle details
description: Usage guide and technical reference for the Vehicle Details module.
sidebar_position: 20
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page describes the Vehicle Details module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Vehicle Details

## Contents
- Usage
- Features
- Developer Notes

The Vehicle Details module is designed to manage and present **vehicle** detail information to visitors on the MHM Rentiva platform.

## Usage

![Frontend view of this shortcode](/img/docs/screens/sc-vehicle-details.webp)

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Vehicle Details"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controls the module's **feature** filter behavior. |
| `show_gallery` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `show_features` | `1` | Controls the module's **general** display behavior. |
| `show_pricing` | `1` | Controls the module's **general** display behavior. |
| `show_booking` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `show_calendar` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `show_price` | `1` | Controls the module's **general** display behavior. |
| `show_booking_button` | `1` | Controls the module's **general** display behavior. |
| `show_favorite_button` | `1` | Controls the module's **general** display behavior. |
| `show_compare_button` | `1` | Controls the module's **general** display behavior. |
| `class` | `(empty)` | Controls the module's **general** layout behavior. |


## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Good to know

- **Gallery:** the photos sit in a grid of two rows. With five or more photos the first is large and four small ones sit beside it; when there are more than five, the last square reads "All photos (N)". With one to four photos the grid keeps the same two rows (one photo fills the width; four give a large photo, two squares beside it and a wide photo below), so the booking box is not pushed down. A click opens the full-screen viewer. On a phone the photos scroll sideways with a counter such as "1 / 4".
- **Browser title:** the browser tab, a search result and a shared link show the vehicle's name followed by the site name. When the address names no vehicle, the page keeps its own title, and an SEO plugin that sets the title itself keeps control of it.
- **Taken dates:** if the page is opened with dates that are already booked (for example from a search), the booking card shows the daily price instead of a total or deposit, and under "Alternative Vehicles" it suggests up to two similar vehicles that are free on those dates. Each has a **Select This Vehicle** button that opens that vehicle's page with the same dates. When the customer changes the dates, availability and price refresh at once.
- **Held days in the calendars:** the card's pickup and return calendars mark the days another booking holds and the days closed by hand like the [booking form](./booking-form.md) does: red, struck through, not selectable; the return range cannot cross a held day; the day another rental starts is the last possible return day, up to that rental's start time; a day with only a short hold stays open before and after the hold.
- **Rental days:** the booking card follows **Default Rental Days** from the booking settings (never below the minimum rental), like the search bar.
- **Past or invalid dates:** a pickup time that has passed or a return before pickup is not priced; the card shows the reason ("The pickup time has already passed. Please choose a later date or time." / "Return date must be after pickup date.").
- **Phone:** the availability legend (Selected, Partly available, Booked, Closed) wraps to a second line instead of overflowing.
- **Number format:** mileage and engine size follow the page language ("18,500 km" and "1.6 L" in English, "18.500 km" and "1,6 L" in Turkish).
- **Ask about this vehicle (Pro):** under the booking box a line says who answers: the vendor (name, rating and "Usually answers within 2 hours" once the vendor has answered at least three times) or "Have a question? Site management answers." The **Ask about this vehicle** button opens the question form in My Account > Messages; a visitor who is not signed in signs in first and comes back to the form. The line is not shown on your own listing or for a vendor who cannot be written to. See [Messaging System](../messages.md).
- **Several languages:** on a Polylang or WPML site the availability message appears in each visitor's own language.
- **Opened without dates:** the booking card starts on dates on which the vehicle is free.
- **Unknown vehicle:** the address of a vehicle that does not exist, or is not published, shows your site's "page not found" (404).
- **Sample vehicle:** visitors see **This is a sample vehicle and cannot be rented.** instead of the booking card. See [Sample vehicles](../setup-wizard.md#sample-vehicles).

## Developer Notes

- **HTML Structure:** All containers start with the `.mhm-rentiva-vehicle-details-wrapper` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The Vehicle Details page has been aligned to the standard documentation structure with consistent reference headings.

## Changelog
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Opens on free dates; unknown vehicle answers 404; sample vehicle notice. |
| 15.12.2026 | 6.6.2 | The card's calendars mark days held by another booking and days closed by hand. |
| 02.12.2026 | 6.5.1 | Booking card follows Default Rental Days. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Gallery with one to four photos, vehicle name in the browser title, "Ask about this vehicle" under the booking box. |
| 18.11.2026 | 6.4.0 | Taken-date suggestions, date messages, number format and multilingual availability message. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
