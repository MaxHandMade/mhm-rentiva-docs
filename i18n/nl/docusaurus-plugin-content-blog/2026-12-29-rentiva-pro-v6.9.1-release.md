---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Rapporten klaar voor betalen bij ophalen, en teksten die hun regels behouden"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


6.9.1 maakt Pro klaar voor het betaaltype **Betalen bij ophalen** van [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Werk Pro bij voordat je dat betaaltype inschakelt.** Pro 6.9.1 vereist MHM Rentiva 6.7.0 of hoger, dus je kunt de twee in willekeurige volgorde bijwerken. Er wordt geen databasestap uitgevoerd. Sites met een licentie zien op het scherm Plugins onder MHM Rentiva Pro de regel "6.9.1 is beschikbaar"; download de ZIP vanuit je wpalemi.com-account en upload deze.

<!--truncate-->

## Omzet telt wanneer het geld er is

De rapporten, de klantcijfers en de activiteit van een aanbieder tellen een boeking die bij ophalen wordt betaald **zodra de betaling ervan is gemarkeerd**, niet wanneer de aanvraag wordt goedgekeurd. Andere boekingen tellen zoals voorheen.

De instelling **Betalen bij ophalen** vermeldt nu ook dat voertuigen van aanbieders en transfers zoals gebruikelijk worden betaald. Zie [Betalen bij ophalen](/docs/core-configuration/payments#pay-at-pickup).

## Je teksten behouden hun regels

De aanbiedersovereenkomst, het bedrijfsadres op overzichten en de voettekst van overzichten verliezen hun regeleinden niet meer wanneer alle instellingen samen worden opgeslagen, bijvoorbeeld door de installatiewizard. Is een tekst al één lange regel geworden, voeg de regeleinden dan opnieuw toe en sla op.

## PHP 8.2

Pro vereist nu PHP 8.2 of nieuwer, net als MHM Rentiva zelf sinds 6.7.1.

---

**Waar je het krijgt.** MHM Rentiva Pro is beschikbaar via je [wpalemi.com](https://wpalemi.com)-account. De vorige update staat in de [release notes van Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).
