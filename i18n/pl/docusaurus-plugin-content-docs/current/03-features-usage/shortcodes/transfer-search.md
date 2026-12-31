---
title: "Formularz wyszukiwania transferu"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu formularza wyszukiwania transferu."
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Wersje — Lite i Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł formularza wyszukiwania transferu jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Formularz wyszukiwania transferu

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Formularz wyszukiwania transferu to pasek wyszukiwania, za pomocą którego odwiedzający szukają **transferu**. Wybierają, gdzie transfer się zaczyna i kończy, kiedy się odbywa oraz ile będzie osób i bagaży, a strona [wyników](./transfer-results.md) pokazuje pojazdy, które mogą go zrealizować.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu pokazujący wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode’u:

```shortcode
[rentiva_transfer_search]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Formularz wyszukiwania transferu”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `button_text` | puste | Tekst przycisku wyszukiwania. Puste pole wyświetla „Szukaj transferu”. |
| `show_pickup` | `1` | `0` ukrywa pole **Od**. |
| `show_dropoff` | `1` | `0` ukrywa pole **Miejsce docelowe**. |

## Co zawiera pasek

- **Od** i **Miejsce docelowe:** listy lokalizacji dostępnych dla transferów. Przycisk między nimi zamienia je miejscami. Wybranie tego samego miejsca w obu polach jest odrzucane, podobnie jak para, między którą nie ma trasy.
- **Data** i **Godzina.**
- **Pasażerowie i bagaż:** jeden przycisk pokazujący krótkie podsumowanie, na przykład „2 pasażerów · 1 bagaż”. Otwiera liczniki **Dorośli** (12 lat i więcej, co najmniej 1), **Dzieci** (do 11 lat), **Duże bagaże** i **Małe bagaże**, a przycisk **Gotowe** je zamyka.
- **Szukaj transferu:** otwiera stronę wyników.

Link z sekcji [popularnych tras](./popular-routes.md) otwiera pasek z już wybranymi polami **Od** i **Miejsce docelowe** (parametry zapytania `origin_id` i `destination_id`).

## Funkcje

### 📱 Responsywny projekt
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Ładowanie warunkowe:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** pasek jest opakowany w element z klasą `.rvs-transfer-search`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Pasek wyszukiwania przyjmuje trasę, datę, godzinę oraz jedną połączoną kontrolkę pasażerów i bagażu.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Przebudowano pasek wyszukiwania: przycisk zamiany i jedna kontrolka pasażerów i bagażu; dodano listę parametrów. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
