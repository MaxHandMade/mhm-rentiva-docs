---
id: vendor-management
title: Vendor Ecosystem (Vendor Management)
sidebar_label: Vendor Management
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
MHM Rentiva can turn a single rental site into a multi-vendor marketplace. This page explains the marketplace from both sides: what a vendor sees in the **vendor panel**, and what you do as administrator on the **Vendor Management** screen.
:::

# 🤝 Vendor Management

Vendor Management lives at **MHM Rentiva > Vendor Management**. The page is a single-page app (React): the tabs below load without a full page reload.

---

## 🏗️ 1. Vendor Role & Authorization

### `rentiva_vendor` Role
Every approved vendor is assigned this role, which comes with the following capabilities:
- `edit_posts`: Can add their own vehicles.
- `upload_files`: Can upload vehicle images.
- `read`: Can open the vendor panel.

### Vendor states
A vendor account is in one of these states:

| State | What it means |
| :--- | :--- |
| **Active** | Normal. The panel is open and the listings are online. |
| **Suspended** | Set by you. Listings are hidden, customers cannot write to the vendor, and the panel shows a short notice instead of its sections. |
| **Cancelled and barred** | Set by you with **Cancel and bar**. The vendor role is gone and the account cannot apply again. The account stays a customer account. |
| **Cancelled, ban lifted** | A barred account whose ban you lifted. It may apply again; the role does not come back by itself. |

### 🛡️ Ownership Enforcement (`VendorOwnershipEnforcer`)
Vendors cannot reach each other's vehicles or bookings:
- A vendor can only edit vehicles that they own.
- The vehicle list in wp-admin is filtered to the vendor's own records.
- In the media library a vendor sees only the files they uploaded.

---

## 📋 2. Applications

Applicant data is stored as `mhmrentiva_vendor_app` records: `Pending` → `Approved` / `Rejected`. The form, the documents and the agreement are described in [Vendor Onboarding](/docs/vendor/onboarding).

**Pending Applications** tab: open an application to read it, view the documents (every opening is recorded) and approve or reject it. On approval the user gets the `rentiva_vendor` role, the application data is copied to the user's profile and a welcome e-mail is sent. Approval also gives the vendor their public profile address, so the directory card links to their page. A vendor you approved or reactivated keeps the vendor role when an administrator saves their user profile.

---

## 🖥️ The vendor panel (what the vendor sees) {#vendor-panel}

The vendor panel is the page called **Vendor Panel**. MHM Rentiva creates it on its own; its address defaults to `/satici-panel/`. A vendor reaches it from the **Vendor Panel** tab in My Account. Visitors who are not logged in are sent to the login page, and a logged-in customer who is not a vendor is sent to the application form (or to My Account while applications are closed). A vendor whose application is still waiting, or whose account is suspended, sees a short notice instead of the sections. You, as administrator, can open the panel too; it shows no vendor data and says so.

### Layout
- **Top line:** the vendor's name, and a summary such as `★ 4.8 · 214 reviews · 38 listings · 31 active` (or *No reviews yet*).
- **Buttons:** **+ New listing** and **Log out**.
- **Menu:** a row of tabs above the content, like My Account. Tabs that do not fit move under **More**; on a phone the row scrolls sideways.
- **Page title:** the name of the section being shown.

### Sections

| Tab | What it shows |
| :--- | :--- |
| **Panel** (title **Overview**) | The newest unread **site warning**, then cards: **Active listings**, **Bookings, last 30 days**, **Earnings, last 30 days**, **Available balance** (with **Request payout**) and the **Trust score** (with **What affects the score?**). Below: a **To do** list (hidden when empty) and the **Recent bookings** with **All bookings**. |
| **My listings** | One row per listing, 50 to a page. |
| **Bookings** | Every booking on the vendor's vehicles. |
| **Earnings & payouts** | Balance cards, payout request, payout history and account movements. |
| **Reviews** | The average rating and every review the vendor's vehicles received. |
| **Trust score** | How the score is calculated, the Verified vendor badge, site warnings, the rules and the history. |
| **Messages** | Conversations with customers and with the site (shown only when messages are licensed). |
| **My profile** | Public profile details and the payout account. |

The numbers next to a tab name are the number of listings (**My listings**), the trust score (**Trust score**) and the conversations waiting for the vendor (**Messages**).

#### Overview: to do
The **To do** list holds up to five items, most urgent first: a listing that expired and can still be renewed (**Renew**), a listing that is **Expiring soon**, a **Listing fee due** (**Complete payment**), a penalty reason that is **In review**, a customer **Waiting for your reply** (**Answer**), and a new reply from the site management.

![Vendor panel, Overview](/img/docs/screens/vendor-panel-overview.webp)

*Vendor panel > Overview: cards, to-do list and recent bookings*

#### My listings
Columns: **Vehicle** (name, plate and year), **Category**, **Daily price**, **Term**, **Status**, **Actions**. The **Term** column shows how long the listing still runs, in the colour of its urgency.

| Listing state | Buttons |
| :--- | :--- |
| Active | **Pause**, **Withdraw**, **Report a problem** |
| Paused | **Resume**, **Withdraw** |
| Expired | **Renew** (within the renewal period, then the listing is withdrawn automatically) |
| Withdrawn | **Relist** (after the waiting period; a relisted listing is reviewed again) |
| Awaiting payment | **Complete payment** (the listing fee is not paid yet) |
| Rejected | The reason you gave |

A listing's category, price and photos cannot be edited from the panel; the vendor uses **Report a problem** to ask you for a change.

**Withdraw** and **Pause** open a window that shows the cost first: the number of withdrawals in the last 12 months, the penalty, the trust score before and after, and the waiting period before relisting. The reason is optional. Leave it empty to proceed and accept the penalty, or write at least 20 characters to appeal: the penalty then waits for your decision. Pausing costs trust points but no money; the window and the listing row show how many pauses are left this month.

![Vendor panel, My listings](/img/docs/screens/vendor-panel-listings.webp)

*Vendor panel > My listings: the listing table with Pause, Withdraw and Report a problem*

![Withdraw vehicle window](/img/docs/screens/vendor-panel-withdraw.webp)

*The Withdraw vehicle window: withdrawals in the last 12 months, penalty, trust score and relisting*

#### New listing
**+ New listing** opens the listing form inside the panel (the **My listings** tab stays highlighted). The same form is also available on its own page with the `[rentiva_vehicle_submit]` shortcode: see [Vendor vehicle submission](../03-features-usage/shortcodes/vehicle-submit.md). On a phone the form opens without the top line and the menu, with a **My listings** link to go back.

#### Bookings
Tabs **All**, **Upcoming**, **Past** and **Cancelled**, each with a count, 20 bookings to a page. Columns: **No.**, **Vehicle**, **Customer**, **Dates**, **Total**, **Status**, **Actions** (**Details** and **Report a problem**). A paid order confirms the booking by itself, so the vendor has nothing to approve. A vendor cannot cancel a customer's booking; if a booking cannot be honoured the vendor writes to you with **Report a problem**.

The **Details** page shows the reservation number, the service type, the vehicle, pick-up and drop-off, the total, the **Payment Status** and the customer. The customer block shows the name always. The phone and the city and country appear once the booking is confirmed (until then it says *Shown once the booking is confirmed*); the e-mail address is never shown. Transfer bookings add the route, passengers and luggage.

When the remainder of the booking is paid online (always the case on a vendor's vehicle, see [Commission and the remainder](#commission-and-the-remainder)), a **Remainder** line shows where it stands:

| Line | Meaning |
| :--- | :--- |
| *Remainder due by (date and time)* | The customer still has until then. |
| *Bank transfer for the remainder pending — deadline passed (the site decides)* | A bank transfer is awaited and the deadline has passed; you decide. |
| *On hold — the site decides* | You put the booking on hold, or its records cannot be read automatically. |
| *Unpaid debt* | The rental has started or ended and the remainder is still unpaid. |
| *Paid* | Nothing is left to pay. |

On a booking whose remainder is paid at pick-up, the page shows **Due at pickup** instead.

#### Earnings & payouts
- **Balance cards:** **Available balance**, **Pending (clearing)** and **Total paid out**. A pending commission is released 7 days after the payment ("Released 7 days after payment."), not when the rental ends. A negative balance is explained on the card: refunds or penalties exceeded the cleared earnings, and the next earnings close the gap before a payout can be requested. Amounts held in another currency are listed separately and are not part of payout requests.
- **Request a payout:** the vendor enters an amount. The form shows the minimum payout amount, the masked IBAN the payment goes to and a **Change the IBAN** link. When there is no usable IBAN, or the balance is below the minimum, the form is replaced by the reason. While a request is open the card **Pending payout request** replaces the form: a vendor can have one open request at a time.
- **Your payout requests:** request, last change, amount, status and **Receipt**, with your rejection reason when a request was rejected. A receipt is not an invoice.
- **Account movements:** 20 to a page, with date, description (order, vehicle, kind), **Gross**, **Commission**, **Net** and status. A credit whose order is no longer paid shows as **On hold** (see [Commission and the remainder](#commission-and-the-remainder)). The **Status** column is shown in the site's language.

#### Trust score
The score runs from 0 to 100 and is recalculated every day. The page shows the **Verified vendor badge** (with each condition marked *met* or *not met yet*), a table that explains the score line by line, the **Site warnings** counted against it, the rules for pausing, withdrawing and cancelling, and the **Score and penalty history**. In the history a charged penalty has an **Appeal the penalty** button; an open appeal shows its state. **Write to the administrator** opens a free message to you.

#### My profile
- **Shown in the directory and on your profile:** profile photo (JPG or PNG, up to 2 MB), public profile address (an old address redirects to the new one; an address another vendor left cannot be taken), phone (not shown on the public profile), city (new listings take their city from here) and **About**. **View my profile** opens the public page.
- **Payout account:** the masked IBAN. To change it the vendor enters the new IBAN, receives a 6-digit code by e-mail (valid for 15 minutes, single use) and sends the request; you approve it under **IBAN Requests**. Payouts keep going to the IBAN on record until then. A vendor with no IBAN on record enters the first one the same way. While the account's e-mail address was changed in the last 72 hours, no change request is accepted.

#### Site warnings in the panel
When you warn a vendor (see below), the **Overview** shows a box at the very top: the reason, the date, a link to the conversation, your note, the trust points taken off and how close the account is to suspension. **I have read it** closes the box and **Write to the site management** opens a message to you; more unread warnings are counted. The **Trust score** page lists every counted warning under **Site warnings**. Your name is never shown. A revoked or expired warning is not shown to the vendor.

#### Messages
The **Messages** tab lists the vendor's conversations in two columns on a wide screen (the list and the conversation), one at a time on a phone. Filters: **Waiting for a reply**, **All** and **Site management**. The number next to the tab, and the **To do** items, count the conversations waiting for the vendor. After at least 3 answers the page says *You usually answer within (time)*, and it reminds the vendor that a question left unanswered for 24 hours is reported to the site management. **Write to the site management** starts a conversation with you. Before a booking is confirmed, phone numbers, e-mail addresses and links in a customer's message are hidden. The customer's side and your own Messages screen are described in [Messages](../03-features-usage/messages.md).

![Vendor panel, Messages](/img/docs/screens/vendor-panel-messages.webp)

*Vendor panel > Messages: a customer question waiting for a reply, with the reply box*

#### E-mail to the vendor about bookings
A vendor receives an e-mail when a booking is made on one of their vehicles and when its status changes (templates **New Reservation (Vendor)** and **Reservation Status Changed (Vendor)**). The e-mail carries the customer's name, the reservation number, the dates, the total in the store currency and the **Payment Status** as the bookings list names it. It never carries the customer's e-mail address, phone number or a cancellation reason. Nothing is sent for the site's own vehicles, nor to a suspended or barred vendor. The button opens the **Bookings** tab.

---

## 🛠️ The Vendor Management screen (what you do) {#vendor-management-screen}

Tabs: **Active Vendors**, **Pending Applications**, **IBAN Requests**, **Commission** and **Banned**, with counters on the ones that wait for you. The links **Payout requests** and **Vendor settings** sit in the page header.

### Active Vendors
A searchable table (filter by status: **Active**, **Suspended**, **Cancelled, ban lifted** or everyone) with city, number of vehicles, commission rate and rating. **Details** opens the vendor's page.

The vendor's page shows:
- **Key figures:** available balance, paid bookings, refunds and the reliability score.
- **Commission:** the rate in effect and its source, and the **Vendor rate** field (see [Commission Rates](/docs/vendor/commission-rates)).
- **Status:** the state, **Suspend vendor** / **Reactivate vendor** and **Warn vendor**.
- **Contact** and **Service city** (you can change the city), **Payment and tax details** (the IBAN is masked; **Show** reveals it and the viewing is recorded; **Reset the IBAN** removes it so the vendor enters a new one).
- **Application:** dates, who approved, the agreement acceptance and the **Documents** (every opening is recorded). **Agreement accepted** shows the time in the site's time zone.
- **Warnings**, **Reliability and penalty history**, **Payout History** and the **Vehicles** list.

### Suspend and reactivate
**Suspend vendor** works only on an active vendor, and **Reactivate vendor** only on a suspended one; any other request is refused. Suspending takes the vendor role away, moves the vendor's published and pending vehicles to draft (so they leave the site), stops customers from writing to the vendor and e-mails the vendor. **Reactivate vendor** gives the role back and puts the vehicles into review: they go live again once you approve them.

### Warn a vendor
**Warn vendor** is on the vendor's page and, for a vendor conversation, on the **Messages** screen. The window offers a reason (*Steering the customer off the site*, *Sharing contact details*, *Rude or disrespectful language*, *Misleading information* or *Other*), a note to the vendor (up to 500 characters) and, from a conversation, **Also close the customer's report**. Only the vendor sees a warning: in the panel and by e-mail (template **Site Warning (Vendor)**).

A warning counts toward the reliability score and toward suspension for a number of months, then stays on record as a faded row. You can **Revoke** a warning given by mistake; its points come back. When the number of counting warnings reaches the threshold, the page suggests suspending the vendor; nothing happens on its own. The three numbers are under **Settings > Vendor Marketplace > Reliability Score Weights**:

| Setting | Default |
| :--- | :--- |
| Points Deducted per Site Warning | 10 |
| Months a Warning Counts | 12 |
| Warnings Before Suspension Is Suggested | 3 |

### For developers: warnings
- REST (namespace `mhm-rentiva/v1`, administrators only): `GET` and `POST /vendors/vendors/{id}/warnings` list and give a warning; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` revokes one.
- Action `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` fires after a warning is saved (the vendor e-mail listens to it).

### Cancel and bar
At the bottom of the vendor's page, **Cancel and bar…** ends the vendor relationship. You give a reason (kept on record and e-mailed to the vendor) and tick *I understand this cannot be undone*. Then:
- the vendor role is removed and the panel closes;
- the listings come off the site;
- open conversations are closed and stay on record;
- the whole remaining balance goes into one payout request (no minimum amount);
- the vendor gets one e-mail (**Vendor Status Cancelled (Vendor)**);
- the account and its e-mail address can never apply again, until you lift the ban.

Bookings already made go on; you handle them with the customers. The account stays a customer account and can still rent. A barred account's page shows a **Remaining balance** card (**Request payout of the remaining balance** if it was not opened) and a **Bank details** card: a cancelled account cannot enter its own IBAN, so you enter the IBAN and account holder there (stored encrypted; the vendor gets an e-mail with the last four digits).

### Banned
The **Banned** tab lists barred accounts: account, e-mail, date, reason, number of warnings and balance. **Lift ban** lets the account apply again; it does not give back the vendor role, the listings or the conversations, and the lifting stays on record.

### IBAN Requests and Commission
**IBAN Requests** lists the IBAN changes vendors asked for (current IBAN masked, requested IBAN); approve or reject each one. A row shows the date the vendor's e-mail address last changed; if the request changed while you were deciding, the decision is refused and you decide again. The **Commission** tab holds the global rate and the volume tiers: see [Commission Rates](/docs/vendor/commission-rates).

### Vendor vehicles on booking documents {#vendor-documents}

Since MHM Rentiva Pro 6.8.0 (it needs MHM Rentiva 6.6.0 or newer). The business details on a booking's documents are the site's own (**Settings > Booking Management**). For a vehicle a vendor owns, that is only half the truth: the site brokered the rental and the vendor rents the vehicle out. So for a booking of a vendor's vehicle:

- **Staff notice.** In the **Documents** box of the booking you see "This vehicle belongs to a vendor. The business details on its documents are the site's own."
- **Heading.** The rental agreement and the handover and return records head your block "Intermediary platform".
- **Vehicle owner.** The documents add a **Vehicle owner** line with the vendor's details, taken when the document is sealed, so every copy (e-mail, print, personal data export) carries them: the account holder name (the display name if there is none), the city, and the tax office with a 10-digit tax number. An 11-digit number is a personal ID number and is never printed. Each item is one line of plain text, at most 120 characters.

The details come from the vendor's profile and are the vendor's own declaration; the site does not verify them. The account holder name is a payout field, so if a vendor entered someone else's name there, that name is printed. Check the details in the vendor's profile before you hand out documents of a new vendor. This works even when the Pro licence has lapsed, so a vendor's vehicle never reads as one the site rents out itself. A site without vendors sees no change. See [Rental documents](../03-features-usage/rental-documents.md).

### Related screens
- **MHM Rentiva > Payout Requests**: approving and rejecting payouts, see [Payout Requests](/docs/vendor/payout-requests).
- **MHM Rentiva > Vendor Reports**: what vendors report or appeal, see [Vendor Reports](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Settings > Vendor Marketplace**: payouts (**Freeze all vendor payouts**, **Minimum payout amount**), listing and withdrawal rules, reliability score weights, **Listing Fee**, **Vendor Agreement** and **Payout Statement**.

:::note Encryption key for IBANs and identity documents
IBANs and identity documents are stored encrypted. For the strongest protection, add a key of your own to `wp-config.php`. While none is set, the Vendor Management page shows a notice with a ready-made line; copy the line into `wp-config.php` above "That's all, stop editing!" once. Do not remove it afterwards: data saved with it cannot be read without it, and a different or missing key leaves it unreadable. Move the line together with the WordPress keys when you move the site. **Got it, do not show this again** hides the notice for you; the advice stays under **Tools > Site Health**. See [Security & Privacy](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Vendor Transfer Location & Route Management (v4.23.0)

Vendors can select locations and routes for transfer services.

### City-Based Filtering
On the vendor vehicle form (`[rentiva_vehicle_submit]`) only the **locations** and **routes** in the city of the vendor's profile are listed. The vendor's city comes from **My profile**, and the server also limits a listing's city, location and route to it.

### Per-Route Pricing
- The vendor selects the routes they want to serve.
- For each route, they enter their own price within the minimum and maximum set by you.
- Capacity details (passengers, luggage) are defined at the vehicle level.

### Admin View
On the vehicle edit screen the vendor's city and their selected locations and routes are displayed.

---

## 🔄 Vehicle Lifecycle Management (v4.24.0)

| Feature | Detail |
|---------|-------|
| **Statuses** | Active / Paused / Withdrawn / Expired / Pending Review |
| **Listing period** | Set under **Settings > Vendor Marketplace > Listing & Duration Settings**, renewable by the vendor |
| **Withdrawal penalty** | Graduated: 1st, 2nd and 3rd-and-later withdrawal in a rolling window, as a percentage of the vendor's average monthly revenue (defaults 10%, 25%, 50%), under **Withdrawal Penalty Settings** |
| **Reliability score** | 0–100 performance rating |
| **Pausing** | Limited per month and per pause; costs trust points, no money |
| **Waiting period** | After a withdrawal the vendor waits before relisting; a relisted listing is reviewed again |

The vendor sees all of this in **My listings** and **Trust score**, as described above.

---

## 💰 Paid Listing System (v4.24.1)

Vendors may be required to pay via WooCommerce to publish a vehicle listing. You can turn this on or off.

### Admin Settings (Settings → Vendor Marketplace → Listing Fee)

| Setting | Type | Default | Description |
|------|-----|-----------|----------|
| Enable Listing Fee | Checkbox | Off | Enable/disable the paid listing system |
| Fee Model | Select | One-Time | `one_time` or `per_period` (every listing period) |
| Listing Fee Amount | Number | 0 | Fee amount in store currency |

### Payment Flow

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

In the panel an unpaid listing shows **Awaiting payment** with a **Complete payment** button, and the Overview's **To do** list reminds the vendor.

### Trigger Points

| Action | Free Flow | Paid Flow |
|-------|---------------|-------------|
| **New Vehicle** | Form → Pending Review | Form → Draft → WC Payment → Pending Review |
| **Renewal** (expired) | AJAX → Lifecycle renewal | AJAX → WC Payment → Lifecycle renewal |
| **Relist** (withdrawn) | AJAX → Lifecycle relist | AJAX → WC Payment → Lifecycle relist |

### WooCommerce Product

- **Type:** `WC_Product_Simple` (virtual, hidden)
- **SKU:** `mhm-rentiva-listing-fee`
- **Visibility:** Hidden in the store (not shown in shop/search results)
- **Price:** Dynamically read from admin settings
- **Cart meta:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Auto-creation:** Automatically created when the feature is first enabled

### Grandfather Rule

- Existing active vehicles are not affected when the feature is enabled
- Renewal payment is required when the listing period expires
- No retroactive fees applied

### Commission Relationship

The listing fee and commission are **independent of each other:**
- Vendor pays the listing fee (upfront, per listing)
- Vendor pays commission (percentage, per booking)
- There is no discount or offset between the two

### Technical Class

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Checks whether the feature is active
- `requires_payment(string $action)` — Determines if payment is required for the given action
- `get_or_create_product()` — Creates or returns the existing WC product
- `add_to_cart(int $vehicle_id, string $action)` — Adds to cart and returns the payment URL
- `on_order_completed()` — Publishes the vehicle when the order is completed

---

## 💵 Commission and the remainder {#commission-and-the-remainder}

These rules apply to vehicles that belong to a vendor. The site's own vehicles follow Lite's **Remaining payment** setting and write no commission.

- **The remainder is always paid online.** On a vendor's vehicle the customer pays the rest of a deposit booking through a payment link before free cancellation ends. Lite's **Settings > Booking > Remaining payment** applies to the site's own vehicles only. A vendor's transfer that is booked too late to take a deposit is paid in full. An unpaid remainder at the deadline cancels the booking without a refund, as Lite describes.
- **Commission is written for every paid order of a booking:** the deposit, the remainder and any price change, each as its own credit, at the moment the order is **Processing**. Cash on delivery is written when the order is **Completed**; if you take such an order back from Completed to **Processing**, its commission is held (the payment counts as not taken yet) and an order note says to release it only once the payment is received. Completing the order again releases it.
- **If an order stops being paid** (cancelled, on hold, pending or failed) without a full refund, its commission is **held**: it leaves the vendor's balance, the pending figures and payouts, and shows as **On hold** in the vendor's account movements. An administrator notice names the order and offers **Release the commission**, **Refund the order** (in WooCommerce) or **Open the order**. A full refund releases the hold by itself. A booking paid online together with other items in one order cannot be credited; the notice then offers **Close without commission**.
- **A booking with money committed cannot be moved between the site's vehicles and a vendor's vehicles, or to another vendor's vehicle.** It can move to the same vendor's other vehicles, and keeps its terms.
- **Commission is recorded while the licence is lapsed.** As long as Pro is active, credits, refunds and holds are written even when the licence has lapsed or is being renewed, so a vendor's earnings are complete when the licence comes back. Payouts (payout requests, statements, balance clearing, the vendor panel) still need the licence. A vendor's vehicle keeps collecting the remainder online. Orders paid while Pro is deactivated are not recorded.

See [Payouts & Ledger](/docs/vendor/payouts-ledger) and [Commission Rates](/docs/vendor/commission-rates) for the figures.

---

## 🔗 WooCommerce My Account — Vendor Panel Tab {#my-account-vendor-panel-tab}

A vendor sees a **Vendor Panel** tab in My Account; it opens the vendor panel page. Everyone else sees **Become a Vendor** (the application), and an applicant sees **My vendor application**. The old My Account address of the vendor panel redirects to the panel page.

---

## Section Summary
- You manage applications, vendors, IBAN changes, commission and bans on one screen, **MHM Rentiva > Vendor Management**.
- Vendors work in the vendor panel: overview, listings, bookings, earnings and payouts, reviews, trust score, messages and profile.
- Warnings, suspension and **Cancel and bar** are your tools against rule breaking; the vendor sees the warnings in the panel.
- Commission is written per paid order and held when an order stops being paid.
- Documents of a vendor's vehicle name the site as the intermediary platform and print the vendor as the vehicle owner.

## Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Booking documents of a vendor's vehicle name the site as the intermediary platform and print the vendor's details as the vehicle owner. |
| 03.12.2026 | Pro 6.7.2 | Commission recorded while the licence is lapsed; cash on delivery taken back to Processing is held; a paid booking stays with its vendor; pending commission released 7 days after payment. |
| 02.12.2026 | Pro 6.7.1 | Approval gives the profile address; the vendor role survives a profile save; Status column and agreement time localised. |
| 01.12.2026 | Pro 6.7.0 | Rebuilt vendor panel (overview, listings, bookings, earnings and payouts, trust score, messages, profile), site warnings, Cancel and bar and the Banned tab, suspend/reactivate rules, remainder always online on vendor vehicles, held commission. |
| 07.05.2026 | 4.43.0 | Unsuspend action. |
| 06.05.2026 | 4.40.0 | React single-page Vendor Management screen. |
| 01.04.2026 | 4.24.1 | Paid listing system, remaining-time display, My Account menu link. |
| 29.03.2026 | 4.24.0 | Vehicle lifecycle system. |
| 26.03.2026 | 4.23.0 | Vendor Transfer Location/Route management and per-route pricing. |
| 19.03.2026 | 4.21.2 | Roles, ownership enforcement and onboarding details. |
