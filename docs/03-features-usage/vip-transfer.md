---
id: vip-transfer
title: VIP Transfer Module
sidebar_label: VIP Transfer
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

The VIP Transfer module is designed to manage chauffeured transportation services (Airport transfers, intercity travel, etc.) separately from standard vehicle rentals. This module is built on route-based pricing and capacity control.

---

## Places and routes

Use **MHM Rentiva > Locations** to define the points you serve and the prices between them. The screen has two tabs:

1. **Locations:** The places where transfers start or end (Airport, Hotel, City Center, etc.), see [Location Management](./locations.md).
2. **Routes:** The connection between two places with a fixed price or a price per kilometre, a vendor price range, and the option to add the way back in one step, see [Transfer Routes](./transfer-routes.md).

A location in use, and a route a vehicle offers, cannot be deleted.

---

## Capacity and vehicle compatibility

The most critical factor in transfer bookings is passenger and luggage count.
- **Passenger Count:** Filtering is based on the seating capacity stated in the vehicle registration.
- **Luggage Capacity:** The luggage count specified in the booking form is compared against the vehicle's luggage volume.

:::warning Important
If a vehicle is a "VIP Minibus" with an 8-person capacity, it will not appear in results when a group of 10 people searches.
:::

---

## Route-based search

- Vehicles are filtered based on routes matching the selected pick-up and drop-off points.
- If a vendor price exists, it is used; otherwise, the route price applies.
- Passenger and luggage capacity is automatically verified.

---

## What the customer sees

1. **Search:** The [search bar](./shortcodes/transfer-search.md) has **From** and **Drop-off point** (with a button to swap them), **Date**, **Time** and one **Passengers and luggage** button that opens adult, child, big bag and small bag counters.
2. **Results:** The [results page](./shortcodes/transfer-results.md) shows the route and the search, with **Change search**, a vehicle type filter, sorting by price or capacity, and a list or grid view. Each vehicle is its own card with the total price and, for several passengers, the price per person. A vehicle from a vendor carries a **Dealer** tag with the vendor's name (a link to the vendor's profile) and rating.
3. **Add-ons and flight:** **Select** opens the **Complete your journey** dialog. For an airport pick-up it first asks for the flight number; below it, the add-ons for transfers are listed with their prices and a running total. **Continue without add-ons** skips the optional ones; required add-ons are still added.
4. **Payment:** The vehicle and its add-ons go to the WooCommerce cart. The deposit is shown in the cart and at checkout.
5. **Confirmation:** A "Transfer" type booking appears in the admin panel.

The [popular routes](./shortcodes/popular-routes.md) cards on your home page lead into this search with the route already chosen.

### Transfer add-ons

A transfer add-on is a normal additional service whose type is **Transfer only** or **Both**.

- **Maximum quantity:** When an add-on's **Maximum quantity** is more than 1, the dialog shows a quantity stepper, and the price is multiplied by it. The cart and order line read, for example, "Child seat × 2".
- **Child seat:** On the add-on's edit screen, tick **Child seat: on a transfer with children, comes pre-ticked**. When the search has children, that add-on is already ticked, with one seat per child up to its maximum quantity, even when it is required. The customer can untick it. The **Note for the customer** under it is shown with the add-on; if you leave it empty, a note about the legal rule (children under 150 cm and 36 kg need a child seat, and over 135 cm may use the seat belt in the back) is shown.

---

## ✈️ Airport pick-up {#airport-pickup}

When a transfer starts at a location whose type is **Airport**, the booking can carry a flight number and a free waiting window, and a reported flight delay moves the pick-up.

### Settings

Under **MHM Rentiva > Settings > Transfer Settings**, the **Airport pickup** section has:

- **Free waiting time (minutes):** How long the driver waits at no charge after the landing time. 0 means no free wait. The most you can set is 240.
- **Waiting fee after the free time:** An amount per 15 minutes, in the site's currency. It is shown for information only and paid to the driver; the site does not collect it. Leave it empty to hide the fee line.
- **Ask for the flight number:** Shows an optional flight number field.

Changes apply to new bookings only. A booking keeps the waiting terms the customer was shown.

### What the customer sees

In the **Complete your journey** dialog, an airport pick-up shows **Your flight** with the optional **Flight number** field (airline code and number, for example TK 1984). Under it the customer reads that a delayed flight moves the pick-up with no charge, how many free minutes are included, and the fee for further waiting. The flight number is stored on the booking. If you turn off **Ask for the flight number**, none is asked or kept.

The waiting time is held on the vehicle's calendar, but the customer is shown the booking's end time without it.

### Reporting a delay

An administrator reports a delay from the **Report delay** box on the booking screen. The box appears on airport pick-ups that are pending or confirmed, until the planned pick-up plus the free wait has passed. The vehicle's vendor can do the same with **Report delay** on the booking's page in the vendor panel; a vendor whose account is not active cannot.

1. Enter the **New estimated landing** (date and time). The date starts on the planned day; change it for a landing after midnight. It cannot be earlier than planned.
2. Optionally add a note.
3. The box previews the new pick-up time and whether it **overlaps** the vehicle's next booking, with the buffer included.
4. **Save delay.** The booking is saved even when it overlaps. **Remove delay** puts the booking back.

The pick-up and return move together within the booking. No e-mail goes to the customer; **My Account** shows the planned and the new pick-up time. Editing the booking's dates by hand, or giving it another vehicle, removes the delay record.

### Overlaps with the next booking

When a delay runs into the next booking on the same vehicle:

- the administrator and the vendor get an e-mail ("A flight delay runs into booking #…"),
- the bookings list shows a box, and the **Bookings** menu entry a count,
- the **Transfer operations** box on the WordPress dashboard lists the overlaps and the airport pick-ups of the next 24 hours.

A new overlap is also reported when a change to the buffer causes it.

:::tip Use a system cron
Overlap checks and the reminders below run on WP-Cron, which only runs when the site gets visitors. On a quiet site, set up a real system cron (for example `wp cron event run --due-now` every minute).
:::

### Giving the next booking another vehicle

An overlap can be solved by moving the next booking to another vehicle. Open the overlapping booking (from the booking screen, the list, or the dashboard box) and choose **Assign a vehicle**. The administrator, or the active vendor who owns the vehicle, can do it for a pending or confirmed booking that has not begun.

- The dialog lists the vehicles that fit, marked **Same class** or **Higher class**. Vehicles that do not fit are listed under **Not listed** with the reason. A vehicle fits when it is in the same fleet (the same vendor, or the site's own), in the same city, has the same transmission and at least as many seats, is the same or a higher class (no vehicle with a lower daily price), and is free for the booking's dates, buffer included.
- The customer's payment and the vendor's earnings do not change.
- The customer gets an e-mail with **I approve** and **I do not approve**. The buttons open an approval page (no sign-in needed) where the customer gives the answer; the same answer can be given in My Account. The link works until the pick-up time.
- The booking stays **Confirmed**, with a badge next to it: **Vehicle change awaiting approval**, **Customer approved**, **Customer did not approve** or **No answer, new vehicle stands**.
- If the customer declines, the overlap stays open: assign another vehicle, or cancel with a full refund by hand. Nothing is cancelled or refunded automatically. If the customer does not answer by the pick-up time, the new vehicle stands.
- Two hours before the pick-up, when the customer declined or the e-mail could not be sent, the team gets a "Call the customer" e-mail.
- If the customer has no e-mail address, confirm you spoke to them by phone and tick that box; the booking is marked "Confirmed by phone (stated)".

The three e-mails (customer, vendor and administrator, and the call reminder) can be edited on the e-mail templates screen.

If the add-on that answers an approval link is not active (Pro switched off or its licence lapsed), the link opens a plain "This link is no longer valid." page.

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGE COMING SOON: Transfer Search Form</strong><br/>
  <em>Frontend view of the transfer search engine.</em>
</div>

---

### Section Summary
- **Transfer** is a route- and capacity-focused module.
- **Pricing** can be fixed or distance-based.
- **Capacity limits** (passenger/luggage) are automatically enforced by the system.
- **Airport pick-ups** take a flight number, a free waiting window and a reported flight delay; an overlap can be solved by assigning the next booking another vehicle.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Redrawn search, results and add-on dialog; add-on quantity and child-seat setting; airport pick-up with flight number, waiting window, delay reporting, overlap warnings and vehicle change; Locations and Routes on one screen. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 26.03.2026 | 4.23.0 | Route-based search engine, vendor pricing, max_price, and City-to-Point hierarchy added. |
| 18.03.2026 | 4.21.2 | Content updated to the hybrid model. |
| 26.02.2026 | 4.21.0 | Initial version created. |
