---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — A profile address for approved vendors, vendors on the vehicle cards, and payout statements that list refunds on their own line"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1 is a small update for the vendor marketplace. A vendor you approve now gets their profile address, so their card in the directory links to their page, and an approved vendor keeps the vendor role when you save their user profile. Rental vehicle cards show the vendor, and the payout statement lists customer refunds on a line of their own. **Update MHM Rentiva (Lite) to 6.5.1 first, then Pro:** beside an older Lite, Pro 6.7.1 switches itself off with a notice. Pro runs no database step on this update. Licensed sites see a "6.7.1 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Vendors

- **Approving a vendor gives them their profile address,** so the vendor's card in the directory links to their page.
- **An approved or unsuspended vendor keeps the vendor role** when an administrator saves their user profile.
- **Rental vehicle cards show the vendor:** a **Dealer** tag, the vendor's name as a link, and the rating.
- **Vendor ledger:** the **Status** column is translated.
- **Vendor application screen:** **Agreement accepted** shows the time in the site's time zone.
- **The warning "Vendor commissions are not being recorded"** is hidden on a site without vendors.

## Payout statements

- **Customer refunds are a separate "Period refunds" line,** no longer counted as penalties. Earlier statements show each refund once. The totals are unchanged.

## Locations

- **Locations > Latest transfer** shows the date of the last transfer booking.

## License

- **The site check during activation** answers with the site hash only. The `MHM_RENTIVA_LICENSE_PING_SECRET` constant is no longer read, so you can remove it from `wp-config.php`.

## Editors

- **Messages:** the **Hide navigation** option is removed from the editors. It had no effect, and existing pages are unchanged.
