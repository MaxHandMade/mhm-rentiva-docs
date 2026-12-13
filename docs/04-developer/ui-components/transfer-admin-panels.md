---
id: transfer-admin-panels
title: Transfer Admin Panels (UI & Dashboards)
sidebar_label: Transfer Admin Panels
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro feature
This page documents a capability of the **MHM Rentiva Pro** add-on. It is not part of the free
Lite edition on WordPress.org and requires Pro installed alongside Lite plus a valid licence.
See [Editions — Lite vs Pro](/docs/) for the full split, or get Pro at [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Purpose
This page describes the technical architecture and data entry rules of the admin interfaces that manage MHM Rentiva's vehicle transfer operations (Airport VIP, Intercity, etc.).
:::

# 🛣️ Transfer Admin Panels

The Transfer module operates on a location-based network structure, distinct from standard vehicle rental. The `TransferAdmin` class controls the one screen where this network is managed: **MHM Rentiva > Locations**, with a **Locations** tab and a **Routes** tab. For the site owner's view see [Location Management](../../03-features-usage/locations.md) and [Transfer Routes](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Architecture Components

- **Page:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). The PHP page prints only the title, the notices marker and a React root. The screen is the React entry `transfer-places` (`src-react/admin/transfer-places`).
- **Tabs:** The tab (`tab=routes`) and the routes' location filter (`location=<id>`) live in the URL, so a reload, a bookmark and Back/Forward land where they were. `TransferAdmin::screen_url( $tab )` builds the address.
- **Data:** The screen reads and writes through the REST controller `Places\PlacesRestController`, see [Locations REST](../../08-api/v1/locations-rest.md). The same rules and storage back the REST routes and the old form handlers: `Places\PlaceRules` (input rules), `Places\PlaceStore` (save and delete), `Places\PlaceUsage` (what uses a record), `Places\PlaceView` (what the screen reads).
- **Old address:** The page `mhm-rentiva-transfer-routes` is no longer in the menu. It stays registered, and `TransferAdmin::redirect_old_routes_page()` sends it to the Routes tab. Only the tab is carried over; an old `action=edit&id=` link opens the plain tab.

---

## 📊 Cards

Each tab shows three cards above its list.

- **Locations tab:** the number of locations (with the count open for rental and for transfers), the number of routes, and the latest transfer booking.
- **Routes tab:** the number of routes (with the count in the showcase), the routes that have vehicles (with the vehicle count), and the routes priced per kilometre (with the fixed-price count).

---

## Location Types

`TransferAdmin::get_location_types()` returns the built-in types plus the custom ones from **Transfer Settings**, and passes them through the `mhmrentiva_location_types` filter:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Location Form Fields

| Field | Type | Description |
|---|---|---|
| `name` | VARCHAR(255) | Location name |
| `city` | VARCHAR(100) | City, picked from the city list; vendors see only locations of their city |
| `type` | VARCHAR(50) | One of the type keys above |
| `priority` | INT | Order in lists, lower first |
| `allow_rental` | TINYINT | Open for car rental searches |
| `allow_transfer` | TINYINT | Open for transfer searches |

---

## Route Form and Pricing Fields

| Field | Type | Description |
|---|---|---|
| `origin_id` | BIGINT | Departure location (must allow transfers) |
| `destination_id` | BIGINT | Arrival location (must allow transfers) |
| `distance_km` | FLOAT | Distance (km), greater than zero |
| `duration_min` | INT | Estimated duration (min), greater than zero |
| `pricing_method` | ENUM | `fixed` or `calculated` (per kilometre) |
| `base_price` | DECIMAL(10,2) | The price, or the price per km. Required: an empty value is refused |
| `min_price` | DECIMAL(10,2) | Lowest vendor price (the lowest price overall on a per-km route) |
| `max_price` | DECIMAL(10,2) | Highest vendor price, 0 for none |
| `is_featured` | TINYINT | Shown first in the popular routes section |

In the vendor marketplace, vendors set their own prices within the `min_price`/`max_price` range.

### Rules in `PlaceRules`

- Departure and arrival must differ; a second route for the same departure and arrival is refused (the way back is a separate route).
- `max_price` cannot be lower than `min_price`, nor, on a fixed route, lower than `base_price`.
- A new route can carry `with_reverse`: the opposite direction is created with the same distance, duration and prices. Both are validated first; if either would be refused, neither is written.

### Delete protection

`PlaceStore::delete_location()` and `delete_route()` refuse with a 409 `in_use` error while something uses the record. A location is used by a route end, a vehicle's rental location (`_mhmrentiva_location_id`), a vehicle's transfer locations (`_mhmrentiva_transfer_locations`), a vendor location (`_mhmrentiva_vendor_location_id`), a transfer booking of any age (`_mhmrentiva_transfer_origin_id` / `_destination_id`), or the `mhmrentiva_default_rental_location` setting. A route is used by every vehicle that lists it (`_mhmrentiva_transfer_routes`) or prices it (`_mhmrentiva_transfer_route_prices`). The screen disables **Delete** from the same counts.

---

## Vendor Vehicle Meta Box (`VehicleTransferMetaBox.php`)

When editing a vendor's vehicle in the admin panel, `VehicleTransferMetaBox` displays the vendor's city information. This allows the admin to see which city's routes the vendor can access.

---

## Data Saving and Security

The screen's REST routes need `manage_options` and a REST nonce. The old `admin_post` handlers stay registered for one more release, for bookmarked and external forms; they keep their capability and nonce checks and call the same `PlaceStore`:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Saving or deleting a location clears the `LocationProvider` cache, and a route change clears the `TransferRouteProvider` cache.

---

## 📦 Database Backward Compatibility (DB Fallback)

Transfer tables operate with the modern `rentiva_` prefix. `PlaceTables` also detects legacy `mhm_rentiva_transfer_*` tables from older sites and uses the current name when both exist.

## Section Summary
- The transfer admin is one React screen with a **Locations** and a **Routes** tab.
- The screen talks to `Places\PlacesRestController`; the rules live in `PlaceRules` and `PlaceStore`.
- A record that is in use cannot be deleted, on the screen or on the server.
- The **min_price/max_price** fields define the vendor price range.
- `VehicleTransferMetaBox` shows city information when editing a vendor vehicle.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Locations and Transfer Routes became one React screen with two tabs on REST routes; delete protection and route rules added; the old Transfer Routes page redirects to the Routes tab. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 27.03.2026 | 4.23.0 | City field added to location form, max_price field added to route form, VehicleTransferMetaBox vendor city info added. |
| 19.03.2026 | 4.21.2 | Page updated to reflect TransferAdmin stats cards and modern location structure. |
