---
title: Search results
description: Usage guide and technical reference for the Search Results module.
sidebar_position: 14
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page describes the Search Results module as a standard reference, covering both technical and operational aspects.
:::

# 🚗 Search Results

## Contents
- Usage
- Features
- Developer Notes

The Search Results module is designed to manage and present **vehicle** search results to visitors on the MHM Rentiva platform.

## Usage

![Frontend view of this shortcode](/img/docs/screens/sc-search-results.webp)

To add this module to any page or post, use the shortcode below:

```shortcode
[rentiva_search_results layout="grid"]
```

You can also insert it visually from the Gutenberg block editor by selecting **"MHM Rentiva → Search Results"**.

### Parameters

The following parameters are available inside the shortcode:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `layout` | `grid` | Controls the module's **general** layout behavior. |
| `show_filters` | `1` | Controls the module's **general** display behavior. |
| `results_per_page` | `12` | Controls the module's **general** display behavior. |
| `show_pagination` | `1` | Controls the module's **general** display behavior. |
| `show_sorting` | `1` | Controls the module's **general** display behavior. |
| `show_view_toggle` | `1` | Controls the module's **general** display behavior. |
| `show_favorite_button` | `1` | Controls the module's **general** display behavior. |
| `show_compare_button` | `1` | Controls the module's **general** display behavior. |
| `show_booking_button` | `1` | Controls the module's **general** display behavior. |
| `show_price` | `1` | Controls the module's **general** display behavior. |
| `show_title` | `1` | Controls the module's **general** display behavior. |
| `show_features` | `1` | Controls the module's **general** display behavior. |
| `show_rating` | `1` | Controls the module's **general** display behavior. |
| `show_badges` | `1` | Controls the module's **general** display behavior. |
| `default_sort` | `price_asc` | The first sort order: `relevance`, `price_asc`, `price_desc`, `name_asc`, `name_desc` or `year_desc`. Replaces `order` and `orderby`, which 6.2.0 no longer reads. |
| `class` | `(empty)` | Controls the module's **general** layout behavior. |


## Features

### 📱 Responsive Design
- **Mobile:** Single-column layout.
- **Tablet (under 782px):** Optimized view.
- **Desktop:** Full view at the configured column count or width.

### 🚀 Performance-Focused
- **Smart Caching:** Database queries are optimized and cached by the system.
- **Conditional Loading:** Static assets are only enqueued on pages where the module is used.

## Sidebar Filters

### Location Filter (Multi-Select)

As of v4.22.1, the location filter uses **checkboxes** instead of radio buttons. This allows users to select multiple locations at once. Selected locations are queried with an `IN()` SQL clause.

- Single selection: selecting one location lists only vehicles at that location.
- Multi-selection: selecting multiple locations shows vehicles available at any of the selected locations.
- **Grouped by city:** when the locations are in more than one city, the filter lists only the city headings with a count, for example "Ankara (2)"; pressing a heading opens that city's locations. The city of a selected location is open when the page loads, and locations without a city come last under **Other**. On a site with one city the list stays flat.
- **Long names:** a long location name wraps without squeezing its checkbox, the numbered locations of a city read in natural order (Branch 2 before Branch 10), and a long city name wraps with its count and arrow still visible.

![Location filter grouped by city](/img/docs/screens/sc-search-results-city-filter.webp)

*Search results: the pickup location filter grouped by city, with one city open*

## Vehicle cards and date problems

- **Required services in the total:** when the page is opened with dates (for example from a search), each card shows the total for the period. If you marked some additional services as required, a line under the total names them, for example "Required service included: Full insurance 25" (several services are listed with commas and one combined amount; a per-day service is multiplied by the number of days). A card without dates shows the daily price and no such line.
- **Daily price with dates:** when dates are chosen, the daily price on a card comes from the same calculation as the total, so season and weekend rates show in both.
- **Dealer line (Pro):** under the title of a rental vehicle that belongs to a vendor, the card shows a **Dealer** tag, the vendor's name (a link to the vendor's profile) and the rating when there is one. Developers can print their own line there with the `mhmrentiva_vehicle_card_dealer_line` filter (see [Hooks and Filters](../../04-developer/core/hooks-and-filters.md)).
- **Block editor preview:** the preview of search results in the block editor no longer shows the comparison bar.
- **Price and button layout:** the card's own width decides the layout. In a narrow card (for example featured vehicles on the home page, or a three-column vehicles page) the price sits above the **Make Booking** button; in a wide card (for example dated search results) they sit side by side. Cards in the same row always look the same.
- **Number format:** mileage and engine size follow the page language: English "18,500 km" and "1.6 L", Turkish "18.500 km" and "1,6 L".

- **Date problems:** if the dates cannot be booked (return before pickup, or a pickup time that has passed), the page says so in a notice above the list ("Return date must be after pickup date." or "The pickup time has already passed. Please choose a later date or time.") with a **Change dates** link. It does not say "no vehicles available"; for a past date the vehicles are listed without dates instead.
- **Several languages:** on a Polylang or WPML site the filter sidebar shows fuel, transmission and category names in each visitor's own language. See [Common issues](../../06-faq/common-issues.md).
- **Dates your settings do not allow (since 6.8.0):** the same notice appears for a same-day search while same-day booking is off, and for a pickup beyond **Advance Booking Days**. Vehicles show their daily price, without a total, and their links carry no dates.

## Developer Notes

- **HTML Structure:** All containers start with the `.mhm-rentiva-search-results-wrapper` class.
- **Customization:** CSS variables (`--mhm-color-primary`, etc.) are inherited from the global `css-variables.css` file.
- **Availability Query:** `QueryHelper::get_availability_subquery()` is protected against empty date parameters. `strtotime('')` returns today's timestamp in PHP instead of `false`; this was fixed in v4.22.1. When an empty date is passed, the availability filter is disabled.
- **Location Query:** `QueryHelper::get_location_subquery()` accepts both single (`int`) and multiple (`array`) location IDs.

## Section Summary
- The Search Results page has been aligned to the standard documentation structure with consistent reference headings.

## Changelog
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Searches on dates that cannot be booked say why and show daily prices. |
| 23.12.2026 | 6.7.0 | Vehicles that are equal in the chosen sort keep one order (newest first) across result pages. |
| 03.12.2026 | 6.5.2 | Location filter grouped by city; long names wrap. |
| 02.12.2026 | 6.5.1 | Daily price with dates uses the same calculation as the total; Dealer line (Pro). |
| 18.11.2026 | 6.4.0 | Required service line, card layout, date problem notice and multilingual filter names. |
| 11.10.2026 | 6.2.0 | `default_sort` values documented; it replaces `order` / `orderby`, which 6.2.0 no longer reads. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 27.03.2026 | 4.22.1 | Location filter changed from radio to checkbox (multi-select). Availability query protected against empty dates. QueryHelper information added to Developer Notes. |
| 19.03.2026 | 4.21.0-docs | Page alphabetized and image placeholder added. |
