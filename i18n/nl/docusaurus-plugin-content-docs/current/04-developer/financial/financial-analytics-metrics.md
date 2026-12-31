---
id: financial-analytics-metrics
title: "Financiële en analysestatistieken"
sidebar_label: "Analysestatistieken"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de logica en gegevensbronnen achter de financiële en operationele statistieken die door `AnalyticsService` worden berekend.
:::

# 📊 Analyse- en financiële statistieken

MHM Rentiva gebruikt de tabel `mhmrentiva_ledger` uitsluitend als **Single Source of Truth** voor financiële statistieken. Operationele statistieken (bezettingsgraad enz.) worden gecombineerd met boekingsmetadata.

## 🛠️ Kernprincipes

- **Alleen het grootboek als waarheid:** Omzetberekeningen komen altijd uit de Ledger-tabel, nooit uit de Order-tabel.
- **UTC-normalisatie:** Alle tijdvensters worden genormaliseerd naar UTC en gebruiken niet-overlappende perioden.
- **Opschoning:** Statistiekquery's bevatten altijd de filters `status = 'cleared'` en `type IN ('commission_credit', 'commission_refund')`.

---

## 📈 Financiële statistieken

Belangrijke financiële indicatoren die door het systeem worden berekend:

| Statistiek | Methode | Berekeningslogica |
| :--- | :--- | :--- |
| **Netto-omzet** | `get_revenue_period()` | `Sum(commission_credit) - Sum(commission_refund)` |
| **Groeipercentage** | `get_growth_rate()` | `((Current - Previous) / Previous) * 100` |
| **Gem. boeking** | `get_avg_booking_value()` | `Total_Net / Unique_Booking_Count` |
| **Sparkline** | `get_sparkline_data()` | Saldopunten genormaliseerd per dag. |

---

## ⚙️ Operationele statistieken

Statistieken die worden gebruikt voor prestatieanalyse per voertuig en per aanbieder:

### 1. Bezettingsgraad
Berekend via de methode `get_vehicle_performance()`. De verhouding tussen het aantal dagen dat het voertuig geboekt was (completed, confirmed, in_progress) en het totale aantal dagen in het opgegeven tijdvenster.

### 2. Annuleringspercentage
Het percentage `cancelled`- en `refunded`-records binnen het totale aantal boekingen.

---

## 🔄 Berekeningsstroom van statistieken

```mermaid
graph TD
    A[Ledger Filters: cleared + audited] --> B[get_revenue_period]
    B --> C[get_growth_rate]
    B --> D[get_sparkline_data]
    C --> E[Dashboard KPI: Revenue, Growth, Sparkline]
    D --> E
    
    F[Booking Meta: active_dates] --> G[get_vehicle_performance]
    G --> H[Occupancy vs Cancellation Rate]
```

---

## 🛡️ Belangrijke details

- **NULL vs 0.0:** Als de vorige periode geen gegevens bevat, geeft `get_growth_rate()` als resultaat `NULL`. Zo wordt in financiële rapportages onderscheid gemaakt tussen "geen verandering" (0.0) en "onvoldoende gegevens" (NULL).
- **Aanvullen van sparklines:** Voor dagen zonder activiteit voegt het systeem automatisch `0.0` in, zodat grafieken geen gaten hebben.
- **Bankiersveilige afronding:** `PHP_ROUND_HALF_UP` wordt gebruikt voor alle percentageberekeningen om de financiële nauwkeurigheid te behouden.

## Samenvatting van deze sectie
- Financiële statistieken zijn uitsluitend gebaseerd op de **Ledger**-tabel.
- Operationele statistieken worden beschermd door tijdvenstercontroles (Window Intersection).
- Alle gegevens worden op basis van UTC en consistent (idempotent) geproduceerd.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt naar de Ledger- en operationele statistiekenstructuur van AnalyticsService. |
