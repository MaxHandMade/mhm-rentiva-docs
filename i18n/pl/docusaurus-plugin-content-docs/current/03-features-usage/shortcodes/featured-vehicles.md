---
title: "Wyróżnione pojazdy"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Wyróżnione pojazdy."
sidebar_position: 12
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Wyróżnione pojazdy jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Wyróżnione pojazdy

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla deweloperów

Moduł Wyróżnione pojazdy służy do zarządzania ofertami **pojazdów** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-featured-vehicles.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_featured_vehicles limit="6"]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Featured Vehicles”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `ids` | `(empty)` | Lista identyfikatorów rozdzielonych przecinkami (np. `12,15,44`). |
| `category` | `(empty)` | Steruje działaniem filtra **funkcji** modułu. |
| `limit` | `6` | Maksymalna liczba wyświetlanych elementów. |
| `layout` | `grid` | Steruje **ogólnym** układem modułu. |
| `columns` | `3` | Steruje **ogólnym** układem modułu. |
| `autoplay` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `interval` | `5000` | Steruje **układem** modułu. |
| `orderby` | `date` | Steruje **ogólnym** sortowaniem modułu. |
| `order` | `DESC` | Steruje **ogólnym** kierunkiem sortowania modułu. |
| `show_price` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_rating` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_category` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_button` | `1` | Wyświetla przycisk rezerwacji na każdej karcie. `1` (włączone) lub `0` (wyłączone). Zastępuje `show_book_button`, którego wersja 6.2.0 już nie odczytuje. |
| `show_features` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `max_features` | `5` | Steruje działaniem filtra **funkcji** modułu. |
| `show_brand` | `0` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_compare_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_favorite_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `image_size` | `medium_large` | Steruje **układem** modułu. |
| `filter_brands` | `(empty)` | Steruje zapytaniami o **dane** w module. |
| `filter_categories` | `(empty)` | Steruje działaniem filtra **funkcji** modułu. |


## Funkcje

### 📱 Responsywny projekt
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Szczegóły karty pojazdu

- **Wymagane usługi w sumie:** gdy strona jest otwierana z datami (na przykład z wyszukiwania), każda karta pokazuje sumę za dany okres. Jeśli oznaczysz niektóre usługi dodatkowe jako wymagane, wiersz pod sumą wymienia je, na przykład „Wliczona wymagana usługa: Pełne ubezpieczenie 25” (kilka usług jest wymienianych po przecinku z jedną łączną kwotą; usługa naliczana za dzień jest mnożona przez liczbę dni). Karta bez dat pokazuje cenę dzienną i nie zawiera takiego wiersza.
- **Cena dzienna z datami:** gdy daty są wybrane, cena dzienna na karcie pochodzi z tego samego wyliczenia co suma, więc stawki sezonowe i weekendowe są widoczne w obu miejscach.
- **Wiersz sprzedawcy (Pro):** pod tytułem pojazdu do wynajmu należącego do sprzedawcy karta pokazuje etykietę **Dealer**, nazwę sprzedawcy (link do profilu sprzedawcy) oraz ocenę, jeśli istnieje. Deweloperzy mogą wyświetlić tam własny wiersz za pomocą filtra `mhmrentiva_vehicle_card_dealer_line` (zobacz [Hooki i filtry](../../04-developer/core/hooks-and-filters.md)).
- **Układ ceny i przycisku:** o układzie decyduje szerokość samej karty. Na wąskiej karcie (na przykład wyróżnione pojazdy na stronie głównej lub trzykolumnowa strona pojazdów) cena znajduje się nad przyciskiem **Zarezerwuj**; na szerokiej karcie (na przykład wyniki wyszukiwania z datami) są obok siebie. Karty w tym samym rzędzie zawsze wyglądają tak samo.
- **Format liczb:** przebieg i pojemność silnika są zgodne z językiem strony: angielski „18,500 km” i „1.6 L”, turecki „18.500 km” i „1,6 L”.
- **Kolumny:** `columns` to maksymalna liczba kart, które suwak pokazuje jednocześnie. Suwak mierzy własną szerokość, więc w wąskim obszarze treści wyświetla mniej kart (każda ma co najmniej 240 px szerokości).

## Uwagi dla deweloperów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-featured-vehicles-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Wyróżnione pojazdy została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 27.12.2026 | 6.8.0 | Liczba kart zależy od szerokości suwaka; `columns` to wartość maksymalna. |
| 02.12.2026 | 6.5.1 | Cena dzienna z datami korzysta z tego samego wyliczenia co suma; wiersz sprzedawcy (Pro). |
| 18.11.2026 | 6.4.0 | Szczegóły karty pojazdu: wiersz wymaganej usługi, układ ceny i przycisku, format liczb. |
| 11.10.2026 | 6.2.0 | Usunięto `title`, `show_book_button`, `show_availability`, `show_badges` i `price_format`: wersja 6.2.0 już ich nie odczytuje. Udokumentowano `show_booking_button` (zastępuje `show_book_button`). |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
