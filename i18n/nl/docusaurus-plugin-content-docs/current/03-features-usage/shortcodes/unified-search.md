---
title: "Geïntegreerd zoeken"
description: "Gebruikshandleiding en technische referentie voor de module Unified Search."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Unified Search als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Unified Search

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Unified Search is ontworpen om zoekprocessen voor **voertuigen** te beheren en aan bezoekers te presenteren op het MHM Rentiva-platform.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-unified-search.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_unified_search default_tab="default"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Unified Search"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `default_tab` | `default` | Bepaalt het **workflow**-gedrag van de module. |
| `default_tab_alias` | `defaultTab` | Bepaalt het **functie**-filtergedrag van de module. |
| `show_rental_tab` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_transfer_tab` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_location_select` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_time_select` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_date_picker` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_dropoff_location` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_pax` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_luggage` | `default` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `service_type` | `both` | Bepaalt het **functie**-filtergedrag van de module. |
| `redirect_page` | `default` | Bepaalt het **workflow**-gedrag van de module. |
| `search_layout` | `horizontal` | `horizontal` of `vertical` (stapelt de velden). Vervangt `layout`, dat 6.2.0 niet meer leest. |
| `style` | `glass` | Bepaalt het **lay-out**-gedrag van de module. |
| `location_required` | `0` | Bepaalt of het selecteren van een locatie verplicht is. `1` (verplicht) of `0` (optioneel). |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |

### Gedrag van verplichte velden

Het gedrag van verplichte velden in het zoekformulier verschilt per tab:

- **Tab Verhuur:** Of velden verplicht zijn, hangt af van de globale instelling `mhmrentiva_fields_required`. De standaardwaarde is `0` (niet verplicht).
- **Huurdagen:** de zoekbalk opent met **Standaard aantal huurdagen** uit de boekingsinstellingen (nooit minder dan de minimale huurperiode) in plaats van een vaste 3 dagen. De boekingskaart op de voertuigpagina volgt dit.
- **Tab Transfer:** Transfervelden (`origin_id`, `destination_id`, `date`, `luggage_count`, `luggage_large`) zijn altijd verplicht (hardcoded `required`). Omdat transfer een routegebaseerde dienst is, kunnen deze velden niet leeg worden gelaten.

:::tip Beheer van instellingen
De waarde `mhmrentiva_fields_required` kun je wijzigen via **MHM Rentiva > Instellingen**. Deze instelling heeft alleen invloed op de verhuurtab; de transfertab is altijd verplicht.
:::

## Functies

### 📱 Responsive ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Ophaallocaties

De lijst met ophaallocaties is gegroepeerd per stad van elke locatie. Locaties zonder stad komen onder **Anders**. Blijft er daardoor maar één groep over, dan blijft de lijst plat.

## Datums die niet geboekt kunnen worden

Als een bezoeker een inleverdatum vóór het ophalen kiest, of een ophaaltijd die al voorbij is, legt de resultatenpagina het probleem uit en biedt **Data wijzigen** aan in plaats van te melden dat er geen voertuigen beschikbaar zijn.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-unified-search-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Unified Search is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 15.12.2026 | 6.6.2 | Ophaallocaties worden per stad gegroepeerd. |
| 02.12.2026 | 6.5.1 | De zoekbalk opent met Standaard aantal huurdagen. |
| 18.11.2026 | 6.4.0 | Opmerking over niet-boekbare datums toegevoegd. |
| 11.10.2026 | 6.2.0 | `filter_categories` en `layout` verwijderd: 6.2.0 leest ze niet meer. Gebruik `search_layout="vertical"` in plaats van `layout`. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.22.1 | Parameter `location_required` toegevoegd. Gedrag van verplichte velden (fields_required) gedocumenteerd: bij verhuur voorwaardelijk, bij transfer altijd verplicht. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
