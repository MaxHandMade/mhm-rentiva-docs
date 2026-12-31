---
id: financial-analytics-metrics
title: "Metryki finansowe i analityczne"
sidebar_label: "Metryki analityczne"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje logikę i źródła danych stojące za metrykami finansowymi i operacyjnymi obliczanymi przez `AnalyticsService`.
:::

# 📊 Metryki analityczne i finansowe

MHM Rentiva używa tabeli `mhmrentiva_ledger` wyłącznie jako **jedynego źródła prawdy** (Single Source of Truth) dla metryk finansowych. Metryki operacyjne (wskaźnik obłożenia itp.) są łączone z metadanymi rezerwacji.

## 🛠️ Podstawowe zasady

- **Prawda tylko z księgi (Ledger):** Obliczenia przychodu zawsze pochodzą z tabeli Ledger, nigdy z tabeli zamówień.
- **Normalizacja do UTC:** Wszystkie okna czasowe są normalizowane do UTC i używają nienakładających się okresów.
- **Oczyszczanie danych:** Zapytania o metryki zawsze zawierają filtry `status = 'cleared'` i `type IN ('commission_credit', 'commission_refund')`.

---

## 📈 Metryki finansowe

Kluczowe wskaźniki finansowe obliczane przez system:

| Metryka | Metoda | Logika obliczeń |
| :--- | :--- | :--- |
| **Przychód netto** | `get_revenue_period()` | `Sum(commission_credit) - Sum(commission_refund)` |
| **Tempo wzrostu** | `get_growth_rate()` | `((Current - Previous) / Previous) * 100` |
| **Śr. rezerwacja** | `get_avg_booking_value()` | `Total_Net / Unique_Booking_Count` |
| **Sparkline** | `get_sparkline_data()` | Punkty salda normalizowane w ujęciu dziennym. |

---

## ⚙️ Metryki operacyjne

Metryki używane do analizy wyników w podziale na pojazdy i sprzedawców:

### 1. Wskaźnik obłożenia
Obliczany za pomocą metody `get_vehicle_performance()`. Stosunek liczby dni, w których pojazd był zarezerwowany (completed, confirmed, in_progress), do łącznej liczby dni w określonym oknie czasowym.

### 2. Wskaźnik anulowań
Procentowy udział rekordów `cancelled` i `refunded` we wszystkich rezerwacjach.

---

## 🔄 Przebieg obliczania metryk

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

## 🛡️ Kluczowe szczegóły

- **NULL a 0.0:** W `get_growth_rate()`, jeśli poprzedni okres nie zawiera żadnych danych, wynikiem jest `NULL`. Pozwala to odróżnić w raportach finansowych stan „bez zmian” (0.0) od „niewystarczających danych” (NULL).
- **Uzupełnianie luk w sparkline:** Dla dni bez aktywności system automatycznie wstawia `0.0`, aby wykresy nie miały przerw.
- **Bezpieczne zaokrąglanie bankowe:** `PHP_ROUND_HALF_UP` jest używane we wszystkich obliczeniach procentowych, aby zachować precyzję finansową.

## Podsumowanie sekcji
- Metryki finansowe opierają się wyłącznie na tabeli **Ledger**.
- Metryki operacyjne są chronione zabezpieczeniami okna czasowego (Window Intersection).
- Wszystkie dane są generowane w oparciu o UTC i w sposób spójny (idempotentny).

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała strukturę metryk Ledger i operacyjnych w AnalyticsService. |
