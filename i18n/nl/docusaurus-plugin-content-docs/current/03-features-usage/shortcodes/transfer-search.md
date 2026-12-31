---
title: "Zoekformulier voor transfers"
description: "Gebruikshandleiding en technische referentie voor de module Zoekformulier voor transfers."
sidebar_position: 17
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een mogelijkheid van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Zoekformulier voor transfers als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Zoekformulier voor transfers

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

Het zoekformulier voor transfers is de zoekbalk die bezoekers gebruiken om een **transfer** te zoeken. Ze kiezen waar de transfer begint en eindigt, wanneer, en met hoeveel personen en tassen, en de pagina met [resultaten](./transfer-results.md) toont de voertuigen die de rit kunnen uitvoeren.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een screenshot toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Om deze module aan een pagina of bericht toe te voegen, gebruik je de onderstaande shortcode:

```shortcode
[rentiva_transfer_search]
```

Je kunt hem ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Zoekformulier voor transfers"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `button_text` | leeg | Tekst van de zoekknop. Leeg toont "Transfer zoeken". |
| `show_pickup` | `1` | `0` verbergt het veld **Van**. |
| `show_dropoff` | `1` | `0` verbergt het veld **Afzetpunt**. |

## Wat de balk bevat

- **Van** en **Afzetpunt:** Lijsten met de locaties die beschikbaar zijn voor transfers. Met een knop ertussen wissel je de twee om. Dezelfde plek voor beide kiezen wordt geweigerd, net als een combinatie waartussen geen route bestaat.
- **Datum** en **Tijd.**
- **Passagiers en bagage:** Eén knop die een korte samenvatting toont, bijvoorbeeld "2 passagiers · 1 tas". Deze opent tellers voor **Volwassenen** (12 jaar en ouder, minimaal 1), **Kinderen** (tot en met 11 jaar), **Grote tassen** en **Kleine tassen**, met **Klaar** om hem te sluiten.
- **Transfer zoeken:** Opent de resultatenpagina.

Een link uit de sectie [populaire routes](./popular-routes.md) opent de balk met **Van** en **Afzetpunt** al ingevuld (de queryparameters `origin_id` en `destination_id`).

## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Indeling met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en in de cache opgeslagen.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** De balk is omsloten door een element met de class `.rvs-transfer-search`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De zoekbalk vraagt om een route, een datum, een tijd en één gecombineerde bediening voor passagiers en bagage.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Zoekbalk opnieuw ontworpen: wisselknop en één bediening voor passagiers en bagage; parameters opgesomd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gesorteerd en tijdelijke afbeelding toegevoegd. |
