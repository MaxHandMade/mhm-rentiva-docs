---
title: "Uitgelichte voertuigen"
description: "Gebruikshandleiding en technische referentie voor de module Uitgelichte voertuigen."
sidebar_position: 12
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Uitgelichte voertuigen als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Uitgelichte voertuigen

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Uitgelichte voertuigen is ontworpen om **voertuig**-advertenties te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-featured-vehicles.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_featured_vehicles limit="6"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Uitgelichte voertuigen"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `ids` | `(empty)` | Kommagescheiden lijst met ID's (bijv. `12,15,44`). |
| `category` | `(empty)` | Bepaalt het **functie**-filtergedrag van de module. |
| `limit` | `6` | Maximaal aantal weer te geven items. |
| `layout` | `grid` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `columns` | `3` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `autoplay` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `interval` | `5000` | Bepaalt het **lay-out**gedrag van de module. |
| `orderby` | `date` | Bepaalt het **algemene** sorteergedrag van de module. |
| `order` | `DESC` | Bepaalt de **algemene** sorteerrichting van de module. |
| `show_price` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_rating` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_category` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_button` | `1` | Toont de boekingsknop op elke kaart. `1` (aan) of `0` (uit). Vervangt `show_book_button`, dat 6.2.0 niet meer uitleest. |
| `show_features` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `max_features` | `5` | Bepaalt het **functie**-filtergedrag van de module. |
| `show_brand` | `0` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_compare_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_favorite_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `image_size` | `medium_large` | Bepaalt het **lay-out**gedrag van de module. |
| `filter_brands` | `(empty)` | Bepaalt het **data**-querygedrag van de module. |
| `filter_categories` | `(empty)` | Bepaalt het **functie**-filtergedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** lay-out met één kolom.
- **Tablet (onder 782px):** geoptimaliseerde weergave.
- **Desktop:** volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Details van de voertuigkaart

- **Verplichte diensten in het totaal:** wanneer de pagina met datums wordt geopend (bijvoorbeeld vanuit een zoekopdracht), toont elke kaart het totaal voor de periode. Als je bepaalde extra diensten als verplicht hebt gemarkeerd, noemt een regel onder het totaal deze diensten, bijvoorbeeld "Verplichte dienst inbegrepen: Volledige verzekering 25" (meerdere diensten worden met komma's opgesomd met één gecombineerd bedrag; een dienst per dag wordt vermenigvuldigd met het aantal dagen). Een kaart zonder datums toont de dagprijs en geen dergelijke regel.
- **Dagprijs met datums:** wanneer er datums zijn gekozen, komt de dagprijs op een kaart uit dezelfde berekening als het totaal, zodat seizoens- en weekendtarieven in beide zichtbaar zijn.
- **Dealerregel (Pro):** onder de titel van een huurvoertuig dat bij een aanbieder hoort, toont de kaart een **Dealer**-label, de naam van de aanbieder (een link naar het profiel van de aanbieder) en de beoordeling als die er is. Ontwikkelaars kunnen daar hun eigen regel weergeven met de filter `mhmrentiva_vehicle_card_dealer_line` (zie [Hooks en filters](../../04-developer/core/hooks-and-filters.md)).
- **Lay-out van prijs en knop:** de breedte van de kaart zelf bepaalt de lay-out. In een smalle kaart (bijvoorbeeld uitgelichte voertuigen op de homepage, of een voertuigenpagina met drie kolommen) staat de prijs boven de knop **Boeking maken**; in een brede kaart (bijvoorbeeld zoekresultaten met datums) staan ze naast elkaar. Kaarten in dezelfde rij zien er altijd hetzelfde uit.
- **Getalnotatie:** kilometerstand en motorinhoud volgen de taal van de pagina: Engels "18,500 km" en "1.6 L", Turks "18.500 km" en "1,6 L".
- **Kolommen:** `columns` is het maximale aantal dat de slider tegelijk toont. De slider meet zijn eigen breedte, dus een smal inhoudsgebied toont minder kaarten (elk minstens 240 px breed).

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** alle containers beginnen met de class `.mhm-rentiva-featured-vehicles-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Uitgelichte voertuigen is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 27.12.2026 | 6.8.0 | Het aantal kaarten volgt de breedte van de slider; `columns` is het maximum. |
| 02.12.2026 | 6.5.1 | Dagprijs met datums gebruikt dezelfde berekening als het totaal; Dealerregel (Pro). |
| 18.11.2026 | 6.4.0 | Details van de voertuigkaart: regel voor verplichte diensten, lay-out van prijs/knop, getalnotatie. |
| 11.10.2026 | 6.2.0 | `title`, `show_book_button`, `show_availability`, `show_badges` en `price_format` verwijderd: 6.2.0 leest ze niet meer uit. `show_booking_button` gedocumenteerd (vervangt `show_book_button`). |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
