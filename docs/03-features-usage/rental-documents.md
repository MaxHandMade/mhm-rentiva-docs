---
id: rental-documents
title: Rental Documents
sidebar_label: Rental Documents
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Since 6.6.0
Rental documents are new in 6.6.0. Everything here is off or empty by default; updating changes nothing until you turn it on.
:::

:::caution Disclaimer
MHM Rentiva is software. It records and issues documents, but your legal obligations remain yours. Have your lawyer review the agreement text and the notices you use.
:::

MHM Rentiva can keep a sealed record of what the customer was told and accepted, and of the condition the vehicle was handed over and returned in. You work with these records on the booking screen, in two boxes: **Documents** and **Handover and return**.

Set up your business details and the retention period first: see [Booking settings](../02-core-configuration/booking-settings.md), section **Business details and booking records**. The documents name your business with those details. For the Turkish 2027 rental regulation, see [Turkish Rental Regulation 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## What is stored

A document is **sealed** when it is made: its content is fixed and given a fingerprint, so it cannot be changed afterwards. A correction never overwrites a document; it opens a new version, and the earlier version stays on record.

| Document | When it is made |
| :--- | :--- |
| **Prepayment notice** | Every time the notice is shown at checkout (when the prepayment notice is switched on). The record keeps the text version, the amount, the mode, whether the customer ticked the box and whether the page really showed it. |
| **Rental agreement** | When the customer accepts the agreement text at checkout (**Require rental agreement** switched on). The text the customer accepted is sealed with the business, renter, vehicle, dates, pick-up and return places, extra services, totals and the cancellation terms. |
| **Vehicle handover record** | When you issue it from **Handover and return**. |
| **Vehicle return record** | When you issue it from **Handover and return**. |

:::note Unsaved bookings
A booking that is not saved yet has no documents. The **Documents** box says "Save the booking first: documents are issued for a saved booking." Save the booking, then issue documents.
:::

## The Documents box

![The Documents box on a booking: prepayment notice, rental agreement, vehicle handover record and the Retention row](/img/docs/screens/booking-documents-box.webp)

The **Documents** box sits in the side column of the booking screen. It shows:

- **Prepayment notice:** each display, with the text version and whether it was shown on the payment page ("Shown on the payment page") or confirmed without the page being verified ("Confirmed; showing it on the page was not verified"). The page is not verified when your theme removes the checkout notice hook.
- **Rental agreement:** the version, when the customer accepted it, whether it was accepted online ("Accepted online") or signed on paper, the delivery state, the fingerprint and the **Retention** row.
- **Handover and return records,** with their versions and delivery state.

### Sealing the agreement

The accepted agreement text is sealed automatically when the booking is made. If sealing fails, the payment still completes and the box shows a **Seal** button; press it to seal the text the customer accepted. A booking with no acceptance record (the agreement was switched off, or staff entered the booking) has no copy to give, and the box says why.

### Giving the copy to the renter

- **Give copy** sends the sealed agreement to the renter by e-mail (e-mail template **Rental Agreement Copy (Customer)**).
- **Print** opens a printed view. After you hand it over, press **Mark as handed over** to record it.
- A booking without an e-mail address can only be given on paper.
- If the vehicle, dates or total changed after the renter accepted, the copy carries an addendum, **Changes after acceptance**, showing both values. The same change is added once.

Every delivery is recorded: "Sent by e-mail", "Handed over on paper", or the e-mail could not be sent.

- If the vehicle, dates or total changed after the renter accepted and the list of changes is not saved yet, opening **Print** no longer saves it by itself. The page warns "Do not hand over this copy" and offers **Save and print**, which saves the list and reopens the agreement with it.
- A paper copy is confirmed (**Mark the printed agreement and record as handed over** in the **Handover and return** box, **Mark as handed over** in the **Documents** box) only while the list of changes is saved and the copy was printed after the last change. Otherwise you are told to open Print, choose **Save and print**, hand over that copy, then confirm; if the copy was printed before the change, print it again. A copy sent by e-mail saves the list itself, as before.
- A booking in the trash gets no pickup or return record, agreement copy or delivery record. Restore it first; it can be edited again after that.

### Test mode

When the e-mail test mode is on (see [E-mail configuration](../02-core-configuration/email-configuration.md)), a copy sent from the box goes to your test address only. The box shows "Sent in test mode — it did not reach the renter". A copy sent in test mode does not count as given: when you switch test mode off, the renter still gets a real copy. A handover made in test mode leaves a note in the booking history.

## The Handover and return box

![The Handover tab of the Handover and return box, before the record is issued](/img/docs/screens/booking-handover-form.webp)

![The Return tab, with the values at handover next to the values at return](/img/docs/screens/booking-return-tab.webp)

The **Handover and return** box has the **Handover** and **Return** tabs. It works without saving the booking again, and each tab shows how the renter will receive the record.

**Handover record.** Enter the time and place, the mileage, the fuel or charge level, damage and faults the vehicle already has, the equipment check (an unticked item is recorded as missing), the drivers (name and whether the licence was seen and fits the vehicle; licence numbers are not recorded), the staff member and a note. One action gives the renter the agreement copy first, then the record. If the booking has no acceptance record, you give a reason to continue and it is written on the record. You can also set the booking status to in progress when you issue it. Damage and fault notes are multi-line: line breaks are kept in the record and on the printed copy ("Where on the vehicle" stays one line).

**Return record.** It shows the values from handover next to the values at return. Damage from handover comes in as "at handover", and new damage is added. A **Contactless return (the renter left the vehicle)** records when the renter left it; if the record is not e-mailed, the box warns you. You can record items found in the vehicle and set the booking to completed. A return record needs a handover record that the renter received; without one, you give a reason and it is written on the record.

**Delivery.** Choose e-mail, a printed copy, or both. On the printed way the agreement, the addendum and the record print on one page, and **Mark the printed agreement and record as handed over** records them together. Until delivery is confirmed the box shows "Sealed, not given to the renter yet", with **Send by e-mail** and **Print**.

**Corrections.** A record that was given cannot be edited. **Make a correction (opens version N)** opens a new version; the reasons of the earlier version carry over, and the earlier version stays valid until the new one is issued. A cancelled or refunded booking cannot get a new record.

The e-mail templates are **Vehicle Handover Record (Customer)** and **Vehicle Return Record (Customer)**; they carry the objection channel you set as the breakdown and accident contact.

On narrow screens the fuel level shortcuts (quarter, half, three-quarter and full) wrap to the next line together (since 6.6.1).

## Vendor vehicles (Pro)

When a vehicle belongs to a vendor of **MHM Rentiva Pro**, the business details on its documents are still the site's own. The documents head the site block **Intermediary platform** and add a **Vehicle owner** line with the vendor's details: the account holder's name (or the display name), the city, and the tax office and 10-digit tax number. An 11-digit number is a personal identity number and never enters the renter's document. The details are the vendor's own statement and are not verified; the account holder is the payment field, so the name shown is the one the vendor entered. The line is fixed when the document is sealed.

In the **Documents** box staff see a notice: "This vehicle belongs to a vendor. The business details on its documents are the site's own." Sites without vendors see no change. This keeps working after a license ends.

## Retention lock

With **Keep booking documents (years)** above 0, a booking that went ahead is kept whole until the retention period you set ends. A booking goes ahead when the renter was given a document, or when it was paid and then confirmed, in progress or completed.

**What the lock does:**

- The booking cannot be trashed or deleted; the trash and delete links are not shown.
- A personal data erasure request does not anonymise it. The request is closed with the booking reported as kept until a date; ask again after that date.
- Bulk **Move to Trash**, **Delete Permanently** and **Empty Trash** skip locked bookings and a notice reports how many were kept: "N bookings kept until the retention period you set ends (earliest: date)".
- The e-mail log entries of the booking are kept as well (see [Privacy and personal data](./privacy-personal-data.md)).

**When it starts and ends.** The period counts from the last document, or from the moment the booking first qualified (for a booking that existed before the update, from the end of the rental). Lowering the number of years does not shorten an existing date; raising it extends it from the last document. Once started, the lock stays even if the status or payment is later reversed.

**The Retention row.** The **Documents** box shows the date: "kept until" the date. It shows this only while the booking is locked; an unlocked booking shows no "kept" date.

### Unlocking with a reason

An administrator can press **Lift the retention lock**, write the **Reason** and confirm with **Lift the lock**. Use it only when the documents no longer need to be kept, for example by a court or authority decision, or when a booking was marked paid by mistake. The lift is recorded with your name, the time and the reason, and a note is added to the booking history. It cannot be done while the rental is in progress; do it after the vehicle is returned. If a new document is sealed later, the lock comes back.

:::caution Removing the plugin
If you remove MHM Rentiva with **WIPE ALL DATA ON UNINSTALL** switched on, the bookings still under the retention period you set are kept together with their records. The uninstall report tells you how many. The other data is deleted as usual. See [Maintenance](../02-core-configuration/maintenance.md).
:::

Opening an agreement's print page does not bring a lifted lock back; only saving does. When saving the list of changes would bring the lock back, the text above the **Save and print** button says so (since 6.6.1).

## Bookings whose personal data was erased

When a booking's personal data has been erased, its boxes have no buttons and say: "This booking's personal data was erased; no new document can be issued." If a copy was being sent at that moment and the erasure came first, the e-mail is sent but no delivery is recorded, and a notice says so. An erasure request that arrives while a document is being sent holds the booking for about two minutes ("This request is still being processed. Try again in a few seconds.") and then runs again.

### Section Summary
- Documents are made from the booking screen (**Documents**, **Handover and return**); a sealed document is never edited, only corrected with a new version.
- Give each record by e-mail or on paper; test mode never counts as given.
- With **Keep booking documents (years)** above 0, bookings that went ahead cannot be deleted or anonymised until the retention period you set ends. Lift the lock with a reason if you must.
- Unsaved bookings and bookings whose personal data was erased get no new documents.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Damage and fault notes in the handover and return records are multi-line. |
| 15.12.2026 | 6.6.1 | The print page of an agreement saves nothing and does not bring back a lifted retention lock; **Save and print** saves the list of changes; a paper copy is confirmed only with its current changes; a booking in the trash gets no document or delivery record; fuel shortcuts wrap together on narrow screens. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Page created: documents box, handover and return records, vendor vehicles, retention lock. |
