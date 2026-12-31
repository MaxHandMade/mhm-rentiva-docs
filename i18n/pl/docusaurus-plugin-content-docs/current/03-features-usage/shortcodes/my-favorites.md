---
title: "Ulubione na koncie"
description: "Instrukcja obsługi i dokumentacja techniczna modułu Ulubione na koncie (Account Favorites)."
sidebar_position: 3
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Account Favorites jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Ulubione na koncie

## Spis treści
- Użycie
- Funkcje
- Uwagi dla programistów

Moduł Account Favorites służy do zarządzania ulubionymi pozycjami **konta** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-my-favorites.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_my_favorites limit="12"]
```

Możesz go też wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **"MHM Rentiva → Account Favorites"**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `limit` | `12` | Maksymalna liczba wyświetlanych elementów. |
| `columns` | `3` | Steruje **ogólnym** układem modułu. |
| `orderby` | `date` | Steruje **ogólnym** sortowaniem modułu. |
| `order` | `DESC` | Steruje **ogólnym** kierunkiem sortowania modułu. |
| `show_image` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_title` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_price` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_features` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_rating` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_favorite_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `layout` | `grid` | Steruje **ogólnym** układem modułu. |
| `no_results_text` | `__(You have no favorite vehicles yet.` | Steruje zachowaniem **treści** modułu. |


## Funkcje

### 📱 Responsywny wygląd
- **Urządzenia mobilne:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Ładowanie warunkowe:** zasoby statyczne są dołączane tylko na stronach, na których użyto modułu.

## Szczegóły karty pojazdu

Ulubione korzystają z tej samej karty pojazdu co siatka pojazdów. Cena i przycisk **Zarezerwuj** dostosowują się do szerokości karty (jeden pod drugim w wąskiej karcie, obok siebie w szerokiej), a przebieg i pojemność silnika są formatowane zgodnie z językiem strony („18,500 km” po angielsku, „18.500 km” po turecku).

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-my-favorites-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Account Favorites została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 18.11.2026 | 6.4.0 | Opisano układ karty i format liczb. |
| 11.10.2026 | 6.2.0 | Usunięto `show_badges`, `show_remove_button` i `show_added_date`: wersja 6.2.0 już ich nie odczytuje. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
