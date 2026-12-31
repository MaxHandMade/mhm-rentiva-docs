---
title: "Commissie-resolver"
description: "Gebruikshandleiding en technische referentie voor de module Commission Resolver."
sidebar_position: 9
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina documenteert een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Commission Resolver als standaardreferentie en behandelt zowel technische als operationele aspecten.
:::

# 🚗 Commission Resolver

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Commission Resolver is ontworpen om **account**processen te beheren en aan bezoekers te presenteren op het MHM Rentiva-platform.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd die de frontend-weergave (voor bezoekers) van deze module toont.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_commission_resolver]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Commission Resolver"** te selecteren.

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
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Notities voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-commission-resolver-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Commission Resolver is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
