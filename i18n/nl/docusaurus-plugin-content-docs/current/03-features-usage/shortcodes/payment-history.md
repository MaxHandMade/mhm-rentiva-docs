---
title: "Accountbetalingen"
description: "Gebruikshandleiding en technische referentie voor de module Accountbetalingen."
sidebar_position: 5
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Accountbetalingen als standaardreferentie en behandelt zowel technische als operationele aspecten.
:::

# 🚗 Accountbetalingen

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Accountbetalingen is ontworpen om de betalingsgeschiedenis van het **account** te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een screenshot toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_payment_history limit="20"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Account Payments"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `limit` | `20` | Maximaal aantal weer te geven items. |
| `hide_nav` | `false` | Zichtbaarheid in-/uitschakelen. `1` (aan) of `0` (uit). |

De optie **Navigatie verbergen** wordt niet langer aangeboden in de editors. Met WooCommerce actief (MHM Rentiva vereist dit) had deze optie nooit effect, dus pagina's die de optie nog bevatten, worden hetzelfde weergegeven.

Bij een betaling die buiten WooCommerce is gedaan, wordt **Offline betaling** als betaalmethode getoond; de boekingse-mails gebruiken hetzelfde label.


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Notities voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-payment-history-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Accountbetalingen is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 03.12.2026 | 6.5.2 | Offline betaling in plaats van de ruwe sleutel van de betaalmethode. |
| 02.12.2026 | 6.5.1 | Navigatie verbergen verwijderd uit de editors (geen effect). |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
