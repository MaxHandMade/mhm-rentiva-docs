---
title: Transfer search form
description: Usage guide and technical reference for the Transfer Search Form module.
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the Transfer Search Form module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Transfer Search Form

## Contents
- Usage
- Features
- Developer Notes

The Transfer Search Form is the search bar visitors use to look for a **transfer**. They pick where the transfer starts and ends, when, and how many people and bags, and the [results](./transfer-results.md) page shows the vehicles that can do it.

## Usage

:::tip IMAGE COMING SOON
A screenshot showing the frontend (visitor-facing) appearance of this module will be added here.
:::

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_transfer_search]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Transfer Search Form"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `button_text` | empty | Text of the search button. Empty shows "Search Transfer". |
| `show_pickup` | `1` | `0` hides the **From** field. |
| `show_dropoff` | `1` | `0` hides the **Drop-off point** field. |

## What the bar contains

- **From** and **Drop-off point:** Lists of the locations open for transfers. A button between them swaps the two. Choosing the same place for both is refused, and so is a pair with no route between them.
- **Date** and **Time.**
- **Passengers and luggage:** One button that shows a short summary, for example "2 passengers · 1 bag". It opens counters for **Adults** (12 years and over, at least 1), **Children** (up to 11 years), **Big Bags** and **Small Bags**, with **Done** to close it.
- **Search Transfer:** Opens the results page.

A link from the [popular routes](./popular-routes.md) section opens the bar with **From** and **Drop-off point** already chosen (the `origin_id` and `destination_id` query parameters).

## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Developer Notes

- **HTML Structure:** The bar is wrapped in an element with the `.rvs-transfer-search` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The search bar takes a route, a date, a time and one combined passengers and luggage control.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Search bar redrawn: swap button and one passengers and luggage control; parameters listed. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
