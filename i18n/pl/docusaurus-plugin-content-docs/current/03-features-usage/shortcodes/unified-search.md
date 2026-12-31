---
title: "Ujednolicone wyszukiwanie"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Unified Search."
sidebar_position: 18
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Unified Search jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Ujednolicone wyszukiwanie

## Spis treści
- Użycie
- Funkcje
- Uwagi dla programistów

Moduł Unified Search służy do zarządzania procesami wyszukiwania **pojazdów** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-unified-search.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_unified_search default_tab="default"]
```

Możesz też wstawić go wizualnie w edytorze bloków Gutenberg, wybierając **"MHM Rentiva → Unified Search"**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `default_tab` | `default` | Steruje zachowaniem **przepływu pracy** modułu. |
| `default_tab_alias` | `defaultTab` | Steruje zachowaniem filtra **funkcji** modułu. |
| `show_rental_tab` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_transfer_tab` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_location_select` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_time_select` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_date_picker` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_dropoff_location` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_pax` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_luggage` | `default` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `service_type` | `both` | Steruje zachowaniem filtra **funkcji** modułu. |
| `redirect_page` | `default` | Steruje zachowaniem **przepływu pracy** modułu. |
| `search_layout` | `horizontal` | `horizontal` lub `vertical` (układa pola jedno pod drugim). Zastępuje `layout`, którego wersja 6.2.0 już nie odczytuje. |
| `style` | `glass` | Steruje zachowaniem **układu** modułu. |
| `location_required` | `0` | Określa, czy wybór lokalizacji jest wymagany. `1` (wymagany) lub `0` (opcjonalny). |
| `class` | `(empty)` | Steruje **ogólnym** zachowaniem układu modułu. |

### Wymagalność pól

Wymagalność pól w formularzu wyszukiwania różni się w zależności od karty:

- **Karta wynajmu:** wymagalność pól jest warunkowa i zależy od ustawienia globalnego `mhmrentiva_fields_required`. Wartość domyślna to `0` (niewymagane).
- **Dni wynajmu:** pasek wyszukiwania otwiera się z wartością **Domyślna liczba dni wynajmu** z ustawień rezerwacji (nigdy poniżej minimalnego okresu wynajmu) zamiast stałych 3 dni. Karta rezerwacji na stronie pojazdu działa tak samo.
- **Karta transferu:** pola transferu (`origin_id`, `destination_id`, `date`, `luggage_count`, `luggage_large`) są zawsze wymagane (na sztywno w kodzie `required`). Ponieważ transfer jest usługą opartą na trasie, tych pól nie można pozostawić pustych.

:::tip Zarządzanie ustawieniami
Wartość `mhmrentiva_fields_required` można zmienić w **MHM Rentiva > Ustawienia**. To ustawienie wpływa tylko na kartę wynajmu; na karcie transferu pola są zawsze wymagane.
:::

## Funkcje

### 📱 Responsywny projekt
- **Urządzenia mobilne:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Ładowanie warunkowe:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Miejsca odbioru

Lista miejsc odbioru jest pogrupowana według miasta każdej lokalizacji. Lokalizacje bez miasta trafiają do grupy **Inne**. Jeśli w efekcie powstaje tylko jedna grupa, lista pozostaje płaska.

## Daty, których nie można zarezerwować

Jeśli odwiedzający wybierze datę zwrotu wcześniejszą niż data odbioru albo godzinę odbioru, która już minęła, strona wyników wyjaśnia problem i oferuje przycisk **Zmień daty** zamiast informować, że brak dostępnych pojazdów.

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-unified-search-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Unified Search została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 15.12.2026 | 6.6.2 | Miejsca odbioru są pogrupowane według miasta. |
| 02.12.2026 | 6.5.1 | Pasek wyszukiwania otwiera się z wartością Domyślna liczba dni wynajmu. |
| 18.11.2026 | 6.4.0 | Dodano uwagę o datach, których nie można zarezerwować. |
| 11.10.2026 | 6.2.0 | Usunięto `filter_categories` i `layout`: wersja 6.2.0 już ich nie odczytuje. Zamiast `layout` używaj `search_layout="vertical"`. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.22.1 | Dodano parametr `location_required`. Udokumentowano wymagalność pól (fields_required): w wynajmie jest warunkowa, w transferze pola są zawsze wymagane. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
