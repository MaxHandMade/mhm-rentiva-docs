---
title: "Szczegóły pojazdu"
description: "Przewodnik użytkowania i dokumentacja techniczna modułu Szczegóły pojazdu."
sidebar_position: 20
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Szczegóły pojazdu jako standardowe źródło informacji, obejmujące zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Szczegóły pojazdu

## Spis treści
- Użycie
- Funkcje
- Uwagi dla deweloperów

Moduł Szczegóły pojazdu służy do zarządzania szczegółowymi informacjami o **pojazdach** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-vehicle-details.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Szczegóły pojazdu”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Steruje zachowaniem filtra **funkcji** modułu. |
| `show_gallery` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_features` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_pricing` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_calendar` | `1` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |
| `show_price` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_favorite_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_compare_button` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `class` | `(empty)` | Steruje **ogólnym** układem modułu. |


## Funkcje

### 📱 Responsywny projekt
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok przy skonfigurowanej liczbie kolumn lub szerokości.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Warto wiedzieć

- **Galeria:** zdjęcia są ułożone w siatce z dwoma rzędami. Przy pięciu lub więcej zdjęciach pierwsze jest duże, a obok niego znajdują się cztery małe; gdy zdjęć jest więcej niż pięć, na ostatnim kwadracie widnieje napis „Wszystkie zdjęcia (N)”. Przy jednym do czterech zdjęć siatka zachowuje te same dwa rzędy (jedno zdjęcie wypełnia całą szerokość; cztery dają duże zdjęcie, dwa kwadraty obok niego i szerokie zdjęcie pod spodem), dzięki czemu pole rezerwacji nie przesuwa się w dół. Kliknięcie otwiera przeglądarkę pełnoekranową. Na telefonie zdjęcia przewija się w bok, z licznikiem w rodzaju „1 / 4”.
- **Tytuł w przeglądarce:** karta przeglądarki, wynik wyszukiwania i udostępniony link pokazują nazwę pojazdu, a po niej nazwę witryny. Gdy adres nie wskazuje żadnego pojazdu, strona zachowuje własny tytuł, a wtyczka SEO, która sama ustawia tytuł, zachowuje nad nim kontrolę.
- **Zajęte terminy:** jeśli strona zostanie otwarta z datami, które są już zarezerwowane (na przykład z wyszukiwarki), karta rezerwacji pokazuje cenę za dzień zamiast sumy lub zaliczki, a w sekcji „Alternatywne pojazdy” proponuje maksymalnie dwa podobne pojazdy wolne w tych dniach. Każdy z nich ma przycisk **Wybierz ten pojazd**, który otwiera stronę danego pojazdu z tymi samymi datami. Gdy klient zmieni daty, dostępność i cena od razu się odświeżają.
- **Zablokowane dni w kalendarzach:** kalendarze odbioru i zwrotu na karcie oznaczają dni zajęte przez inną rezerwację oraz dni zamknięte ręcznie tak samo jak [formularz rezerwacji](./booking-form.md): na czerwono, przekreślone, bez możliwości wyboru; zakres zwrotu nie może obejmować zajętego dnia; dzień, w którym zaczyna się inny wynajem, jest ostatnim możliwym dniem zwrotu, do godziny rozpoczęcia tego wynajmu; dzień z jedynie krótką blokadą pozostaje dostępny przed nią i po niej.
- **Dni wynajmu:** karta rezerwacji, podobnie jak pasek wyszukiwania, stosuje wartość **Domyślna liczba dni wynajmu** z ustawień rezerwacji (nigdy poniżej minimalnego okresu wynajmu).
- **Przeszłe lub nieprawidłowe daty:** godzina odbioru, która już minęła, lub data zwrotu wcześniejsza niż data odbioru nie jest wyceniana; karta pokazuje przyczynę („Godzina odbioru już minęła. Wybierz późniejszą datę lub godzinę.” / „Data zwrotu musi być późniejsza niż data odbioru.”).
- **Telefon:** legenda dostępności (Wybrane, Częściowo dostępne, Zarezerwowane, Zamknięte) przechodzi do drugiej linii zamiast wychodzić poza ekran.
- **Format liczb:** przebieg i pojemność silnika są zapisywane zgodnie z językiem strony („18,500 km” i „1.6 L” po angielsku, „18.500 km” i „1,6 L” po turecku).
- **Zapytaj o ten pojazd (Pro):** pod polem rezerwacji widnieje informacja, kto odpowiada: sprzedawca (nazwa, ocena oraz „Zwykle odpowiada w ciągu 2 godzin”, gdy sprzedawca odpowiedział już co najmniej trzy razy) lub „Masz pytanie? Odpowie administracja witryny.”. Przycisk **Zapytaj o ten pojazd** otwiera formularz pytania w Moje konto > Wiadomości; niezalogowany odwiedzający najpierw się loguje, a potem wraca do formularza. Ta informacja nie jest wyświetlana przy Twoim własnym ogłoszeniu ani w przypadku sprzedawcy, do którego nie można napisać. Zobacz [System wiadomości](../messages.md).
- **Wiele języków:** w witrynie z Polylang lub WPML komunikat o dostępności wyświetla się w języku każdego odwiedzającego.
- **Otwarcie bez dat:** karta rezerwacji startuje z datami, w których pojazd jest wolny.
- **Nieznany pojazd:** adres pojazdu, który nie istnieje lub nie jest opublikowany, wyświetla stronę „nie znaleziono” (404) Twojej witryny.
- **Przykładowy pojazd:** zamiast karty rezerwacji odwiedzający widzą komunikat **To jest przykładowy pojazd i nie można go wynająć.** Zobacz [Przykładowe pojazdy](../setup-wizard.md#sample-vehicles).

## Uwagi dla deweloperów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-vehicle-details-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Szczegóły pojazdu została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 27.12.2026 | 6.8.0 | Otwieranie na wolnych datach; nieznany pojazd zwraca 404; komunikat o przykładowym pojeździe. |
| 15.12.2026 | 6.6.2 | Kalendarze karty oznaczają dni zajęte przez inną rezerwację i dni zamknięte ręcznie. |
| 02.12.2026 | 6.5.1 | Karta rezerwacji stosuje ustawienie Domyślna liczba dni wynajmu. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galeria z jednym do czterech zdjęć, nazwa pojazdu w tytule przeglądarki, „Zapytaj o ten pojazd” pod polem rezerwacji. |
| 18.11.2026 | 6.4.0 | Propozycje przy zajętych terminach, komunikaty o datach, format liczb i wielojęzyczny komunikat o dostępności. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
