---
id: vendor-overview
title: Vendor Economy & Management
sidebar_label: Overview
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Vendor Economy & Management

The documentation hub covering the lifecycle, financial operations, and marketplace rules for vendors who rent vehicles through the MHM Rentiva portal.

:::tip VENDOR MANAGEMENT
Use the cards below to find detailed information about vendor onboarding, payout processes, and security standards.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Vendor Onboarding</h3>
      <p className="cardDescription">New vendor registration, profile approval, and a guide to uploading vehicles to the system.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Onboarding Guide</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Payout & Ledger</h3>
      <p className="cardDescription">Financial ledger records, payout requests, and payment period management.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Financial Details</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Analytics & Performance</h3>
      <p className="cardDescription">Per-vendor revenue statistics, vehicle occupancy rates, and performance data.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Vendor Statistics</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Security & Privacy</h3>
      <p className="cardDescription">Personal data protection, vendor agreements, and secure transaction protocols.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Security Guide</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 Paid Listing System</h3>
      <p className="cardDescription">WooCommerce-based listing fee: payment gate for new vehicles, renewals, and relists.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-paid-listing-system-v4241">Listing Fee Details</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Vehicle Lifecycle</h3>
      <p className="cardDescription">90-day listing period, pausing, renewal, withdrawal, and reliability score.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-vehicle-lifecycle-management-v4240">Lifecycle Details</Link>
    </div>
  </div>
</div>

## 🔝 Quick References
- 💰 [How to Create a Payout Request?](/docs/vendor/payout-requests)
- 🏢 [The vendor panel: what vendors see](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Vendor Management screen: warnings, suspension, bans](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [Commission and the remainder](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [Paid Listing System](/docs/vendor/vendor-management#-paid-listing-system-v4241)

---

### Section Summary
- This section defines the commercial and technical bridge between Admin and Vendor.
- All financial transactions are recorded in the append-only **MHM Ledger**.
- Vendors work in the vendor panel; you manage applications, warnings, payouts and bans from **MHM Rentiva > Vendor Management** and **MHM Rentiva > Payout Requests**.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Quick references now lead to the rebuilt vendor panel and the Vendor Management screen. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 01.04.2026 | 4.24.1 | Paid Listing System and Vehicle Lifecycle cards added. Quick references updated. |
| 28.03.2026 | 4.23.1 | Version badge updated; v4.23.1 vendor form redesign and SelectWoo migration references. |
| 26.03.2026 | 4.23.0 | Version badge updated; v4.23.0 transfer location architecture references. |
| 19.03.2026 | 4.21.2 | Overview page with premium card design created for vendor category. |
