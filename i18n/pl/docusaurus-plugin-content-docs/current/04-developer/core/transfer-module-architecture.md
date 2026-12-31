---
id: transfer-module-architecture
title: "Architektura transferów MHM Rentiva"
sidebar_label: "Architektura transferów"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona wyjaśnia główne klasy modułu transferów, silnik wyceny oparty na trasach oraz przepływ danych.
:::

# 🚕 Architektura transferów MHM Rentiva

Moduł transferów to podsystem zbudowany na silniku wyszukiwania i wyceny opartym na zasadzie „Czas + Lokalizacja”, odrębny od modułu wynajmu pojazdów.

## 🛠️ Główne komponenty (mapa klas)

Operacjami transferowymi zarządzają następujące główne klasy:

| Klasa | Rola |
| :--- | :--- |
| `TransferSearchEngine` | Główny silnik, który stosuje filtrowanie pojazdów według tras, wycenę sprzedawców i filtry wskaźnika bagażu. |
| `LocationProvider` | Usługa zapytań o lokalizacje; obsługuje filtrowanie według miasta za pomocą metody `get_by_city()`. |
| `TransferShortcodes` | Zarządza formularzami wyszukiwania i listami wyników na froncie (`[rentiva_transfer_search]`). |
| `TransferCartIntegration` | Integruje wybraną usługę transferu z koszykiem WooCommerce. |
| `TransferBookingHandler` | Zapisuje szczegóły transferu (ID trasy, km, czas trwania) w rezerwacji po złożeniu zamówienia. |

---

## 🔄 Przepływ danych i proces wyszukiwania

Podczas wyszukiwania transferu system wykonuje następujące kroki:

```mermaid
sequenceDiagram
    participant U as User
    participant S as TransferSearchEngine
    participant R as DB: Transfer Routes
    participant V as DB: Vehicle Meta
    
    U->>S: Search (Origin, Dest, Pax, Luggage)
    S->>R: Fetch Route Info (KM, Duration, Price type)
    R-->>S: Route Data
    S->>V: Filter Eligible Vehicles (Pax >= N, Luggage Score)
    V-->>S: Vehicle List
    S->>S: Conflict Check (Overlap Check)
    S-->>U: Priced Results
```

---

## 🔍 Logika wyceny i pojemności

### 1. Wycena oparta na trasach
Ceny transferów są obliczane na podstawie reguł w tabeli `wp_rentiva_transfer_routes`:
- **Stała:** Zdefiniowana wartość `base_price` jest stosowana bezpośrednio.
- **Odległość:** Używana jest formuła `base_price * distance_km`. Opcjonalnie można dodać dolny próg `min_price`.
- **Mnożnik:** Mnożnik dla danego pojazdu (`_mhmrentiva_transfer_price_multiplier`) umożliwia automatyczne podwyższanie cen dla pojazdów VIP.

### 1a. Wycena sprzedawców (v4.23.0)
W integracji z marketplace sprzedawców wycena działa następująco:
- Administrator ustawia zakres `min_price` i `max_price` dla każdej trasy.
- Sprzedawca przypisuje własnemu pojazdowi cenę zależną od trasy (meta JSON `_mhmrentiva_transfer_route_prices`).
- `TransferSearchEngine` najpierw sprawdza cenę sprzedawcy; jeśli jej brak, używa wartości `base_price` trasy.
- Jeśli cena sprzedawcy wykracza poza zakres ustalony przez administratora, jest uznawana za nieprawidłową.

### 2. Obliczanie wskaźnika bagażu
System oblicza pojemność bagażową pojazdu przy użyciu następującego modelu matematycznego:
`Luggage Score = (Small Bags * 1) + (Large Bags * 2.5)`
Podczas wyszukiwania, jeśli żądana ilość bagażu przekracza wartość `_mhmrentiva_transfer_max_luggage_score` pojazdu, pojazd zostaje wykluczony.

---

## 🛡️ Kluczowe hooki i akcje

- **Wyszukiwanie AJAX:** `mhmrentiva_transfer_search_results` — Zwraca wyniki wyszukiwania.
- **Dodanie do koszyka:** `rentiva_transfer_add_to_cart` — Przesyła dane transferu wraz z polami meta do koszyka.
- **Tworzenie zamówienia:** `woocommerce_checkout_create_order_line_item` — Przekształca szczegóły trasy w trwały rekord zamówienia.

## Filtrowanie według miasta (v4.23.0)

Metoda `LocationProvider::get_by_city()` pobiera lokalizacje w mieście, w którym zarejestrowany jest sprzedawca. Ta struktura jest używana w następujący sposób:

1. W formularzu zgłaszania pojazdu przez sprzedawcę (`VehicleSubmit.php`) wyświetlane są tylko lokalizacje i trasy w mieście sprzedawcy.
2. W panelu administracyjnym `VehicleTransferMetaBox` wyświetla informacje o mieście sprzedawcy.

---

## Struktura meta pojazdu

Moduł transferów używa następujących kluczy meta:

| Klucz meta | Typ | Opis |
|---|---|---|
| `_mhmrentiva_transfer_locations` | array | ID lokalizacji obsługiwanych przez pojazd |
| `_mhmrentiva_transfer_routes` | array | ID tras obsługiwanych przez pojazd |
| `_mhmrentiva_transfer_route_prices` | JSON | Ceny sprzedawcy zależne od trasy (`{route_id: price}`) |

---

## Podsumowanie sekcji
- Moduł transferów to niezależny silnik wyceny oparty na trasach.
- **Wycena sprzedawców:** Administrator ustala zakres `min_price`/`max_price`; sprzedawcy ustalają własną cenę.
- **Filtrowanie według miasta:** Dzięki `LocationProvider::get_by_city()` sprzedawcy widzą tylko trasy w swoim mieście.
- **Wskaźnik bagażu** i **Liczba pasażerów** to najważniejsze filtry danych.
- Konflikty rezerwacji są sprawdzane za pomocą `Util::has_overlap()`, współdzielonego z systemem głównym.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 27.03.2026 | 4.23.0 | Dodano wycenę sprzedawców, `LocationProvider::get_by_city()`, filtrowanie według miasta oraz klucze meta pojazdu. |
| 19.03.2026 | 4.21.2 | Zaktualizowano architekturę transferów o szczegóły wyceny opartej na trasach i zarządzania bagażem. |
