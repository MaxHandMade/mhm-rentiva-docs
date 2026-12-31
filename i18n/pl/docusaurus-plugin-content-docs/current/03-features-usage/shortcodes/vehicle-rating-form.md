---
title: "Formularz oceny pojazdu"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Formularz oceny pojazdu."
sidebar_position: 21
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Formularz oceny pojazdu jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Formularz oceny pojazdu

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla deweloperów

Moduł Formularz oceny pojazdu służy do zarządzania formularzami opinii z kategorii **wsparcie** i wyświetlania ich odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
Tutaj zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_vehicle_rating_form vehicle_id=""]
```

Możesz go też wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **„MHM Rentiva → Formularz oceny pojazdu”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Steruje działaniem filtra **funkcji** modułu. |
| `show_rating_display` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_form` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_ratings_list` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `class` | `(empty)` | Steruje **ogólnym** układem modułu. |


## Funkcje

### 📱 Responsywny wygląd
- **Urządzenia mobilne:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nacisk na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla deweloperów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-vehicle-rating-form-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Formularz oceny pojazdu została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
