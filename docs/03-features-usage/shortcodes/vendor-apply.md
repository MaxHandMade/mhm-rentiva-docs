---
title: Vendor application form
description: Usage guide and technical reference for the Vendor Application Form module.
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the Vendor Application Form module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Vendor Application Form

## Contents
- Usage
- Features
- Developer Notes

The Vendor Application Form module is designed to manage and present **vendor** onboarding processes to visitors on the MHM Rentiva platform.

## Usage

:::tip IMAGE COMING SOON
A screenshot showing the frontend (visitor-facing) appearance of this module will be added here.
:::

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_vendor_apply]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Vendor Application Form"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| - | - | This shortcode accepts no parameters. |


## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

### 📜 Vendor agreement

When **Require vendor agreement** is on (**Settings → Vendor Marketplace → Vendor Agreement**), the form shows the agreement text and a required consent checkbox; the application cannot be submitted without it. If the text is empty, a built-in template is shown instead. It is a starting point, not legal advice: review it and adapt it to your business and local law. The text accepts `# Heading`, `**bold**`, `- list item` and `---`. See [Vendor onboarding](/docs/vendor/onboarding).

### 📝 Form sections and states

The form has the sections **Personal Information** (the name and e-mail come from the account; phone and city are asked), **Financial Information** (**Account Holder Name**, **IBAN**, optional **Tax Office** and **Tax Number**), **About You** (**Short Bio**), **Required Documents** and, when the agreement is on, **Vendor Agreement**. The IBAN is checked when the form is sent. The same form opens in the **Become a Vendor** tab of My Account.

What a visitor sees instead of the form: a login prompt (not logged in); *Your application is under review.* after sending; *You are already a vendor on this site.* with **Go to the vendor panel**; *Your vendor account is suspended.*; a notice that new applications are closed; and, for an account you cancelled and barred, *This account cannot apply to become a vendor.* with **Browse vehicles** and **Write to the site management**. See [Vendor onboarding](/docs/vendor/onboarding).

## Developer Notes

- **HTML Structure:** All containers start with the `.mhm-rentiva-vendor-apply-wrapper` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The Vendor Application Form page has been aligned to the standard documentation structure with consistent reference headings.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Form sections and the states a visitor sees documented. |
| 18.11.2026 | Pro 6.5.0 | Vendor agreement shown on the form, with the built-in template for an empty text, documented. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
