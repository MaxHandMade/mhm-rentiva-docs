---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Transfers paid in the vehicle, and vendor pages in every language"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


With 6.10.0 a transfer can be paid in the vehicle, and it asks where the passenger is picked up. Vendor pages answer in every language of a multilingual site. **Update Pro first, then [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 needs MHM Rentiva 6.7.0 or later; the language part, paying in the vehicle and refunds of a shared order need MHM Rentiva 6.10.0. Two database steps run by themselves and keep your data. Licensed sites see a "6.10.0 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Transfers

- **Pay in the vehicle:** a new payment type for transfers with your own vehicles. The visitor sends a request, you approve it, and the passenger pays in the vehicle. It is off until you choose it; vendor vehicles are paid as before.
- **The passenger's address:** a transfer asks for the address at each end that is not an airport. You see it on the booking screen and in the transfer list.
- **Address suggestions:** with your own Geoapify key, addresses are suggested while the passenger types. The visitor's browser never gets the key, and Geoapify never gets the visitor's IP address.
- **A search that offers what can be had:** no past times and no vehicles in maintenance, and only places joined by a route. On a site with many vehicles it answers in a fraction of a second.
- **Luggage in plain words:** cards say how many large and small suitcases fit. Passengers, luggage and the flight number are on the cart, the order and its e-mails.

See [Transfer Settings](/docs/core-configuration/transfer-settings).

## Vendors and languages

- The vendor directory and the vendor pages have an address in every language, and the language menu leads to the same vendor.
- Inside a language plugin's menu Pro looked switched off, because the licence took the language in the address for another site. That is fixed, and sites licensed today keep their licence.
- Pro now ships in nine languages besides English: Dutch, Polish and Russian are new.

## Bookings

- A vehicle change, a flight delay or a sale saved at the same moment can no longer put two bookings on one vehicle.
- When a cancelled booking shares its order with another vendor's booking, its share is not refunded by itself; you decide.
- A location can carry an address, a phone number, opening hours and a map position for visitors. See [Locations](/docs/features-usage/locations).

---

**Where to get it.** MHM Rentiva Pro is available from your [wpalemi.com](https://wpalemi.com) account. The previous update is in the [Pro 6.9.1 release notes](/blog/rentiva-pro-v6.9.1-release).
