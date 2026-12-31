---
title: "Kalendarz dostępności"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Kalendarz dostępności."
sidebar_position: 6
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Kalendarz dostępności jako standardowe źródło informacji, obejmujące zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Kalendarz dostępności

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł Kalendarz dostępności służy do zarządzania dostępnością **rezerwacji** i prezentowania jej odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-availability-calendar.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_availability_calendar vehicle_id=""]
```

Możesz go też wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **„MHM Rentiva → Kalendarz dostępności”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Steruje działaniem filtra **funkcji** modułu. |
| `show_pricing` | `apply_filters(mhmrentiva_availability_calendar_show_pricing` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_booking_button` | `apply_filters(` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `theme` | `apply_filters(mhmrentiva_availability_calendar_theme` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `months_ahead` | `apply_filters(mhmrentiva_availability_calendar_months_ahead` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `months_to_show` | `apply_filters(mhmrentiva_availability_calendar_months_to_show` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `start_month` | `(empty)` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_weekends` | `apply_filters(mhmrentiva_availability_calendar_show_weekends` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `show_past_dates` | `apply_filters(mhmrentiva_availability_calendar_show_past_dates` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `class` | `(empty)` | Steruje **ogólnym** układem modułu. |


## Funkcje

### 📱 Responsywny projekt
- **Telefon:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których użyto modułu.

## Jak czytać kalendarz

| Dzień | Znaczenie |
| :--- | :--- |
| Dostępny | Wolny przez cały dzień. |
| Częściowo dostępny | Tego dnia kończy się lub zaczyna rezerwacja. Dzień zwrotu pojazdu pokazuje „11:00 →” (godzina zwrotu plus czas buforowy, zaokrąglona w górę do pełnej połówki godziny); dzień odbioru pokazuje „→ 09:00” (godzina odbioru minus bufor, zaokrąglona w dół). Komórka jest wypełniona do połowy; na telefonie wyświetlana jest skrócona godzina. |
| Zarezerwowany | Zajęty przez rezerwację. |
| Zamknięty (przekreślony) | Ten dzień został przez ciebie zamknięty ręcznie. Nie jest już wyświetlany jako „Zarezerwowany”. |

Legenda pod kalendarzem zawiera pozycje: Dostępny, Częściowo dostępny, Zarezerwowany, Zamknięty i Miniony.

Jeśli klient wybierze dzień zwrotu pojazdu jako początek wynajmu, godzina odbioru zostanie przesunięta na tę godzinę, panel o tym poinformuje („W dniu ... pojazd jest wolny od ...; ustawiono tę godzinę.”), a link rezerwacji przekaże tę godzinę. Dzień oznaczony „→ 09:00” może być wyłącznie dniem zwrotu pojazdu; jeśli wybrana godzina zwrotu jest późniejsza, kalendarz wyświetli ostrzeżenie („W dniu ... pojazd jest wolny do ... Wybierz wcześniejszy dzień zwrotu.”).

### „Nie znaleziono pojazdu.”
Jeśli parametr `vehicle_id` shortcode'u wskazuje pojazd, który już nie istnieje lub nie może być wynajęty, kalendarz wyświetli komunikat **Nie znaleziono pojazdu.** Sprawdź identyfikator w shortcodzie.

:::info Pamięć podręczna stron po aktualizacji do wersji 6.4.0
Po aktualizacji wyczyść pamięć podręczną stron (u dostawcy hostingu, w LiteSpeed Cache, WP Rocket itp.). Strona zapisana w pamięci podręcznej w wersji 6.3.x zachowuje stary formularz rezerwacji i stary kod HTML kalendarza, przez co nowe skrypty nie mogą na niej działać. Własna, krótkotrwała pamięć podręczna MHM Rentiva odświeża się sama. Zobacz [Wydajność i pamięć podręczna](../../06-faq/performance-cache.md).
:::

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-availability-calendar-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Kalendarz dostępności została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 18.11.2026 | 6.4.0 | Dni częściowo dostępne i zamknięte, podpowiedzi godzin, komunikat „Nie znaleziono pojazdu.” oraz uwaga o pamięci podręcznej stron. |
| 11.10.2026 | 6.2.0 | Usunięto `show_seasonal_prices`, `show_discounts`, `start_date` i `integrate_pricing`: wersja 6.2.0 już ich nie odczytuje. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
