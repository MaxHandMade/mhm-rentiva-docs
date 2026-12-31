---
id: analytics
title: "Analityka sprzedawcy"
sidebar_label: "Analityka"
sidebar_position: 20
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
MHM Rentiva zapewnia sprzedawcom analitykę biznesową (Business Intelligence) w czasie rzeczywistym. Ten dokument wyjaśnia obliczenia kart KPI, analizę trendów oraz strategie agregacji danych na poziomie bazy danych.
:::

# 📊 System analityki i raportowania

**Jedynym źródłem prawdy** dla analityki finansowej jest tabela Ledger (księga). Analityka operacyjna jest obliczana dynamicznie na podstawie statusów rezerwacji.

---

## 🏗️ 1. Strategia agregacji danych (`AnalyticsService`)

`AnalyticsService` działa na tabeli Ledger, korzystając z filtrów `status = 'cleared'` i `vendor_id`.

### Wskaźniki finansowe
- **Przychód netto:** Suma wpisów `commission_credit` (dodatnich) i `commission_refund` (ujemnych) w danym zakresie dat.
- **Średnia wartość rezerwacji (ABV):** Łączny przychód netto podzielony przez liczbę unikalnych wartości `booking_id`.

### Wskaźniki operacyjne
- **Wskaźnik obłożenia:** `(Rented Days / Total Available Days) * 100`.
- **Wskaźnik anulowań:** `(Cancelled Bookings / Total Requests) * 100`.

---

## 📉 2. Analiza wzrostu i trendów

System oblicza tempo wzrostu, porównując wybrany zakres dat z poprzednim równoważnym okresem.

### Model obliczeń
`Growth = ((Current Period - Previous Period) / Previous Period) * 100`

**Szczegóły techniczne:**
- **Lustrzane okno czasowe:** Jeśli wybrano ostatnie 7 dni, jako punkt odniesienia używane jest poprzednie 7 dni (bez nakładania się).
- **Ochrona przed dzieleniem przez zero:** Jeśli przychód z poprzedniego okresu wynosi 0, tempo wzrostu zwraca `NULL` zamiast `0%`. W interfejsie jest to wyświetlane jako „—”.

---

## 📈 3. Struktura danych wykresów sparkline

Metoda `get_sparkline_data()` jest używana do wykresów trendów w kokpicie.

- **Uzupełnianie luk:** Daty bez aktywności, dla których baza danych zwraca pusty wynik, są automatycznie wypełniane wartością `0.0` po stronie PHP.
- **Normalizacja UTC:** Wszystkie grupowania dat korzystają z funkcji MySQL `DATE()` w strefie UTC, aby zapobiec przesunięciom stref czasowych.

---

## ⚡ 4. Wydajność i buforowanie (`MetricCacheManager`)

Dane analityczne wymagają kosztownych zapytań SQL, dlatego stosowany jest wielowarstwowy mechanizm buforowania.

| Warstwa | Czas trwania | Unieważnienie |
|---|---|---|
| **Transients** | 15 minut | Nowa rezerwacja, potwierdzenie płatności lub zmiana statusu. |
| **Object Cache** | Na sesję | Brak ponownych zapytań przy przełączaniu kart kokpitu. |
| **Pominięcie** | — | Bufor jest wyłączony dla wyszukiwań z niestandardowym zakresem dat. |

---

## ⚙️ 5. Dokumentacja techniczna API

### Obliczanie przychodu
```php
// AnalyticsService::get_revenue_period($vendor_id, $from_ts, $to_ts)
// PostgreSQL/MySQL compatible UTC normalization.
```

### Wydajność poszczególnych pojazdów
```php
// AnalyticsService::get_vehicle_performance($vehicle_id, $from_ts, $to_ts)
// Returns occupancy and revenue report for a specific vehicle.
```

## Podsumowanie sekcji
- Podstawą raportów finansowych są wyłącznie wpisy księgi `cleared`; uznania o statusie `pending` lub `held` (zamówienie przestało być opłacone) nie są uwzględniane.
- Tempo wzrostu jest obliczane za pomocą algorytmu liniowego przesunięcia w czasie.
- `MetricCacheManager` minimalizuje obciążenie bazy danych.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Udokumentowano analitykę opartą na księdze oraz wzory wzrostu. |
