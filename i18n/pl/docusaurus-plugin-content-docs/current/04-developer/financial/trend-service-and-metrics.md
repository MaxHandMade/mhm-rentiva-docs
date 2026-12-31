---
id: trend-service-and-metrics
title: "TrendService i infrastruktura metryk"
sidebar_label: "TrendService i metryki"
sidebar_position: 14
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje możliwość dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona wyjaśnia, jak obliczane są wskaźniki wzrostu, dane trendów i okresowe metryki wyświetlane w kokpicie. `TrendService` pełni rolę „inteligencji analitycznej” systemu.
:::

# 📈 TrendService i infrastruktura metryk

`TrendService` to centralny silnik, który analizuje dynamiczne metryki (rezerwacje, wiadomości, odbiory itp.) w określonych oknach czasowych.

---

## 🏗️ Architektura

System zapewnia rozszerzalną strukturę metryk:
1.  **MetricRegistry:** Każda metryka (np. `total_bookings`) jest rejestrowana w systemie jako klasa zawierająca własną logikę obliczeń.
2.  **TrendService:** Korzysta z zarejestrowanych metryk, aby porównać „Poprzedni tydzień” z „Ten tydzień”.
3.  **TrendMath:** Przekształca wyniki porównania w informacje o procentowym (%) wzroście i kierunku (wzrost/spadek).

---

## 🔄 Przepływ obliczania metryk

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

## ⏱️ Okna czasowe (windowing)

`TrendService` używa dwóch **7-dniowych** okien do analizy porównawczej:
-   **Bieżący okres:** ostatnie 7 dni (włącznie z dzisiejszym).
-   **Poprzedni okres:** 7 dni wcześniej (od 14 dni temu do 7 dni temu).

Dzięki temu użytkownicy otrzymują dane takie jak „X% wzrostu/spadku w porównaniu z poprzednim tygodniem”.

---

## 📋 Dostępne typy metryk

| Klucz metryki | Kontekst | Opis |
| :--- | :--- | :--- |
| `total_bookings` | `customer` | Łączna liczba rezerwacji użytkownika oraz liczba rezerwacji z ostatniego okresu. |
| `upcoming_pickups`| `customer` | Liczba odbiorów pojazdów w ciągu najbliższych 7 dni. |
| `unread_messages` | `customer` | Trend nieprzeczytanych wiadomości otrzymanych od sprzedawców. |
| `net_revenue` | `vendor` | Trend wzrostu zarobków sprzedawcy (na podstawie księgi rozliczeń). |

---

## ⚡ Wydajność i pamięć podręczna

Obliczanie metryk może generować obciążenie `WP_Query` w dużych bazach danych. Dzięki `MetricCacheManager`:
-   Obliczone trendy są przechowywane jako transienty przez **1 godzinę**.
-   Klucze pamięci podręcznej opierają się na `context`, `metric` i `subject_id` (ID/e-mail użytkownika).
-   Gdy pojawi się nowa rezerwacja lub wiadomość, odpowiednia pamięć podręczna jest automatycznie unieważniana.

## Podsumowanie sekcji
-   Trendy zawsze opierają się na **porównaniu 7-dniowym**.
-   Nowe typy metryk można łatwo dodać za pomocą `MetricRegistry`.
-   Wszystkie dane są udostępniane przez zwirtualizowaną **warstwę pamięci podręcznej**.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Strona napisana od nowa, aby odzwierciedlić architekturę TrendService i MetricRegistry. |
