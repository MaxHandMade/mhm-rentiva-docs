---
id: notification-templates
title: Notification Templates
sidebar_label: Notification Templates
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

The Notification Templates tab is the hub where you can customize, test, and restore all email content (HTML) sent to customers and administrators — including returning to the "Gold Standard" design. Access it via **MHM Rentiva > Settings > Notification Templates**. If a field is empty, the system uses the Gold Standard layout.

---

## 🛠️ Management Tools

Two critical buttons appear in the top-right of the page:
- **Email Settings:** Provides quick access to global settings such as sender name and color.
- **Restore Gold Standard:** Used to fix errors in templates or revert to the original professional design.

---

## 📂 Template Categories

Notifications are grouped under tabs:

### 1. Booking Notifications
Core messages related to the customer's rental process. Each one has its own **Enabled** switch (where it applies), **Subject** and **Content (HTML)**:
- **New Booking Email:** Sent to the customer when a booking is created. Its default subject is "Booking Received: #…" — the booking is received, not yet confirmed; the confirmation reaches the customer through the status email when the payment arrives.
- **Booking Status Change Email:** Status updates such as Confirmed or Pending.
- **Admin Notification Email:** The alert sent to you when a new booking arrives (you choose the recipient address).
- **Auto Cancel Email:** Sent when the payment period expires.
- **Manual Cancellation Email:** Sent when staff cancel a booking.
- **Cancellation e-mail to you:** the copy of a cancellation e-mail that goes to the administrator has its own text, written for you instead of the customer's wording.
- **One notice per cancellation** (since 6.6.1): when a booking is cancelled through MHM Rentiva's cancel flow (a My Account cancellation, the deposit screen or the refund review), you receive only the cancellation notice, not also **Status Change (Admin)**. A status change from the edit screen, an automatic cancellation and a cancelled WooCommerce order still send **Status Change (Admin)**.
- **Pickup Reminder Email:** Sent shortly before pickup; lists the pickup and the return.
- **Customer Welcome Email:** Sent after the customer's first booking.
- **Remaining payment e-mails:** four customer e-mails for the online remaining payment (see [Remaining Payment](./payments.md#remaining-payment)). Each has only an **Enabled** switch; their text is not edited here.
  - **Remaining Payment Reminder (Customer):** sent 24 hours before the payment is due.
  - **Cancelled: Remaining Payment Not Received (Customer):** sent when an unpaid remaining amount cancels the booking.
  - **Booking Changed: Remaining Payment (Customer):** sent when a change by your team moves the payment deadline; the booking is not cancelled automatically.
  - **Payment Received After Cancellation (Customer):** sent when a payment arrives after the booking was cancelled.
  The payment link itself is sent by **Remaining Payment Link (Customer)** when you press **Send Payment Link** on a booking.
- **Rental document e-mails** (Since 6.6.0): three customer e-mails that carry a booking document, sent when you give the renter the document from the booking's **Documents** or **Handover and return** box (see [Rental Documents](../03-features-usage/rental-documents.md)):
  - **Rental Agreement Copy (Customer):** the copy of the agreement the renter accepted.
  - **Vehicle Handover Record (Customer):** the record of the vehicle's condition at handover.
  - **Vehicle Return Record (Customer):** the record of the vehicle's condition at return.
- **Rental request e-mails** (since 6.9.0): three customer e-mails for [Pay at pickup](./payments.md#pay-at-pickup). They are listed while that payment type is chosen, and you can edit their subject and text. Requests that wait when you choose another payment type still get them.
  - **Rental Request Received (Customer):** sent instead of the new booking e-mail when a customer sends a request.
  - **Rental Request Approved (Customer):** sent when you approve the request.
  - **Rental Request Declined (Customer):** sent when you reject the request or do not answer it in time.

The subject and content you see in these fields are exactly what is sent. If you saved the settings screen with an earlier default subject, the new default is shown and used; a subject you wrote yourself is kept.

### 2. Refund Emails
Templates specific to refund processes:
- **Customer Refund Email:** The refunded amount, the booking number and how the money reaches the customer.
- **Admin Refund Email:** Information sent to the administrator for accounting and operational tracking.

When a refund is paid back by hand (bank transfer, cash), the customer receives MHM Rentiva's "the refund will be transferred to you manually" email instead of the WooCommerce "your order has been refunded" email. If MHM Rentiva's email is switched off, or the booking has no valid address, WooCommerce's email is sent as before. For a refund the payment gateway returns itself, the WooCommerce email is unchanged. When you confirm the hand transfer of a refund, the customer gets a second email: "…your refund has been transferred to you", with the transfer reference if you entered one.

### 3. Message and Vendor Notifications (Pro)
> These tabs appear when **MHM Rentiva Pro** is active.

- **Message Notifications:** New message alert to staff, the reply email to the customer and the automatic acknowledgment.
- **Vendor Notifications:** Emails for the vendor marketplace. Its **Booking Notifications** part (**New Reservation (Vendor)** and **Reservation Status Changed (Vendor)**) accepts these placeholders: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (the service type, **Car Rental** or **Transfer**), `{{booking.payment_status_label}}` and `{{status_change.new_status_label}}`. A body you write yourself has no transfer route table; the default template shows one for transfers.
- A status change the vendor made themselves is not e-mailed back to them. A change the system makes (the cancellation of an expired booking, a completion) always reaches the vendor.
- **Vendor Account** templates (edit them with **Subject** and **Content (HTML)**; they have no **Enabled** switch): **Vendor Approved**, **Vendor Rejected**, **Vendor Suspended**, **Site Warning** (sent to the vendor only, when the site warns them), **Vendor Status Cancelled** (sent once when the site cancels the vendor status and bars the account), **Bank Details Saved by the Site** (sent to a vendor whose status was cancelled each time the site saves their bank details), **Application Received** and **New Application (Admin)**.
- **Transfer e-mails (Pro).** These are sent by the transfer flow. They have no **Enabled** switch and their text is not edited on this page: **Flight Delay Overlap (Vendor)** and **Flight Delay Overlap (Admin)** (a reported flight delay runs into the vehicle's next booking), **Vehicle Change (Customer)** (asks the customer about the replacement vehicle), **Vehicle Change (Vendor and Admin)** (the customer's answer, or the team's confirmation) and **Call the Customer (Vendor and Admin)** (less than two hours to hand-over and the customer has not agreed).

### 4. Email Preview
See below.

---

## 🔍 Email Preview & Testing

Use the **Email Preview** tab to check the live state of templates:
- **Live Preview:** Shows how the email will appear in the customer's inbox.
- **Send Test:** Select a specific template and send a "Test Email" to any address to verify delivery.

---

## 🎨 Boxes and Buttons in Templates

Template content may use boxes (`div`), button-style links (the `cta-button` class) and small print. They keep their class and style in the e-mail, so a button or an information box shows as designed instead of as a plain link. Scripts, event handlers and script addresses are still removed. Developers can widen the allowed HTML with the `mhmrentiva_email_layout_allowed_html` filter (see [Hooks and Filters](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Available Dynamic Tags (Placeholders)

Add the following codes within `{}` brackets in template content to have data populated automatically. The tag list is also printed above each tab. The full list is on the [Emails & Notifications](./emails.md) page:
- `{booking_id}`: Booking number.
- `{vehicle_title}`: Vehicle name.
- `{pickup_date}` / `{dropoff_date}`: Dates.
- `{pickup_time}` / `{return_time}`: Times.
- `{pickup_datetime}` / `{return_datetime}`: Date and time together (date alone if no time is stored).
- `{total_price}`: Total amount.
- `{contact_name}` / `{salutation_name}`: Customer name; the second is meant for greetings and prints "valued customer" when there is no name.
- `{site_name}`: Your site's name.
- Only in the three rental request e-mails: `{request_reference}` (the booking number, with the vehicle's name when several were requested together), `{request_deadline}` (the last time to answer), `{request_due_label}` and `{request_due}` (the label and the amount to pay at pickup), and `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (a sentence that follows the payment, for example "There is nothing to pay now.").

**Values are printed as text.** What a tag puts into the e-mail body (a customer's name, a vehicle title, a message) is printed as text, not as HTML, so a link or markup typed into a name does not become a link in the e-mail. Tags whose name ends in `url` (for example `{my_account_url}`) are cleaned as a link address. The subject line is unchanged. MHM Rentiva Pro's saved e-mail bodies (vendor, message, payout and vehicle e-mails) work the same from Pro 6.7.2.

**Bank transfer deadline.** While auto-cancel is on, the customer's booking e-mail for a bank-transfer order ends with the time to send the transfer by. It is added after the body, so an edited body keeps it (see [Payments](./payments.md)).

![Booking e-mail with the bank transfer deadline](/img/docs/screens/email-transfer-deadline.webp)

*Booking e-mail for a bank transfer, ending with "Send your transfer by"*

---

## ✉️ Sending an email to a customer from a booking

On a booking's edit screen, the **Send Email to Customer** box lets you pick a type — Booking confirmation, Booking reminder, Booking cancellation or Custom message. The subject and body are filled in from the template here and you can change them before sending. An unchanged template goes out exactly like the automatic email; if you change the subject, that becomes the email's title. If sending is switched off or test mode is on, the box tells you; if the customer has turned notifications off, a note is added. The send is recorded in the booking history.

---

![Settings > Notification Templates tab](/img/docs/screens/settings-email-templates.webp)

*Settings > Notification Templates tab, template list and preview tool*

---

### Section Summary
- Start with a professional email design using the **Gold Standard**.
- Personalize messages with **Dynamic Tags**.
- Use the **Preview Tool** to fix errors before publishing.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| XX.01.2027 | 6.9.0 | Three e-mails of a rental request and their tags. |
| 15.12.2026 | 6.6.1 | A cancellation through MHM Rentiva's cancel flow sends the administrator one notice instead of two. |
| 14.12.2026 | 6.6.0 | Three rental document e-mails added: Rental Agreement Copy, Vehicle Handover Record and Vehicle Return Record (Customer). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Tag values printed as text; bank transfer deadline at the end of the booking e-mail. |
| 02.12.2026 | 6.5.1 | The administrator's copy of the cancellation e-mail has its own text. |
| 01.12.2026 | 6.5.0 | Four remaining payment e-mails, boxes and buttons in templates, and the vendor placeholder list added. |
| 18.11.2026 | 6.4.0 | Template types, date-and-time tags, `{salutation_name}`, new-booking subject "Booking Received", refund emails for hand refunds, and the "Send Email to Customer" box documented. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Notification Templates documentation created with 4 tabs and preview tool details. |
