---
id: vehicle-management
title: Vehicle Management (Settings)
sidebar_label: Vehicle Management
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

The Vehicle Management tab holds the booking rules of your fleet: how long, how early and where a vehicle can be rented. Access it via **MHM Rentiva > Settings > Vehicle Management**.

---

## 💰 Prices are in the Pricing calendar

Since 6.7.0 this tab has no price fields. The base price multiplier, the weekday multipliers (the former weekend multiplier), seasons and special periods are on one page: [Pricing calendar](../03-features-usage/pricing-calendar.md). Your old values were moved there by the update; prices did not change.

Taxes come from WooCommerce (**WooCommerce > Settings > Tax**).

---

## 📅 Vehicle Availability Settings

Rules governing for how long and under what conditions customers can rent vehicles are defined here.

- **Minimum / Maximum Rental Duration:** The minimum and maximum number of days vehicles can be rented (Default: 1 – 30 Days). The rule is checked on the booking form, in the cart and at checkout, for manual bookings and when you edit a booking. Staff can make an exception, see [Bookings](../03-features-usage/bookings.md).
- **Advance Booking Days:** How far in advance from today customers can make a booking (e.g., 365 Days).
- **Allow Same Day Booking:** When checked, customers can create a booking request for the current day (emergency rental).
- **Default Rental Location (Fallback):** If a specific location is not defined for a vehicle or the vehicle's owner (vendor), the system uses this "Fallback" location.

**Advance Booking Days** and **Allow Same Day Booking** are checked by the server since 6.8.0, not only by the calendar: in the booking form, the price, the availability answers (REST included), the search, and in the cart and at checkout. A rental that waited in the cart until its date is no longer allowed is removed with a message. A booking already made in time, and still holding its dates, can still be paid. Transfers are not affected.

A booking your staff enter on the booking screen is **not** limited. A site administrator who uses the public booking form is limited like any visitor.

---

### Section Summary
- Set prices in the [Pricing calendar](../03-features-usage/pricing-calendar.md).
- Use **Availability Limits** to define your operational boundaries (min/max days).

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Same-day and advance booking rules are checked by the server on every customer path. |
| 23.12.2026 | 6.7.0 | Price fields moved to the Pricing calendar; the rental-day limits are checked on every path. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Vehicle Management (Settings) documentation created based on panel screenshot and code analysis. |
