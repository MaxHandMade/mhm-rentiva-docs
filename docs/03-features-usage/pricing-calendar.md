---
id: pricing-calendar
title: "Pricing Calendar"
sidebar_label: "Pricing Calendar"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

The pricing calendar decides what a vehicle costs on each day. Seasons, one-time dates and weekday surcharges are set here, on one page, and a preview shows the result before you save. Open it at **MHM Rentiva > Pricing calendar**.

It is part of MHM Rentiva from version 6.7.0. Two of its options, minimum days per period and period prices per vehicle, need [MHM Rentiva Pro](#pro).

The screen with four seasons and two special periods. The preview shows which rule prices each day (click the image to enlarge):

[![Pricing calendar screen: twelve-month preview, day lookup, seasons, special periods and weekday multipliers](/img/docs/screens/pricing-calendar-en.webp)](/img/docs/screens/pricing-calendar-en.webp)

---

## How the price of a day is calculated

Each day of a rental is priced on its own and the days are added up:

1. The vehicle's daily price × the **Base price multiplier**.
2. × the multiplier of the **special period** the day is in; otherwise that of its **season**; without either, 1.00.
3. × the multiplier of the **weekday**.

**Example.** A vehicle costs 1,000 per day, Summer is 1.30 and Saturday is 1.20. A Saturday in July costs 1,000 × 1.30 × 1.20 = **1,560**. If that Saturday is also in a special period with 1.50, the special period replaces the season: 1,000 × 1.50 × 1.20 = 1,800.

A rental that crosses from one season into another pays each day by its own rule. The deposit and the remaining amount are worked out from that total.

---

## Seasons

Seasons repeat every year and start and end on any day you choose. Click **Add season**, give it a name, a start, an end (the end day is included) and a multiplier, then **Apply changes**.

- A season may pass New Year, for example 1 December to 28 February.
- Seasons cannot overlap.
- On days without a season, vehicles are rented at their daily price.

The list of seasons:

![Seasons table: Spring, Summer, Autumn and Winter with dates, multiplier, effect and minimum days](/img/docs/screens/pricing-calendar-seasons-en.webp)

The form for a season. **Minimum days** needs Pro:

![Season form for Summer: name, start, end, multiplier and minimum days](/img/docs/screens/pricing-calendar-season-form-en.webp)

## Special periods

A special period has one-time dates: a holiday, a trade fair, New Year. On those days it replaces the season; the weekday multiplier still comes on top. Special periods cannot overlap each other. A past period stays in the list as **Past** and no longer affects any price.

## Weekdays and base price multiplier

- **Weekdays:** one multiplier for each day of the week. 1.00 means no change. The old weekend multiplier is now on Saturday and Sunday.
- **Base price multiplier:** applied first, to every vehicle. 1.00 leaves prices as they are, 1.10 raises them all by 10%.

## Switch season prices on or off

**Apply season and special period prices** turns seasons and special periods on or off without deleting them. The base multiplier and the weekday multipliers always apply.

---

## Check before you save

- The **Preview** shows twelve months and which rule prices each day, including changes you have not saved yet.
- **Look up a day** shows the calculation for one date and a sample daily price.
- Nothing reaches your customers until you click **Save Changes**. If a period form is still open, apply or cancel it first.
- If someone else saved the calendar while you were working, your save is refused, so neither of you overwrites the other. **Discard and reload** loads their version.

Here 17 July 2027, a Saturday, is looked up: 1,000 × Summer 1.30 × Saturday 1.20 = 1,560.

![Preview of twelve months with a colour per season, and Look up a day: 17 July 2027 costs 1,560](/img/docs/screens/pricing-calendar-preview-en.webp)

---

## What customers see

- Vehicle cards without dates show the base price. A search with dates, the booking form and the cart show the real price of those days.
- A vehicle that is already in a cart follows the current calendar. If its total changed, the payment page shows the new total and asks the customer to confirm it once more.
- Pages can show an old price for up to five minutes after you save, because of the plugin's cache. A page cache of your own can hold it longer; clear it after a price change.
- **Existing bookings keep their price.** A booking is priced again only when you change its vehicle, dates or services.

Example: a vehicle that costs 1,950 per day, rented from Thursday 15 to Monday 19 July. Four days at the Summer price (× 1.30) make 10,140; Saturday and Sunday (× 1.20) add the **Day difference** of 1,014:

![Booking form summary: rental for 4 days, day difference, total and deposit](/img/docs/screens/pricing-calendar-customer-price-en.webp)

---

## Pro: minimum days and period prices per vehicle {#pro}

These two need MHM Rentiva Pro 6.9.0 with MHM Rentiva 6.7.0.

**Minimum days of a period.** The season and special period forms have a **Minimum days** field. It applies when even one charged day of the rental falls in the period. When a rental touches more than one period, the highest minimum applies. Leave it empty to use the general minimum from the settings. Example: with 3 days for Summer, a two-day rental in July is refused.

What the customer sees with a minimum of 3 days in Summer and a two-day rental:

![Booking form refusing a two-day rental in July: minimum rental period is 3 days](/img/docs/screens/pricing-calendar-min-days-en.webp)

**Period prices of one vehicle.** Edit a vehicle and find the **Period prices** box. For each period choose:

| Choice | What it does |
| --- | --- |
| **Use the general rule** | The multiplier from the pricing calendar. |
| **Different multiplier** | A multiplier for this vehicle only, from 0.1 to 100. |
| **Fixed daily price** | This price per day. The weekday multiplier is not applied. The vehicle needs a daily price of its own. |

Example: a vehicle costs 1,950 per day and has a fixed Summer price of 2,800. Five days in July cost 14,000.

The box with a fixed price for Summer and a different multiplier for Christmas. **One day** shows the result while you type:

![Period prices box of a vehicle: fixed daily price in Summer and its own multiplier at Christmas](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

When you delete a period, its rows on the vehicles are removed too. While season prices are switched off, neither option applies.

---

## After updating from 6.6

Your old season and weekend settings are moved into the calendar automatically, and prices stay the same. Two cases are worth knowing:

- If your server and your site use different time zones, days at the very start or end of a month could be priced by the wrong month before. The calendar uses the booking date itself, so those days may now have a different, correct price. A notice tells you when this applies to your site.
- If a developer had stored a base multiplier outside 0.1 to 100, it is brought to the nearest limit.

If you go back to 6.6, change the season settings there and then update again, the calendar from your first update is kept.

---

## If prices cannot be calculated

| Message | What to do |
| --- | --- |
| "The pricing calendar cannot be read, so prices cannot be calculated and bookings are stopped." | Open the pricing calendar, check the values, enter your seasons again and save. Saving repairs the calendar. |
| "The pricing calendar could not be found, so standard prices apply." | Open the pricing calendar and save it once. |
| "Prices cannot be calculated right now. Please try again." (shown to customers) | Usually a short database problem. If it stays, look at the two messages above in your admin area. |

---

## For developers

- Filter `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): change the rule of one day for one vehicle.
- Filter `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): change the minimum number of days.
- REST, administrators only: `GET` and `PUT mhm-rentiva/v1/pricing-calendar`, and `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Page created. |
