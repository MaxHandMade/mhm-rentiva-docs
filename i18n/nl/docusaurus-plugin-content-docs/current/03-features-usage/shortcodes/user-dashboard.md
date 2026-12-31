---
title: "Master account-dashboard (buiten gebruik)"
description: "De shortcode, het blok en de Elementor-widget voor het klantendashboard zijn in MHM Rentiva 6.2.0 buiten gebruik gesteld; klanten gebruiken de pagina Mijn account."
sidebar_position: 13
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::warning Buiten gebruik gesteld in 6.2.0
Het aparte klantendashboard is buiten gebruik gesteld. De startpagina van een klant is de pagina **Mijn account** (de accountpagina van WooCommerce), waar boekingen, favorieten en betalingen worden weergegeven. Verwijder `[rentiva_user_dashboard]`, het bijbehorende blok of de bijbehorende Elementor-widget van je pagina's.
:::

# 🚗 Master account-dashboard (buiten gebruik)

## Inhoud
- Wat de shortcode nu toont
- Waar klanten nu naartoe gaan
- Notities voor ontwikkelaars

## Wat de shortcode nu toont

De shortcode is nog steeds geregistreerd, dus een pagina die de shortcode bevat, gaat niet stuk:

```shortcode
[rentiva_user_dashboard]
```

Sinds MHM Rentiva 6.2.0 tonen de shortcode, het blok **Master Account Dashboard** en de Elementor-widget geen dashboard meer:

| Wie de pagina bekijkt | Wat diegene ziet |
| :--- | :--- |
| Ingelogde klant | Eén regel die meldt dat het account is verplaatst, en een link **Naar mijn account** naar de pagina Mijn account. |
| Bezoeker (niet ingelogd) | Dezelfde regel en link **Naar mijn account** als een klant. |
| Beheerder | Dezelfde regel en link, plus een melding dat dit dashboard verouderd is en van de pagina verwijderd moet worden. Alleen beheerders zien de melding. |

- Het blok en de Elementor-widget zijn verborgen in de editors, dus je kunt ze niet meer aan nieuwe pagina's toevoegen.
- **MHM Rentiva > Shortcodepagina's** biedt niet meer aan om deze pagina aan te maken.
- Op een pagina met de slug `panel` worden bezoekers en ingelogde gebruikers die geen beheerder zijn doorgestuurd naar Mijn account; beheerders kunnen de pagina nog steeds openen.
- De shortcode heeft geen parameters.
- **Bezoekers die niet zijn ingelogd** zien nu dezelfde regel "Je account is verplaatst" en de link **Naar mijn account** als klanten (eerder zagen ze een lege pagina). Alleen de eigen `/panel/`-pagina van de plugin stuurt een bezoeker door: die verwijst door naar de pagina Mijn account, waar het inlogformulier staat.

## Waar klanten nu naartoe gaan

Gebruik de pagina **Mijn account**. De onderdelen ervan worden hier beschreven:

- [Mijn boekingen](./my-bookings)
- [Mijn favorieten](./my-favorites)
- [Betalingsgeschiedenis](./payment-history)

## Notities voor ontwikkelaars

- **HTML-structuur:** De melding staat in `.mhm-rentiva-retired-dashboard`; de beheerdersmelding is `.mhm-rentiva-retired-dashboard__admin`.
- **Filter:** `mhmrentiva_retired_dashboard_notice` filtert de uitgevoerde markup (`$html`, `$role` = `customer` of `admin`).
- **Verwijderd in 6.2.0:** de klassen van het klantendashboard (`CustomerDashboard`, `DashboardConfig`, `DashboardContext`, `DashboardDataProvider`, `DashboardNavigation`) en de `mhmrentiva_dashboard_*`-hooks. Zie het [releasebericht van 6.2.0](/blog/rentiva-v6.2.0-release).

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 18.11.2026 | 6.4.0 | Bezoekers zien nu de regel "account is verplaatst" in plaats van een lege pagina. |
| 11.10.2026 | 6.2.0 | Pagina herschreven: het klantendashboard is buiten gebruik gesteld; klanten gebruiken Mijn account. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
