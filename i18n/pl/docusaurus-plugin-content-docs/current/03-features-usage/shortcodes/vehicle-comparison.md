---
title: "Porównanie pojazdów"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Porównanie pojazdów."
sidebar_position: 19
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Porównanie pojazdów jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Porównanie pojazdów

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł Porównanie pojazdów służy do zarządzania procesami porównywania **pojazdów** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu w interfejsie użytkownika (widocznym dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego krótkiego kodu:

```shortcode
[rentiva_vehicle_comparison vehicle_ids=""]
```

Możesz go także wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **„MHM Rentiva → Vehicle Comparison”**.

### Parametry

W krótkim kodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `vehicle_ids` | `(empty)` | Steruje działaniem filtra **funkcji** modułu. |
| `max_vehicles` | `4` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_add_vehicle` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_remove_buttons` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_prices` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_images` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_buttons` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `layout` | `table` | Steruje **ogólnym** układem modułu. |
| `title` | `(empty)` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `manual_add` | `0` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `class` | `(empty)` | Steruje **ogólnym** układem modułu. |


## Funkcje

### 📱 Responsywny projekt
- **Urządzenia mobilne:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok przy skonfigurowanej liczbie kolumn lub szerokości.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Ładowanie warunkowe:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-vehicle-comparison-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Porównanie pojazdów została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 11.10.2026 | 6.2.0 | Usunięto `show_features`: wersja 6.2.0 już go nie odczytuje. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
