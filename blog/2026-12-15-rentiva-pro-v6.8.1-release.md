---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — A complete account anonymisation, vendor ledger status names, the child-seat note and plural report counts"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

6.8.1 makes the account anonymisation of the automatic account clean-up complete and honest, keeps suspended or banned vendors out of that clean-up, names every vendor ledger status, keeps backslashes in the child-seat note and uses singular and plural forms in report counts. **Pro runs no database step on this update.** **Update MHM Rentiva (Lite) to 6.6.1 together with it:** Pro 6.8.1 needs MHM Rentiva 6.6.0 or later. Licensed sites see a "6.8.1 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Account anonymisation

- **Honest result.** The clean-up no longer marks an account as anonymised when WordPress refused the update. It logs "User anonymization failed" and tries again at the next clean-up.
- **Complete.** Anonymising an account replaces the login (`anonymous_<id>`), the e-mail (`anonymous_<id>@anonymized.invalid`) and the display name ("Anonymous User"). It clears the profile (first and last name, nickname, description, website), the MHM Rentiva phone and address, the WooCommerce billing and shipping fields and saved payment cards, application passwords, sessions and the persistent cart, and changes the password. No "your e-mail changed" message goes to the old address, and a "do not e-mail me" choice is kept.
- **Multisite.** Only an account that belongs to this site alone and is not a super admin is anonymised.
- **Kept accounts are logged.** An account kept for legal retention is logged at the default log level ("User retained…", once a day per user).
- **Vendors stay.** A suspended or banned vendor account, even if its role went back to customer, is neither deleted nor anonymised by the clean-up; the vendor record is under legal retention.

See [Privacy and personal data](/docs/features-usage/privacy-personal-data).

## Vendors, add-ons and reports

- **Vendor ledger.** Every status shows by its translated name and tone; a held entry reads **On hold**.
- **Child-seat note.** The note of an add-on service keeps backslashes when saved.
- **Report counts.** Counts before a noun (days, bookings, vehicles) and the vendor report's minimum length message use singular and plural forms in every bundled language.
- **Spanish.** "Transfer" (the vehicle transfer service) now reads "Traslado"; bank-transfer wording is unchanged.

---

**Where to get it.** MHM Rentiva Pro is available from your [wpalemi.com](https://wpalemi.com) account. The previous update is in the [Pro 6.8.0 release notes](/blog/rentiva-pro-v6.8.0-release).
