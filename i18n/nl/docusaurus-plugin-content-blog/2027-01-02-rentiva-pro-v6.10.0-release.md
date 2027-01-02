---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Transfers die in het voertuig worden betaald, en aanbiederspagina's in elke taal"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Met 6.10.0 kan een transfer in het voertuig worden betaald, en de transfer vraagt waar de passagier wordt opgehaald. Aanbiederspagina's werken in elke taal van een meertalige site. **Werk eerst Pro bij en daarna [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 vereist MHM Rentiva 6.7.0 of hoger; het taalgedeelte, betalen in het voertuig en terugbetalingen van een gedeelde bestelling vereisen MHM Rentiva 6.10.0. Twee databasestappen worden vanzelf uitgevoerd en behouden je gegevens. Sites met een licentie zien op het scherm Plugins onder MHM Rentiva Pro de regel "6.10.0 is beschikbaar"; download de ZIP vanuit je wpalemi.com-account en upload deze.

<!--truncate-->

## Transfers

- **Betalen in het voertuig:** een nieuw betalingstype voor transfers met je eigen voertuigen. De bezoeker stuurt een aanvraag, jij keurt die goed en de passagier betaalt in het voertuig. Het staat uit totdat je het kiest; voertuigen van aanbieders worden betaald zoals voorheen.
- **Het adres van de passagier:** een transfer vraagt om het adres bij elk uiteinde dat geen luchthaven is. Je ziet het op het boekingsscherm en in de transferlijst.
- **Adressuggesties:** met je eigen Geoapify-sleutel worden adressen voorgesteld terwijl de passagier typt. De browser van de bezoeker krijgt de sleutel nooit, en Geoapify krijgt nooit het IP-adres van de bezoeker.
- **Een zoekfunctie die aanbiedt wat er is:** geen tijden in het verleden, geen voertuigen in onderhoud en alleen plaatsen die door een route zijn verbonden. Op een site met veel voertuigen antwoordt die in een fractie van een seconde.
- **Bagage in duidelijke woorden:** de kaarten vermelden hoeveel grote en kleine koffers er passen. Passagiers, bagage en het vluchtnummer staan in de winkelwagen, de bestelling en de e-mails ervan.

Zie [Transferinstellingen](/docs/core-configuration/transfer-settings).

## Aanbieders en talen

- Het aanbiedersoverzicht en de aanbiederspagina's hebben in elke taal een adres, en het taalmenu leidt naar dezelfde aanbieder.
- In het menu van een taalplugin leek Pro uitgeschakeld, omdat de licentie de taal in het adres voor een andere site aanzag. Dat is opgelost, en sites die nu een licentie hebben, behouden die.
- Pro wordt nu naast Engels in negen talen geleverd: Nederlands, Pools en Russisch zijn nieuw.

## Boekingen

- Een voertuigwissel, een vluchtvertraging of een verkoop die op hetzelfde moment wordt opgeslagen, kan niet langer twee boekingen op één voertuig zetten.
- Deelt een geannuleerde boeking haar bestelling met de boeking van een andere aanbieder, dan wordt haar deel niet vanzelf terugbetaald; jij beslist.
- Een locatie kan een adres, een telefoonnummer, openingstijden en een positie op de kaart voor bezoekers hebben. Zie [Locaties](/docs/features-usage/locations).

---

**Waar je het krijgt.** MHM Rentiva Pro is beschikbaar via je [wpalemi.com](https://wpalemi.com)-account. De vorige update staat in de [release notes van Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).
