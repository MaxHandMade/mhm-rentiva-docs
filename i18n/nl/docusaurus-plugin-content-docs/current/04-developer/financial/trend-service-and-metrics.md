---
id: trend-service-and-metrics
title: "TrendService en metrische infrastructuur"
sidebar_label: "TrendService & metrics"
sidebar_position: 14
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een mogelijkheid van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina legt uit hoe groeipercentages, trendgegevens en periodieke metrics die op het dashboard worden weergegeven, worden berekend. `TrendService` fungeert als de "analytische intelligentie" van het systeem.
:::

# 📈 TrendService en metrische infrastructuur

`TrendService` is een centrale engine die dynamische metrics (boekingen, berichten, ophaalmomenten enz.) binnen specifieke tijdvensters analyseert.

---

## 🏗️ Architectuur

Het systeem biedt een uitbreidbare metrische structuur:
1.  **MetricRegistry:** Elke metric (bijv. `total_bookings`) wordt in het systeem geregistreerd als een klasse met een eigen berekeningslogica.
2.  **TrendService:** Gebruikt geregistreerde metrics om "Vorige week" te vergelijken met "Deze week".
3.  **TrendMath:** Zet vergelijkingsresultaten om in procentuele (%) groei en richting (omhoog/omlaag).

---

## 🔄 Berekeningsflow van metrics

```mermaid
graph LR
    A[Dashboard Request] --> B[TrendService::get_trend]
    B --> C{Cache Check?}
    C -- Hit --> D[Return Cached Data]
    C -- Miss --> E[MetricRegistry::get]
    
    E --> F[7-Day Window: Current]
    E --> G[14-7 Day Window: Previous]
    
    F & G --> H[TrendMath::calculate]
    H --> I[Growth % & Direction]
    I --> J[JSON Response]
```

---

## ⏱️ Tijdvensters (windowing)

`TrendService` gebruikt twee vensters van **7 dagen** voor vergelijkende analyse:
-   **Huidige periode:** De afgelopen 7 dagen (inclusief vandaag).
-   **Vorige periode:** De 7 dagen daarvoor (van 14 dagen geleden tot 7 dagen geleden).

Zo krijgen gebruikers gegevens als "X% groei/daling ten opzichte van vorige week".

---

## 📋 Beschikbare typen metrics

| Metric-sleutel | Context | Beschrijving |
| :--- | :--- | :--- |
| `total_bookings` | `customer` | Totaal aantal boekingen van de gebruiker en aantal boekingen in de recente periode. |
| `upcoming_pickups`| `customer` | Aantal keren dat een voertuig wordt opgehaald in de komende 7 dagen. |
| `unread_messages` | `customer` | Trend van ongelezen berichten ontvangen van aanbieders. |
| `net_revenue` | `vendor` | Groeitrend van de inkomsten van de aanbieder (op basis van het grootboek). |

---

## ⚡ Prestaties en caching

Metrische berekeningen kunnen bij grote databases `WP_Query`-belasting veroorzaken. Dankzij `MetricCacheManager`:
-   Worden berekende trends **1 uur** lang als transients opgeslagen.
-   Zijn cachesleutels gebaseerd op `context`, `metric` en `subject_id` (gebruikers-ID/e-mail).
-   Wordt de betreffende cache automatisch ongeldig gemaakt zodra er een nieuwe boeking of een nieuw bericht binnenkomt.

## Samenvatting van deze sectie
-   Trends werken altijd op basis van een **vergelijking over 7 dagen**.
-   Nieuwe typen metrics kun je eenvoudig toevoegen via `MetricRegistry`.
-   Alle gegevens worden geleverd via een gevirtualiseerde **cachelaag**.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina volledig herschreven om de architectuur van TrendService en MetricRegistry weer te geven. |
