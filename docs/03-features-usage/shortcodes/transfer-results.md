---
title: Transfer results
description: Usage guide and technical reference for the Transfer Results module.
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the Transfer Results module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Transfer Results

## Contents
- Usage
- Features
- Developer Notes

The Transfer Results module lists the vehicles that can do the transfer a visitor searched for with the [search form](./transfer-search.md).

## Usage

:::tip IMAGE COMING SOON
A screenshot showing the frontend (visitor-facing) appearance of this module will be added here.
:::

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_transfer_results]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Transfer Results"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `layout` | `list` | `list` shows one wide card per row, `grid` shows several. Visitors can switch with the **List** and **Grid** buttons. |
| `columns` | `2` | Cards per row in the grid view (1 to 4). |
| `order` | `asc` | `asc` lists the cheapest first, `desc` the dearest first. The page opens in this order and is not sorted again on load. |
| `show_price` | `1` | Price on each card. |
| `show_booking_button` | `1` | The **Select** button. |
| `show_passenger_count` | `1` | "Up to N passengers" on each card. |
| `show_luggage_info` | `1` | The bag capacity on each card. |
| `show_route_info` | `1` | The distance on each card. |
| `show_vehicle_details` | `1` | The duration on each card. |
| `show_favorite_button`, `show_compare_button` | `1` | The favourites and compare buttons. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | The route, the date and time, and the people and bags in the search summary. |

## What the page shows

- **Your search:** The route, the date and time, and the number of people and bags, with a **Change search** link back to the search form.
- **Vehicle type:** A row of filters (**All** and each vehicle type), with the number of vehicles on the route.
- **Sort:** **Price: low to high**, **Price: high to low** or **Capacity: largest first**.
- **List or grid:** Each vehicle is its own card with its photo, type, capacity, bags and duration, and the **Total** price. When several people travel, the price per person is shown too. On a phone the card shows the price, the favourite button and **Select** in one row.
- **Vendor line:** A vehicle that belongs to a vendor carries a **Dealer** tag, the vendor's name (a link to the vendor's profile) and the vendor's rating when it has one.
- **Select:** Opens the **Complete your journey** dialog (flight number for an airport pick-up, add-ons and the total), then adds the transfer to the cart. See [VIP Transfer](../vip-transfer.md).
- **No results:** "No transfers found" with a **Change search** button.

## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Developer Notes

- **HTML Structure:** The page is wrapped in an element with the `.rvs-transfer-results` class; each vehicle card uses `.rvs-transfer-card`.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The results page shows one card per vehicle, with a type filter, sorting, a list or grid view and the vendor line.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Results page redrawn: route summary, type filter, sorting, list and grid, vendor line; parameters listed. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
