---
title: "Wyniki wyszukiwania"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Wyniki wyszukiwania."
sidebar_position: 14
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Wyniki wyszukiwania jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Wyniki wyszukiwania

## Spis treści
- Użycie
- Funkcje
- Uwagi dla programistów

Moduł Wyniki wyszukiwania służy do zarządzania wynikami wyszukiwania **pojazdów** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

![Widok tego shortcode'u na froncie strony](/img/docs/screens/sc-search-results.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_search_results layout="grid"]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **"MHM Rentiva → Wyniki wyszukiwania"**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `layout` | `grid` | Steruje **ogólnym** układem modułu. |
| `show_filters` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `results_per_page` | `12` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_pagination` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_sorting` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_view_toggle` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_favorite_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_compare_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_price` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_title` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_features` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_rating` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_badges` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `default_sort` | `price_asc` | Pierwsza kolejność sortowania: `relevance`, `price_asc`, `price_desc`, `name_asc`, `name_desc` lub `year_desc`. Zastępuje `order` i `orderby`, których wersja 6.2.0 już nie odczytuje. |
| `class` | `(empty)` | Steruje **ogólnym** układem modułu. |


## Funkcje

### 📱 Responsywny projekt
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których użyto modułu.

## Filtry na pasku bocznym

### Filtr lokalizacji (wielokrotny wybór)

Od wersji v4.22.1 filtr lokalizacji używa **pól wyboru** zamiast przycisków opcji. Dzięki temu użytkownicy mogą wybrać kilka lokalizacji jednocześnie. Wybrane lokalizacje są wyszukiwane za pomocą klauzuli SQL `IN()`.

- Pojedynczy wybór: wybranie jednej lokalizacji wyświetla tylko pojazdy w tej lokalizacji.
- Wielokrotny wybór: wybranie kilku lokalizacji pokazuje pojazdy dostępne w dowolnej z wybranych lokalizacji.
- **Grupowanie według miast:** gdy lokalizacje znajdują się w więcej niż jednym mieście, filtr pokazuje tylko nagłówki miast z liczbą lokalizacji, na przykład "Ankara (2)"; kliknięcie nagłówka rozwija lokalizacje danego miasta. Miasto wybranej lokalizacji jest rozwinięte po załadowaniu strony, a lokalizacje bez miasta znajdują się na końcu w grupie **Inne**. Na stronie z jednym miastem lista pozostaje płaska.
- **Długie nazwy:** długa nazwa lokalizacji zawija się bez ściskania pola wyboru, numerowane lokalizacje miasta są ułożone w naturalnej kolejności (Oddział 2 przed Oddziałem 10), a długa nazwa miasta zawija się, przy czym liczba i strzałka pozostają widoczne.

![Filtr lokalizacji pogrupowany według miast](/img/docs/screens/sc-search-results-city-filter.webp)

*Wyniki wyszukiwania: filtr miejsca odbioru pogrupowany według miast, z jednym rozwiniętym miastem*

## Karty pojazdów i problemy z datami

- **Usługi obowiązkowe w sumie:** gdy strona zostanie otwarta z datami (na przykład z wyszukiwarki), każda karta pokazuje sumę za dany okres. Jeśli oznaczysz niektóre usługi dodatkowe jako obowiązkowe, wiersz pod sumą wymienia je, na przykład "Wliczona usługa obowiązkowa: Pełne ubezpieczenie 25" (kilka usług jest wymienianych po przecinku z jedną łączną kwotą; usługa naliczana za dzień jest mnożona przez liczbę dni). Karta bez dat pokazuje cenę dzienną bez takiego wiersza.
- **Cena dzienna z datami:** gdy daty są wybrane, cena dzienna na karcie pochodzi z tego samego wyliczenia co suma, więc stawki sezonowe i weekendowe są widoczne w obu miejscach.
- **Wiersz dealera (Pro):** pod tytułem pojazdu na wynajem należącego do sprzedawcy karta pokazuje etykietę **Dealer**, nazwę sprzedawcy (link do profilu sprzedawcy) oraz ocenę, jeśli istnieje. Programiści mogą wyświetlić tam własny wiersz za pomocą filtra `mhmrentiva_vehicle_card_dealer_line` (zobacz [Hooki i filtry](../../04-developer/core/hooks-and-filters.md)).
- **Podgląd w edytorze bloków:** podgląd wyników wyszukiwania w edytorze bloków nie pokazuje już paska porównania.
- **Układ ceny i przycisku:** o układzie decyduje szerokość samej karty. W wąskiej karcie (na przykład polecane pojazdy na stronie głównej lub strona pojazdów w trzech kolumnach) cena znajduje się nad przyciskiem **Zarezerwuj**; w szerokiej karcie (na przykład wyniki wyszukiwania z datami) są obok siebie. Karty w tym samym wierszu zawsze wyglądają tak samo.
- **Format liczb:** przebieg i pojemność silnika są zgodne z językiem strony: angielski "18,500 km" i "1.6 L", turecki "18.500 km" i "1,6 L".

- **Problemy z datami:** jeśli dat nie da się zarezerwować (zwrot pojazdu przed odbiorem lub godzina odbioru, która już minęła), strona informuje o tym w komunikacie nad listą ("Data zwrotu musi być późniejsza niż data odbioru." lub "Godzina odbioru już minęła. Wybierz późniejszą datę lub godzinę.") z linkiem **Zmień daty**. Nie wyświetla komunikatu "brak dostępnych pojazdów"; w przypadku daty z przeszłości pojazdy są zamiast tego wyświetlane bez dat.
- **Wiele języków:** na stronie z Polylang lub WPML pasek boczny z filtrami pokazuje nazwy rodzajów paliwa, skrzyń biegów i kategorii w języku danego odwiedzającego. Zobacz [Typowe problemy](../../06-faq/common-issues.md).
- **Daty niedozwolone przez twoje ustawienia (od 6.8.0):** ten sam komunikat pojawia się przy wyszukiwaniu na ten sam dzień, gdy rezerwacja na ten sam dzień jest wyłączona, oraz przy odbiorze wykraczającym poza **Rezerwacja z wyprzedzeniem (dni)**. Pojazdy pokazują cenę dzienną bez sumy, a ich linki nie zawierają dat.

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-search-results-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.
- **Zapytanie o dostępność:** `QueryHelper::get_availability_subquery()` jest zabezpieczone przed pustymi parametrami dat. `strtotime('')` zwraca w PHP dzisiejszy znacznik czasu zamiast `false`; naprawiono to w wersji v4.22.1. Gdy przekazana zostanie pusta data, filtr dostępności jest wyłączany.
- **Zapytanie o lokalizację:** `QueryHelper::get_location_subquery()` przyjmuje zarówno pojedyncze (`int`), jak i wielokrotne (`array`) identyfikatory lokalizacji.

## Podsumowanie sekcji
- Strona Wyniki wyszukiwania została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 27.12.2026 | 6.8.0 | Wyszukiwania na daty, których nie można zarezerwować, podają przyczynę i pokazują ceny dzienne. |
| 23.12.2026 | 6.7.0 | Pojazdy równorzędne w wybranym sortowaniu zachowują jedną kolejność (najnowsze najpierw) na wszystkich stronach wyników. |
| 03.12.2026 | 6.5.2 | Filtr lokalizacji pogrupowany według miast; długie nazwy są zawijane. |
| 02.12.2026 | 6.5.1 | Cena dzienna z datami korzysta z tego samego wyliczenia co suma; wiersz dealera (Pro). |
| 18.11.2026 | 6.4.0 | Wiersz usług obowiązkowych, układ karty, komunikat o problemie z datami i wielojęzyczne nazwy filtrów. |
| 11.10.2026 | 6.2.0 | Udokumentowano wartości `default_sort`; zastępuje on `order` / `orderby`, których wersja 6.2.0 już nie odczytuje. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.22.1 | Filtr lokalizacji zmieniono z przycisków opcji na pola wyboru (wielokrotny wybór). Zapytanie o dostępność zabezpieczono przed pustymi datami. Dodano informacje o QueryHelper do Uwag dla programistów. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
