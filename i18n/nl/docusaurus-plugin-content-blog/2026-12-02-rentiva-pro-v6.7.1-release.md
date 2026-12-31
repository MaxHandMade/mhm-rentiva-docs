---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Een profieladres voor goedgekeurde aanbieders, aanbieders op de voertuigkaarten en uitbetalingsoverzichten met terugbetalingen op een eigen regel"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1 is een kleine update voor de aanbiedersmarktplaats. Een aanbieder die je goedkeurt krijgt nu zijn profieladres, zodat zijn kaart in de gids naar zijn pagina linkt, en een goedgekeurde aanbieder behoudt de aanbiedersrol wanneer je zijn gebruikersprofiel opslaat. Huurvoertuigkaarten tonen de aanbieder en het uitbetalingsoverzicht vermeldt terugbetalingen aan klanten op een eigen regel. **Werk eerst MHM Rentiva (Lite) bij naar 6.5.1 en daarna Pro:** naast een oudere Lite schakelt Pro 6.7.1 zichzelf uit met een melding. Pro voert bij deze update geen databasestap uit. Sites met een licentie zien op het scherm Plugins onder MHM Rentiva Pro de regel "6.7.1 is beschikbaar"; download het ZIP-bestand via je wpalemi.com-account en upload het.

<!--truncate-->

## Aanbieders

- **Als je een aanbieder goedkeurt, krijgt deze zijn profieladres,** zodat de kaart van de aanbieder in de gids naar zijn pagina linkt.
- **Een goedgekeurde of niet langer geschorste aanbieder behoudt de aanbiedersrol** wanneer een beheerder zijn gebruikersprofiel opslaat.
- **Huurvoertuigkaarten tonen de aanbieder:** een **Dealer**-label, de naam van de aanbieder als link en de beoordeling.
- **Aanbiedersgrootboek:** de kolom **Status** is vertaald.
- **Scherm voor aanbiedersaanvragen:** **Overeenkomst geaccepteerd** toont de tijd in de tijdzone van de site.
- **De waarschuwing "Aanbiederscommissies worden niet geregistreerd"** wordt verborgen op een site zonder aanbieders.

## Uitbetalingsoverzichten

- **Terugbetalingen aan klanten staan op een aparte regel "Terugbetalingen in periode",** en worden niet langer als boetes meegeteld. Eerdere overzichten tonen elke terugbetaling één keer. De totalen zijn ongewijzigd.

## Locaties

- **Locaties > Laatste transfer** toont de datum van de laatste transferboeking.

## Licentie

- **De sitecontrole tijdens activering** antwoordt alleen met de sitehash. De constante `MHM_RENTIVA_LICENSE_PING_SECRET` wordt niet meer gelezen, dus je kunt deze uit `wp-config.php` verwijderen.

## Editors

- **Berichten:** de optie **Navigatie verbergen** is uit de editors verwijderd. Deze had geen effect en bestaande pagina's blijven ongewijzigd.
