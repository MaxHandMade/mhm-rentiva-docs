---
title: "Opinie klientów"
description: "Przewodnik użytkowania i dokumentacja techniczna modułu Opinie klientów."
sidebar_position: 15
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Opinie klientów jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Opinie klientów

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł Opinie klientów służy do zarządzania opiniami dotyczącymi **wsparcia** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_testimonials limit="apply_filters(mhmrentiva_testimonials_limit"]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Testimonials”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `limit` | `apply_filters(mhmrentiva_testimonials_limit` | Maksymalna liczba wyświetlanych elementów. |
| `rating` | `apply_filters(mhmrentiva_testimonials_rating` | Steruje działaniem filtra **funkcji** modułu. |
| `vehicle_id` | `apply_filters(mhmrentiva_testimonials_vehicle_id` | Steruje działaniem filtra **funkcji** modułu. |
| `orderby` | `apply_filters(mhmrentiva_testimonials_orderby` | Steruje **ogólnym** sposobem sortowania w module. |
| `order` | `apply_filters(mhmrentiva_testimonials_order` | Steruje **ogólnym** kierunkiem sortowania w module. |
| `show_rating` | `apply_filters(mhmrentiva_testimonials_show_rating` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_date` | `apply_filters(mhmrentiva_testimonials_show_date` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_vehicle` | `apply_filters(mhmrentiva_testimonials_show_vehicle` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_customer` | `apply_filters(mhmrentiva_testimonials_show_customer` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `layout` | `apply_filters(mhmrentiva_testimonials_layout` | Steruje **ogólnym** układem modułu. |
| `columns` | `apply_filters(mhmrentiva_testimonials_columns` | Steruje **ogólnym** układem modułu. |
| `auto_rotate` | `apply_filters(mhmrentiva_testimonials_auto_rotate` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `class` | `apply_filters(mhmrentiva_testimonials_class` | Steruje **ogólnym** układem modułu. |


## Funkcje

### 📱 Responsywny wygląd
- **Urządzenia mobilne:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których moduł jest używany.

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-testimonials-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Opinie klientów została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
