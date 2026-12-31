---
id: dashboard-widgets
title: "Architektura widżetów kokpitu (UI i analityka)"
sidebar_label: "Widżety kokpitu"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje architekturę kart KPI, widżetów i komponentów analitycznych używanych zarówno w panelu administracyjnym WordPressa, jak i w panelach użytkowników na froncie.
:::

# Architektura widżetów kokpitu

W dokumentacji MHM Rentiva „widżet” oznacza niezależny blok interfejsu, który wizualizuje dane i umożliwia interakcje. Bloki te działają w dwóch głównych warstwach: **Frontend (Elementor)** i **Admin (własne tabele list)**.

---

## 1. Warstwa widżetów frontendu (Elementor)

Wszystkie komponenty wizualne w panelach na froncie (klienta/sprzedawcy) są zarządzane przez klasę `ElementorIntegration`.

### Podstawowe widżety KPI
Wszystkie karty KPI pobierają dane asynchronicznie za pomocą `TrendService`:
- **Widżet Moje rezerwacje:** pokazuje liczbę aktywnych rezerwacji i trendy wzrostu.
- **Widżet Historia płatności:** przedstawia zarobki sprzedawcy i historię płatności w formie tabeli.
- **Widżet Moje wiadomości:** odzwierciedla liczbę nieprzeczytanych wiadomości w czasie rzeczywistym.

---

## 2. Warstwa widżetów panelu administracyjnego

Widżety w panelu administracyjnym są zarządzane przez klasy `DashboardPage.php`, `Reports.php`, `Messages.php` i `RevenueReport.php`.

### Widżet statystyk (Stats)
- **Wygląd:** układ siatki 2×2 z ikonami i kolorami za pomocą wbudowanego CSS.
- **Pamięć podręczna:** prefiks klucza pamięci podręcznej `mhmrentiva_dashboard_stats` (poprawiony w v4.23.0; poprzedni, błędny prefiks: `mhm_dashboard_stats`).
- **Plik:** `Reports.php`

### Wykres przychodów
- **Format daty:** zlokalizowane daty za pomocą `date_i18n(get_option('date_format'))`.
- **Zbiór danych anulowań:** anulowane rezerwacje są pokazywane osobno czerwoną przerywaną linią.
- **Strefa czasowa:** używa `wp_date('Y-m-01')` zamiast `gmdate('Y-m-01')` (dla dat przychodów miesięcznych).
- **Pliki:** `RevenueReport.php` + `reports-charts.js`

### Nadchodzące operacje
- **Wyświetlanie godziny:** `start_date + start_time` są łączone i wyświetlane (naprawiono wcześniejszy błąd 00:00).
- **Wyświetlany identyfikator:** ID zamówienia WC wyświetlane za pomocą `mhmrentiva_get_display_id()` z klikalnym linkiem.
- **Plik:** `Reports.php`

### Ostatnie rezerwacje
- **Wyświetlanie ID:** zgodność z ID zamówień WC dzięki `mhmrentiva_get_display_id()`.
- **Pliki:** `recent-bookings.php` + `transfer-widget.php`

### Widżet wiadomości
- **Wygląd:** samodzielny wbudowany CSS, plakietka nieprzeczytanych wiadomości, inicjały w awatarze i format „x czasu temu”.
- **Plik:** `Messages.php`

### Okno podręczne kalendarza
- **Wyświetlanie godziny:** pola `_mhmrentiva_start_time`/`_mhmrentiva_end_time` za pomocą `get_post_meta()` (zamiast SQL JOIN).
- **Plik:** `BookingColumns.php`

### Tabela listy wypłat (`PayoutListTable.php`)
Centralna tabela operacji finansowych, zawierająca:
- **Kolumny analityczne:** bieżące saldo, wnioskowana kwota i status transakcji.
- **Działania zbiorcze:** zbiorcze zatwierdzanie oczekujących płatności jednym kliknięciem.
- **Zgodność z bankiem:** aktualizuje statusy transakcji (Potwierdzona / Nieudana) w czasie rzeczywistym z warstwy Processor.

---

## 3. Kontrola dostępu do widżetów Lite / Pro

Żaden widżet kokpitu administracyjnego nie jest zarezerwowany dla wersji Pro:

| Widżet | Dostęp | Zabezpieczenie |
|---|---|---|
| Widżet statystyk | Lite + Pro | — |
| Ostatnie rezerwacje | Lite + Pro | — |
| Wykres przychodów | Lite + Pro | — |
| Nadchodzące operacje | Lite + Pro | — |
| Szybkie działania Pro (Raporty, Sprzedawcy, Wiadomości, Eksport) | Pro | każde na podstawie własnej funkcji licencji, za pomocą filtra `mhmrentiva_dashboard_quick_actions` |

---

## 4. Obsługa strefy czasowej i dat

Od wersji v4.23.0 wszystkie widżety kokpitu używają strefy czasowej WordPressa:

| Poprzednio (błędnie) | Obecnie (poprawnie) | Opis |
|---|---|---|
| `time()` | `current_time('timestamp')` | Obliczenia odliczania |
| `strtotime('today')` | `strtotime(wp_date('Y-m-d'))` | Początek dnia |
| `gmdate('Y-m-01')` | `wp_date('Y-m-01')` | Daty przychodów miesięcznych |

**Pliki:** `DashboardPage.php`, `upcoming-operations.php`, `Reports.php`

---

## 5. Synchronizacja statusów

Wywołania `update_post_meta` nie uruchamiają haka `save_post`. Dodano dodatkowe haki, aby kokpit poprawnie odzwierciedlał status:
- `updated_post_meta` — gdy zmieniają się istniejące metadane
- `added_post_meta` — gdy dodawane są nowe metadane

**Plik:** `DashboardPage.php`

---

## 6. Integracja z WooCommerce

- **Zdjęcie pojazdu w e-mailu:** filtr `woocommerce_order_item_thumbnail` dodaje zdjęcie pojazdu do e-maili zamówień WC.
- **Plik:** `WooCommerceBridge.php`

---

## 7. Przepływ danych i wydajność

Widżety używają warstwy **Tier-1 Cache**, aby zminimalizować obciążenie bazy danych:

```mermaid
graph TD
    A[Widget Render] --> B{Cache Hit?}
    B -- Yes --> C[Fast Render]
    B -- No --> D[TrendService::get_trend]
    D --> E[WP_Query / Ledger Sum]
    E --> F[Save to Cache - 1 Hour]
    F --> C
```

---

## 8. Zasady bezpieczeństwa

- **Izolacja danych:** sprzedawca widzi wyłącznie własne dane (dopasowanie `post_author`).
- **Sprawdzanie uprawnień:** przycisk zbiorczego zatwierdzania w `PayoutListTable` jest widoczny tylko dla użytkowników z uprawnieniem `mhmrentiva_approve_payout`.
- **Bezpieczeństwo nonce:** wszystkie żądania AJAX wysyłane przez widżety Elementora są weryfikowane kluczem nonce `mhmrentiva_elementor`.

## Podsumowanie sekcji
- Widżety frontendu są oparte na **Elementorze** i używają `TrendService`.
- Widżety panelu administracyjnego są zarządzane przez klasy `DashboardPage`, `Reports`, `Messages` i `RevenueReport`.
- Wykres przychodów i Nadchodzące operacje działają w wersji Lite; Pro dodaje jedynie skróty szybkich działań do własnych ekranów.
- Wszystkie widżety używają strefy czasowej WordPressa (`current_time`, `wp_date`).
- Prefiks klucza pamięci podręcznej: `mhmrentiva_dashboard_stats`.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 09.11.2026 | 6.3.1 | Poprawka: Wykres przychodów i Nadchodzące operacje nie są dostępne wyłącznie w Pro; usunięto niemożliwy do zweryfikowania wiersz widżetu Wiadomości i dodano szybkie działania Pro. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.23.0 | Udokumentowano 12 poprawek widżetów kokpitu: strefa czasowa, synchronizacja statusów, godzina w kalendarzu, zgodność ID, zdjęcie w e-mailu WC, wygląd wiadomości, wykres przychodów, pamięć podręczna statystyk, ograniczenia Lite/Pro. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała integrację z Elementorem i strukturę KPI TrendService. |
