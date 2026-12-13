---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Vendor vehicles on rental documents, and records kept for the retention period"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

6.8.0 works with the rental documents and the retention period of MHM Rentiva 6.6.0. Documents for a vendor's vehicle name your site as the intermediary platform and carry the vendor as the vehicle owner, and personal data erasure, trash emptying and the automatic account clean-up keep what belongs to a booking under the retention period you set. **Update MHM Rentiva (Lite) to 6.6.0 first, then Pro:** beside an older Lite, Pro 6.8.0 switches itself off with a notice. Pro runs no database step on this update. Licensed sites see a "6.8.0 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Vendor vehicles on rental documents

When a booked vehicle belongs to a vendor, its documents — the rental agreement and the pickup and return records — still carry your site's business details, now under the heading **Intermediary platform**, and add a **Vehicle owner** line with the vendor's details: the account holder's name (or the display name), the city, and the tax office with a 10-digit tax number. An 11-digit number is a personal identity number and never enters the renter's document. Each item is one plain line of at most 120 characters, fixed when the document is sealed. The details are the vendor's own statement and are not verified.

Staff see a notice in the booking's **Documents** box: "This vehicle belongs to a vendor. The business details on its documents are the site's own." Sites without vendors see no change, and it keeps working after a licence ends. See [Vendor management](/docs/vendor/vendor-management) and [Rental documents](/docs/features-usage/rental-documents).

## Kept for the retention period you set

- **Personal data erasure** keeps the message threads of a booking under the retention period and reports them as kept: "N message threads are kept until the retention period of their booking ends." A new request after the period erases them. A thread whose booking cannot be checked is not erased either, and is reported as such.
- **WordPress's automatic trash emptying** keeps a trashed conversation whose booking is under the retention period; it is removed once the period ends. Deleting it permanently by hand still works.
- **The automatic account clean-up** neither deletes nor anonymises an account whose booking is under the retention period, or whose bookings cannot be read.

See [Messages](/docs/features-usage/messages) and [Privacy and personal data](/docs/features-usage/privacy-personal-data).

## Name

User-facing text names the product in full, MHM Rentiva: licence notices, vendor screens and the vendor role. A vendor role created as "Rentiva Vendor" is renamed once.

---

**Where to get it.** MHM Rentiva Pro is available from your [wpalemi.com](https://wpalemi.com) account. The previous update is in the [Pro 6.7.2 release notes](/blog/rentiva-pro-v6.7.2-release).
