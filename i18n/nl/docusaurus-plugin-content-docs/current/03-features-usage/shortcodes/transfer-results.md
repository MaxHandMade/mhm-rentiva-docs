---
title: "Transferresultaten"
description: "Gebruikershandleiding en technische referentie voor de module Transferresultaten."
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Transferresultaten als standaardreferentie en behandelt zowel technische als operationele aspecten.
:::

# 🚗 Transferresultaten

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Transferresultaten toont de voertuigen die de transfer kunnen uitvoeren waarnaar een bezoeker heeft gezocht met het [zoekformulier](./transfer-search.md).

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_transfer_results]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Transfer Results"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `layout` | `list` | `list` toont één brede kaart per rij, `grid` toont er meerdere. Bezoekers kunnen wisselen met de knoppen **Lijst** en **Raster**. |
| `columns` | `2` | Kaarten per rij in de rasterweergave (1 tot 4). |
| `order` | `asc` | `asc` toont de goedkoopste eerst, `desc` de duurste eerst. De pagina opent in deze volgorde en wordt bij het laden niet opnieuw gesorteerd. |
| `show_price` | `1` | Prijs op elke kaart. |
| `show_booking_button` | `1` | De knop **Selecteren**. |
| `show_passenger_count` | `1` | "Tot N passagiers" op elke kaart. |
| `show_luggage_info` | `1` | De bagagecapaciteit op elke kaart. |
| `show_route_info` | `1` | De afstand op elke kaart. |
| `show_vehicle_details` | `1` | De reisduur op elke kaart. |
| `show_favorite_button`, `show_compare_button` | `1` | De knoppen voor favorieten en vergelijken. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | De route, de datum en tijd, en de personen en bagage in de zoeksamenvatting. |

## Wat de pagina toont

- **Je zoekopdracht:** De route, de datum en tijd, en het aantal personen en bagagestukken, met een link **Zoekopdracht wijzigen** terug naar het zoekformulier.
- **Voertuigtype:** Een rij filters (**Alles** en elk voertuigtype), met het aantal voertuigen op de route.
- **Sorteren:** **Prijs: laag naar hoog**, **Prijs: hoog naar laag** of **Capaciteit: grootste eerst**.
- **Lijst of raster:** Elk voertuig heeft een eigen kaart met foto, type, capaciteit, bagage en reisduur, en de prijs bij **Totaal**. Als er meerdere personen reizen, wordt ook de prijs per persoon getoond. Op een telefoon toont de kaart de prijs, de favorietenknop en **Selecteren** op één rij.
- **Aanbiedersregel:** Een voertuig dat van een aanbieder is, krijgt een label **Dealer**, de naam van de aanbieder (een link naar het profiel van de aanbieder) en de beoordeling van de aanbieder als die er een heeft.
- **Selecteren:** Opent het dialoogvenster **Maak je reis compleet** (vluchtnummer bij ophalen op een luchthaven, extra diensten en het totaal) en voegt de transfer daarna toe aan de winkelwagen. Zie [VIP-transfer](../vip-transfer.md).
- **Geen resultaten:** "Geen transfers gevonden" met een knop **Zoekopdracht wijzigen**.

## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Indeling met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en in de cache opgeslagen.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Notities voor ontwikkelaars

- **HTML-structuur:** De pagina is omsloten door een element met de class `.rvs-transfer-results`; elke voertuigkaart gebruikt `.rvs-transfer-card`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De resultatenpagina toont één kaart per voertuig, met een typefilter, sortering, een lijst- of rasterweergave en de aanbiedersregel.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Resultatenpagina opnieuw ontworpen: routesamenvatting, typefilter, sortering, lijst en raster, aanbiedersregel; parameters opgesomd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
