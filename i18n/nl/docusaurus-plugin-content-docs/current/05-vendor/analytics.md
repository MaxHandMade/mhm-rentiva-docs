---
id: analytics
title: "Analytics voor aanbieders"
sidebar_label: "Analytics"
sidebar_position: 20
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina documenteert een functionaliteit van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of verkrijg Pro via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
MHM Rentiva biedt aanbieders realtime Business Intelligence. Dit document legt de berekeningen van de KPI-kaarten, de trendanalyse en de strategieën voor data-aggregatie op databaseniveau uit.
:::

# 📊 Analytics- en rapportagesysteem

De **enige bron van waarheid** voor financiële analytics is de Ledger-tabel. Operationele analytics worden dynamisch berekend op basis van boekingsstatussen.

---

## 🏗️ 1. Strategie voor data-aggregatie (`AnalyticsService`)

`AnalyticsService` werkt op de Ledger-tabel met de filters `status = 'cleared'` en `vendor_id`.

### Financiële statistieken
- **Netto-omzet:** De som van de `commission_credit`-boekingen (positief) en `commission_refund`-boekingen (negatief) binnen een bepaald datumbereik.
- **Gemiddelde boekingswaarde (ABV):** De totale netto-omzet gedeeld door het aantal unieke `booking_id`-waarden.

### Operationele statistieken
- **Bezettingsgraad:** `(Rented Days / Total Available Days) * 100`.
- **Annuleringspercentage:** `(Cancelled Bookings / Total Requests) * 100`.

---

## 📉 2. Groei- en trendanalyse

Het systeem berekent groeipercentages door het geselecteerde datumbereik te vergelijken met de voorgaande, gelijkwaardige periode.

### Rekenmodel
`Growth = ((Current Period - Previous Period) / Previous Period) * 100`

**Technische details:**
- **Venster-spiegeling:** Als de laatste 7 dagen zijn geselecteerd, worden de 7 dagen daarvoor (zonder overlap) als basislijn gebruikt.
- **Bescherming tegen deling door nul:** Als de omzet in de vorige periode 0 is, geeft het groeipercentage `NULL` terug in plaats van `0%`. Dit wordt in de interface weergegeven als "—".

---

## 📈 3. Datastructuur van sparklines

De methode `get_sparkline_data()` wordt gebruikt voor de trendgrafieken op het dashboard.

- **Aanvullen:** Datums zonder activiteit die leeg uit de database terugkomen, worden aan de PHP-kant automatisch aangevuld met `0.0`.
- **UTC-normalisatie:** Alle datumgroeperingen gebruiken de MySQL-functie `DATE()` op basis van UTC om tijdzoneverschuiving te voorkomen.

---

## ⚡ 4. Prestaties en caching (`MetricCacheManager`)

Analyticsgegevens vereisen zware SQL-query's, daarom wordt een cachingmechanisme met meerdere lagen gebruikt.

| Laag | Duur | Ongeldig maken |
|---|---|---|
| **Transients** | 15 minuten | Nieuwe boeking, betalingsbevestiging of statuswijziging. |
| **Object Cache** | Per sessie | Geen nieuwe query bij het wisselen tussen dashboardtabs. |
| **Omzeilen** | — | De cache is uitgeschakeld bij zoekopdrachten met een aangepast datumbereik. |

---

## ⚙️ 5. Technische API-referentie

### Omzetberekening
```php
// AnalyticsService::get_revenue_period($vendor_id, $from_ts, $to_ts)
// PostgreSQL/MySQL compatible UTC normalization.
```

### Prestaties per voertuig
```php
// AnalyticsService::get_vehicle_performance($vehicle_id, $from_ts, $to_ts)
// Returns occupancy and revenue report for a specific vehicle.
```

## Samenvatting van deze sectie
- Alleen `cleared`-ledgerboekingen worden als basis voor financiële rapporten gebruikt; credits die `pending` of `held` zijn (de bestelling is niet langer betaald) worden niet meegeteld.
- Groeipercentages worden berekend met een lineair tijdverschuivingsalgoritme.
- `MetricCacheManager` minimaliseert de databasebelasting.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Ledger-gebaseerde analytics en groeiformules gedocumenteerd. |
