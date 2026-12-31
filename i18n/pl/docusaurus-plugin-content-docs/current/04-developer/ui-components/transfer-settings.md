---
id: transfer-settings
title: "Ustawienia transferów (konfiguracja globalna)"
sidebar_label: "Ustawienia transferów"
sidebar_position: 8
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział funkcji, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje klasę `TransferSettings`, która definiuje globalne działanie modułu transferów (zasady płatności, stawki zaliczek, niestandardowe typy lokalizacji oraz zasady odbioru z lotniska).
:::

# ⚙️ Ustawienia transferów

`TransferSettings` to centralna klasa definiująca zasady finansowe i strukturalne dla operacji transferowych. Jest w pełni zintegrowana z nowoczesną architekturą `SettingsHelper` i `SettingsCore` wtyczki MHM Rentiva.

---

## 🏗️ Grupy ustawień i pola

Klasa zarządza w panelu administracyjnym następującymi ustawieniami o identyfikatorze `mhmrentiva_transfer_section`:

### 1. Sposób płatności (typ płatności)
Określa model płatności, z którego korzysta klient podczas dokonywania rezerwacji transferu:
- **Wymagana pełna płatność:** Pełna kwota jest pobierana w momencie rezerwacji.
- **Zaliczka (procentowa):** Pobierany jest tylko określony procent (zaliczka). Pojazd z własną stawką zaliczki używa zamiast tego tej stawki.

### 2. Stawka zaliczki
Stawka stosowana, gdy model płatności jest ustawiony na „Wartość procentowa”.
- **Domyślnie:** 20%
- **Zakres:** 1% – 100% (walidacja `number_field` z kontrolą typu).

### 3. Niestandardowe typy lokalizacji
Typy wprowadzane ręcznie w celu zaspokojenia potrzeb operacyjnych, oprócz domyślnych typów lokalizacji (Lotnisko, Hotel itp.).
- **Format:** Wprowadzane za pomocą `textarea_field`, jedna kategoria w wierszu.
- **Przykład:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Odbiór z lotniska
Druga sekcja, `mhmrentiva_transfer_airport_section`, zawiera zasady dla transferów rozpoczynających się w lokalizacji typu `airport`. Niestandardowy typ o nazwie „Lotnisko” się nie liczy; liczy się tylko wbudowany klucz.
- `mhmrentiva_transfer_free_wait_min`: bezpłatne minuty oczekiwania po godzinie lądowania. Domyślnie 60, ograniczone do zakresu 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: kwota za każde 15 minut w walucie witryny, wyświetlana informacyjnie i płacona kierowcy. Domyślnie pusta. Jest odczytywana za pomocą `CurrencyHelper::to_amount()` (więc „12,5” to 12.5), a wartość nie większa od 0 lub większa od 100000 jest zapisywana jako pusta.
- `mhmrentiva_transfer_ask_flight`: czy wyświetlać opcjonalne pole numeru lotu. Domyślnie włączone.

`WaitPolicy::current()` odczytuje te wartości na bieżąco. `WaitPolicy::for_booking( $id )` zwraca wartości, z którymi utworzono rezerwację (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), dzięki czemu późniejsza zmiana ustawień nie zmienia tego, co zostało pokazane istniejącemu klientowi.

---

## 🛠️ Integracja techniczna

### Rejestracja
Pola ustawień są rejestrowane z zachowaniem bezpieczeństwa typów za pomocą `SettingsHelper`:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Metody dostępowe
Dostępne są metody statyczne zapewniające bezpieczny dostęp do tych ustawień z innych części kodu:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` i `WaitPolicy::ask_flight()` dla wartości dotyczących lotniska

---

## 🛡️ Zasady walidacji

- **Oczyszczanie:** Wartości tekstowe są filtrowane za pomocą `sanitize_text_field`; wartości pól tekstowych wielowierszowych za pomocą `sanitize_textarea_field`.
- **Walidacja:** Pola liczbowe są konwertowane na liczby całkowite za pomocą `absint` i nie mogą przekraczać określonych wartości min./maks.

## Podsumowanie sekcji
- Wszystkie globalne zasady modułu transferów są zarządzane przez tę klasę.
- Ustawienia są prezentowane jako zintegrowana sekcja na stronie ustawień ogólnych MHM Rentiva.
- Zasady płatności są wykorzystywane bezpośrednio przez `TransferBookingHandler`.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Dodano ustawienia odbioru z lotniska; poprawiono zakres stawki zaliczki na 1–100. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano klasę TransferSettings, aby odzwierciedlała modele płatności i typy lokalizacji. |
