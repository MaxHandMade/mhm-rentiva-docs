---
id: transfer-admin-panels
title: "Beheerpanelen voor transfers (UI & dashboards)"
sidebar_label: "Transferbeheerpanelen"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de technische architectuur en de regels voor gegevensinvoer van de beheerinterfaces die de voertuigtransfers van MHM Rentiva beheren (Airport VIP, Intercity, enz.).
:::

# 🛣️ Beheerpanelen voor transfers

De transfermodule werkt met een netwerkstructuur op basis van locaties, los van de standaard voertuigverhuur. De klasse `TransferAdmin` beheert het enige scherm waarop dit netwerk wordt beheerd: **MHM Rentiva > Locaties**, met een tab **Locaties** en een tab **Routes**. Voor de weergave van de site-eigenaar, zie [Locatiebeheer](../../03-features-usage/locations.md) en [Transferroutes](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Architectuuronderdelen

- **Pagina:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). De PHP-pagina toont alleen de titel, de markering voor meldingen en een React-root. Het scherm is het React-entrypoint `transfer-places` (`src-react/admin/transfer-places`).
- **Tabs:** De tab (`tab=routes`) en het locatiefilter van de routes (`location=<id>`) staan in de URL, zodat herladen, een bladwijzer en Terug/Vooruit uitkomen waar je was. `TransferAdmin::screen_url( $tab )` bouwt het adres op.
- **Gegevens:** Het scherm leest en schrijft via de REST-controller `Places\PlacesRestController`, zie [Locaties REST](../../08-api/v1/locations-rest.md). Dezelfde regels en opslag liggen ten grondslag aan de REST-routes en de oude formulierhandlers: `Places\PlaceRules` (invoerregels), `Places\PlaceStore` (opslaan en verwijderen), `Places\PlaceUsage` (wat een record gebruikt), `Places\PlaceView` (wat het scherm leest).
- **Oud adres:** De pagina `mhm-rentiva-transfer-routes` staat niet meer in het menu. Ze blijft geregistreerd, en `TransferAdmin::redirect_old_routes_page()` stuurt haar door naar de tab Routes. Alleen de tab wordt meegenomen; een oude `action=edit&id=`-link opent de gewone tab.

---

## 📊 Kaarten

Elke tab toont drie kaarten boven de lijst.

- **Tab Locaties:** het aantal locaties (met het aantal dat openstaat voor verhuur en voor transfers), het aantal routes en de laatste transferboeking.
- **Tab Routes:** het aantal routes (met het aantal in de etalage), de routes met voertuigen (met het aantal voertuigen) en de routes met een prijs per kilometer (met het aantal met een vaste prijs).

---

## Locatietypen

`TransferAdmin::get_location_types()` geeft de ingebouwde typen plus de aangepaste typen uit **Transferinstellingen** terug en stuurt ze door het filter `mhmrentiva_location_types`:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Velden van het locatieformulier

| Veld | Type | Beschrijving |
|---|---|---|
| `name` | VARCHAR(255) | Naam van de locatie |
| `city` | VARCHAR(100) | Stad, gekozen uit de lijst met steden; aanbieders zien alleen locaties in hun stad |
| `type` | VARCHAR(50) | Een van de bovenstaande typesleutels |
| `priority` | INT | Volgorde in lijsten, laagste eerst |
| `allow_rental` | TINYINT | Open voor zoekopdrachten naar autohuur |
| `allow_transfer` | TINYINT | Open voor zoekopdrachten naar transfers |

---

## Routeformulier en prijsvelden

| Veld | Type | Beschrijving |
|---|---|---|
| `origin_id` | BIGINT | Vertreklocatie (moet transfers toestaan) |
| `destination_id` | BIGINT | Aankomstlocatie (moet transfers toestaan) |
| `distance_km` | FLOAT | Afstand (km), groter dan nul |
| `duration_min` | INT | Geschatte duur (min), groter dan nul |
| `pricing_method` | ENUM | `fixed` of `calculated` (per kilometer) |
| `base_price` | DECIMAL(10,2) | De prijs, of de prijs per km. Verplicht: een lege waarde wordt geweigerd |
| `min_price` | DECIMAL(10,2) | Laagste prijs voor aanbieders (de laagste totaalprijs bij een route per km) |
| `max_price` | DECIMAL(10,2) | Hoogste prijs voor aanbieders, 0 voor geen |
| `is_featured` | TINYINT | Wordt als eerste getoond in de sectie populaire routes |

In de marktplaats voor aanbieders stellen aanbieders hun eigen prijzen in binnen het bereik `min_price`/`max_price`.

### Regels in `PlaceRules`

- Vertrek en aankomst moeten verschillen; een tweede route met hetzelfde vertrek en dezelfde aankomst wordt geweigerd (de terugweg is een aparte route).
- `max_price` mag niet lager zijn dan `min_price`, en bij een vaste route ook niet lager dan `base_price`.
- Een nieuwe route kan `with_reverse` meekrijgen: de tegenovergestelde richting wordt aangemaakt met dezelfde afstand, duur en prijzen. Beide worden eerst gevalideerd; als een van beide zou worden geweigerd, wordt geen van beide opgeslagen.

### Bescherming tegen verwijderen

`PlaceStore::delete_location()` en `delete_route()` weigeren met een 409-fout `in_use` zolang iets het record gebruikt. Een locatie wordt gebruikt door een eindpunt van een route, de huurlocatie van een voertuig (`_mhmrentiva_location_id`), de transferlocaties van een voertuig (`_mhmrentiva_transfer_locations`), een locatie van een aanbieder (`_mhmrentiva_vendor_location_id`), een transferboeking van welke leeftijd ook (`_mhmrentiva_transfer_origin_id` / `_destination_id`), of de instelling `mhmrentiva_default_rental_location`. Een route wordt gebruikt door elk voertuig dat haar vermeldt (`_mhmrentiva_transfer_routes`) of er een prijs voor heeft (`_mhmrentiva_transfer_route_prices`). Het scherm schakelt **Verwijderen** uit op basis van dezelfde tellingen.

---

## Metabox voor voertuigen van aanbieders (`VehicleTransferMetaBox.php`)

Wanneer je in het beheerpaneel een voertuig van een aanbieder bewerkt, toont `VehicleTransferMetaBox` de stadsgegevens van de aanbieder. Zo kan de beheerder zien tot de routes van welke stad de aanbieder toegang heeft.

---

## Gegevens opslaan en beveiliging

De REST-routes van het scherm vereisen `manage_options` en een REST-nonce. De oude `admin_post`-handlers blijven nog één release geregistreerd, voor formulieren in bladwijzers en externe formulieren; ze behouden hun controles op capability en nonce en roepen dezelfde `PlaceStore` aan:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Bij het opslaan of verwijderen van een locatie wordt de cache `LocationProvider` geleegd, en een wijziging van een route leegt de cache `TransferRouteProvider`.

---

## 📦 Achterwaartse compatibiliteit van de database (DB-fallback)

Transfertabellen werken met het moderne voorvoegsel `rentiva_`. `PlaceTables` detecteert ook verouderde `mhm_rentiva_transfer_*`-tabellen van oudere sites en gebruikt de huidige naam wanneer beide bestaan.

## Samenvatting van de sectie
- Het transferbeheer is één React-scherm met een tab **Locaties** en een tab **Routes**.
- Het scherm communiceert met `Places\PlacesRestController`; de regels staan in `PlaceRules` en `PlaceStore`.
- Een record dat in gebruik is, kan niet worden verwijderd, niet op het scherm en niet op de server.
- De velden **min_price/max_price** bepalen het prijsbereik voor aanbieders.
- `VehicleTransferMetaBox` toont stadsgegevens bij het bewerken van een voertuig van een aanbieder.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Locaties en Transferroutes zijn één React-scherm geworden met twee tabs op REST-routes; bescherming tegen verwijderen en routeregels toegevoegd; de oude pagina Transferroutes verwijst door naar de tab Routes. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Stadsveld toegevoegd aan het locatieformulier, veld max_price toegevoegd aan het routeformulier, stadsgegevens van de aanbieder toegevoegd aan VehicleTransferMetaBox. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt voor de statistiekkaarten van TransferAdmin en de moderne locatiestructuur. |
