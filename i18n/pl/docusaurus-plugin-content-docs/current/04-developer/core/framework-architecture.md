---
id: framework-architecture
title: "Architektura frameworka wynajmu (Leasing Framework)"
sidebar_label: "Architektura i dostosowanie"
sidebar_position: 2
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona wyjaśnia, w jaki sposób MHM Rentiva zarządza modelem zasobów do wynajmu, jakie są techniczne różnice między wersjami Lite i Pro oraz jak działa elastyczny system atrybutów.
:::

# 🏗️ Architektura frameworka wynajmu

MHM Rentiva to nie tylko wtyczka do wynajmu pojazdów; to elastyczny **framework wynajmu** (Rental Framework), który możesz dostosować do samochodów, rowerów, łodzi lub podobnych zasobów do wynajmu.

## 🛠️ Architektura modułowa (Lite vs Pro)

Wersja Lite nie ma warstwy licencjonowania. Dawna klasa `MHMRentiva\Admin\Licensing\Mode` została usunięta z wersji Lite w wersji 5.2.0, a wraz z nią wszystkie limity pojemności: Lite **nie ma limitów pojazdów, rezerwacji, klientów, galerii ani usług dodatkowych**.

Licencjonowanie istnieje wyłącznie w dodatku MHM Rentiva Pro. Pro sprawdza własną bramkę, `MHMRentiva\Pro\Edition`, zanim zarejestruje każdy ze swoich modułów.

### 📊 Funkcje licencji Pro
| Moduł Pro | Bramka |
| :--- | :--- |
| Marketplace sprzedawców, wypłaty, raporty sprzedawców, cykl życia ogłoszeń | `Edition::canUseVendorMarketplace()` (funkcja licencji `vendor_marketplace`) |
| Wiadomości | `Edition::canUseMessages()` (`messaging`) |
| Raporty | `Edition::canUseAdvancedReports()` (`advanced_reports`) |
| Rozszerzony eksport (CSV i JSON) | `Edition::canUseExport()` (`export`) |
| Narzędzia RODO | `Edition::canUseGdpr()` (`gdpr_tools`) |
| Transfer VIP | `Edition::isPro()` (dowolna aktywna licencja) |

Serwer licencji wydaje również `full_rest_api` i `custom_emails`, ale żaden kod ich nie odczytuje: niczego nie odblokowują.

---

## 🧬 Rozdzielenie pól podstawowych i atrybutów

Platforma dzieli dane na dwie główne grupy według priorytetu operacyjnego:

### 1. Pola podstawowe
:::danger Nie można ich usunąć / wyłączyć
Te pola są niezbędne dla mechanizmu obliczania cen, rezerwacji i fakturowania w systemie.
:::
- **Ceny:** Dzienna cena bazowa i stawki podatku.
- **Dostępność:** Kontrola stanów oparta na kalendarzu.
- **Identyfikacja zasobu:** Numer rejestracyjny, numer seryjny lub unikalny identyfikator.

### 2. Pola atrybutów
:::tip Konfigurowalne
Pola, które możesz dodawać lub całkowicie usuwać w zależności od modelu biznesowego.
:::
- **Szczegóły zasobu:** Rodzaj paliwa, skrzynia biegów, liczba miejsc.
- **Dodatkowe parametry:** Pola zarządzane przez `MHMRentiva\Core\Attribute\AllowlistRegistry`, których możesz używać jako parametrów w shortcode'ach.

---

## 🧩 Elastyczność modułów (Clean Slate)

Wtyczka stosuje politykę **„Clean Slate”** (czystej karty). Dzięki temu możesz uprościć interfejs, wyłączając funkcje, których nie potrzebujesz:

- **Ustawienia wtyczki:** Nieużywane pola możesz ukryć na kartach w `MHM Rentiva > Settings`.
- **Potok interfejsu:** Gdy pole jest ukryte, zostaje automatycznie usunięte zarówno z formularzy w panelu administracyjnym, jak i z tabeli specyfikacji na stronie.

## Podsumowanie sekcji
- System egzekwuje limity za pomocą klasy `Mode`.
- **Pro** usuwa wszystkie limity techniczne, umożliwiając nieograniczone skalowanie.
- Architektura dostosowuje się do modeli wynajmu wykraczających poza pojazdy (poprzez zmianę atrybutów technicznych).

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 09.11.2026 | 6.3.1 | Poprawka: usunięto tabelę pojemności wersji Lite (3 pojazdy, 50 rezerwacji…); te limity oraz klasa `Mode` zniknęły z wersji Lite w wersji 5.2.0. Zamiast niej wymieniono bramki `Edition` wersji Pro i odpowiadające im funkcje licencji. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o limity Lite/Pro i aktualne szczegóły architektury. |
