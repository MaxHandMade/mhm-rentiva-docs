---
id: security-privacy
title: Vendor Security & Privacy Architecture
sidebar_label: Security & Privacy
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
MHM Rentiva uses a multi-layer security architecture (Defense-in-Depth) to protect vendors' financial data and personal information. This page explains encryption methods, data isolation, and audit trail mechanisms.
:::

# 🛡️ Security & Privacy Layers

Vendor data is protected by four main layers, from the database level to the application interface.

---

## 🔒 1. Financial Data Encryption (IBAN and documents)

Vendors' IBANs and identity documents are never stored as plain text.

- **Cipher:** modern authenticated encryption (XChaCha20-Poly1305). A value is tied to its owner and field, so it cannot be copied to another record and still open. IBANs stored by MHM Rentiva before 6.3.0 were converted on update; one that could not be converted is listed in a notice, and the vendor enters it again under **My profile** (you approve it).
- **Key:** by default derived from the WordPress keys (salts). You can add a key of your own: define `MHM_RENTIVA_SENSITIVE_KEY` in `wp-config.php` (a base64-encoded 32-byte value). While none is set, the Vendor Management page shows a notice with a ready-made line. Add it once, above "That's all, stop editing!", and do not change the WordPress keys in the same edit. **Got it, do not show this again** hides the notice for you when your salts live in `wp-config.php`; the advice stays under **Tools > Site Health**.
- **Keep the line.** Data saved with the key cannot be read without it. If the key is missing or different you see an error notice and IBANs and documents cannot be read; putting the previous value back fixes it, defining a new key recovers nothing. Move the line together with the WordPress keys when you move the site.
- **Viewing is recorded.** The IBAN is masked everywhere; **Show** on the vendor's page or in the approval window reveals it, and every reveal, every document opening, IBAN decision, payout decision and commission change is written to an audit log with the administrator and the time.
- **Documents** are kept in private storage, not in the public media library.

:::warning Keys
If you rely on the WordPress keys only, changing them in `wp-config.php` makes existing IBANs and documents unreadable. Back the keys up, or define `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. High-Criticality Field Change Approval

A vendor cannot change the IBAN on their own; an **Admin Approval Process** applies.

### IBAN Change Workflow
1. **Request:** in the vendor panel (**My profile > Payout account**) the vendor enters the new IBAN and asks for a code.
2. **Code:** a 6-digit code is e-mailed to the account's address (valid for 15 minutes, single use). The vendor enters it to send the request. While the account's e-mail address was changed in the last 72 hours, no request is accepted.
3. **Waiting:** the new IBAN is stored encrypted as a pending request; payouts keep going to the IBAN on record. You and the vendor are e-mailed.
4. **Decision:** under **Vendor Management > IBAN Requests** you approve or reject it. The vendor is e-mailed the result.

**Reset the IBAN** on the vendor's page removes the IBAN (the vendor is e-mailed) and the vendor enters a new one the same way. For a cancelled account you enter the bank details yourself.

## 📁 3. Data & Media Isolation

Vendors cannot access other users' data or media files.

- **Media Isolation:** The `ajax_query_attachments_args` filter restricts vendors to seeing only the images they have uploaded.
- **Dashboard Isolation:** The `VendorOwnershipEnforcer` class automatically adds a `post_author` filter to all database queries, preventing unauthorized access.

---

## 📝 4. Audit Trail

All critical security events are logged via `AdvancedLogger`.

| Event | Content | Level |
|---|---|---|
| IBAN Change | "Vendor #X requested an IBAN change." | `INFO` |
| Login Attempt | Failed vendor dashboard login attempts. | `WARNING` |
| Payout Approval | "Admin #Y approved a payout for Vendor #X." | `CRITICAL` |

Logs can be monitored from the **System Logs** section of the admin panel and are automatically purged based on the `mhmrentiva_log_retention_days` setting.

---

## 🧾 5a. Vendor Details on Booking Documents

Since MHM Rentiva Pro 6.8.0. A booking document handed to a renter (rental agreement, handover and return records) for a vendor's vehicle prints a **Vehicle owner** line. Only these items of the vendor's profile reach it, and only as plain text, one line each, at most 120 characters:

- the account holder name (the display name if there is none) and the city;
- the tax office and a **10-digit** tax number. An 11-digit number is a personal ID number and is never printed.

The IBAN, e-mail address, phone number and uploaded documents are never printed. The details are the vendor's own declaration and are not verified. They are copied into the document when it is sealed, so the renter's copy, the print and the personal data export carry them as they were then, and the document is kept under the retention period you set like any other. The line is added even when the licence has lapsed. See [Rental documents](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Technical Security Summary

| Mechanism | Protection Type | Detail |
|---|---|---|
| **Nonce (CSRF)** | Form Security | Unique token for every AJAX and form operation. |
| **Capability** | Authorization | Access outside the `rentiva_vendor` role is blocked. |
| **Masking** | Privacy | Only the last 4 digits of IBANs are shown in the UI. |

## Section Summary
- IBANs and identity documents are stored encrypted, optionally with a key of your own in `wp-config.php`.
- Critical changes are subject to admin approval.
- Multi-layer isolation keeps vendor data separated from one another.

## Changelog
| Date | Version | Note |
|---|---|---|
| 13.12.2026 | Pro 6.8.0 | Vendor details printed on the booking documents of a vendor's vehicle documented. |
| 01.12.2026 | Pro 6.7.0 | Encryption, the optional `MHM_RENTIVA_SENSITIVE_KEY`, the vendor-side IBAN change with an e-mailed code and the audit log documented. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Data encryption, IBAN approval workflow, and media isolation details added. |
