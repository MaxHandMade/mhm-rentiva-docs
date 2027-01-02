---
id: common-issues
title: Common Issues & Solutions
sidebar_label: Common Issues
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page covers the most common technical and operational issues MHM Rentiva users and administrators may encounter, along with quick resolution steps.
:::

# 🛠️ Common Issues & Solutions

The topics below are organized around the scenarios most frequently seen in support requests.

---

## 📅 1. Booking & Calendar Issues

### A booking is created but doesn't appear on the calendar?
- **Reason:** The calendar shows bookings that are `pending`, `confirmed`, `in_progress` or `completed`. A booking that is cancelled, refunded or a no-show, or that is in the trash, is not shown.
- **Fix:** Check the status in the booking list. If the booking should occupy the calendar, reopen or restore it.

### I'm getting a "Selected dates are not available" error?
- **Reason:** There is another confirmed booking on those dates, or the vehicle is in "Maintenance" mode.
- **Fix:** Check custom restrictions under `Vehicle Settings > Availability` or inspect `Util::has_overlap()` conflicts.

### Visitors see "Prices cannot be calculated right now. Please try again."?
- **Reason:** The pricing calendar could not be read. No price is shown and nothing is booked, instead of a wrong price.
- **Fix:** Usually it is a short database problem and passes by itself. If it stays, open **MHM Rentiva > Pricing calendar**, check the values and click **Save Changes**; saving repairs the calendar. See [If prices cannot be calculated](../03-features-usage/pricing-calendar.md#if-prices-cannot-be-calculated).

### A booking is refused because of the number of days?
- **Reason:** The rental is shorter or longer than the limits under **Settings > Vehicle Management**, or shorter than the minimum days of a period in the pricing calendar (Pro).
- **Fix:** Change the limits, or enter the booking yourself and tick **Save outside the rental rules**. See [Rental day limits](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Payment & WooCommerce Integration

### Payment succeeded but booking status didn't change?
- **Reason:** The WooCommerce Webhook or IPN (Instant Payment Notification) signal is not reaching MHM Rentiva.
- **Fix:**
    1. Check error logs under WooCommerce > Status > Logs.
    2. Use `Order > Actions > Re-send Payment Notification` for manual triggering.
    3. Verify status mappings in the `WooCommerceBridge` class.

### "No payment methods available" error on the payment page?
- **Reason:** The currency defined for the vehicle does not match the currency accepted by the payment method.
- **Fix:** Check `CurrencyHelper` settings and WooCommerce payment method restrictions.

### The deposit option is missing, a coupon is refused, or a booking was cancelled for an unpaid remaining amount?
- **Reason:** **Remaining payment** is set to **Online** under **Settings > Booking Management**. The deposit is offered only when there is time to pay the rest, a booking paid online is paid on its own without coupons, and an unpaid remaining amount cancels the booking at the deadline.
- **Fix:** See [Remaining Payment: Common Questions](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Vendor Issues

### Cannot access the vendor dashboard (403 Error)?
- **Reason:** The user has not been assigned the `rentiva_vendor` role, or the account is in "Suspended" status.
- **Fix:** Activate the account from the user profile and verify the role.

### Vendor balance shows 0?
- **Reason:** The booking has not yet moved to `completed` status, or the Ledger entry has not yet been `cleared`.
- **Fix:** Review the "Earnings Cycle" section in the `Payouts & Ledger` documentation.

---

## ⚡ 4. Performance & Interface Issues

### Changes are not reflecting on the frontend?
- **Reason:** Aggressive page caching (WP Rocket, LiteSpeed, etc.) or browser cache.
- **Fix:**
    1. Perform a "Cache Flush" from MHM Rentiva settings.
    2. Try using the `cache="false"` parameter in shortcodes.

### On a Polylang or WPML site, visitors see another language's names?
- **Since 6.4.0:** the vehicle page's availability message and the search sidebar's fuel, transmission and category names appear in each visitor's own language. MHM Rentiva's shared caches hold no text; category names are read from your translation plugin's terms.
- **Fix if one language still shows wrong names:** translate the vehicle categories in your translation plugin, and clear your page cache.

### How do I set up a site in more than one language? {#multilingual-site}
Since 6.10.0, links, vehicle addresses, the language menu and hreflang lead to the page in the visitor's language. This was tested with Polylang.
1. **Pages:** create each MHM Rentiva page once per language, and link the pages as translations of each other in your language plugin.
2. **Vehicles:** do not translate them. Keep one copy of each vehicle; it is shown in every language. If your language plugin keeps a copy for every language, each copy has its own calendar and the same vehicle can be rented twice. MHM Rentiva warns you about this.
3. **Cart, checkout and My Account:** these pages belong to WooCommerce, so the WooCommerce add-on of your language plugin maps them. With free Polylang alone, the checkout appears in the main language.
4. **Vendor pages (Pro):** the vendor directory and every vendor page have an address in each language. The word in the address is the same in every language.

### Map or Location services are not working?
- **Reason:** Invalid Google Maps API key or restricted HTTP referer.
- **Fix:** Test the key from MHM Rentiva > Settings > API tab.

---

## 📝 Troubleshooting Checklist
If the issue persists, follow these steps:
1. Enable `WP_DEBUG` mode.
2. Review `AdvancedLogger` records (System Logs).
3. Temporarily disable other plugins to test for plugin conflicts.

## Changelog
| Date | Version | Note |
|---|---|---|
| 02.01.2027 | 6.10.0 | Setting up a multilingual site. |
| 23.12.2026 | 6.7.0 | Prices that cannot be calculated and bookings refused for the number of days. |
| 01.12.2026 | 6.5.0 | Remaining payment question added. |
| 18.11.2026 | 6.4.0 | Multilingual (Polylang/WPML) note added. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Detailed troubleshooting items for bookings, payments, and vendors added. |
