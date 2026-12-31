---
title: "Voertuigenlijst"
description: "Gebruikshandleiding en technische referentie voor de module Voertuigenlijst."
sidebar_position: 23
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Voertuigenlijst als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Voertuigenlijst

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Voertuigenlijst is ontworpen om **voertuig**-vermeldingen te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-vehicles-list.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_vehicles_list limit="12"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Vehicles List"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `limit` | `12` | Maximaal aantal items dat wordt weergegeven. |
| `columns` | `1` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `orderby` | `title` | Sorteervolgorde: `title`, `date`, `price`, `featured` of een volgorde op beoordeling. `price` laat voertuigen zonder prijs weg; `featured` verbergt niets (gebruik `order="DESC"` om uitgelichte voertuigen eerst te tonen). Gelijke voertuigen worden van nieuw naar oud weergegeven. |
| `order` | `ASC` | Bepaalt de **algemene** sorteerrichting van de module. |
| `category` | `(empty)` | Bepaalt het filtergedrag voor **functies** van de module. |
| `featured` | `0` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_image` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_title` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_price` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_features` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_rating` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_favorite_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_category` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_brand` | `0` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_description` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_compare_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `enable_lazy_load` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `enable_ajax_filtering` | `0` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `enable_infinite_scroll` | `0` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `image_size` | `medium` | Bepaalt het **lay-out**gedrag van de module. |
| `ids` | `(empty)` | Kommagescheiden lijst met ID's (bijv. `12,15,44`). |
| `max_features` | `5` | Bepaalt het filtergedrag voor **functies** van de module. |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `custom_css_class` | `(empty)` | Bepaalt het **lay-out**gedrag van de module. |
| `min_rating` | `(empty)` | Bepaalt het **query**gedrag van de module. |
| `min_reviews` | `(empty)` | Bepaalt het **query**gedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** lay-out met één kolom.
- **Tablet (onder 782px):** geoptimaliseerde weergave.
- **Desktop:** volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Details van de voertuigkaart

- **Verplichte diensten in het totaal:** wanneer de pagina met datums wordt geopend (bijvoorbeeld vanuit een zoekopdracht), toont elke kaart het totaal voor de periode. Als je bepaalde extra diensten als verplicht hebt gemarkeerd, noemt een regel onder het totaal deze diensten, bijvoorbeeld "Verplichte dienst inbegrepen: Volledige verzekering 25" (meerdere diensten worden met komma's vermeld met één gecombineerd bedrag; een dienst per dag wordt vermenigvuldigd met het aantal dagen). Een kaart zonder datums toont de dagprijs en geen dergelijke regel.
- **Dagprijs met datums:** wanneer er datums zijn gekozen, komt de dagprijs op een kaart uit dezelfde berekening als het totaal, zodat seizoens- en weekendtarieven in beide zichtbaar zijn.
- **Dealerregel (Pro):** onder de titel van een huurvoertuig dat bij een aanbieder hoort, toont de kaart een **Dealer**-label, de naam van de aanbieder (een link naar het profiel van de aanbieder) en de beoordeling als die er is. Ontwikkelaars kunnen daar hun eigen regel weergeven met de filter `mhmrentiva_vehicle_card_dealer_line` (zie [Hooks en filters](../../04-developer/core/hooks-and-filters.md)).
- **Lay-out van prijs en knop:** de breedte van de kaart zelf bepaalt de lay-out. In een smalle kaart (bijvoorbeeld uitgelichte voertuigen op de homepage, of een voertuigenpagina met drie kolommen) staat de prijs boven de knop **Boeking maken**; in een brede kaart (bijvoorbeeld zoekresultaten met datums) staan ze naast elkaar. Kaarten in dezelfde rij zien er altijd hetzelfde uit.
- **Getalnotatie:** kilometerstand en motorinhoud volgen de taal van de pagina: Engels "18,500 km" en "1.6 L", Turks "18.500 km" en "1,6 L".

## Notities voor ontwikkelaars

- **HTML-structuur:** alle containers beginnen met de class `.mhm-rentiva-vehicles-list-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Voertuigenlijst is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.12.2026 | 6.7.0 | `orderby="price"` en `"featured"` sorteren zoals gedocumenteerd; gelijke voertuigen behouden één volgorde. |
| 02.12.2026 | 6.5.1 | Dagprijs met datums gebruikt dezelfde berekening als het totaal; Dealerregel (Pro). |
| 18.11.2026 | 6.4.0 | Details van de voertuigkaart: regel voor verplichte diensten, lay-out van prijs/knop, getalnotatie. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_availability` en `price_format` verwijderd: 6.2.0 leest ze niet meer. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
