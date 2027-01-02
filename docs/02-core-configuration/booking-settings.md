---
id: booking-settings
title: Booking Management (Settings)
sidebar_label: Booking Management
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

The Booking Management tab is where you configure the timing rules of the rental process, automatic cancellation mechanisms, and email notification preferences. Access it via **MHM Rentiva > Settings > Booking Management**.

---

## 📋 Basic Booking Settings

- **Default Rental Days:** The default rental duration pre-selected on the frontend booking form before a date is chosen (e.g., 1 Day). The search bar opens on this value too (never below the minimum rental); it used to open on a fixed 3 days. The booking card of the vehicle page follows. The value stays within the minimum and maximum rental days.

---

## ⏳ Time Management Settings

The lifecycle and operational lead times of bookings are managed here.

- **Cancellation Deadline (Hours):** Defines how many hours before the booking start time the customer retains the right to cancel (e.g., 24 Hours).
- **Payment Deadline (Minutes):** The time allowed to complete payment after a booking is created, counted from the moment the booking is made. At least 5 minutes. To stop bookings from being cancelled for late payment, turn off **Enable Auto Cancel** instead of entering a number.
- **Bank transfer payment window (minutes):** The time a customer paying by bank transfer is given for the payment to be confirmed (5 to 10080 minutes). Left empty, it follows the payment deadline. The vehicle is held during this time, and the booking is cancelled automatically if the payment is not confirmed (while auto-cancel is on). If you confirm transfers during the working day, make it longer (for example 1440 = 24 hours), or payments that arrive at night are cancelled; a longer window also means someone who does not pay can hold the vehicle for longer. Since 6.6.0. See [Payments](./payments.md).
    - Since 6.10.0, a **first installation** starts with 1440 minutes (24 hours). A site that already runs MHM Rentiva keeps its own value; while it is shorter than a day, the dashboard asks once, with the buttons **Give bank transfers 24 hours** and **Keep … minutes**.
    - When the pickup comes sooner, the time ends at the pickup.
- **Enable Auto Cancel:** Automatically moves bookings whose payment period has expired to "Cancelled" status. While it is on, a bank-transfer customer sees the time to send the transfer by (booking time plus **Payment Deadline (Minutes)**) on the thank-you page and at the end of the booking e-mail. See [Payments](./payments.md).
- **Remaining payment:** How the rest of a deposit booking is collected. **At pickup** (default) works as before. **Online, by the end of the free cancellation period** makes the customer pay the rest through a payment link before free cancellation ends; a booking still unpaid at that deadline is cancelled and the deposit is not refunded. Saving the setting as Online shows a notice that explains what changes. Bookings that already exist keep the terms they were made under. See [Remaining Payment](./payments.md#remaining-payment).
- **Buffer Time (Minutes):** A "preparation and cleaning" gap inserted between two bookings. During this period the vehicle appears as busy in the calendar.

---

![Settings > Booking Management tab](/img/docs/screens/settings-booking.webp)

*Settings > Booking Management tab, deadlines and the Remaining payment field set to Online*

---

## 🔔 Notification Settings

Controls the automatic email notifications sent at critical steps in the process.

- **Send Confirmation Emails:** Sends the customer an automatic notification when a booking is confirmed.
- **Send Reminder Emails:** Sends the customer a reminder email before the booking start time.
- **Admin Notifications:** Sends the site administrator an email notification when a new booking is created.
- **Send Auto-Cancel Email:** Notifies the customer when a booking is cancelled automatically due to payment timeout.

The four e-mails of the online remaining payment flow have their own **Enabled** switches on the [Notification Templates](./notification-templates.md) page.

---

## 📜 Rental Agreement

An agreement the customer reads and accepts on the booking form before booking.

- **Require rental agreement:** When on, customers must accept the agreement before booking. The time and the version of the text they accepted are saved with the booking. Off by default, so a site that updates keeps its booking form as it was.
- **Agreement text:** Leave empty to use the built-in template (seven sections, translated for Turkish sites). The template is a starting point, not legal advice: review it and adapt it to your business and local law. Formatting: `# Heading`, `**bold**`, `- list item`, `---` line.

What happens when it is on:

- The booking form shows a scrollable **Rental agreement** box under the additional services, with an "I have read and accept the rental agreement." checkbox. A booking without the tick is refused, in the browser and on the server. See [Booking Form](../03-features-usage/shortcodes/booking-form.md).
- If you change the text, a customer whose page was open or cached before the change is asked to reload the page and review the new text.
- On the booking edit screen, the **Customer Account** box shows "Rental agreement: Accepted" with the date and the version. A booking you entered by hand shows "No acceptance (admin booking)".
- The acceptance is included in the personal data export (as "Rental agreement accepted").
- The agreement is not shown for transfer bookings.
- Since 6.6.0, the text the customer accepted is sealed as a document when the booking is made, so you can later give the renter an exact copy. If sealing fails, the booking and its payment still complete, and the booking's **Documents** box offers a button to seal it afterwards. See [Rental Documents](../03-features-usage/rental-documents.md).

---

## 🧾 Prepayment Notice

![Settings > Booking Management: Prepayment notice](/img/docs/screens/settings-prepayment-notice.webp)

Tells the customer, before they place a booking, the amount they agree to prepay. Each confirmation is saved with the booking. Off by default, so a site that updates keeps its checkout as it was. Since 6.6.0.

- **Show the prepayment notice:** Shows the notice above the button that confirms the booking at checkout, and on the payment page when a booking is paid later. It is not shown when the remaining amount is paid.
- **How it is confirmed:** **Shown as text** (the customer only reads it) or **The customer ticks a box** (a booking cannot be placed until the box is ticked).
- **Notice text:** Leave empty to use the default sentence. `{prepayment_amount}` is replaced with the amount due when the booking is placed (the deposit, when a deposit is collected).

Every showing is saved with the booking: where it was shown, the text, the amount, the confirmation, and whether the page really displayed the notice. If your theme removes the notice from the checkout or payment page, the record reads "not verified". See [Payments](./payments.md) and the **Documents** box on the booking in [Rental Documents](../03-features-usage/rental-documents.md).

---

## 🏢 Business Details and Booking Records

![Settings > Booking Management: Business details and booking records](/img/docs/screens/settings-business-details.webp)

The rental business as booking documents name it, and how long those documents are kept. Since 6.6.0. Everything here starts empty or off, so updating changes nothing until you fill it in.

- **Legal business name:** The registered name of the business that rents the vehicles out.
- **Business address:** Several lines are allowed.
- **Tax number**, **Trade registry number**, **Business phone**, **Business e-mail**.
- **Breakdown and accident contact:** Who the renter calls after a breakdown or an accident, for example a phone number reachable at all hours.
- **Keep booking documents (years):** From 0 to 10. The default, **0**, turns the retention lock off. Above 0, a booking that carries documents cannot be deleted or anonymised for this many years. Lowering the number does not shorten the date already set for existing documents. How the lock works, and how an administrator lifts it, is described in [Rental Documents](../03-features-usage/rental-documents.md).
- **Country profile:** Appears only when a plugin registers a profile. It adds the document fields of a country and shows the settings it suggests; nothing changes until you apply them. If the plugin of a profile you selected is switched off, the choice stays and reads "(plugin not active)".

---

## 💡 Technical Notes

:::important Cron Dependency
The "Auto-Cancel" and "Reminder Emails" features require the WordPress Cron system to be active. You can monitor these tasks from the **Settings > Cron Job Monitor** tab.
:::

---

### Section Summary
- Use **Time Management** to clarify payment and cancellation rules.
- Use **Buffer Time** to allow time for operational preparation.
- Use **Automatic Notifications** to automate communication between customers and administrators.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Bank transfers get 24 hours on a first installation; the time ends at the pickup at the latest. |
| 14.12.2026 | 6.6.0 | Prepayment notice, Business details and booking records (with the retention period) and Bank transfer payment window added; the accepted agreement is sealed; the payment deadline no longer accepts 0. |
| 03.12.2026 | 6.5.2 | Default Rental Days stays within the minimum and maximum; bank-transfer customers see the time to pay by while auto-cancel is on. |
| 02.12.2026 | 6.5.1 | Default Rental Days also sets the search bar and the vehicle page's booking card. |
| 01.12.2026 | 6.5.0 | Remaining payment setting added. |
| 18.11.2026 | 6.4.0 | Rental agreement section added. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Booking Management documentation updated based on panel screenshot and code analysis. |
