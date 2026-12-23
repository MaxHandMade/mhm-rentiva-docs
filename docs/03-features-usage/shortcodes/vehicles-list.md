---
title: Vehicles list
description: Usage guide and technical reference for the Vehicles List module.
sidebar_position: 23
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page describes the Vehicles List module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Vehicles List

## Contents
- Usage
- Features
- Developer Notes

The Vehicles List module is designed to manage and present **vehicle** listings to visitors on the MHM Rentiva platform.

## Usage

![Frontend view of this shortcode](/img/docs/screens/sc-vehicles-list.webp)

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_vehicles_list limit="12"]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Vehicles List"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `limit` | `12` | Maximum number of items to display. |
| `columns` | `1` | Controls the module's **general** layout behavior. |
| `orderby` | `title` | Sort order: `title`, `date`, `price`, `featured`, or a rating order. `price` leaves out vehicles without a price; `featured` hides none (use `order="DESC"` to put featured vehicles first). Vehicles that are equal are listed newest first. |
| `order` | `ASC` | Controls the module's **general** sorting direction. |
| `category` | `(empty)` | Controls the module's **feature** filter behavior. |
| `featured` | `0` | Visibility toggle. `1` (on) or `0` (off). |
| `show_image` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `show_title` | `1` | Controls the module's **general** display behavior. |
| `show_price` | `1` | Controls the module's **general** display behavior. |
| `show_features` | `1` | Controls the module's **general** display behavior. |
| `show_rating` | `1` | Controls the module's **general** display behavior. |
| `show_booking_button` | `1` | Controls the module's **general** display behavior. |
| `show_favorite_button` | `1` | Controls the module's **general** display behavior. |
| `show_category` | `1` | Controls the module's **general** display behavior. |
| `show_brand` | `0` | Visibility toggle. `1` (on) or `0` (off). |
| `show_description` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `show_compare_button` | `1` | Controls the module's **general** display behavior. |
| `enable_lazy_load` | `1` | Visibility toggle. `1` (on) or `0` (off). |
| `enable_ajax_filtering` | `0` | Visibility toggle. `1` (on) or `0` (off). |
| `enable_infinite_scroll` | `0` | Visibility toggle. `1` (on) or `0` (off). |
| `image_size` | `medium` | Controls the module's **layout** behavior. |
| `ids` | `(empty)` | Comma-separated ID list (e.g. `12,15,44`). |
| `max_features` | `5` | Controls the module's **feature** filter behavior. |
| `class` | `(empty)` | Controls the module's **general** layout behavior. |
| `custom_css_class` | `(empty)` | Controls the module's **layout** behavior. |
| `min_rating` | `(empty)` | Controls the module's **query** behavior. |
| `min_reviews` | `(empty)` | Controls the module's **query** behavior. |


## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Vehicle card details

- **Required services in the total:** when the page is opened with dates (for example from a search), each card shows the total for the period. If you marked some additional services as required, a line under the total names them, for example "Required service included: Full insurance 25" (several services are listed with commas and one combined amount; a per-day service is multiplied by the number of days). A card without dates shows the daily price and no such line.
- **Daily price with dates:** when dates are chosen, the daily price on a card comes from the same calculation as the total, so season and weekend rates show in both.
- **Dealer line (Pro):** under the title of a rental vehicle that belongs to a vendor, the card shows a **Dealer** tag, the vendor's name (a link to the vendor's profile) and the rating when there is one. Developers can print their own line there with the `mhmrentiva_vehicle_card_dealer_line` filter (see [Hooks and Filters](../../04-developer/core/hooks-and-filters.md)).
- **Price and button layout:** the card's own width decides the layout. In a narrow card (for example featured vehicles on the home page, or a three-column vehicles page) the price sits above the **Make Booking** button; in a wide card (for example dated search results) they sit side by side. Cards in the same row always look the same.
- **Number format:** mileage and engine size follow the page language: English "18,500 km" and "1.6 L", Turkish "18.500 km" and "1,6 L".

## Developer Notes

- **HTML Structure:** All containers start with the `.mhm-rentiva-vehicles-list-wrapper` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.

## Section Summary
- The Vehicles List page has been aligned to the standard documentation structure with consistent reference headings.

## Changelog
| Date | Version | Note |
|---|---|---|
| 24.12.2026 | 6.7.0 | `orderby="price"` and `"featured"` sort as documented; equal vehicles keep one order. |
| 02.12.2026 | 6.5.1 | Daily price with dates uses the same calculation as the total; Dealer line (Pro). |
| 18.11.2026 | 6.4.0 | Vehicle card details: required service line, price/button layout, number format. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_availability` and `price_format` removed: 6.2.0 no longer reads them. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
