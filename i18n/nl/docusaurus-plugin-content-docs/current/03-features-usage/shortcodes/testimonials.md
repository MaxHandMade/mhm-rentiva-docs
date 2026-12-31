---
title: "Klantbeoordelingen"
description: "Gebruikshandleiding en technische referentie voor de module Klantbeoordelingen."
sidebar_position: 15
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Klantbeoordelingen als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Klantbeoordelingen

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Klantbeoordelingen is ontworpen om **ondersteunende** beoordelingen te beheren en aan bezoekers van het MHM Rentiva-platform te tonen.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_testimonials limit="apply_filters(mhmrentiva_testimonials_limit"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Testimonials"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `limit` | `apply_filters(mhmrentiva_testimonials_limit` | Maximaal aantal items dat wordt weergegeven. |
| `rating` | `apply_filters(mhmrentiva_testimonials_rating` | Bepaalt het gedrag van het **functie**filter van de module. |
| `vehicle_id` | `apply_filters(mhmrentiva_testimonials_vehicle_id` | Bepaalt het gedrag van het **functie**filter van de module. |
| `orderby` | `apply_filters(mhmrentiva_testimonials_orderby` | Bepaalt het **algemene** sorteergedrag van de module. |
| `order` | `apply_filters(mhmrentiva_testimonials_order` | Bepaalt de **algemene** sorteervolgorde van de module. |
| `show_rating` | `apply_filters(mhmrentiva_testimonials_show_rating` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_date` | `apply_filters(mhmrentiva_testimonials_show_date` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_vehicle` | `apply_filters(mhmrentiva_testimonials_show_vehicle` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_customer` | `apply_filters(mhmrentiva_testimonials_show_customer` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `layout` | `apply_filters(mhmrentiva_testimonials_layout` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `columns` | `apply_filters(mhmrentiva_testimonials_columns` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `auto_rotate` | `apply_filters(mhmrentiva_testimonials_auto_rotate` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `class` | `apply_filters(mhmrentiva_testimonials_class` | Bepaalt het **algemene** lay-outgedrag van de module. |


## Functies

### 📱 Responsive ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en in de cache opgeslagen.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-testimonials-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Klantbeoordelingen is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
