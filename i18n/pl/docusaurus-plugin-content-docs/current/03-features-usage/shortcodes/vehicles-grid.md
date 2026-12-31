---
title: "Siatka pojazdów"
description: "Instrukcja użycia i dokumentacja techniczna modułu Siatka pojazdów."
sidebar_position: 22
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Siatka pojazdów jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Siatka pojazdów

## Spis treści
- Użycie
- Funkcje
- Uwagi dla deweloperów

Moduł Siatka pojazdów służy do zarządzania listami **pojazdów** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-vehicles-grid.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_vehicles_grid limit="12"]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Siatka pojazdów”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `limit` | `12` | Maksymalna liczba wyświetlanych elementów. |
| `columns` | `2` | Steruje **ogólnym** zachowaniem układu modułu. |
| `orderby` | `title` | Kolejność sortowania: `title`, `date`, `price`, `featured` lub według oceny. `price` pomija pojazdy bez ceny; `featured` niczego nie ukrywa (użyj `order="DESC"`, aby wyświetlić wyróżnione pojazdy jako pierwsze). Pojazdy o równej pozycji są wyświetlane od najnowszych. |
| `order` | `ASC` | Steruje **ogólnym** kierunkiem sortowania modułu. |
| `category` | `(empty)` | Steruje zachowaniem filtra **funkcji** modułu. |
| `featured` | `0` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_image` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_title` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_price` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_features` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_rating` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_favorite_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_category` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_brand` | `0` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_compare_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `enable_lazy_load` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `enable_ajax_filtering` | `0` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `enable_infinite_scroll` | `0` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `image_size` | `medium` | Steruje zachowaniem **układu** modułu. |
| `class` | `(empty)` | Steruje **ogólnym** zachowaniem układu modułu. |
| `custom_css_class` | `(empty)` | Steruje zachowaniem **układu** modułu. |
| `min_rating` | `(empty)` | Steruje zachowaniem **zapytania** modułu. |
| `min_reviews` | `(empty)` | Steruje zachowaniem **zapytania** modułu. |
| `layout` | `grid` | Steruje **ogólnym** zachowaniem układu modułu. |


## Funkcje

### 📱 Responsywny projekt
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Szczegóły karty pojazdu

- **Usługi obowiązkowe w sumie:** gdy strona jest otwierana z datami (na przykład z wyszukiwania), każda karta pokazuje sumę za dany okres. Jeśli oznaczysz niektóre usługi dodatkowe jako obowiązkowe, pod sumą pojawi się wiersz z ich nazwami, na przykład „Wliczona usługa obowiązkowa: Pełne ubezpieczenie 25” (kilka usług jest wymienianych po przecinku z jedną łączną kwotą; usługa naliczana za dzień jest mnożona przez liczbę dni). Karta bez dat pokazuje cenę dzienną i nie zawiera takiego wiersza.
- **Cena dzienna z datami:** gdy daty są wybrane, cena dzienna na karcie pochodzi z tego samego wyliczenia co suma, więc stawki sezonowe i weekendowe są widoczne w obu miejscach.
- **Wiersz dealera (Pro):** pod tytułem pojazdu do wynajmu należącego do sprzedawcy karta pokazuje etykietę **Dealer**, nazwę sprzedawcy (link do profilu sprzedawcy) oraz ocenę, jeśli istnieje. Deweloperzy mogą wyświetlić w tym miejscu własny wiersz za pomocą filtra `mhmrentiva_vehicle_card_dealer_line` (zobacz [Hooki i filtry](../../04-developer/core/hooks-and-filters.md)).
- **Układ ceny i przycisku:** o układzie decyduje szerokość samej karty. W wąskiej karcie (na przykład wyróżnione pojazdy na stronie głównej lub strona pojazdów w trzech kolumnach) cena znajduje się nad przyciskiem **Zarezerwuj**; w szerokiej karcie (na przykład wyniki wyszukiwania z datami) są obok siebie. Karty w tym samym wierszu zawsze wyglądają tak samo.
- **Format liczb:** przebieg i pojemność silnika są zgodne z językiem strony: angielski „18,500 km” i „1.6 L”, turecki „18.500 km” i „1,6 L”.

## Uwagi dla deweloperów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-vehicles-grid-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Siatka pojazdów została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.12.2026 | 6.7.0 | `orderby="price"` i `"featured"` sortują zgodnie z dokumentacją; pojazdy o równej pozycji zachowują jedną kolejność. |
| 02.12.2026 | 6.5.1 | Cena dzienna z datami korzysta z tego samego wyliczenia co suma; wiersz dealera (Pro). |
| 18.11.2026 | 6.4.0 | Szczegóły karty pojazdu: wiersz usługi obowiązkowej, układ ceny i przycisku, format liczb. |
| 11.10.2026 | 6.2.0 | Usunięto `show_badges`, `show_description` i `show_availability`: wersja 6.2.0 już ich nie odczytuje. |
| 23.04.2026 | 4.27.2-docs | Dodano tłumaczenie na angielski. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
