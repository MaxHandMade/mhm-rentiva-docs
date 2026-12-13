---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — A rebuilt vendor panel with messaging, new Reports, Export and Locations screens, and spreadsheet files that cannot run formulas"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

6.7.0 rebuilds what vendors and administrators work in. The vendor panel has a new shell with an overview, listings, bookings, earnings, trust score, profile and messages; customers and vendors write to each other from My Account and the vendor panel, and administrators can warn, suspend or bar a vendor. Reports, Export, Locations and Payout requests are new admin screens, and the license screen is redesigned. Every CSV and XLS file Pro writes now escapes spreadsheet formulas, and the Export screen needs the manage options permission. On a vendor's vehicle the remaining amount is paid online before free cancellation ends, and the vendor commission is written for every paid order. **Update MHM Rentiva (Lite) to 6.5.0 first, then Pro:** beside an older Lite, Pro 6.7.0 switches itself off with a notice. Pro runs no database step on this update. Licensed sites see a "6.7.0 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

:::caution Customer questions about a vendor's vehicle now go to that vendor
After updating, a customer's question about a vendor's vehicle reaches the vendor. To keep receiving them yourself, set Settings > Messages > Customer questions to the site. Without the vendor marketplace everything still goes to the site.
:::

:::caution Report figures for the same period can differ from 6.6.0
Several report calculations were wrong and are fixed (see Reports below), so the same period can show different numbers than before.
:::

:::caution The Export screen needs the "manage options" permission
A role that has only the "export" permission is now refused (403) on the Export screen, its downloads and its REST routes.
:::

## Security

- **Every CSV and XLS file Pro writes** (exports, report files, the payout CSV) escapes spreadsheet formulas, also after a separator or a line break in ;-separated locales such as Turkish and German.
- **The Export screen, its downloads and its REST routes need the "manage options" permission** (see the box above).
- **A vendor's profile photo type is read from the file,** not from what the browser reports, and a listing's city, location and route are limited to the vendor's city on the server too.

## Messages between customers and vendors

- **Customers (My Account) and vendors (vendor panel) have messages:** the list and the conversation side by side, a new message, a question to a vendor, report to the site, and an e-mail on a new message. Under the booking box on a vehicle page, a line says who answers, and "Ask about this vehicle" opens the question form.
- **Limits:** a customer can open 5 new conversations and send 30 messages an hour, each up to 2,000 characters. A second question about the same vehicle or booking joins the open conversation. Before a booking, phone numbers, e-mail addresses and links in messages are hidden.
- **The admin Messages screen has six boxes:** All, Own vehicles, General questions, Vendor conversations, Reported and 24 hours unanswered. A reminder e-mail goes out for conversations unanswered for 24 hours.
- **Conversations are no longer included in the WordPress export file** (Tools > Export). A deleted customer's conversations can be found from a privacy request by their last e-mail address.

## A rebuilt vendor panel

- **A new shell:** the page title is the section's name, the vendor's name and rating sit above it, the menu is a row of tabs above the content (like My Account), "+ New listing" opens the form inside the panel, and "Log out" sits next to it.
- **Overview, listings and bookings are redrawn:** balance cards, a to-do list, pick-up and return times, a booking details page and "report an issue". New screens show the trust score, My profile (photo, public address, phone, city, about) and a booking archive (All, Upcoming, Past, Cancelled).
- **A new payout IBAN, safely:** a vendor asks for another IBAN from My profile; a 6-digit code is e-mailed, the site owner approves, and payouts keep going to the IBAN on record until then.
- **The vendor directory, profile and application pages are redrawn** and sit between the theme's header and footer on block themes. A vendor profile lists every active vehicle (vehicles nobody had rated were left out), and the Become a Vendor tab in My Account is as wide as the other tabs.
- **Fixed in the panel:** the report and appeal window never opened; after a rejected withdrawal an appeal could stay open and still write a penalty; the same penalty could be refunded twice; an accepted report made the listing permanently excused; a vendor could report another vendor's listing, booking or penalty, or take another vendor's old profile address. The bookings table no longer cuts off its buttons, the booking details page has its styles and the store's amount format, ledger movements show readable names, no payout form is drawn for a request that would be refused, the new-listing form's messages are translatable, a second photo no longer drops the first, and an empty engine size no longer shows as "0".

## Payouts and vendor accounts

- **The Payout requests screen.** Requests are approved one by one with the bank's transfer number, which is printed on the receipt, or rejected with a reason; vendor management has "Reset the IBAN". The vendor sees the receipt link and the rejection reason, and a vendor can have one open payout request at a time.
- **Warn a vendor** from a conversation or the vendor's page: the vendor is e-mailed and sees the warning in the panel, and warnings count for twelve months toward a suspension suggestion. Suspend works only on an active vendor and lifting it only on a suspended one; otherwise the request is refused (409).
- **Cancel and bar a vendor account:** listings come down, open conversations close, the remaining balance goes into one payout request and the vendor is e-mailed. A Banned tab lists these accounts, a barred vendor cannot apply again, and Tools > Export Personal Data includes the warnings and the ban record.
- **Fixed:** the "freeze all vendor payouts" setting now stops payouts, a payout request can be rejected, a pending request shows the right date, and an e-mail template that was never sent is sent.

## Money on vendor bookings

- **On a vendor's vehicle the remaining amount is always paid online before free cancellation ends;** Lite's Remaining payment setting applies to the site's own vehicles. A vendor transfer booked too late for a deposit is paid in full. The vendor panel's booking page shows where the remaining amount stands (due by a date, bank transfer pending, on hold, unpaid, paid) instead of "Due at pickup".
- **The vendor commission is written for every paid order** of a booking (deposit, remaining amount, price change) when the order is Processing, instead of only when it is Completed; cash on delivery is still written at Completed.
- **A paid order that leaves its paid status without a full refund** has its commission held out of the vendor's balance, pending figures and payouts, and an admin notice offers to release it or to refund the order in WooCommerce.
- **A booking with a payment made or in progress cannot be swapped** between the site's vehicles and vendor vehicles; on the same side it keeps its terms.
- **Vendors get an e-mail** when a booking is made on their vehicle or its status changes, also when the change runs in the vendor's own page visit on sites with `ALTERNATE_WP_CRON`. The e-mail carries only the customer's name, the visible booking number and the store currency, no longer says "Payment Status: Unknown", and a body saved in the template editor no longer freezes the amount, the payment state or "Car Rental" as fixed text.

## Reports

- **The Reports screen is rebuilt:** one period control for all tabs, a comparison with the previous period, and charts with a screen-reader summary and a table form.
- **Fixed calculations:** the daily average revenue was divided only by days that earned; average occupancy ignored vehicles never rented; the last day of the period was not counted as rented; the vehicle revenue total stopped at 20 vehicles; "new customer" counted returning customers; an unrecorded payment method showed an untranslated "Unknown".

## Export

- **The Export screen is rebuilt** with Bookings, Vehicles and App logs tabs, filters, a preview, a file box and a history. CSV dates are in the site's time instead of GMT; booking files gain the vehicle, the pick-up and return times and the transfer places; CSV headers follow the site language. The history keeps the last 50 exports instead of one week. A licensed administrator gets an Export shortcut on the bookings list.
- **Fixed:** vehicle JSON files no longer carry app-log fields, JSON exports are no longer cut at 50 rows, the preview count equals the file, and an export with no records downloads nothing and says so.
- **Deprecated:** in JSON exports the old date and contact keys stay next to the new `created` and `customer_*` keys, and are removed in 7.0. The empty "regional distribution" report figure is removed in 7.0 as well.

## Locations, routes and VIP transfers

- **Locations and Transfer Routes are one screen with two tabs;** the old Transfer Routes menu entry is gone and its address opens the Routes tab. A route can add its way back, shows a per-km price preview and lists its vehicles.
- **Fixed:** a location or route that listings, vehicles, vendors or past bookings still use could be deleted, and they lost their place name; now Delete is disabled and the server refuses it. A second route between the same two places, and a route that starts where it ends, are refused. A route saved with an empty price no longer shows as free.
- **The VIP transfer search bar, results, add-on dialog and popular routes are redrawn,** with a child-seat setting and a vendor line. A transfer add-on can be taken more than once, up to its own maximum.
- **Airport transfers carry a flight number and a free waiting window.** A reported flight delay moves the pick-up within the booking, tells the admin and the vendor, warns about overlaps and shows in a dashboard box. When a delay runs into the next booking on the same vehicle, an administrator or the vendor can give that booking another vehicle of the same class or higher, and the customer approves or declines from an e-mailed link.

## License screen, translations and the admin look

- **The license screen is redesigned,** with the key shown masked, ten clear states (none, active, expiring, grace, expired and more) and a layout that fits a phone. It no longer shows an expired key as "Lite edition active", and after the grace period it says the site has been offline too long instead of "0 more days".
- **German, Spanish, French, Italian and Brazilian Portuguese translations ship with Pro,** next to Turkish.
- **Pro admin screens share the admin look of MHM Rentiva:** 4 px cards, round status badges, one block spacing and notices under the page title. On a phone, wide tables scroll inside their box and Reports amounts no longer overflow. On themes with a narrow content column, the vendor panel's Messages screen shows the list or the conversation instead of squeezing the conversation to one word a line.
- **Also:** the advice to give IBANs and identity documents an encryption key of their own can be put away ("Got it, do not show this again") and stays in Tools > Site Health. Text a person writes (listing brand, notes, messages, reports, rejection reasons, receipts, the About text) keeps "%10" and backslashes; text saved earlier is not restored. After a WordPress import the admin no longer shows a notice pointing to a "Transfer Import" page that never existed, and the German License screen no longer says "noch" twice.

## For developers and site owners

- **Removed:** the REST routes `/customer/messages*` and `/customer/bookings`. The admin locations and routes use new `admin/places` REST routes; the old form handlers stay for this release.
- **New filter** `mhmrentiva_pro_unpaid_processing_methods` lists the payment methods whose commission waits for Completed (cash on delivery by default). Ledger rows can carry the new status `held`, which no balance or payout counts.
- **On update:** export history moves from its one-week cache to a stored option on first read, report caches rebuild on first view, and an hourly reminder job for unanswered conversations is scheduled on the next page load.
