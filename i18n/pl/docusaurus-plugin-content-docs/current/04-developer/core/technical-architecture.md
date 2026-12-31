---
id: technical-architecture
title: "Architektura modułów MHM Rentiva"
sidebar_label: "Architektura modułów"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten dokument zbiera w jednym miejscu, jako dokumentację techniczną, granice odpowiedzialności, przepływ danych oraz hierarchię zależności między usługami w modułach MHM Rentiva.
:::

# 🧱 Architektura modułów MHM Rentiva

MHM Rentiva zbudowano w podejściu **„Modular Monolith”** (monolit modułowy). Każdy moduł jest zaprojektowany jako samodzielna „Usługa” (Service) lub „Menedżer” (Manager), ale cały system jest koordynowany przez klasę główną `MHMRentiva\Plugin` (Service Graph).

## 🚀 Graf usług i bootstrap

Ze względu na wydajność i przewidywalność wtyczka stosuje ściśle określoną kolejność inicjalizacji usług. Tą hierarchią zarządza metoda `Plugin::initialize_services()`.

### 📊 Hierarchia między modułami

```mermaid
graph TD
    A[Plugin::bootstrap] --> B[Core Services]
    B --> C[Post Types & Taxonomy]
    C --> D[Admin Services]
    C --> E[Frontend Services]
    D --> F[Financial Services]
    E --> G[Booking & Layout]
    F --> H[Vendor & Payout]
```

---

## 📂 Kategorie modułów i ich zakresy odpowiedzialności

| Kategoria | Przestrzeń nazw | Odpowiedzialność |
| :--- | :--- | :--- |
| **Core** | `MHMRentiva\Core` | Baza danych (Migrations), bezpieczeństwo (Governance), sprawdzanie licencji (Licensing). |
| **Admin** | `MHMRentiva\Admin` | Interfejsy panelu administracyjnego, tabele list (ListTables), strony ustawień. |
| **Financial** | `MHMRentiva\Core\Financial` | Wpisy w księdze (Ledger), zasady prowizji, zarządzanie wypłatami. |
| **Layout** | `MHMRentiva\Layout` | Walidacja manifestu, import atomowy (Atomic Import), zarządzanie tokenami projektu. |
| **API** | `MHMRentiva\Api` | Punkty końcowe REST API, obsługa webhooków i dane wyjściowe JSON. |

---

## 🛠️ Podstawowe zasady architektury

### 1. Singleton i dostęp statyczny
Klasy podstawowe (np. `Plugin.php`) korzystają ze wzorca Singleton. Dzięki temu usługi nie są inicjalizowane więcej niż raz w ramach jednego żądania, co optymalizuje zużycie pamięci.

### 2. Wstrzykiwanie zależności (luźne powiązania)
Moduły nie są ze sobą ściśle powiązane. To, czy dany moduł zostanie uruchomiony, jest ustalane dynamicznie na podstawie sprawdzeń `is_class_available()` oraz bramki licencyjnej.

### 3. Architektura sterowana zdarzeniami (hooki)
System można rozszerzać za pomocą ekosystemu `add_action` i `add_filter` WordPressa. Na przykład po zakończeniu rezerwacji (`mhmrentiva_booking_completed`) automatycznie uruchamiane są zapisy finansowe (Ledger).

---

## 🛡️ Bezpieczeństwo i zgodność

Każdy moduł musi przestrzegać następujących protokołów bezpieczeństwa:
- **Sanityzacja:** Wszystkie dane wejściowe są oczyszczane za pomocą klas pomocniczych, takich jak `Sanitizer::text_field_safe()`.
- **Nonce i uprawnienia:** Sprawdzenia `current_user_can()` i `check_admin_referer()` są standardem dla każdego żądania po stronie panelu administracyjnego.
- **Dzienniki audytu:** Każda krytyczna operacja finansowa lub architektoniczna jest rejestrowana za pomocą `AdvancedLogger`.

## Podsumowanie sekcji
- System jest zbudowany na grafie opartym na usługach (Service Graph).
- Moduł **Core** stanowi fundament na samym dole, na którym opiera się cały system.
- Komunikacja między modułami odbywa się za pomocą hooków (sterowanie zdarzeniami) lub centralnych wywołań usług.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dokumentację przetłumaczono na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o szczegóły dotyczące Service Graph i Modular Monolith. |
