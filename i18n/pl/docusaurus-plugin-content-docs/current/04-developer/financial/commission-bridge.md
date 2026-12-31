---
id: commission-bridge
title: "Most prowizji WooCommerce"
sidebar_label: "Most prowizji"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje możliwość dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje, jak komponent `CommissionBridge` zarządza przepływem danych między zamówieniami WooCommerce a rdzeniem finansowym MHM Rentiva (Ledger).
:::

# 🌉 Most prowizji WooCommerce

`CommissionBridge` działa jako tłumacz między warstwą e-commerce (WooCommerce) a warstwą ewidencji finansowej (Ledger). Nasłuchuje zdarzeń zamówień i przekształca je w finansowe wpisy w Ledger.

## 🚀 Zdarzenia wyzwalające (hooki)

Most działa, monitorując następujące kluczowe zdarzenia WooCommerce:

- **`woocommerce_payment_complete`**: wywoływane po pomyślnym zakończeniu płatności.
- **`woocommerce_order_status_processing`**: wywoływane, gdy zamówienie przechodzi w status Przetwarzanie. Prowizja jest zapisywana właśnie tutaj, gdy tylko pieniądze wpłyną.
- **`woocommerce_order_status_completed`**: wywoływane, gdy zamówienie zostaje oznaczone jako zrealizowane, ręcznie lub automatycznie.
- **`woocommerce_order_status_changed`**: używane do wstrzymania uznania, gdy opłacone zamówienie przestaje być opłacone.
- **`woocommerce_order_refunded`**: używane do tworzenia wpisu odwracającego przy operacjach zwrotu środków.

### Kiedy prowizja jest zapisywana

Uznanie jest zapisywane dla **każdego opłaconego zamówienia** rezerwacji pojazdu sprzedawcy (zaliczka, pozostała kwota, zmiana ceny), każde z własnym UUID, gdy zamówienie ma status Przetwarzanie, Zrealizowano lub Zwrócono. Metody płatności wymienione w filtrze `mhmrentiva_pro_unpaid_processing_methods` (domyślnie `array( 'cod' )`, płatność przy dostawie) osiągają status Przetwarzanie, zanim pieniądze zostaną pobrane, dlatego ich prowizja jest zapisywana dopiero wtedy, gdy zamówienie ma status **Zrealizowano**.

### Wstrzymane uznania

Jeśli opłacone zamówienie przechodzi w status `cancelled`, `on-hold`, `pending` lub `failed` bez pełnego zwrotu środków, nie jest zapisywany żaden wiersz odwracający. Status uznania w księdze zmienia się na `held` — nie jest on uwzględniany w żadnym saldzie, kwocie oczekującej, sumie zarobków ani wypłacie, a zadanie rozliczeniowe go pomija. Decyzję podejmuje się za pomocą powiadomienia administratora (**Zwolnij prowizję**, **Zwróć środki za zamówienie**, **Otwórz zamówienie**); pełny zwrot środków przez WooCommerce zwalnia wstrzymanie, gdy tylko jego wiersze zwrotu anulują uznanie. Zamówienia zawierającego rezerwację opłaconą online razem z innymi pozycjami nie da się przypisać: żadne uznanie nie jest zapisywane, a powiadomienie oferuje opcję **Zamknij bez prowizji**.

---

## 🔄 Przepływ przetwarzania finansowego

Gdy zamówienie zostaje opłacone, system wykonuje następujące kroki:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Kluczowe funkcje i logika

### 1. Idempotencja (zapobieganie zduplikowanym wpisom)
Dla każdego wpisu generowany jest unikalny **UUID** w formacie `pay_cmp_{order_id}_{booking_id}`. Nawet jeśli WooCommerce wywoła to samo zdarzenie wielokrotnie, klasa `Ledger` zapobiega zduplikowanym wpisom dzięki temu UUID.

### 2. Obsługa zwrotów środków i wpisów odwracających
Gdy za zamówienie zostają zwrócone środki (`on_order_refunded`), zamiast usuwać istniejący wpis, system tworzy nowy **wpis zwrotu środków** z przeciwnymi wartościami (saldo `-`). Jest to wymagane dla zachowania integralności ścieżki audytu finansowego.

### 3. Synchronizacja metryk
Gdy tylko wpis finansowy zostanie zapisany w Ledger, wywoływane jest `MetricCacheManager`, dzięki czemu wykresy wydajności dla sprzedawców i pojazdów są natychmiast aktualizowane.

---

## 📋 Mapowanie danych

| Pole WooCommerce | Pole Ledger | Opis |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Wskazuje, że źródłem jest zamówienie WC. |
| `order_total` | `gross_amount` | Łączna kwota z podatkiem. |
| `currency` | `currency` | Waluta zamówienia. |
| `_mhmrentiva_booking_id` | `reference_id` | Numer referencyjny rezerwacji MHM Rentiva. |

## Podsumowanie sekcji
- `CommissionBridge` przekształca zdarzenia WooCommerce w finansowe struktury transakcji.
- **Logika wpisów odwracających** zapobiega usuwaniu danych.
- Użycie **UUID** zapewnia spójność danych (idempotencję).

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Prowizja zapisywana przy statusie Przetwarzanie dla każdego opłaconego zamówienia; wstrzymane uznania. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o logikę zwrotów środków i szczegóły idempotencji. |
