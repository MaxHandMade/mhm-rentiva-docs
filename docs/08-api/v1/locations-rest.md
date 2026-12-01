---
id: locations-rest
title: Location Services (Locations REST)
sidebar_label: Locations REST
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
This page describes the endpoints that list the rental and transfer locations defined in the system (airports, hotels, city centers, etc.), and the admin endpoints the Locations screen uses to manage locations and routes.
:::

:::note Pro
Both groups of endpoints belong to MHM Rentiva Pro. The list endpoint needs an active Pro licence.
:::

# 📍 Location Services Endpoint

Location data is fed from a central source for both the "Rent-a-Car" (Rental) and "Transfer" modules. The `LocationProvider` class processes the data returned by this endpoint to populate UI components.

---

## 📍 Endpoint Details
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Method:** `GET`
- **Permission:** A valid REST nonce (`X-WP-Nonce` header, as the plugin's own pages send it) or a signed-in administrator (`manage_options`). Requests are rate limited per IP address.

---

## 🔍 1. Query Parameters

| Parameter | Type | Values | Description |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Which locations to return: those open for rentals, those open for transfers, or all active ones (Default: `both`). |

Only active locations are returned, ordered by their order number and then by name.

---

## 📤 2. Response Structure Example

The response is a plain JSON array:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Values come straight from the database, so numbers arrive as strings. `type` is the type key (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital`, or a custom key).

---

## ⚡ 3. Performance and Caching

Because location list data changes infrequently, `LocationProvider` caches the list for one hour, per `service_type`. Saving or deleting a location on the Locations screen clears the cache.

---

## 🛠️ 4. Admin endpoints (Locations screen)

The Locations screen reads and writes through these routes. All of them need the `manage_options` capability and a REST nonce. They replace the old form handlers, which stay for one more release.

| Method and path | Purpose |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | All locations with what uses them, the card counts, the type list and the city list. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Add a location (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Update a location. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Delete a location (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | All routes with their vehicles and the card counts. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Add a route (201). With `with_reverse` set, the way back is added too and the response carries `item` and `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Update a route. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Delete a route (204). |

**Location body:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Route body:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` or `calculated`), `base_price`, `min_price`, `max_price`, `is_featured`, and `with_reverse` on a new route.

### Errors

- **422:** A rule was broken. The error data carries the `field` it belongs to, for example a route with the same departure and arrival, a second route for the same pair, an empty `base_price`, or a `max_price` below the price. If the way back of a new route would be refused, neither route is saved.
- **409 `in_use`:** The location or route is still used (routes, vehicles, vendors, transfer bookings or the default rental location setting for a location; vehicles for a route). The message names what uses it, and the error data carries the counts.
- **404:** The location or route does not exist.

---

## 🚀 5. Operational Notes
- **Transfer Integration:** Transfer distance and price calculations run on the IDs returned by this endpoint.
- **Search forms:** The `name` and `city` fields feed the location lists in the search forms.

## Section Summary
- The Locations endpoint is the foundation of all location-based modules.
- It filters by service type (`rental`, `transfer`, `both`) and is cached for an hour.
- The admin places routes let the Locations screen add, change and delete locations and routes, and refuse a delete while something still uses the record.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parameters, permission and response corrected to the code; admin places routes added. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Coordinate support, service type filters, and caching details added. |
