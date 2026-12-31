---
title: "Beoordelingsformulier voor voertuigen"
description: "Gebruikshandleiding en technische referentie voor de module Beoordelingsformulier voor voertuigen."
sidebar_position: 21
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Beoordelingsformulier voor voertuigen als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Beoordelingsformulier voor voertuigen

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Beoordelingsformulier voor voertuigen is ontworpen om **ondersteunende** beoordelingsformulieren te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de voorkant (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_vehicle_rating_form vehicle_id=""]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Vehicle Rating Form"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Bepaalt het **functie**-filtergedrag van de module. |
| `show_rating_display` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_form` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_ratings_list` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en in de cache opgeslagen.
- **Voorwaardelijk laden:** Statische bestanden worden alleen in de wachtrij geplaatst op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-vehicle-rating-form-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Beoordelingsformulier voor voertuigen is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
