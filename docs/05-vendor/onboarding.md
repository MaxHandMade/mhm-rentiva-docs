---
id: onboarding
title: Vendor Onboarding
sidebar_label: Onboarding
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page provides a technical explanation of the vendor onboarding process — from the application form to admin approval, role assignment, and data synchronization.
:::

# 🚀 Vendor Onboarding Process

The MHM Rentiva onboarding module uses a **two-stage approval mechanism** to guarantee a controlled Marketplace structure.

---

## 📝 1. Application Form & Shortcode

Vendor applications are submitted through a form rendered by the `[rentiva_vendor_apply]` shortcode.

### Technical Implementation
- **Class:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **AJAX Handler:** Runs via the `handle_ajax()` method on the `mhmrentiva_vendor_apply` action.
- **Security:** CSRF protection is provided using `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` for each application.

### Required Fields
| Field | Meta Key | Type | Encrypted |
|---|---|---|---|
| Full Name | `_vendor_full_name` | Text | No |
| Phone | `_vendor_phone` | Text | No |
| City / Region | `_vendor_city` | SelectWoo | No |
| **IBAN** | `_vendor_iban` | Text | **Yes (encrypted)** |
| **Account Holder** | `_vendor_account_holder` | Text | No |
| ID Document | `_vendor_doc_id` | File | No |
| Driver's License | `_vendor_doc_license` | File | No |
| Proof of Address | `_vendor_doc_address` | File | No |

### Optional Fields
| Field | Meta Key | Type | Note |
|---|---|---|---|
| Tax Office | `_vendor_tax_office` | Text | Added in v4.23.1 |

:::info v4.23.1 Form Changes
- **Service Areas:** The checkbox section was removed and replaced with an informational note.
- **Vehicle Insurance:** Removed from the application form and moved to the vehicle submission form (`[rentiva_vehicle_submit]`).
- **City Selection:** Converted from a text input (`<datalist>`) to a `<select>` + WooCommerce SelectWoo component (`CityHelper::render_select()`).
- **Account Holder:** New required field — bank account holder information.
- **Tax Office:** New optional field.
:::

### Vendor Agreement (v4.61.0)

You can require applicants to read and accept a **vendor agreement** before they can submit the application.

- Enable **Require vendor agreement** under **Settings → Vendor Marketplace → Vendor Agreement**. The **Agreement Text** field below it holds the text shown to applicants.
- When enabled, the apply form displays the agreement and a **required consent checkbox** — the form cannot be submitted until it is ticked. The same requirement is enforced **server-side**, so the gate cannot be bypassed by tampering with the form.
- The acceptance is stored as proof (with a **timestamp**) on the application and shown on the application detail, giving you a record of who accepted and when.
- **Empty text:** if you switch the agreement on and leave the text empty, applicants see a built-in template with eight sections: your vehicles and listings, bookings, commission and payouts, cancellations, damage, insurance and liability, personal data, suspension and ending the agreement, and changes. The template is a starting point, not legal advice: review it and adapt it to your business and local law.
- **Formatting:** the text accepts light formatting: `# Heading`, `**bold**`, `- list item` and `---` for a line. No other HTML is printed.

---

## 🛡️ 2. Eligibility Checks (`Eligibility`)

Before a user can apply, the following rules are checked via `VendorApplicationManager::can_apply()`:
1. The user must not already hold the `rentiva_vendor` role.
2. There must be no existing Pending application.
3. The `Mode::canUseVendorMarketplace()` check must confirm that the license supports this feature.

---

## 🔒 3. Data Storage & Security

Applications are stored as `mhmrentiva_vendor_app` CPT entries.

### IBAN and document encryption
IBANs and identity documents are never written to the database as plain text; they are encrypted and tied to their record, and documents are kept in private storage. You can protect them with a key of your own. See [Security & Privacy](/docs/vendor/security-privacy).

---

## ⚙️ 4. Admin Approval & Role Assignment

### Approval Flow (`Approve`)
When "Approve" is clicked in the admin panel, `VendorOnboardingController::approve()` performs the following in sequence:
1. **Role Upgrade:** The user is assigned the `rentiva_vendor` role.
2. **Meta Sync:** Data from the application post (`_vendor_*`) is copied to the user meta tables (`_mhmrentiva_vendor_*`). From v4.23.1, the `_vendor_account_holder` and `_vendor_tax_office` fields are also synchronized.
3. **Logging:** The approval date and the approving admin's ID are recorded.
4. **Notification:** The `mhmrentiva_vendor_approved` hook is triggered.

### Rejection Flow (`Reject`)
When the admin rejects an application:
1. The application status is moved to `trash`.
2. The rejection reason is written to `_vendor_rejection_note`.
3. The `mhmrentiva_vendor_rejected` hook is triggered.

---

## 📧 5. Email Notifications

All status changes in the vendor lifecycle are handled by the `VendorNotifications` class:
- **Application Received:** The applicant is notified that the application is under review.
- **Approved:** A welcome message and dashboard access details are sent.
- **Rejected:** An informational email is sent with the rejection reason.

---

## 🚗 6. Vehicle Submission Process (v4.23.0)

After a vendor is approved, they can add vehicles using the `[rentiva_vehicle_submit]` form. Features added in v4.23.0:

### City-Filtered Location/Route Selection
Transfer locations and routes are filtered based on the vendor's `_vendor_city` meta value. `LocationProvider::get_by_city()` is used to query by city.

### Per-Route Pricing
Vendors can set their own price for each route. The `min_price` / `max_price` range defined by the admin is enforced. Meta key: `_mhmrentiva_transfer_route_prices` (JSON).

### Capacity Fields
- **Passenger capacity:** Maximum number of passengers.
- **Luggage limits:** Large and small luggage capacities.

### Vehicle Registration Document Upload
Vendors can upload the vehicle registration document via the form. This document is reviewed by the admin for verification.

### Vehicle Insurance Document Upload (v4.23.1)
An insurance document can be uploaded in addition to the registration. Meta key: `_mhmrentiva_vehicle_insurance_doc`. This field was moved from the application form to the vehicle submission form — allowing a separate insurance document per vehicle.

### Paid Listing Gate (v4.24.1)

If the paid listing system is enabled by the admin, the vehicle is saved as a **draft** when the vendor submits the form, and the vendor is redirected to the WooCommerce payment page. Once payment is complete, the vehicle automatically moves to the "Pending Review" status. See [Paid Listing System](/docs/vendor/vendor-management#-paid-listing-system-v4241) for details.

### Edit & Re-Review
When a vendor makes a change to a critical field (make, model, plate number, etc.), the vehicle is automatically re-queued for review (`VendorVehicleReviewManager`). Minor changes (price, description) are published immediately.

### Vendor Badge
Vendor vehicles are marked with a vendor badge on vehicle cards.

---

### What the applicant sees (6.7.0)
The form (**Personal Information**, **Financial Information**, **About You**, **Required Documents** and, when switched on, **Vendor Agreement**) is also in the **Become a Vendor** tab of My Account. **Tax Number** (10 or 11 digits) and **Tax Office** are optional; **Short Bio** is shown on the public profile. The IBAN is checked when the form is sent. After sending, the applicant sees *Your application is under review.* and is e-mailed the result. A suspended vendor sees *Your vendor account is suspended.* An approved vendor sees *You are already a vendor on this site.* with a **Go to the vendor panel** button. An account whose vendor status you cancelled and barred sees *This account cannot apply to become a vendor.* with **Browse vehicles** and **Write to the site management**.

### The listing form in the vendor panel (6.7.0)
**+ New listing** in the vendor panel opens the vehicle form inside the panel. The city is the one in **My profile** and is read-only; the pickup location is not asked for transfer-only vehicles; colour and mileage are optional; engine size is not asked for an electric vehicle. Photos pile up as the vendor adds them (the first is the main photo, each can be removed, a counter shows how many of the minimum and maximum are used). The registration and insurance documents are seen only by you. With a listing fee the vendor is taken to the payment page after sending; otherwise the listing goes to review, and once approved it stays live for the listing period.

## Section Summary
- The onboarding process is fully AJAX-based and requires no page refresh.
- Sensitive financial data (IBAN) and identity documents are stored encrypted.
- Role and meta synchronization runs as an atomic operation.
- The application form supports 3 document uploads (ID, license, proof of address). Insurance document was moved to the vehicle submission form in v4.23.1.
- The vehicle submission form includes city-filtered location/route selection, per-route pricing, and insurance document upload.
- City selection uses the SelectWoo component across all forms (v4.23.1).
- If the paid listing feature is enabled, the vehicle form submission redirects to the WC payment page (v4.24.1).

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Application states, the listing form inside the vendor panel and the encryption of IBANs and documents updated. |
| 18.11.2026 | Pro 6.5.0 | Built-in agreement template for an empty text and the light formatting documented. |
| 29.06.2026 | 4.61.0 | Vendor agreement gate documented: required consent checkbox on the apply form, server-side enforcement, and timestamped acceptance proof on the application. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 01.04.2026 | 4.24.1 | Paid listing gate: vehicle submission → draft → WC payment → pending review flow added. |
| 28.03.2026 | 4.23.1 | Application form: Service Areas and Vehicle Insurance removed. Account Holder (required) and Tax Office (optional) added. City selection converted to SelectWoo. Vehicle insurance document moved to vehicle submission form. Meta synchronization updated. |
| 27.03.2026 | 4.23.0 | Document uploads (4 types), vehicle submission process, city-filtered route selection, route pricing, capacity fields, and re-review mechanism added. |
| 19.03.2026 | 4.21.2 | Page updated with HMAC encryption and meta synchronization details. |
