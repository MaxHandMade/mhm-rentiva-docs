---
title: "Grootboek voor aanbieders"
description: "Gebruikshandleiding en technische referentie voor de shortcode van het financiële grootboek aan aanbiederszijde — gepagineerde transactiegeschiedenis met filters."
sidebar_position: 29
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina documenteert een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina documenteert de shortcode `[rentiva_vendor_ledger]` — het financiële grootboek aan aanbiederszijde dat elke transactie (commissiecredits per boeking, terugbetalingen, uitbetalingen) op het account van de huidige aanbieder weergeeft. Niet bedoeld voor openbare plaatsing; het aanbiederspaneel heeft een eigen tabblad **Inkomsten & uitbetalingen**.
:::

# 📊 Grootboek voor aanbieders (financiële transacties)

## Inhoud
- Wat deze shortcode is
- Authenticatie & rolcontrole
- Weergegeven transactiesoorten
- Gebruik op de frontend (URL-filters)
- Paginering
- Lege toestanden
- Waar dit past in het aanbiederspaneel

## Wat deze shortcode is

`[rentiva_vendor_ledger]` toont de financiële transactiegeschiedenis van de aanbieder — credits verdiend per boeking, teruggedraaide terugbetalingen en verrichte uitbetalingen — op basis van de centrale service `Ledger`. Elke rij toont het transactietype, de bijbehorende boeking (indien van toepassing), het bedrag (opgemaakt via de valuta-instellingen van WooCommerce) en de tijdstempel. De kolom **Status** wordt weergegeven in de taal van de site.

Dit is het **transparante overzicht** achter het inkomstenbedrag van de aanbieder op het dashboard. Wanneer een klant een van de voertuigen van de aanbieder boekt en betaalt, komt hier automatisch een creditboeking binnen; de credit gaat altijd naar de aanbieder die eigenaar is van het voertuig. Wanneer de beheerder een uitbetaling verwerkt, komt hier een bijbehorende debetboeking binnen. Wanneer een boeking wordt terugbetaald, wordt een tegenboeking geschreven tegen de aanbieder wiens credit wordt teruggedraaid, zodat het grootboek nooit uit balans raakt. Een terugbetaling van een bestelling die nooit is betaald, schrijft niets totdat de bestelling is betaald (dan worden de credit en de terugbetaling samen geschreven), en de eigen voertuigen van de site schrijven geen rijen.

## Authenticatie & rolcontrole

De shortcode voert twee controles uit:

1. `is_user_logged_in()` — anonieme bezoekers krijgen een lege string.
2. De huidige gebruiker moet de rol `rentiva_vendor` hebben — gebruikers die geen aanbieder zijn, zien de melding "Toegang geweigerd. Alleen aanbieders kunnen het financiële grootboek bekijken."

De Pro-controle wordt **overgenomen van de pagina** — een gebruikelijke plaatsing is een pagina voor aanbieders, waarvoor de Pro-functie `vendor_marketplace` vereist is.

## Weergegeven transactiesoorten

| Soort | Bron | Richting |
| :--- | :--- | :--- |
| Commissie per boeking | Geschreven voor elke betaalde bestelling van de boeking (aanbetaling, restant, prijswijziging) wanneer de bestelling In behandeling is (betalen bij levering: Voltooid), naar de eigenaar van het gehuurde voertuig. Een credit waarvan de bestelling niet langer betaald is, staat **In de wacht** en telt nergens mee totdat je deze vrijgeeft | Credit (+) |
| Terugbetaling | Geschreven wanneer de bestelling wordt terugbetaald, tegen de credit die wordt teruggedraaid | Debet (−) |
| Uitbetaling | De uitbetalingsverwerking door de beheerder schrijft via `Ledger::debit()` | Debet (−) |
| Handmatige correctie | Handmatige grootboekboekingen door de beheerder (zelden) | Beide |

Het lopende saldo op het dashboard van de aanbieder is `SUM(credits) - SUM(debits)` over het grootboek van de aanbieder.

## Gebruik op de frontend

```shortcode
[rentiva_vendor_ledger]
```

Geen shortcode-attributen — de shortcode leest filters in plaats daarvan uit de querystring van de URL, waardoor elke filtercombinatie deelbaar / als bladwijzer op te slaan / te linken is vanuit een pagineringselement voor aanbieders:

| Queryparameter | Doel |
| :--- | :--- |
| `paged` | Paginanummer (server-side, standaard 1) |
| Overige filterargumenten | Type, datumbereik, boekings-ID — verwerkt binnen `Ledger::query()` |

De shortcode valideert elke queryparameter via speciale helpers `get_query_int()` / `get_query_string()`; de docblock vermeldt "complex shortcode wrappers limiting inputs securely via GET processing."

## Paginering

Server-side. De standaard paginagrootte is **15 items** per pagina; `?paged=N` gaat verder. Het pagineringselement onderaan het weergegeven raster neemt alle actieve URL-filters mee, zodat bij het navigeren naar pagina 2 het datumbereik of typefilter behouden blijft dat de gebruiker op pagina 1 had toegepast.

## Lege toestanden

| Toestand | Weergave |
| :--- | :--- |
| Aanbieder nog zonder transacties | Placeholder "Nog geen transacties" (bijv. gloednieuwe aanbieder) |
| Filter sluit alle rijen uit | "Geen transacties die aan deze filters voldoen" met een link "Wis filters" |
| Gebruiker die geen aanbieder is | Melding "Toegang geweigerd. Alleen aanbieders kunnen het financiële grootboek bekijken." |
| Uitgelogde gebruiker | Lege string (stil) |

## Waar dit past in het aanbiederspaneel

Het aanbiederspaneel bouwt zijn financiële scherm niet langer op met deze shortcode: het tabblad **Inkomsten & uitbetalingen** bevat saldokaarten, een formulier voor uitbetalingsaanvragen, een uitbetalingsgeschiedenis met bewijzen en de rekeningmutaties, beschreven in [Beheer van aanbieders](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` blijft beschikbaar als eenvoudige transactielijst voor een aangepaste aanbiederspagina.

Het equivalent aan klantzijde voor de transactiegeschiedenis is `[rentiva_payment_history]` ([referentie](./payment-history)), dat de betalingen van de klant toont in plaats van de inkomsten van de aanbieder.

## Gerelateerde architectuur

- **Service `Ledger`** (`MHMRentiva\Core\Financial\Ledger`) — de enige bron van waarheid voor transacties van aanbieders. Alle grootboekboekingen lopen via deze class, zodat het lopende saldo nooit afwijkt.
- **`CommissionBridge`** — luistert naar betalings-, voltooiings- en terugbetalingsgebeurtenissen van WooCommerce en schrijft de credit en de terugbetalingsboekingen in tegengestelde richting, zodat het audittrail in beide richtingen klopt.

## Zie ook

- [Shortcode voor boekingen van aanbieders](./vendor-bookings) — boekingsinbox aan aanbiederszijde
- [Shortcode voor betalingsgeschiedenis van klanten](./payment-history) — de tegenhanger aan klantzijde
- [Onboarding van aanbieders](/docs/vendor/onboarding) — operationele handleiding
- [Documentatie van het uitbetalingsgrootboek](/docs/vendor/payouts-ledger) — uitbetalingsproces aan beheerderszijde + boekhoudmodel


## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | De kolom Status wordt vertaald. |
| 01.12.2026 | Pro 6.7.0 | Commissie geschreven per betaalde bestelling bij In behandeling; vastgehouden credits; de shortcode maakt geen deel meer uit van het aanbiederspaneel. |
| 18.11.2026 | Pro 6.5.0 | Credit gaat naar de eigenaar van het gehuurde voertuig; terugbetalingen volgen de oorspronkelijke credit; bronnen gecorrigeerd. |