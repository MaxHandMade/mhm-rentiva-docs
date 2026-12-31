---
title: "Wyniki transferów"
description: "Przewodnik użytkowania i dokumentacja techniczna modułu Wyniki transferów."
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł Wyniki transferów jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Wyniki transferów

## Spis treści
- Użycie
- Funkcje
- Uwagi dla deweloperów

Moduł Wyniki transferów wyświetla listę pojazdów, które mogą wykonać transfer wyszukany przez odwiedzającego za pomocą [formularza wyszukiwania](./transfer-search.md).

## Użycie

:::tip OBRAZ WKRÓTCE
Tutaj zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_transfer_results]
```

Możesz też wstawić go wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Transfer Results”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `layout` | `list` | `list` wyświetla jedną szeroką kartę w wierszu, `grid` wyświetla kilka. Odwiedzający mogą przełączać widok przyciskami **Lista** i **Siatka**. |
| `columns` | `2` | Liczba kart w wierszu w widoku siatki (od 1 do 4). |
| `order` | `asc` | `asc` wyświetla najpierw najtańsze, `desc` najpierw najdroższe. Strona otwiera się w tej kolejności i nie jest ponownie sortowana po załadowaniu. |
| `show_price` | `1` | Cena na każdej karcie. |
| `show_booking_button` | `1` | Przycisk **Wybierz**. |
| `show_passenger_count` | `1` | „Do N pasażerów” na każdej karcie. |
| `show_luggage_info` | `1` | Pojemność bagażowa na każdej karcie. |
| `show_route_info` | `1` | Odległość na każdej karcie. |
| `show_vehicle_details` | `1` | Czas trwania na każdej karcie. |
| `show_favorite_button`, `show_compare_button` | `1` | Przyciski ulubionych i porównania. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | Trasa, data i godzina oraz liczba osób i bagaży w podsumowaniu wyszukiwania. |

## Co wyświetla strona

- **Twoje wyszukiwanie:** Trasa, data i godzina oraz liczba osób i bagaży, z linkiem **Zmień wyszukiwanie** prowadzącym z powrotem do formularza wyszukiwania.
- **Rodzaj pojazdu:** Wiersz filtrów (**Wszystko** i każdy typ pojazdu) z liczbą pojazdów na trasie.
- **Sortowanie:** **Cena: od najniższej**, **Cena: od najwyższej** lub **Pojemność: od największej**.
- **Lista lub siatka:** Każdy pojazd ma własną kartę ze zdjęciem, typem, pojemnością, bagażami i czasem trwania oraz ceną **Łącznie**. Gdy podróżuje kilka osób, wyświetlana jest również cena za osobę. Na telefonie karta pokazuje cenę, przycisk ulubionych i **Wybierz** w jednym wierszu.
- **Wiersz sprzedawcy:** Pojazd należący do sprzedawcy ma etykietę **Dealer**, nazwę sprzedawcy (link do jego profilu) oraz ocenę sprzedawcy, jeśli taką posiada.
- **Wybierz:** Otwiera okno **Dokończ swoją podróż** (numer lotu przy odbiorze z lotniska, usługi dodatkowe i suma), a następnie dodaje transfer do koszyka. Zobacz [VIP Transfer](../vip-transfer.md).
- **Brak wyników:** „Nie znaleziono transferów” z przyciskiem **Zmień wyszukiwanie**.

## Funkcje

### 📱 Responsywny design
- **Telefon:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Ładowanie warunkowe:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla deweloperów

- **Struktura HTML:** Strona jest opakowana w element z klasą `.rvs-transfer-results`; każda karta pojazdu używa `.rvs-transfer-card`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona wyników wyświetla jedną kartę na pojazd, z filtrem typu, sortowaniem, widokiem listy lub siatki oraz wierszem sprzedawcy.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Strona wyników przeprojektowana: podsumowanie trasy, filtr typu, sortowanie, lista i siatka, wiersz sprzedawcy; dodano listę parametrów. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
