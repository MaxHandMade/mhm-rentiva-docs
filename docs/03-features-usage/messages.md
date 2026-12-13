---
id: messages
title: Messaging System
sidebar_position: 12
slug: /features-usage/messages
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Messages are the conversations between your customers, your vendors and you. A customer writes from **My Account > Messages**, a vendor from the **Messages** tab of the vendor panel, and you read and answer everything under **MHM Rentiva > Messages**. A number on the menu item shows how many conversations are unread.

:::note Messages from the contact form
Messages that visitors send through the website's [contact form](./shortcodes/contact.md) are a different list: **MHM Rentiva > Contact Messages**. There the selected booking is shown on the message, the type filter matches the types on the form, and the form's spam protection and **Spam** filter live. This page is about the conversations of signed-in customers and vendors.
:::

---

## Who gets a customer's question {#who-gets-a-customers-question}

A customer never picks a person to write to. The site decides:

- A question about **a vendor's vehicle** or **a vendor's profile** goes to that vendor. You still see the conversation and can write in it.
- A question about **the site's own vehicle** and a **general question** come to you.
- A question about a **booking** goes to the vendor of the booked vehicle, or to you when the vehicle is the site's own.

You can send every question to yourself instead: open **MHM Rentiva > Messages**, choose **Message settings**, and on the **Customer questions** tab pick **To the site management**. See [Message Settings](../02-core-configuration/message-settings.md#customer-questions). Without the vendor marketplace, every question comes to you.

When a site that was already using messages is updated, a notice tells you once that customer questions now go to the vendor; **Configure** opens the setting and **Dismiss** closes the notice.

---

## The Messages screen

At the top, three figures show **Awaiting reply**, **Unread** and **Total conversations**. Below them the list is narrowed in two ways.

**Boxes** (shown while the vendor marketplace is on) sort conversations by who they are with:

| Box | What it holds |
| :--- | :--- |
| **All** | Every conversation. |
| **Own vehicles** | Questions about your own vehicles and bookings. |
| **General questions** | Questions that are not about a vehicle. |
| **Vendor conversations** | Conversations between a customer and a vendor. |
| **Reported** | Conversations a customer or a vendor has reported to you. |
| **24 hours unanswered** | Vendor conversations nobody has answered for 24 hours. |

A line above the list tells you where customer questions go now, with a **Change** link to the setting.

**Status tabs** (**All**, **Pending**, **Answered**, **Closed**) narrow the list further, and the search box and the category and priority filters work on top of both. The columns are **Subject**, **Customer**, a column that depends on the box (who it went to, the vehicle, the booking, the category or the vendor), **Status**, **Priority** and **Last activity**. Tick several rows to change their status together or move them to the trash with **Bulk actions**.

On a screen 782 px wide or narrower each row becomes a card.

---

## Reading and answering a conversation

Open a conversation to see the whole thread, the customer's details and the related booking. At the bottom you write your reply; **Reply and close** answers and closes in one step. In the side column you can change the **Status**, the **Priority** and the **Category**; changes are saved at once. A closed conversation can be opened again with **Reopen conversation**.

What you write in a vendor conversation is seen by both sides.

### About a vendor conversation

A conversation between a customer and a vendor has an **About this conversation** box that names the customer, the vendor, the vehicle and the booking.

- **Contact details are hidden.** Until a customer has a confirmed, running or completed booking with that vendor, phone numbers, e-mail addresses and links are taken out of their messages for the other side. You always see the original: **Show hidden** highlights what was taken out, and the subject is shown as written.
- **Reports.** Either side can report a conversation to you. The box shows what each side reported; **Close report** says you have looked at it. The conversation itself stays as it is.

### Warn a vendor

If a vendor breaks the rules in a conversation, choose **Warn vendor** in the same box. A dialog asks for a **Reason** (steering the customer off the site, sharing contact details, rude or disrespectful language, misleading information, or other) and a **Note to the vendor** of up to 500 characters, and tells you how many warnings the vendor already has and at which number suspending the vendor is suggested. You can close the customer's report in the same step. Only the vendor sees the warning, in the vendor panel and by e-mail; the customer does not. The button is disabled for a vendor who is not active.

Warnings, the trust score and suspending a vendor are covered in [Vendor Management](../05-vendor/vendor-management.md).

---

## The 24-hour reminder

When a customer's message to a vendor has gone unanswered for 24 hours, the site sends one e-mail about that conversation to the vendor (if the vendor can still be written to) and one to you. The wait ends with any answer, yours included, or when the conversation is closed. The same conversations fill the **24 hours unanswered** box.

---

## Conversations about a booking and the retention period you set {#retention}

Since MHM Rentiva Pro 6.8.0 (it needs MHM Rentiva 6.6.0 or newer). If you set a retention period for booking documents (see [Booking Settings](../02-core-configuration/booking-settings.md) and [Rental documents](./rental-documents.md)), a booking that is kept for that period keeps its conversations too. A conversation counts as tied to the booking when its first message or any reply is about that booking.

- **Personal data erasure.** The conversation is not deleted. The result of the erasure says "N message threads are kept until the retention period of their booking ends." This is not a failure, so there is nothing to run again in a quarter of an hour. When the period ends, or an administrator lifts the lock on the booking, a new erasure request deletes the conversation.
- **If the booking cannot be checked** (for example the booking could not be read at that moment), the conversation is not deleted either, and the result names the reason "its booking could not be checked". Run the erasure again later.
- **WordPress's automatic trash emptying.** A conversation (or one of its replies) in the trash stays there while its booking is kept, instead of being deleted after 30 days. It is deleted when the period ends or the lock is lifted.
- **Delete Permanently.** Deleting a conversation by hand with **Delete Permanently** is a deliberate action and is not blocked.
- **With an older MHM Rentiva** (before 6.6.0) there is no retention lock, so conversations are deleted as before.

---

## What customers and vendors see

- **Customers:** **My Account > Messages** shows the conversation list and the open conversation side by side (one at a time on a phone), a **New message** button, and the filters **All**, **Vendors** and **Site management**. Inside a conversation a customer can reply, **Report to the site management** and close the conversation. See [Account messages](./shortcodes/messages.md).
- **Vendors:** the vendor panel has a **Messages** tab with the filters **Waiting for a reply**, **All** and **Site management**, and a **Write to the site management** button. After at least three answers it shows how fast the vendor usually answers.
- **Ask about this vehicle:** under the booking box of a vehicle page, a line says who answers (the vendor's name, rating and usual answering time, or "Site management answers") and **Ask about this vehicle** opens the question form in My Account. A visitor who is not signed in is asked to sign in and comes back to the form. If the customer already has an open conversation about that vehicle, it opens instead of a new form.

### Limits

| Rule | Value |
| :--- | :--- |
| New conversations per customer | 5 an hour |
| Messages per customer (replies included) | 30 an hour |
| Length of a message | 2,000 characters |
| Length of a report | 500 characters |

A second question about the same vehicle or booking joins the open conversation. A vendor's answers are not counted against the limit.

---

## E-mails

- A new message in a conversation is e-mailed to the other side, the vendor or the customer. One e-mail is sent until that side reads the conversation, or a day passes. The e-mail carries the text but no address, and an answer is written on the site, not by replying to the e-mail.
- A report goes to you each time.
- The 24-hour reminder goes to the vendor and to you.

You can edit the wording of these e-mails under **MHM Rentiva > Settings > Notification Templates**; see [Notification Templates](../02-core-configuration/notification-templates.md).

---

### Section Summary
- Customers and vendors write from My Account and the vendor panel; you read everything under **MHM Rentiva > Messages**.
- Choose where customer questions go in **Message settings > Customer questions**.
- Contact details stay hidden until a booking is confirmed; you can warn a vendor from the conversation.
- A customer can open 5 new conversations and send 30 messages an hour.
- A conversation about a booking that is kept for the retention period you set is kept with it, also on personal data erasure and in the trash (Pro 6.8.0).

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 13.12.2026 | Pro 6.8.0 | Conversations about a booking kept for the retention period you set are kept on personal data erasure and in the automatic trash emptying. |
| 01.12.2026 | Pro 6.7.0 | Customer and vendor messaging screens, six admin boxes, question routing, reports, warnings, limits and 24-hour reminder. |
| 11.05.2026 | 4.48.0 | Mobile stacked layout for message table (≤782px). |
| 11.05.2026 | 4.40.0 | Full React SPA migration of the Messages screen. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 19.03.2026 | 4.21.2 | Message documentation updated with reply flow and booking association features against the real interface. |
| 26.02.2026 | 4.21.0 | Initial version created. |
