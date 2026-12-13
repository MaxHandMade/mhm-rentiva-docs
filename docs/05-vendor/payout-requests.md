---
id: payout-requests
title: Payout Requests
sidebar_label: Payout Requests
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

When the vendor marketplace is active, paying vendors what they earned is managed on the **MHM Rentiva > Payout Requests** screen.

:::info MHM Rentiva moves no money
You send the payment from your own bank, to the IBAN shown on the request. Approving a request in MHM Rentiva only records that you paid: the vendor gets the receipt by e-mail and the amount leaves their balance.
:::

---

## 📅 Payout Request Flow

1. **Request:** the vendor asks for a payout in the vendor panel (**Earnings & payouts > Request a payout**). The amount must reach the minimum payout amount and the vendor needs an IBAN on record. A vendor can have one open request at a time. An administrator can also open one: when a vendor is cancelled and barred, the whole remaining balance goes into one request, with no minimum (it is marked **Closing request**).
2. **Review:** you see the waiting requests on the screen.
3. **Payment:** you send the amount from your bank.
4. **Approval:** you approve the request and enter the bank's transfer number. The receipt is issued and the request becomes **Paid**.

### The screen
- **Cards:** **Waiting requests**, **Waiting total**, **Paid this month** and **Waiting longest**.
- **Tabs:** **Waiting**, **Paid**, **Rejected**, **Failed** and **All**, with a vendor search and **Download as CSV**.
- **Table:** request, vendor, amount, available balance, IBAN, date, status and the buttons **Approve** and **Reject**. A request with no IBAN says *No IBAN* and links to the vendor's page, where you can get the bank details.
- **Approve:** the window shows the vendor, amount and IBAN (viewing the IBAN is recorded). You tick *I sent the amount to this IBAN from my own bank* and may add the **Bank reference**, which is printed on the receipt. **Approve and send the receipt** finishes it. Select several rows and use **Approve selected** to approve them together.
- **Reject:** a **Rejection reason** is required. The amount stays in the vendor's balance; the vendor gets the reason by e-mail and sees it in the panel.
- **Frozen payouts:** while **Settings > Vendor Marketplace > Vendor Payouts > Freeze all vendor payouts** is on, nothing can be approved and the screen says so. **Minimum payout amount** is in the same section.

## 🏧 Earnings Calculation Parameters

The system accounts for the following items:
- **Total Rental Fee:** The net rental amount for the vehicle.
- **Platform Commission:** The share retained by the admin.
- **Extra Revenue:** Additional income from services such as insurance, child seat, etc.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Image Coming Soon: Payout Request List</strong><br/>
  <em>The MHM Rentiva payout management screen will appear here.</em>
</div>

---

## 📄 Payout Statements (v4.61.0)

When you approve a payout, the system automatically generates a **payment statement** (_hakediş makbuzu_) for the period that payout covers. The statement is **sequentially numbered** (e.g. `MKB-2026-0001`) and frozen as an **immutable record** at the moment of approval — it is never rewritten afterwards, so it always reflects the figures as they were when the vendor was paid.

The statement lists every ledger movement in the period — earnings and any penalties — with the period totals and the amount paid. The vendor automatically receives an **email** with a link to view and print it from their panel.

### Where to find it

- **Admin:** the statement number and a **View** link appear on the **Payout Requests** screen, next to the approved payout.
- **Vendor:** the statement appears in the vendor's payout requests (**Receipt**), and the email links straight to it (opened from inside the vendor's own session in the panel).

### Commission breakdown

Each earning line on the statement shows the full split, so the vendor sees exactly how their net was calculated:

| Column | Meaning |
| :--- | :--- |
| **Gross** | The total booking amount before commission. |
| **Commission** | The platform's rate and the amount deducted (e.g. `%20 · 400.00`). |
| **Net** | What the vendor actually earned (Gross − Commission). |

A period **"Total commission deducted"** row sums the commission across all earnings in the statement. Penalty and refund lines show "—" for Gross/Commission (they carry no commission). Statements issued **before v4.61.0** were not captured with this detail and show the net only.

**Period refunds.** Customer refunds are a separate line, **Period refunds**, and are not counted as penalties. An earlier statement shows each refund once. The totals are unchanged.

### Statement branding

The statement carries your company identity. Under **Settings → Vendor Marketplace → Payout Statement** you can set:

- Company name, address, tax office and tax number, phone, and email
- A company **logo**
- A custom **footer note** (e.g. a legal disclaimer)

Branding is applied **when the statement is viewed**, so updating these settings is reflected on every statement immediately — including ones already issued.

---

## 🛠️ Technical Infrastructure

All earnings logs are stored atomically in the `mhmrentiva_ledger` table. A refund is written as a debit against the vendor whose credit it reverses. Statements are stored as an immutable snapshot on the approved payout record and rendered on demand.

---

### Section Summary
- **Payout** is the system that manages vendor earnings.
- **Balance tracking** is automatically updated after each booking.
- **Requests** are finalized with admin approval.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Customer refunds are a separate Period refunds line on the payout statement. |
| 01.12.2026 | Pro 6.7.0 | Payout Requests screen documented: you send the payment, approve with the bank reference or reject with a reason, bulk approval, CSV, closing requests, one open request per vendor. |
| 29.06.2026 | 4.61.0 | Payout statements (numbered, printable), commission breakdown, and statement branding documented. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 18.03.2026 | 4.21.2 | New document created. |
