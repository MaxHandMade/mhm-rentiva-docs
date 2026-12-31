---
title: "Accountfavorieten"
description: "Gebruikershandleiding en technisch naslagwerk voor de module Accountfavorieten."
sidebar_position: 3
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Accountfavorieten als standaard naslagwerk en behandelt zowel technische als operationele aspecten.
:::

# 🚗 Accountfavorieten

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Accountfavorieten is ontworpen om favorieten van het **account** te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

![Frontend-weergave van deze shortcode](/img/docs/screens/sc-my-favorites.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_my_favorites limit="12"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Accountfavorieten"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `limit` | `12` | Maximaal aantal items dat wordt weergegeven. |
| `columns` | `3` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `orderby` | `date` | Bepaalt het **algemene** sorteergedrag van de module. |
| `order` | `DESC` | Bepaalt de **algemene** sorteerrichting van de module. |
| `show_image` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_title` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_price` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_features` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_rating` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_favorite_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `layout` | `grid` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `no_results_text` | `__(You have no favorite vehicles yet.` | Bepaalt het **inhoudelijke** gedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en in de cache opgeslagen.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Details van de voertuigkaart

Favorieten gebruiken dezelfde voertuigkaart als het voertuigenraster. De prijs en de knop **Boeking maken** passen zich aan de breedte van de kaart aan (onder elkaar in een smalle kaart, naast elkaar in een brede kaart), en kilometerstand en motorinhoud volgen de taal van de pagina ("18,500 km" in het Engels, "18.500 km" in het Turks).

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-my-favorites-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Accountfavorieten is afgestemd op de standaard documentatiestructuur met consistente naslagkoppen.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 18.11.2026 | 6.4.0 | Kaartlay-out en getalnotatie beschreven. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_remove_button` en `show_added_date` verwijderd: 6.2.0 leest ze niet meer. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gesorteerd en tijdelijke afbeelding toegevoegd. |
