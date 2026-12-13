---
title: Account messages
description: Usage guide and technical reference for the Account Messages module.
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the Account Messages module: the screen where a signed-in customer reads and writes conversations. It is the **Messages** tab of My Account and can also be placed on any page.
:::

# 🚗 Account Messages

## Contents
- Usage
- What the customer sees
- Features
- Developer Notes

The Account Messages module shows a customer their conversations with the vendors they asked and with the site management. Administrators read the same conversations under **MHM Rentiva > Messages**; see [Messaging System](../messages.md).

## Usage

:::tip IMAGE COMING SOON
A screenshot showing the frontend (customer-facing) appearance of this module will be added here.
:::

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_messages]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Account Messages"**, or with the **My Messages** Elementor widget. A visitor who is not signed in is asked to sign in first.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` hides the My Account navigation above the messages. |
| `show_thread_preview` | `0` | `1` shows the first words of the last message under each subject. |
| `class` | `(empty)` | Adds your own CSS class to the module. |

The **Hide navigation** option is no longer offered in the editors. With WooCommerce active (MHM Rentiva requires it) it never had an effect, so pages that still carry it render the same.

## What the customer sees

- **The list and the conversation** sit side by side; on a phone the customer sees one at a time. Each row shows who the conversation is with, the subject, how long ago it moved and a tag (for example **New reply**, **Waiting for a reply**, **Answered** or **Closed**). The filters **All**, **Vendors** and **Site management** narrow the list.
- **New message:** the customer chooses **To** from their bookings (a booking of a vendor's vehicle goes to the vendor, one of the site's own vehicles to the site management) or a general topic. A **Category** is asked only for a general topic. A question from a vendor's profile or from a vehicle page opens a shorter form, **Question to** the vendor or the site management, with an optional **Which vehicle?** list.
- **Inside a conversation** the customer can reply, **Report to the site management** (a short note that only the site management reads) and close the conversation. A closed conversation cannot be written in any more.
- **Phone numbers, e-mail addresses and links** the other side writes are hidden until the customer has a confirmed booking with that vendor; a small tag such as "phone hidden" shows where something was taken out.
- **Limits:** a message is at most 2,000 characters, and a customer can open 5 new conversations and send 30 messages an hour. A second question about the same vehicle or booking joins the open conversation. Each text box shows its limit ("Up to 2,000 characters.").

## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** List and conversation side by side.

### 🚀 Performance-Focused
- **Not cached:** the screen shows one person's conversations, so it is rendered on the server for every visit and never kept as cached HTML.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Developer Notes

- **HTML Structure:** The module's root element has the `.rvs-msgs` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.
- **REST:** the customer screen no longer uses REST routes; the old `/customer/messages*` routes were removed. See [Messaging REST](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` fires when a customer or a vendor reports a conversation. Its arguments are the conversation ID and the party that reported.

## Section Summary
- Account Messages is the customer's own message screen: list, conversation, new message and report.
- Contact details stay hidden until a booking is confirmed, and limits protect vendors from floods.

## Changelog
| Date | Version | Note |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Hide navigation removed from the editors (no effect). |
| 01.12.2026 | Pro 6.7.0 | Screen rebuilt: list and conversation side by side, new message and vendor question forms, report, limits. Parameters `hide_nav` and `show_thread_preview` documented. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
