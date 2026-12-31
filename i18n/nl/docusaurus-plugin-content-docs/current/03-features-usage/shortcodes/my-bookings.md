---
title: "Accountboekingen"
description: "Gebruikershandleiding en technische referentie voor de module Accountboekingen."
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Accountboekingen als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Accountboekingen

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Accountboekingen is ontworpen om boekingsprocessen van het **account** te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_my_bookings limit="10"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Account Bookings"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `limit` | `10` | Maximaal aantal weer te geven items. |
| `status` | `(empty)` | Bepaalt het **workflow**-gedrag van de module. |
| `order` | `DESC` | Bepaalt de **algemene** sorteerrichting van de module. |
| `hide_nav` | `false` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |

De opties **Navigatie verbergen** en **Voertuigafbeelding tonen** worden niet meer aangeboden in de editors. Met WooCommerce actief (MHM Rentiva vereist dit) hadden ze nooit effect, dus pagina's die ze nog bevatten worden hetzelfde weergegeven.


## De pagina Mijn account {#my-account-page}

De schermen voor boekingen, favorieten, betalingen en berichten bevinden zich op de pagina **Mijn account** van WooCommerce. Het menu is een **enkele rij tabbladen boven de inhoud**. Tabbladen die niet binnen de paginabreedte passen, komen in een menu **Meer** terecht, en op een telefoon scrolt de rij zijwaarts. Een tabblad toont een aantal wanneer er iets te tellen is, bijvoorbeeld "Mijn boekingen (2)" voor aankomende boekingen.

### Boekingsdetails

Open een boeking om het voertuig, de datums, de bedragen en de tijdlijn te bekijken.

Bestellingen voor het restbedrag verschijnen in de tijdlijn als **Saldo betaald** (sinds 6.6.1).

- **Ophalen** en **Inleveren** tonen de datum en tijd, met de locatie eronder.
- Bij een **transfer**-boeking luidt de tweede rij **Aankomst**: de ophaalrij toont het vertrekpunt en de aankomstrij toont de bestemming, en de tijdlijn gebruikt dezelfde twee plaatsen. Het afdrukbare overzicht toont **Route** (vertrekpunt → bestemming). Bij een huur blijft de locatie van het voertuig zichtbaar.
- Wanneer de boeking een restbedrag heeft, opent een knop **Restbedrag betalen** een betaling daarvoor. Als het restbedrag online wordt betaald, toont de boeking ook vóór wanneer je moet betalen en wat er gebeurt als er niet wordt betaald (zie [Restbetaling](../../02-core-configuration/payments.md#remaining-payment)). Voor zo'n boeking wordt geen upload van een betaalbewijs aangeboden.
- Wanneer het restbedrag bij het ophalen wordt betaald en de aanbetaling nog niet is ontvangen, wordt **Restbedrag betalen** niet getoond. De boeking vermeldt dan "Je aanbetaling is nog niet ontvangen. We nemen contact met je op over de betaling."
- Een betaalbewijs van een bankoverschrijving kan een JPG, PNG of PDF zijn van maximaal 5 MB (of de uploadlimiet van de server, als die lager is).

![Boekingsdetails in Mijn account](/img/docs/screens/account-booking-remaining.webp)

*Mijn account > boekingsdetails van een boeking met aanbetaling waarvan het restant online wordt betaald*

## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Indeling met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-my-bookings-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Accountboekingen is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 15.12.2026 | 6.6.1 | Bestellingen voor het restbedrag worden in de boekingstijdlijn getoond als **Saldo betaald**. |
| 03.12.2026 | 6.5.2 | Geen Restbedrag betalen voordat de aanbetaling is ontvangen; groottelimiet voor betaalbewijzen. |
| 02.12.2026 | 6.5.1 | Navigatie verbergen en Voertuigafbeelding tonen verwijderd uit de editors (geen effect). |
| 01.12.2026 | 6.5.0 | Menu Mijn account als rij tabbladen met een menu Meer; vertrekpunt en bestemming van de transfer in de boekingsdetails; regels voor de restbetaling. |
| 11.10.2026 | 6.2.0 | `orderby` verwijderd: 6.2.0 leest het niet meer. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
