---
title: "Eksperymentalny shortcode POC"
description: "Instrukcja użycia i dokumentacja techniczna modułu Eksperymentalny shortcode POC."
sidebar_position: 11
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Eksperymentalny shortcode POC jako standardowe źródło informacji, obejmując zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Eksperymentalny shortcode POC

## Spis treści
- Użycie
- Funkcje
- Uwagi dla programistów

Moduł Eksperymentalny shortcode POC służy do zarządzania procesami **wsparcia** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

:::tip OBRAZ WKRÓTCE
Tutaj zostanie dodany zrzut ekranu pokazujący wygląd tego modułu na stronie (widok dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_home_poc]
```

Możesz go również wstawić wizualnie w edytorze bloków Gutenberg, wybierając **"MHM Rentiva → Experimental POC Shortcode"**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| - | - | Ten shortcode nie przyjmuje żadnych parametrów. |


## Funkcje

### 📱 Responsywny design
- **Urządzenia mobilne:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-home-poc-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Eksperymentalny shortcode POC została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
