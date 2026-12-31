---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Commissies van aanbieders vastgelegd terwijl de licentie verlopen is, betaalde boekingen blijven bij hun aanbieder, en oplossingen voor e-mails en rapporten"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

6.7.2 houdt het account van een aanbieder compleet. Commissies worden vastgelegd terwijl de licentie verlopen is of wordt verlengd, een betaalde boeking blijft bij haar aanbieder, en een rembours-bestelling die terug wordt gezet naar In behandeling houdt haar commissie vast. De opgeslagen e-mails van Pro tonen tagwaarden als tekst, en het klantenrapport telt elke klant. **Werk eerst MHM Rentiva (Lite) bij naar 6.5.2, daarna Pro:** naast een oudere Lite schakelt Pro 6.7.2 zichzelf uit met een melding. Pro voert bij deze update geen databasestap uit. Sites met een licentie zien een regel "6.7.2 is beschikbaar" onder MHM Rentiva Pro op het scherm Plugins; download het ZIP-bestand vanuit je wpalemi.com-account en upload het.

<!--truncate-->

## Commissies van aanbieders

- **Vastgelegd terwijl de licentie verlopen is.** Zolang Pro actief is, worden tegoeden, terugbetalingen en blokkeringen geschreven, ook als de licentie verlopen is of wordt verlengd, zodat de inkomsten van een aanbieder compleet zijn wanneer je verlengt. Uitbetalen (uitbetalingsaanvragen, overzichten, het vereffenen van saldo, het aanbiederspaneel) vereist nog steeds de licentie. Bestellingen die betaald worden terwijl Pro gedeactiveerd is, worden niet vastgelegd.
- **Het restbedrag blijft online** bij het voertuig van een aanbieder terwijl de licentie verlopen is, net als met een licentie.
- **Een betaalde boeking blijft bij haar aanbieder.** Een boeking waarvoor geld is vastgelegd, kan worden verplaatst naar andere voertuigen van dezelfde aanbieder, niet naar het voertuig van een andere aanbieder: "Een betaalde boeking kan niet naar het voertuig van een andere aanbieder worden verplaatst. Annuleer haar en maak een nieuwe boeking aan." Vereist MHM Rentiva 6.5.2.
- **Rembours terug naar In behandeling.** Een bestelling die van Voltooid terug wordt gezet naar In behandeling houdt de commissie van de aanbieder vast, met een bestelnotitie om deze pas vrij te geven zodra de betaling is ontvangen. Als je de bestelling opnieuw voltooit, wordt de commissie vrijgegeven.
- **Aanbiederspaneel:** een openstaande commissie wordt 7 dagen na de betaling vrijgegeven; het paneel meldde voorheen dat deze werd vrijgegeven wanneer de huur afloopt.

## Beveiliging

- **De opgeslagen e-mailteksten van Pro** (e-mails voor aanbieders, berichten, uitbetalingen en voertuigen) tonen tagwaarden, zoals de naam van een klant of een bericht, als tekst. Vereist MHM Rentiva 6.5.2.

## Aanbieders, rapporten en de licentiepagina

- **Avatars van aanbieders:** de avatar met initialen is een echt bestand onder `uploads/mhm-rentiva-avatars/`. De header-avatar van een ingelogde aanbieder toont niet langer een kapotte afbeelding, en de gestructureerde gegevens van de winkelpagina van de aanbieder bevatten niet langer een `data:`-adres als afbeelding.
- **Klantenrapport:** op een site met meer dan 100 klanten omvatten de totalen, groepen en de aantallen nieuwe / opnieuw huurende klanten elke klant van de periode. De lijst toont de eerste 50.
- **Licentiepagina:** het openen van **Deactiveren op deze site** drukt de tekst van de verplaatsingskaart niet langer samen; de bevestiging opent eronder.

## Voor ontwikkelaars

- **Filter** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: betaalmethoden waarbij **In behandeling** betekent dat het geld nog niet is ontvangen (standaard `cod`). Deze volgen de bovenstaande regels voor rembours.
- **Verwijderd:** het ongebruikte attribuut `hide_nav` van `[rentiva_vendor_bookings]`. Pagina's die het instellen, worden weergegeven zoals voorheen.

---

**Waar je het krijgt.** MHM Rentiva Pro is beschikbaar via je [wpalemi.com](https://wpalemi.com)-account. De vorige update staat in de [release notes van Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).
