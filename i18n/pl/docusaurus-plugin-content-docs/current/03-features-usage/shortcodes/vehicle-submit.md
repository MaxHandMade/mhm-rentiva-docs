---
title: "Zgłaszanie pojazdów przez sprzedawców"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu zgłaszania pojazdów przez sprzedawców (Vendor Vehicle Submission)."
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł zgłaszania pojazdów przez sprzedawców jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Zgłaszanie pojazdów przez sprzedawców

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł zgłaszania pojazdów przez sprzedawców (Vendor Vehicle Submission) służy do obsługi i prezentowania odwiedzającym procesów zgłaszania pojazdów przez **sprzedawców** na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu pokazujący wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_vehicle_submit]
```

Możesz też wstawić go wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Vendor Vehicle Submission”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| - | - | Ten shortcode nie przyjmuje żadnych parametrów. |


## Funkcje

### 📱 Responsywny wygląd
- **Urządzenia mobilne:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których moduł jest używany.

### 🚗 Wybór lokalizacji i tras transferu (v4.23.0)

Od wersji v4.23.0 formularz zgłaszania pojazdu zawiera pola przeznaczone dla modułu transferów.

#### Wybór lokalizacji filtrowany według miasta
Lokalizacje transferu są automatycznie filtrowane na podstawie wartości meta `_vendor_city` sprzedawcy. Zapytanie odbywa się przez `LocationProvider::get_by_city()`. Sprzedawcy widzą i mogą wybierać tylko lokalizacje należące do ich własnego miasta.

- **Klucz meta:** `_mhmrentiva_transfer_locations` (tablica)
- **Klucz meta:** `_mhmrentiva_transfer_routes` (tablica)

#### Wprowadzanie ceny dla każdej trasy
Dla każdej wybranej trasy sprzedawca może wprowadzić własną cenę w zakresie `min_price` / `max_price` ustalonym przez administratora. Ceny spoza zakresu są odrzucane.

- **Klucz meta:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Wartość zastępcza:** jeśli sprzedawca nie ustawił ceny, używana jest wartość `base_price` trasy.

#### Pojemność pasażerska i bagażowa
- **Liczba pasażerów:** maksymalna liczba pasażerów, jaką pojazd może przewieźć.
- **Duży bagaż:** maksymalna liczba dużych walizek.
- **Mały bagaż:** maksymalna liczba małych toreb/bagażu podręcznego.

#### Przesyłanie dokumentu pojazdu (dowodu rejestracyjnego)
Sprzedawca może przesłać dowód rejestracyjny pojazdu za pomocą formularza. Dokument jest sprawdzany przez administratora w celu weryfikacji.

### 🖥️ W panelu sprzedawcy (6.7.0)

Przycisk **+ Nowe ogłoszenie** w panelu sprzedawcy otwiera ten formularz wewnątrz panelu ([Zarządzanie sprzedawcami](/docs/vendor/vendor-management#vendor-panel)). Sekcje: **Szczegóły pojazdu**, **Krótki opis**, **Cena i dane techniczne**, **Rodzaj usługi**, **Cechy i wyposażenie pojazdu** oraz **Dokumenty i zdjęcia**.

- **Miejscowość:** pochodzi z sekcji **Mój profil** sprzedawcy i jest tylko do odczytu (link prowadzi do profilu). Serwer również ogranicza miasto, lokalizację i trasę do tego miasta.
- **Miejsce odbioru:** pole pojawia się, gdy sprzedawca ma do wyboru lokalizacje wynajmu; pojazdy przeznaczone wyłącznie do transferów go nie mają. Kolor i przebieg są opcjonalne. Pole **Pojemność silnika (L)** nie jest wymagane dla pojazdu elektrycznego.
- **Zdjęcia:** gromadzą się w miarę dodawania ich przez sprzedawcę; pierwsze jest zdjęciem głównym, każde można usunąć, a licznik pokazuje, ile zostało dodanych (od minimum do maksimum ustawionego w **Ustawienia > Platforma sprzedawców**; domyślnie 4 i 8).
- **Dokumenty:** **Dowód rejestracyjny pojazdu** i **Ubezpieczenie pojazdu** widzi wyłącznie administrator witryny.
- **Po wysłaniu:** jeśli obowiązuje opłata za ogłoszenie, sprzedawca przechodzi na stronę płatności, a ogłoszenie trafia do weryfikacji po jej opłaceniu; w przeciwnym razie trafia do weryfikacji od razu. Po zatwierdzeniu pozostaje aktywne przez okres ważności ogłoszenia. Przycisk **Przejdź do moich ogłoszeń** prowadzi z powrotem do panelu.

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-vehicle-submit-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.
- **Pola transferu:** są pokazywane/ukrywane przełącznikiem JS, gdy rodzaj usługi jest ustawiony na „Transfer” lub „Oba”.

## Podsumowanie sekcji
- Formularz zgłaszania pojazdów przez sprzedawców zawiera, oprócz podstawowych informacji o pojeździe, wybór lokalizacji/tras transferu, ceny dla poszczególnych tras oraz pola pojemności.
- Filtrowanie według miasta sprawia, że sprzedawcy widzą tylko lokalizacje ze swojego regionu.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Opisano formularz w panelu sprzedawcy. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 27.03.2026 | 4.23.0 | Opisano wybór lokalizacji/tras transferu filtrowany według miasta, ceny dla poszczególnych tras, pola pojemności i przesyłanie dowodu rejestracyjnego. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
