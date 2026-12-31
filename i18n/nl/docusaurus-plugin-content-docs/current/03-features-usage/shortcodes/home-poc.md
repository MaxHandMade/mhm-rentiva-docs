---
title: "Experimentele POC-shortcode"
description: "Gebruikshandleiding en technische referentie voor de module Experimentele POC-shortcode."
sidebar_position: 11
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Experimentele POC-shortcode als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Experimentele POC-shortcode

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Experimentele POC-shortcode is ontworpen om **support**processen op het MHM Rentiva-platform te beheren en aan bezoekers te presenteren.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd die laat zien hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_home_poc]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Experimental POC Shortcode"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| - | - | Deze shortcode accepteert geen parameters. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Indeling met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen in de wachtrij gezet op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-home-poc-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Experimentele POC-shortcode is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
