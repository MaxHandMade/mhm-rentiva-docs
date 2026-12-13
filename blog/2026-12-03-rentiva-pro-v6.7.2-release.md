---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Vendor commissions recorded while the licence is lapsed, paid bookings kept with their vendor, and e-mail and report fixes"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

6.7.2 keeps a vendor's account complete. Commissions are recorded while the licence is lapsed or being renewed, a paid booking stays with its vendor, and a cash-on-delivery order taken back to Processing holds its commission. Pro's saved e-mails print tag values as text, and the customer report counts every customer. **Update MHM Rentiva (Lite) to 6.5.2 first, then Pro:** beside an older Lite, Pro 6.7.2 switches itself off with a notice. Pro runs no database step on this update. Licensed sites see a "6.7.2 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Vendor commissions

- **Recorded while the licence is lapsed.** As long as Pro is active, credits, refunds and holds are written even when the licence has lapsed or is being renewed, so a vendor's earnings are complete when you renew. Paying out (payout requests, statements, balance clearing, the vendor panel) still needs the licence. Orders paid while Pro is deactivated are not recorded.
- **The remainder stays online** on a vendor's vehicle while the licence is lapsed, as with a licence.
- **A paid booking stays with its vendor.** A booking with money committed can be moved to the same vendor's other vehicles, not to another vendor's vehicle: "A paid booking cannot be moved to another vendor's vehicle. Cancel it and create a new booking." Requires MHM Rentiva 6.5.2.
- **Cash on delivery taken back to Processing.** An order moved from Completed back to Processing holds its vendor commission, with an order note to release it only once the payment is received. Completing the order again releases it.
- **Vendor panel:** a pending commission is released 7 days after the payment; the panel used to say it is released when the rental ends.

## Security

- **Pro's saved e-mail bodies** (vendor, message, payout and vehicle e-mails) print tag values such as a customer's name or a message as text. Requires MHM Rentiva 6.5.2.

## Vendors, reports and the License page

- **Vendor avatars:** the initials avatar is a real file under `uploads/mhm-rentiva-avatars/`. A signed-in vendor's header avatar no longer shows a broken image, and the vendor storefront's structured data no longer carries a `data:` address as its image.
- **Customer report:** on a site with more than 100 customers, the totals, groups and new / rented-again counts cover every customer of the period. The list shows the first 50.
- **License page:** opening **Deactivate on this site** no longer squeezes the move card's text; the confirmation opens below it.

## For developers

- **Filter** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: payment methods for which **Processing** means the money is not taken yet (default `cod`). They follow the cash-on-delivery rules above.
- **Removed:** the unused `hide_nav` attribute of `[rentiva_vendor_bookings]`. Pages that set it render as before.

---

**Where to get it.** MHM Rentiva Pro is available from your [wpalemi.com](https://wpalemi.com) account. The previous update is in the [Pro 6.7.1 release notes](/blog/rentiva-pro-v6.7.1-release).
