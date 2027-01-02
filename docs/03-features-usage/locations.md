---
id: locations
title: Location Management
sidebar_label: Location Management
sidebar_position: 7
slug: /features-usage/locations
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

The Locations screen is where you define the places (airport, hotel, city centre and so on) your vehicle rental and transfer service works from, and the transfer routes between them. Open it from **MHM Rentiva > Locations**.

The screen has two tabs: **Locations** and **Routes**. This page covers the Locations tab. The Routes tab is described in [Transfer Routes](./transfer-routes.md).

:::note Upgrading
The separate **Transfer Routes** menu entry is gone. An old bookmark or link to it opens the **Routes** tab of this screen.
:::

---

## 📍 The Locations tab

Three cards sit above the list: the number of locations (with how many are open for rental and how many for transfers), the number of routes, and the date of the latest transfer booking.

The list can be searched by name and filtered by type, city and service (Rental or Transfer). Each row shows the location's city, type, the services it is open for, the number of routes that start or end there, and its order. Select the route count to open the Routes tab filtered to that location.

---

## ➕ Adding or editing a location

Use the form next to the list (on a phone it folds above the list). It has these fields:

- **Name:** What the customer sees, for example "Dalaman Airport".
- **City:** Pick the city from the list. Vendors only see the locations and routes of their own city.
- **Type:** Airport, Hotel, Port / Cruise, Train / Bus Station, City Center, Hospital / Clinic, or one of your own types (see [Transfer Settings](../02-core-configuration/transfer-settings.md)). A transfer that starts at an **Airport** location gets the [airport pick-up](./vip-transfer.md#airport-pickup) features.
- **Order:** Lower numbers come first in lists.
- **Where it shows:** Tick **Car rental searches** if the place can be a pick-up and return point for rentals, and **Transfer searches** if it can be the departure or arrival of a transfer route. A location with transfer turned off cannot be used on a new route. A route that already uses it stays, is marked "Location closed to transfers", and no longer shows in searches.
- **Information for visitors (optional)** (since Pro 6.10.0): **Street address**, **Phone**, **Opening hours** and **Map position**. For the position, right-click the place on a map, copy the two numbers and paste them. A theme that supports it shows this information to visitors.

A new location does not show in transfer searches until you link it to a route.

---

![Locations tab](/img/docs/screens/locations-tab.webp)

*Locations > Locations tab: cards, filters, the location list and the form*

---

## 🗑️ Deleting a location

A location that is still in use cannot be deleted: its **Delete** button is disabled, and the server refuses the request as well. A location is in use when any of these point at it:

- a route (as departure or arrival),
- a vehicle's rental location,
- a vehicle's transfer locations,
- a vendor's location,
- a transfer booking, past ones included,
- the default rental location setting.

If a delete is refused, the message names what uses the location. If you no longer need the place, turn off **Car rental searches** and **Transfer searches** for it instead.

---

## 🚘 Vehicle assignment

A vehicle is tied to a location through its rental location. When a customer picks a location, only the vehicles that serve it are listed.

---

## 🗺️ Transfer connection

Locations are the departure and arrival points of VIP Transfer routes. A route cannot be created until its places exist here and are open for transfers.

### City → point hierarchy

Every location has a **city**. This keeps vendors to their own area:
- **Administrator:** Sees and edits all locations and routes.
- **Vendor:** Sees only the locations in their own city. The vehicle submission form lists only locations and routes of that city.
- **Search:** Route-based search shows the customer only active vehicles of the relevant city.

---

### Section Summary
- **Define your points** on the Locations tab, then link them with routes on the Routes tab.
- **Where it shows** decides whether a place is used for rentals, transfers or both.
- **A location in use cannot be deleted;** turn it off instead.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Address, phone, opening hours and map position for visitors. |
| 01.12.2026 | Pro 6.7.0 | Locations and Routes are one screen with two tabs; a location in use cannot be deleted; fields the form does not have removed from this page. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 26.03.2026 | 4.23.0 | City field and City→Point hierarchy documentation added. |
| 19.03.2026 | 4.21.2 | Location Management usage guide created. |
