---
id: privacy-personal-data
title: Privacy and Personal Data
sidebar_label: Privacy and Personal Data
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva plugs into WordPress's own personal data tools. When a customer asks what you hold about them, or asks you to erase it, you handle the request from **Tools > Export Personal Data** and **Tools > Erase Personal Data**, and MHM Rentiva adds its data to both. It also adds a ready-made section to your privacy policy guide.

> Parts marked **(Pro)** need **MHM Rentiva Pro**. They keep working after a license ends, because the data and the customer's rights over it remain.

---

## Export Personal Data

Enter the customer's e-mail address; the export gathers the following (WordPress's own tools export the WordPress account and WooCommerce's the billing fields). Message conversations are not part of the content file from **Tools > Export**; they are exported only here:

| Group | What is included |
| :--- | :--- |
| **MHM Rentiva bookings** | Every booking of the person, guest bookings included (matched by e-mail address): number, status, vehicle, pick-up and return dates, name, e-mail, phone, notes, total, payment status, cancellation and refund details, payment receipt link and note, the **Rental agreement accepted** line (date and text version) and the booking's history notes, staff notes included. Who cancelled it and the internal action log are left out. |
| **MHM Rentiva contact messages** | Date, type, name, e-mail, phone, company, message, consent, IP address, browser and attachment name. |
| **MHM Rentiva booking documents** | Every document of the person's bookings as its own line, for example "Booking document: Vehicle handover record (version 1)": when it was sealed, its fingerprint (sha256) and its content, and a delivery line for each way it was given (sent by e-mail, handed over on paper, could not be sent, or sent in test mode; the test address is not written). If the booking was unlocked, the date and reason of the unlock are included. "Kept until" appears only while the booking is kept; an unlocked booking shows no such date. Staff who issued or handed over a document and additional drivers are not exported. |
| **MHM Rentiva e-mail log** | Date and subject of the e-mails sent. |
| **MHM Rentiva account details** | Phone, address, favourite vehicles, vehicles to compare, last login and activity, and the notification choices (welcome e-mail, booking notifications, marketing e-mails). |
| **MHM Rentiva Pro messages (Pro)** | The person's message conversations: subject, booking number and every message, with who wrote it (the person, the vendor or the site), and the person's report to the site if there is one. A conversation is found by the account's address, and also by the last address of an account that has since been deleted. |
| **MHM Rentiva Pro messages to customers (Pro)** | What a vendor wrote to customers, with the date, and the vendor's own reports to the site. |
| **MHM Rentiva Pro vendor data (Pro)** | Vendor profile, every application, every payout (rejected ones included, with their status) and the reports, page by page. The bank account (IBAN) appears as its **last 4 digits only**. |
| **MHM Rentiva Pro vendor warnings and ban (Pro)** | The site's warnings to a vendor (reason, note, date, the conversation it came from, when the vendor read it and when it was taken back) and the ban record if the vendor was cancelled and barred (date, reason). After a ban is lifted the record is found by the address and no longer shows the plain address. |
| **MHM Rentiva Pro consent records (Pro)** | When privacy consent was given or withdrawn. |

---

## Erase Personal Data

The erasure follows these rules:

- **Bookings:** completed, cancelled, refunded and no-show bookings are **anonymised**: name, contact details and notes are removed; the date, vehicle and amount stay for your accounts, and the copy on the linked WooCommerce order line is anonymised too. The booking's documents and delivery records are removed with it. Bookings that are pending, confirmed or in progress are **kept** and listed in the result, because a running rental still needs someone to reach. Run the erasure again once they end.
- **Bookings under the retention lock:** a booking that is kept whole by the retention period you set (see [Rental documents](./rental-documents.md)) is not anonymised. The result says "Booking #N is kept whole until the retention period you set ends (date). Ask again after that date to have it anonymised." and the request is closed. After that date, or after an administrator lifts the lock, a new request anonymises it. Documents are sealed records, so the erasure never edits one; it only removes them together with an anonymised booking. If a booking cannot be fully anonymised the result says so; run it again in 15 minutes.
- **Contact messages, e-mail log and application log:** deleted. The e-mail log entries of a booking that is kept are **kept** too, and the result says "N e-mail log entries are kept until the retention period of their booking ends." This covers the document e-mails and the ordinary confirmation and status e-mails.
- **Scheduled processing:** if the booking is being worked on when the request arrives (for example a document is being sent), the booking waits about two minutes and the erasure runs again; the result tells you to try again.
- **Account details:** MHM Rentiva's account details are deleted. The WordPress user account is **not** deleted; delete it from **Users** if you need to. If the customer had switched an e-mail notification **off**, that choice is kept so the deleted account does not start receiving e-mails again.
- **Linked WooCommerce orders** keep their billing details according to your WooCommerce privacy setting.
- **Messages (Pro):** the person's conversations are deleted completely, your replies included. A conversation that has an open report stays until you close the report, and the result says so. A conversation whose first message or any reply belongs to a booking that is kept by the retention period you set is **not** deleted: the result says "N message threads are kept until the retention period of their booking ends." (this is not a failure). Once the period ends, or the lock is lifted, a new request deletes it. If the booking cannot be checked, the thread is not deleted either and the result says "its booking could not be checked".
- **Automatic trash emptying (Pro):** a message conversation in the trash that belongs to a kept booking is not deleted by WordPress's automatic trash emptying (30 days); it stays in the trash until the lock ends. Deleting it by hand with **Delete Permanently** is a deliberate action and is not blocked.
- **Automatic account cleanup (Pro):** the cleanup of inactive customer accounts keeps a customer whose booking is under the retention period you set (bookings in the trash included) or whose bookings cannot be read. It neither deletes nor anonymises that account, also when anonymising is switched on.
- **Messages to customers (Pro):** a vendor's conversations stay with the customers, closed, without the vendor's name and contact details.
- **Vendor data (Pro):** applications, payouts, the ledger and reports are **kept** for legal retention, and the result says so.
- **Vendor warnings and ban (Pro):** the warnings are deleted and the vendor's trust score is recalculated. The ban record is **kept** to prevent abuse, so that a barred address cannot apply again, and the result says so. If the warnings cannot be erased at that moment, the result asks you to run the erasure again.
- **Consent records (Pro):** erased. The result also reminds you that copies in report caches are refreshed within 24 hours.

- **What anonymising an account does (Pro 6.8.1):** the automatic account cleanup replaces the login with `anonymous_<id>`, the e-mail with `anonymous_<id>@anonymized.invalid` and the display name with "Anonymous User". It clears the profile (first and last name, nickname, description, website), MHM Rentiva phone and address, WooCommerce billing and shipping fields and saved payment cards, application passwords, sessions and the persistent cart, and changes the password. No "your e-mail changed" message goes to the old address. A "do not e-mail me" choice is kept. On multisite, only an account that belongs to this site alone and is not a super admin is anonymised.
- **When a step fails:** if WordPress refuses the update or a step does not complete, the account is not marked as anonymised, the error log says "User anonymization failed", and the next cleanup tries again.
- **Vendors:** a suspended or banned vendor account (even if its role went back to customer) is neither deleted nor anonymised by the cleanup; the vendor record is under legal retention.
- **Kept accounts in the log:** an account kept for legal retention is logged at the default log level ("User retained…", once a day per user).

---

## Policy guide text

Under **Settings > Privacy** (the policy guide) MHM Rentiva adds two suggestions that you copy into your own privacy policy. Keep what applies to your site and adjust the retention periods:

- **MHM Rentiva:** sections for **Bookings**, **Contact form**, **E-mails and logs** and **Your account**, plus a reminder that database backups made with MHM Rentiva's database tools contain this data and are not changed by an erasure request: delete old backups yourself.
- **Retention paragraph:** while **Keep booking documents (years)** is above 0, the **Bookings** section adds a paragraph: a booking that went ahead is kept whole until the retention period ends, and an erasure request made before then is closed with the booking marked as retained; ask again after the period.
- **MHM Rentiva Pro (Pro):** sections for **Messages** (including that a vendor sees the customer's first name and initial, and that contact details are hidden until a booking is confirmed), **Vendors** (including the warnings and the ban record) and **Consent**, plus a reminder that report caches hold copies of customer names and e-mail addresses for up to 24 hours, that report CSV files saved in `uploads/mhm-rentiva-exports/` are not deleted automatically (delete them when you no longer need them), and that the administrator audit log, which records which staff member viewed bank or document details, is kept.

---

## My Account privacy controls (Pro)

Customers see these in **My Account**:

- **Privacy consent card:** while the customer has not given consent, a card with **Accept** and **Decline** appears at the top of the My Account dashboard, inside the page. It is not a pop-up over other pages any more.
- **Privacy Controls** section: **Request Data Export**, **Request Data Erasure** and, only after the customer has given consent, **Withdraw Consent**.

**Request Data Export** and **Request Data Erasure** open a standard WordPress request that the customer confirms by e-mail (a new confirmation e-mail can be sent every 10 minutes). Once confirmed, you process the request from the **Tools** screens above. The consent shown on the card is the same answer the booking form's consent check reads.

:::info Changed in 6.4.0
The personal data export and erasure, the policy guide text and the My Account requests are new in 6.4.0. **Withdraw Consent** now appears only after the customer has given consent, and the consent card sits on top of the My Account dashboard instead of opening in a box over the page.
:::

---

### Suggested policy paragraph

Adjust this to your site and your retention period:

> If a retention period is set, a booking that went ahead (one you were given a document of, or one that was paid and confirmed) is kept whole until that period ends. An erasure request made before then is closed with the booking marked as retained; ask again after the period to have it anonymised.

---

## E-mail log clean-up and kept bookings

With **Log Retention (Days)** in the e-mail settings, the e-mail log deletes old entries after the number of days you set. That daily clean-up skips the entries of a booking that is kept by the retention period you set; it looks again every 30 days and deletes them once the lock ends. See [E-mail configuration](../02-core-configuration/email-configuration.md).

:::info Since 6.6.0
The booking documents export, the retention lock on erasure and the kept e-mail log entries are new in 6.6.0; the kept message conversations and the account cleanup are new in MHM Rentiva Pro 6.8.0.
:::

### Section Summary
- Use **Tools > Export / Erase Personal Data**; MHM Rentiva adds bookings, contact messages, e-mail log, account details and the application log (erase only). Pro adds messages, vendor data, vendor warnings and ban records, and consent records.
- Closed bookings are anonymised, running ones are kept, and so are bookings under the retention period you set (with their e-mail log entries and, with Pro, their message conversations).
- Copy the policy guide sections into your privacy policy.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Account anonymisation in the automatic account cleanup replaces the login, e-mail and display name and erases the account's profile, MHM Rentiva, WooCommerce and saved-card data; a failed step is not marked as done and is retried; suspended or banned vendors are no longer deleted or anonymised; kept accounts are logged. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Booking documents in the export; erasure, e-mail log clean-up, message conversations and account cleanup respect the retention period you set. |
| 01.12.2026 | Pro 6.7.0 | Conversations are not in the **Tools > Export** file and are found by a deleted account's last address; exporters and erasers for vendor warnings, the ban record and messages to customers. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Page created: personal data export and erasure, policy guide text, My Account privacy controls. |
