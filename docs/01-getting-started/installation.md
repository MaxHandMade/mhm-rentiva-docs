---
id: installation
title: Installation & Getting Started
sidebar_label: Installation
sidebar_position: 2
slug: /getting-started/installation
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva is a professional plugin designed to turn your WordPress site into a powerful vehicle rental platform. This guide walks you through installing the plugin from scratch and completing the initial configuration steps.

:::tip Tutorial Video
Click the video box below to watch a step-by-step installation walkthrough.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Tutorial Video Coming Soon</strong></p>
  <small>It will be available here once published on our official YouTube channel.</small>
</div>
:::

---

## 1. System Requirements

For stable operation, your server and WordPress installation must meet the following minimum requirements:

| Requirement | Minimum Version | Notes |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Tested up to WordPress 7.2. The latest stable release is recommended. |
| **PHP** | 8.2+ | Required for security and performance. |
| **WooCommerce** | Active, current release | **Required** for all frontend payment flows. The plugin will not activate without it. |
| **MHM Rentiva Pro** (optional) | MHM Rentiva 6.7.0+ | Pro 6.9.0 needs MHM Rentiva 6.7.0 or newer; with an older MHM Rentiva, Pro switches itself off and shows an admin notice. |
| **SSL Certificate** | HTTPS | Required for payment gateways (Stripe, iyzico, etc.) to work. |
| **Permalink Structure** | Post Name | `%postname%` is recommended for SEO and routing. |

---

## 2. Step-by-Step Installation

MHM Rentiva is published on the [WordPress.org plugin directory](https://wordpress.org/plugins/mhm-rentiva/), so the ordinary route is the one WordPress offers itself. The other two methods are for installing a **specific build** rather than the current release.

### Method A: From the WordPress.org directory (Recommended)
1. From your WordPress dashboard, go to **Plugins > Add New**.
2. Search for **MHM Rentiva**.
3. Click **Install Now** and, once the process completes, click **Activate**.

From here on WordPress keeps the plugin up to date the same way it updates any other directory plugin — you do not need to download anything by hand again.

---

![Plugins > Add New search results with MHM Rentiva listed](/img/docs/screens/plugin-search.webp)

*Screenshot showing the Plugins > Add New search results with MHM Rentiva listed*

---

### Method B: Uploading a ZIP file
Use this when you need a particular build — for example a version from the [GitHub releases page](https://github.com/MaxHandMade/mhm-rentiva/releases) — rather than the one currently in the directory.

1. Go to **Plugins > Add New** and click the **Upload Plugin** button.
2. Choose the ZIP file and click **Install Now**.
3. Once the process completes, click **Activate Plugin**.

---

![Plugins screen after activating MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*The screen showing the "Activate Plugin" button after a successful upload*

---

### Method C: Via FTP/SFTP
1. Extract the plugin ZIP file into a folder on your computer.
2. Connect to your server with an FTP client (such as FileZilla).
3. Upload the extracted folder to the `/wp-content/plugins/` directory.
4. Activate the plugin from your WordPress dashboard.

---

## 3. Automatic Post-Install Actions

When the plugin is activated, the following actions run automatically in the background:

1. **Database Tables:** Functional tables such as `payment_log`, `sessions`, and `transfer_routes` are created.
2. **CPT Registration:** The `mhmrentiva_vehicle`, `mhmrentiva_booking` and `mhmrentiva_addon` custom post types and their related taxonomies are registered.
3. **Customer Role:** A custom user role named `mhmrentiva_customer` is added.
4. **Rewrite Rules:** Permalinks are automatically refreshed for vehicle pages.

---

## 4. Initial Setup Wizard

The first time you activate the plugin, the system automatically redirects you to the **Setup Wizard**. This wizard:
- Checks your server (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, email delivery).
- Automatically creates the required pages (Booking Form, Search, Search Results, Vehicle Details, Vehicles List, Contact Form).
- Sets the sender details for emails and the basic display and rental-day defaults.

:::info Manual Navigation
If the wizard does not open automatically, you can start it manually via **MHM Rentiva > Setup Wizard** in the WordPress admin menu.
:::

**Languages:** MHM Rentiva ships fully translated into Turkish, German, Spanish, French, Italian, Brazilian Portuguese, Dutch, Polish and Russian (interface, notices and e-mails). It follows the **Site Language** set in **Settings > General** in WordPress; any other language can be translated.

---

## Technical Details (For Developers)

During activation, the plugin uses `register_activation_hook` to fire the `mhmrentiva_single_site_activation()` function. That function keeps the database schema up to date through the `DatabaseMigrator` class.

When `WP_DEBUG` is enabled during development, installation errors will surface in the PHP logs or in the error notice boxes at the top of the screen.

---

## Updating

WordPress updates MHM Rentiva like any directory plugin. If you also use **MHM Rentiva Pro**, update MHM Rentiva (Lite) first, then Pro.

:::info Updating to 6.10.0
If you use MHM Rentiva Pro, update **Pro to 6.10.0 first**, then MHM Rentiva. Coming from 6.7.x or newer, MHM Rentiva itself runs no database step; Pro runs two and keeps your data. Clear your page cache afterwards. On an existing site **One-page booking** stays off and your payment times stay as they are.
:::

:::info Changed in 6.4.0
MHM Rentiva now requires WordPress 7.0 or newer (it was 6.7). After updating, **clear your page cache** (your host, LiteSpeed Cache, WP Rocket and so on): a page cached by 6.3.x keeps the old booking form and calendar markup, and the new scripts will not run on it. MHM Rentiva's own short-lived cache refreshes by itself.
:::

:::info Updating to 6.7.1
MHM Rentiva now requires PHP 8.2 or newer (it was 8.1). On a server with PHP 8.1, WordPress lists the update but does not install it, and the site keeps its current version; ask your host to switch to a newer PHP (8.3 is a good choice). Coming from 6.7.0, no database step runs, and Pro 6.9.0 works with this version as it is. Coming from 6.6.x or older, the note for 6.7.0 below applies as well.
:::

:::info Updating to 6.7.0
This update runs one database step: it moves your season and weekend settings into the new [pricing calendar](../03-features-usage/pricing-calendar.md). If you use MHM Rentiva Pro, update MHM Rentiva to 6.7.0 or newer first, then Pro to 6.9.0: Pro 6.9.0 requires MHM Rentiva 6.7.0 or newer, and beside an older MHM Rentiva it switches its features off and shows an admin notice.
:::

:::info Updating to 6.6.1
No database step runs on this update. If you use MHM Rentiva Pro, update Pro to 6.8.1 as well: Pro 6.8.1 needs MHM Rentiva 6.6.0 or newer, and the two are meant to be updated together.
:::

:::info Updating to 6.6.0
No database step runs on this update. If you use MHM Rentiva Pro, update MHM Rentiva to 6.6.0 first, then Pro to 6.8.0: Pro 6.8.0 requires MHM Rentiva 6.6.0 or newer, and beside an older MHM Rentiva it switches its features off and shows an admin notice. Every new setting starts empty or off, so your site behaves as before until you turn it on.
:::

:::info Updating to 6.5.2
No database step runs on this update. If you use MHM Rentiva Pro, update MHM Rentiva to 6.5.2 first, then Pro to 6.7.2: Pro 6.7.2 requires MHM Rentiva 6.5.2 or newer, and beside an older MHM Rentiva it switches its features off and shows an admin notice. Update both on the same day: Pro's own e-mails print placeholder values as text only from Pro 6.7.2.
:::

:::info Updating to 6.5.1
No database step runs on this update. If you use MHM Rentiva Pro, update MHM Rentiva to 6.5.1 first, then Pro to 6.7.1: Pro 6.7.1 requires MHM Rentiva 6.5.1 or newer, and beside an older MHM Rentiva it switches its features off and shows an admin notice.
:::

:::info Updating to 6.5.0
No database step runs on this update. **Clear your page cache** afterwards, so pages cached by 6.4.x pick up the new booking card and My Account markup. If you use MHM Rentiva Pro, update Pro to 6.7.0 after Lite 6.5.0: Pro 6.7.0 requires MHM Rentiva 6.5.0 or newer, and beside an older Lite it switches its features off and shows the notice "MHM Rentiva Pro requires MHM Rentiva 6.5.0 or newer. Version X is active, so Pro features are switched off until MHM Rentiva is updated." Pro 6.6.0 keeps working with Lite 6.5.0 until you update it.
:::

---

### Section Summary
- **WordPress 7.0+**, **PHP 8.2+** and **WooCommerce** are required.
- The **Setup Wizard** must be completed after installation.
- Database tables are created automatically on activation.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Update note for 6.10.0; Dutch, Polish and Russian added to the bundled languages. |
| 24.12.2026 | 6.7.1 | Minimum PHP raised to 8.2; update notes for 6.7.1 and 6.7.0; MHM Rentiva Pro 6.9.0 needs MHM Rentiva 6.7.0 or newer. |
| 15.12.2026 | 6.6.1 | Update note for 6.6.1; MHM Rentiva Pro 6.8.1 needs MHM Rentiva 6.6.0 or newer and is meant to be updated together with it. |
| 14.12.2026 | 6.6.0 | Tested up to WordPress 7.2; update note for 6.6.0; MHM Rentiva Pro 6.8.0 needs MHM Rentiva 6.6.0 or newer. |
| 03.12.2026 | 6.5.2 | Update note for 6.5.2; Pro 6.7.2 needs MHM Rentiva 6.5.2 or newer. |
| 02.12.2026 | 6.5.1 | Update note for 6.5.1; Pro 6.7.1 needs MHM Rentiva 6.5.1 or newer. |
| 18.11.2026 | 6.4.0 | Minimum WordPress raised to 7.0; Pro requirement and update notes (page cache) added; wizard description updated. |
| 01.12.2026 | 6.5.0 | Updating notes for 6.5.0 and the Pro 6.7.0 requirement; bundled languages. |
| 23.08.2026 | 6.0.7 | Installation now starts at the WordPress.org directory; post-activation identifiers updated for the 6.0.0 renames. |
| 23.04.2026 | 4.27.2 | Documentation synchronized with the current plugin release. |
| 18.03.2026 | 4.21.2 | Design revision and expanded content. |
| 26.02.2026 | 4.21.0 | Initial version created. |
