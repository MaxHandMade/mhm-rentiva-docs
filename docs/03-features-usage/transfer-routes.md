---
id: transfer-routes
title: Transfer Routes and Route Management
sidebar_label: Transfer Routes
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Routes are the connections between two places, with the price of travelling them. You manage them on the **Routes** tab of the Locations screen: **MHM Rentiva > Locations**, then **Routes**.

There is no separate Transfer Routes menu entry any more. An old bookmark to it opens the Routes tab. The places a route connects are defined on the other tab, see [Location Management](./locations.md).

---

## The Routes tab

Three cards sit above the list: the number of routes (and how many are in the showcase), how many routes have vehicles on them (and how many vehicles), and how many routes are priced per kilometre (and how many have a fixed price).

You can search the list, and filter it by location or showcase. A location filter chosen from the Locations tab shows as "Location: …" with a link to remove it. Each row shows the route, its distance and time, the price, the vendor ceiling and the number of vehicles. Select the vehicle count to list the vehicles that offer the route.

A route whose departure or arrival location was later closed to transfers stays in the list, marked "Location closed to transfers", and does not show in searches.

---

## Adding or editing a route

Use the form next to the list. A route has these fields:

- **Departure** and **Arrival:** Only locations that are open for transfers are listed.
- **Distance (km)** and **Duration (min):** Both must be greater than zero.
- **Pricing:** **Fixed price** or **Per kilometre**.
- **Price:** The fixed price, or the price per km.
- **Vendor minimum** (fixed price) or **Minimum price** (per kilometre): The lowest price a vendor may ask. Leave it empty for no minimum. On a per-kilometre route it is also the least a customer pays.
- **Vendor ceiling:** The highest price a vendor may ask on this route. Leave it empty for no ceiling. It cannot be lower than the price or the minimum.
- **Showcase:** Shows the route first in the [popular routes](./shortcodes/popular-routes.md) section.
- **Add the way back too** (new routes only): Also creates the route from arrival to departure with the same distance, duration and prices. It is unavailable when a route back already exists. If the way back cannot be added, neither route is saved.

On a per-kilometre route the form shows a preview, such as "12 km × 1.50 = 18.00. The customer sees 18.00.", and tells you when the minimum price applies instead.

A route must have a price. An empty price is refused, so a route can no longer end up free by accident. A price of 0 you type yourself is kept.

### Rules the form enforces

- Departure and arrival must be different places.
- A second route between the same two places in the same direction is refused. The way back is a separate route.
- The vendor ceiling cannot be lower than the price or the minimum price.

---

![Routes tab](/img/docs/screens/routes-tab.webp)

*Routes tab: the route form priced per kilometre, with its preview and "Add the way back too"*

![Routes tab with a vehicle list open](/img/docs/screens/routes-vehicle-list.webp)

*Routes tab: a route's vehicle list opened from the Vehicle column*

---

## Deleting a route

A route that vehicles still offer or price cannot be deleted. **Delete** is disabled and the server refuses the request. Remove the route from the vehicle's transfer routes first; the vehicle count on the row lists the vehicles.

---

## Vendor pricing

In a multi-vendor setup each vendor sets their own price for the routes they serve, inside the range you defined:

- You set the price, the **Vendor minimum** and the **Vendor ceiling** when you create the route.
- The vendor enters a price within that range in the vehicle submission form.
- The transfer search uses the vendor's price. If the vendor set none, it uses the route price.

---

## Transfer search

When a customer searches, the routes matching the chosen departure and arrival are found, and vehicles assigned to those routes are filtered by passenger and luggage capacity. Prices from different vendors for the same route can be compared. The search itself is described in [VIP Transfer](./vip-transfer.md).

---

### Section Summary
- Define **routes** between places that are open for transfers.
- Choose a **fixed price** or a **price per kilometre**, and a vendor range.
- Use **Add the way back too** to create both directions at once.
- A route a vehicle offers cannot be deleted.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Routes moved to the Routes tab of the Locations screen; the way back, per-kilometre preview and vehicle list added; a route in use cannot be deleted; same-place and duplicate routes refused; an empty price is refused. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 26.03.2026 | 4.23.0 | Vendor pricing model, max_price, route-based search engine, and City-to-Point hierarchy added. |
| 19.03.2026 | 4.21.2 | Transfer Routes (Route Management) usage guide created. |
