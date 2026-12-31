---
title: "Voertuigvergelijking"
description: "Gebruikshandleiding en technische referentie voor de module Voertuigvergelijking."
sidebar_position: 19
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Voertuigvergelijking als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Voertuigvergelijking

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Voertuigvergelijking is ontworpen om processen voor het vergelijken van **voertuig**en te beheren en aan bezoekers te presenteren op het MHM Rentiva-platform.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_vehicle_comparison vehicle_ids=""]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Vehicle Comparison"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `vehicle_ids` | `(empty)` | Bepaalt het **functie**filtergedrag van de module. |
| `max_vehicles` | `4` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_add_vehicle` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_remove_buttons` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_prices` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_images` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_buttons` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `layout` | `table` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `title` | `(empty)` | Bepaalt het **algemene** weergavegedrag van de module. |
| `manual_add` | `0` | Bepaalt het **algemene** weergavegedrag van de module. |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-vehicle-comparison-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Voertuigvergelijking is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 11.10.2026 | 6.2.0 | `show_features` verwijderd: 6.2.0 leest dit niet meer. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gesorteerd en tijdelijke afbeelding toegevoegd. |
