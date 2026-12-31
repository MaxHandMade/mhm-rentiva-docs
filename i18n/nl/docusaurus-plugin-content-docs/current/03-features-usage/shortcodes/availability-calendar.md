---
title: "Beschikbaarheidskalender"
description: "Gebruikershandleiding en technische referentie voor de module Beschikbaarheidskalender."
sidebar_position: 6
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Beschikbaarheidskalender als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Beschikbaarheidskalender

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Beschikbaarheidskalender is ontworpen om de beschikbaarheid voor **boekingen** te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-availability-calendar.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_availability_calendar vehicle_id=""]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Availability Calendar"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Bepaalt het **functie**filtergedrag van de module. |
| `show_pricing` | `apply_filters(mhmrentiva_availability_calendar_show_pricing` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_button` | `apply_filters(` | Bepaalt het **algemene** weergavegedrag van de module. |
| `theme` | `apply_filters(mhmrentiva_availability_calendar_theme` | Bepaalt het **algemene** weergavegedrag van de module. |
| `months_ahead` | `apply_filters(mhmrentiva_availability_calendar_months_ahead` | Bepaalt het **algemene** weergavegedrag van de module. |
| `months_to_show` | `apply_filters(mhmrentiva_availability_calendar_months_to_show` | Bepaalt het **algemene** weergavegedrag van de module. |
| `start_month` | `(empty)` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_weekends` | `apply_filters(mhmrentiva_availability_calendar_show_weekends` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_past_dates` | `apply_filters(mhmrentiva_availability_calendar_show_past_dates` | Bepaalt het **algemene** weergavegedrag van de module. |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |


## Functies

### 📱 Responsive ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## De kalender lezen

| Dag | Betekenis |
| :--- | :--- |
| Beschikbaar | De hele dag vrij. |
| Gedeeltelijk beschikbaar | Op die dag eindigt of begint een boeking. Een inleverdag toont "11:00 →" (inlevertijd plus de buffertijd, naar boven afgerond op het halve uur); een ophaaldag toont "→ 09:00" (ophaaltijd min de buffertijd, naar beneden afgerond). De cel is half gekleurd; op een telefoon wordt de korte tijd getoond. |
| Geboekt | Bezet door een boeking. |
| Gesloten (doorgestreept) | Je hebt de dag handmatig gesloten. Deze wordt niet langer als "Geboekt" getoond. |

De legenda onder de kalender toont Beschikbaar, Gedeeltelijk beschikbaar, Geboekt, Gesloten en Verleden.

Als een klant een inleverdag als startdag kiest, verschuift de ophaaltijd naar die tijd, meldt het paneel dit ("Op ... is het voertuig vrij vanaf ...; de tijd is daarop ingesteld.") en neemt de boekingslink de tijd mee. Een dag gemarkeerd met "→ 09:00" kan alleen een inleverdag zijn; als de gekozen inlevertijd later is dan dat, geeft de kalender een waarschuwing ("Op ... is het voertuig vrij tot ... Kies een eerdere inleverdag.").

### "Voertuig niet gevonden."
Als `vehicle_id` van de shortcode verwijst naar een voertuig dat niet meer bestaat of niet gehuurd kan worden, toont de kalender **Voertuig niet gevonden.** Controleer de ID in de shortcode.

:::info Paginacache na updaten naar 6.4.0
Leeg na het updaten je paginacache (van je host, LiteSpeed Cache, WP Rocket enzovoort). Een pagina die onder 6.3.x is gecachet, behoudt de oude markup van het boekingsformulier en de kalender, en de nieuwe scripts kunnen daarop niet worden uitgevoerd. De eigen korte cache van MHM Rentiva ververst zichzelf. Zie [Prestaties & cache](../../06-faq/performance-cache.md).
:::

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-availability-calendar-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Beschikbaarheidskalender is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 18.11.2026 | 6.4.0 | Gedeeltelijk beschikbare en gesloten dagen, tijdhints, "Voertuig niet gevonden." en opmerking over paginacache. |
| 11.10.2026 | 6.2.0 | `show_seasonal_prices`, `show_discounts`, `start_date` en `integrate_pricing` verwijderd: 6.2.0 leest deze niet meer. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
