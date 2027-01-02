---
id: transfer-settings
title: Transfer Settings
sidebar_label: Transfer Settings
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

The Transfer Settings tab is where you configure payment, deposit rates, custom location types and airport pick-up rules for VIP transfer services. Access it from the **MHM Rentiva > Settings > Transfer Settings** tab.

---

## 🛠️ Quick Access Tools

Two shortcut buttons appear in the top-right corner of the page:

- **Manage Locations:** Opens the **Locations** tab of the Locations screen, where you define airports, hotels or custom zones.
- **Manage Routes:** Opens the **Routes** tab of the same screen, where you define transfer prices and lines between locations.

---

## 💳 Transfer Configuration

Rules that determine how customers pay for transfer bookings:

- **Payment Type:**
    - **Full Payment Required:** The full amount is collected at the time of booking.
    - **Deposit (Percentage):** Only a defined percentage is collected online; the remainder is paid later. A vehicle with its own deposit rate uses that rate instead of this setting.
    - **Pay in the vehicle** (since Pro 6.10.0): nothing is paid on the site. The visitor sends a request, you approve it, and the passenger pays in the vehicle. It applies to your own vehicles; transfers with a vendor's vehicle are paid as before. Needs MHM Rentiva 6.10.0.
- **Deposit Rate (%):** If the payment type is a deposit, this is the percentage collected online when the vehicle has no deposit rate of its own (1 to 100, default 20).
- **Custom Location Types:** Enter names for custom categories beyond the standard types (Airport, Hotel, Port / Cruise, Train / Bus Station, City Center, Hospital / Clinic), for example Stadium or Exhibition Center. Enter one per line. They are added to the **Type** list when you create a location under **MHM Rentiva > Locations**.
- **Ask for the address** (since Pro 6.10.0): Shows an optional address field for each end of the transfer that is not an airport, such as the hotel or home where the passenger is picked up or dropped off. On by default. The address is shown on the booking screen and in the transfer list.
- **Address suggestions (Geoapify API key)** (since Pro 6.10.0): Suggests addresses while the passenger types. Enter your own key from Geoapify, a map service with a free plan. The typed text goes to Geoapify through your site: the visitor's browser never gets the key, and Geoapify never gets the visitor's IP address. Leave it empty to have no suggestions.

---

## ✈️ Airport pickup

These settings apply to transfers that start at a location of the **Airport** type. See [VIP Transfer](../03-features-usage/vip-transfer.md#airport-pickup) for how they work.

- **Free waiting time (minutes):** How long the driver waits at no charge after the landing time. 0 means no free wait (default 60, at most 240).
- **Waiting fee after the free time:** An amount per 15 minutes in the site's currency, shown for information only and paid to the driver; the site does not collect it. Leave it empty to hide the fee line. A comma works as the decimal mark ("12,5").
- **Ask for the flight number:** Shows an optional flight number field to the customer (on by default).

Changes apply to new bookings only.

---

### 🖼️ IMAGE: TRANSFER SETTINGS PANEL
*(Settings > Transfer Settings tab: payment, custom location type and airport pickup fields)*

---

## 💡 Related Links
For full use of the transfer system, see the following documentation:
- [Location Management](../03-features-usage/locations.md)
- [Transfer Routes & Pricing](../03-features-usage/transfer-routes.md)
- [VIP Transfer](../03-features-usage/vip-transfer.md)

---

### Section Summary
- Use **Payment Type** to define your collection strategy (full/partial).
- Use **Custom Location Types** to extend the list of location types.
- Use the **Airport pickup** section to set the free waiting window and the flight number question.
- Use the **Quick Access** buttons to jump to the Locations and Routes tabs.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Pay in the vehicle, Ask for the address and Address suggestions added. |
| 01.12.2026 | Pro 6.7.0 | Airport pickup section added; quick access buttons open the tabs of the Locations screen; payment types match the plugin. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Transfer Settings documentation updated based on panel screenshot and code analysis. |
