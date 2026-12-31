---
id: transfer-module-architecture
title: "Transferarchitectuur van MHM Rentiva"
sidebar_label: "Transferarchitectuur"
sidebar_position: 5
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina legt de kernklassen van de transfermodule, de routegebaseerde prijsengine en de gegevensstroom uit.
:::

# 🚕 Transferarchitectuur van MHM Rentiva

De transfermodule is een subsysteem dat is gebouwd op een zoek- en prijsengine op basis van "tijd + locatie", los van de module voor voertuigverhuur.

## 🛠️ Kerncomponenten (klassenoverzicht)

Transferprocessen worden beheerd door de volgende kernklassen:

| Klasse | Rol |
| :--- | :--- |
| `TransferSearchEngine` | De hoofdengine die routegebaseerde voertuigfiltering, aanbiederprijzen en bagagescorefilters toepast. |
| `LocationProvider` | Service voor locatiequery's; ondersteunt filtering op stad via de methode `get_by_city()`. |
| `TransferShortcodes` | Beheert zoekformulieren en resultaatlijsten aan de frontend (`[rentiva_transfer_search]`). |
| `TransferCartIntegration` | Voegt de geselecteerde transferservice toe aan de WooCommerce-winkelwagen. |
| `TransferBookingHandler` | Slaat transfergegevens (route-ID, km, duur) na het afrekenen op bij de boeking. |

---

## 🔄 Gegevensstroom en zoekproces

Wanneer er naar een transfer wordt gezocht, doorloopt het systeem de volgende stappen:

```mermaid
sequenceDiagram
    participant U as User
    participant S as TransferSearchEngine
    participant R as DB: Transfer Routes
    participant V as DB: Vehicle Meta
    
    U->>S: Search (Origin, Dest, Pax, Luggage)
    S->>R: Fetch Route Info (KM, Duration, Price type)
    R-->>S: Route Data
    S->>V: Filter Eligible Vehicles (Pax >= N, Luggage Score)
    V-->>S: Vehicle List
    S->>S: Conflict Check (Overlap Check)
    S-->>U: Priced Results
```

---

## 🔍 Prijs- en capaciteitslogica

### 1. Routegebaseerde prijzen
Transferprijzen worden berekend op basis van de regels in de tabel `wp_rentiva_transfer_routes`:
- **Vast:** de ingestelde `base_price` wordt direct toegepast.
- **Afstand:** de formule `base_price * distance_km` wordt gebruikt. Optioneel kan een ondergrens `min_price` worden toegevoegd.
- **Vermenigvuldiger:** een vermenigvuldiger per voertuig (`_mhmrentiva_transfer_price_multiplier`) maakt automatische prijsverhogingen voor VIP-voertuigen mogelijk.

### 1a. Aanbiederprijzen (v4.23.0)
In de integratie met de aanbiedersmarktplaats werken de prijzen als volgt:
- De beheerder stelt voor elke route een bereik in met `min_price` en `max_price`.
- De aanbieder kent een routegebaseerde prijs toe aan het eigen voertuig (`_mhmrentiva_transfer_route_prices` JSON-meta).
- `TransferSearchEngine` controleert eerst de aanbiederprijs; als die ontbreekt, wordt teruggevallen op de route-`base_price`.
- Als de aanbiederprijs buiten het bereik van de beheerder valt, wordt deze als ongeldig beschouwd.

### 2. Berekening van de bagagescore
Het systeem berekent de bagagecapaciteit van een voertuig met het volgende wiskundige model:
`Luggage Score = (Small Bags * 1) + (Large Bags * 2.5)`
Als tijdens het zoeken de gevraagde hoeveelheid bagage de waarde `_mhmrentiva_transfer_max_luggage_score` van het voertuig overschrijdt, wordt het voertuig uitgesloten.

---

## 🛡️ Belangrijke hooks en acties

- **AJAX-zoekopdracht:** `mhmrentiva_transfer_search_results` — Geeft zoekresultaten terug.
- **Toevoegen aan winkelwagen:** `rentiva_transfer_add_to_cart` — Stuurt transfergegevens met metavelden naar de winkelwagen.
- **Bestelling aanmaken:** `woocommerce_checkout_create_order_line_item` — Zet routegegevens om in een permanent bestelrecord.

## Filtering op stad (v4.23.0)

De methode `LocationProvider::get_by_city()` vraagt locaties op in de stad waar de aanbieder is geregistreerd. Deze structuur wordt als volgt gebruikt:

1. In het formulier waarmee aanbieders voertuigen indienen (`VehicleSubmit.php`) worden alleen locaties en routes in de eigen stad van de aanbieder getoond.
2. In het beheerpaneel toont `VehicleTransferMetaBox` de stadsgegevens van de aanbieder.

---

## Metastructuur van voertuigen

De transfermodule gebruikt de volgende metasleutels:

| Metasleutel | Type | Beschrijving |
|---|---|---|
| `_mhmrentiva_transfer_locations` | array | Locatie-ID's die het voertuig bedient |
| `_mhmrentiva_transfer_routes` | array | Route-ID's die het voertuig bedient |
| `_mhmrentiva_transfer_route_prices` | JSON | Routegebaseerde aanbiederprijzen (`{route_id: price}`) |

---

## Samenvatting van deze sectie
- De transfermodule is een onafhankelijke, routegebaseerde prijsengine.
- **Aanbiederprijzen:** de beheerder stelt het bereik `min_price`/`max_price` in; aanbieders stellen hun eigen prijs in.
- **Filtering op stad:** met `LocationProvider::get_by_city()` zien aanbieders alleen routes in hun eigen stad.
- **Bagagescore** en **passagierscapaciteit** zijn de belangrijkste gegevensfilters.
- Boekingsconflicten worden gecontroleerd via `Util::has_overlap()`, dat wordt gedeeld met het kernsysteem.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Aanbiederprijzen, `LocationProvider::get_by_city()`, filtering op stad en metasleutels voor voertuigen toegevoegd. |
| 19.03.2026 | 4.21.2 | Transferarchitectuur bijgewerkt met details over routegebaseerde prijzen en bagagebeheer. |
