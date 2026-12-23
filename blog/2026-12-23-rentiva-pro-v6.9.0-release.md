---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Period prices for one vehicle and minimum days per period"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

6.9.0 builds on the pricing calendar of MHM Rentiva 6.7.0: one vehicle can have its own price in a season or special period, and a period can ask for a minimum number of rental days. **Update MHM Rentiva (Lite) to 6.7.0 first, then Pro:** beside an older Lite, Pro 6.9.0 switches itself off with a notice. Pro runs no database step on this update. Licensed sites see a "6.9.0 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Period prices for one vehicle

The vehicle edit screen has a new **Period prices** box. For each season and upcoming special period, the vehicle follows the general rule, has its own multiplier (0.1 to 100) or a fixed daily price. **One day** shows the result while you type.

![Period prices box of a vehicle: fixed daily price in Summer and its own multiplier at Christmas](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Example: a vehicle costs 1,950 per day and has a fixed Summer price of 2,800. Five days in July cost 14,000. The weekday multiplier does not apply to a fixed price, and the vehicle needs a daily price of its own.

## Minimum days of a period

The season and special period forms have a **Minimum days** field. A rental with at least one charged day in the period needs that many days; when it touches more than one period, the highest applies. With 3 days for Summer, a two-day rental in July is refused.

Both apply only while season prices are switched on in the calendar. See [Pro: minimum days and period prices per vehicle](/docs/features-usage/pricing-calendar#pro).

## Vehicle swaps

A swap is refused when the new vehicle breaks the minimum or maximum rental days that the old one met. The message points to the booking edit screen, where staff can save outside the rules. Transfers are exempt.

---

**Where to get it.** MHM Rentiva Pro is available from your [wpalemi.com](https://wpalemi.com) account. The previous update is in the [Pro 6.8.1 release notes](/blog/rentiva-pro-v6.8.1-release).
