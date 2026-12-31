---
title: "Boekingenlijst voor aanbieders"
description: "Gebruikershandleiding en technische referentie voor de shortcode van de boekingeninbox aan aanbiederszijde — toont elke reservering die is gemaakt op de voertuigen van de huidige aanbieder."
sidebar_position: 28
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de shortcode `[rentiva_vendor_bookings]` — de inbox aan aanbiederszijde die elke reservering toont die klanten hebben gemaakt op de voertuigen van de huidige aanbieder. Niet bedoeld voor openbare plaatsing; het aanbiederspaneel heeft een eigen tabblad voor boekingen.
:::

# 📥 Boekingen van aanbieder (inbox in het aanbiederspaneel)

## Inhoud
- Wat deze shortcode is
- Authenticatie & rolcontrole
- Gebruik op de frontend
- Attributenreferentie
- Lege toestanden
- Plaats in het aanbiederspaneel

## Wat deze shortcode is

`[rentiva_vendor_bookings]` is een **widget voor het paneel, alleen voor aanbieders**. De huidige ingelogde gebruiker moet de rol `rentiva_vendor` hebben; anders retourneert de shortcode een lege string. De uitvoer is een lijst met `mhmrentiva_booking`-berichten waarvan de `post_author` van het onderliggende voertuig overeenkomt met de huidige gebruiker — met andere woorden: elke reservering die een klant heeft gemaakt op een auto die deze aanbieder bezit.

Dit is **niet** de lijst "mijn boekingen" aan klantzijde (daarvoor is `[rentiva_my_bookings]`). "Mijn boekingen" voor klanten leest boekingen die de **huidige gebruiker heeft gemaakt**; boekingen van aanbieders leest boekingen waarvoor de **huidige gebruiker het aanbod bezit**. Het zijn bewust twee aparte shortcodes, omdat query's aan aanbiederszijde ook de identiteit van de klant moeten tonen, terwijl query's aan klantzijde het voertuig en de aanbieder tonen.

Het aanbiederspaneel gebruikt deze shortcode niet meer (zie hieronder). Wie een aangepaste aanbiederspagina bouwt, kan deze shortcode naar behoefte op een pagina plaatsen die door Pro is afgeschermd.

## Authenticatie & rolcontrole

Twee lagen beschermen de uitvoer:

1. **Authenticatie vereist.** `requires_auth = true` in het register — niet-ingelogde bezoekers zien een melding "Auth error" via het filter `mhmrentiva_shortcode_auth_error` (standaard: "Log in om deze content te bekijken.").
2. **Rol vereist.** De handler stopt met `error => 'not_vendor'` wanneer de huidige gebruiker de rol `rentiva_vendor` niet heeft. Het template toont in dat geval niets.

De Pro-afscherming wordt **overgenomen van de pagina** — een gebruikelijke plaatsing is een pagina voor aanbieders, waarvoor de Pro-functie `vendor_marketplace` vereist is. Lite-aanbieders hebben sowieso geen toegang tot de paneelpagina.

## Gebruik op de frontend

```shortcode
[rentiva_vendor_bookings]
```

De shortcode leest slechts één attribuut, `limit`:

```shortcode
[rentiva_vendor_bookings limit="10"]
```

Het querypad:

1. Haal alle `mhmrentiva_vehicle`-ID's op die eigendom zijn van de huidige aanbieder (`post_author = $user_id`, `post_status` in `[publish, pending]`).
2. Voer een `mhmrentiva_booking`-query uit die via de meta `_mhmrentiva_vehicle_id` koppelt aan die voertuig-ID's.
3. Toon de resulterende lijst met de identiteit van de klant, het voertuig, de datums en de status.

Paginering gebeurt aan de serverzijde en leest `?paged=N` uit het verzoek.

## Attributenreferentie

| Attribuut | Standaard | Type | Doel |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Aantal boekingen dat per pagina wordt getoond. |

## Lege toestanden

| Toestand | Weergave |
| :--- | :--- |
| Aanbieder zonder eigen voertuigen | Lege lijst met hint "nog geen aanbod" |
| Aanbieder met voertuigen maar zonder boekingen | Lege lijst met hint "nog geen boekingen" |
| Gebruiker die geen aanbieder is | Lege string (stil) |
| Uitgelogde gebruiker | Authenticatiefoutmelding (gefilterd via `mhmrentiva_shortcode_auth_error`) |

## Plaats in het aanbiederspaneel

Het aanbiederspaneel bouwt het tabblad **Boekingen** niet meer op met deze shortcode: het paneel heeft een eigen tabblad voor boekingen (Alle, Aankomend, Afgelopen, Geannuleerd, een pagina **Details** per boeking), beschreven in [Aanbiedersbeheer](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` blijft beschikbaar als eenvoudige lijst voor een aangepaste pagina voor ingelogde aanbieders.

Het equivalent aan klantzijde is `[rentiva_my_bookings]` ([referentie](./my-bookings)) — die werkt op de meta `_mhmrentiva_customer_user_id`, deze werkt op de auteur van het voertuig.

## Zie ook

- [Shortcode voor het aanbiedersgrootboek](./vendor-ledger) — lijst met financiële transacties van de aanbieder
- [Aanmeldformulier voor aanbieders](./vendor-apply) — onboarding
- [Openbaar profiel van de aanbieder](./vendor-profile) — de openbare vertrouwenspagina
- [Shortcode "mijn boekingen" voor klanten](./my-bookings) — de tegenhanger aan klantzijde (ander querypad)
- [Onboarding van aanbieders](/docs/vendor/onboarding) — operationele handleiding
