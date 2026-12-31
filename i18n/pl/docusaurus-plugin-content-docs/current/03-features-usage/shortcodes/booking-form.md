---
title: "Formularz rezerwacji"
description: "Przewodnik po użyciu i dokumentacja techniczna modułu Formularz rezerwacji."
sidebar_position: 8
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Formularz rezerwacji jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Formularz rezerwacji

## Spis treści
- Użycie
- Funkcje
- Uwagi dla programistów

Moduł Formularz rezerwacji służy do zarządzania procesami **rezerwacji** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użycie

![Widok tego shortcode’u na stronie](/img/docs/screens/sc-booking-form.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode’u:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

Możesz też wstawić go wizualnie w edytorze bloków Gutenberg, wybierając **"MHM Rentiva → Booking Form"**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Steruje działaniem filtra **funkcji** modułu. |
| `start_date` | `(empty)` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `end_date` | `(empty)` | Steruje działaniem **przepływu pracy** modułu. |
| `show_vehicle_selector` | `1` | Steruje **ogólnym** sposobem wyświetlania modułu. |
| `default_days` | `(from settings)` | Steruje działaniem **przepływu pracy** modułu. |
| `show_addons` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `class` | `(empty)` | Steruje **ogólnym** układem modułu. |
| `redirect_url` | `(empty)` | Steruje działaniem **przepływu pracy** modułu. |
| `enable_deposit` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `form_title` | `(empty)` | Steruje działaniem **treści** modułu. |
| `show_vehicle_info` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |
| `show_time_select` | `1` | Przełącznik widoczności. `1` (wł.) lub `0` (wył.). |

### Zaliczka i płatność pozostałej kwoty

Gdy opcja **Płatność pozostałej kwoty** jest ustawiona na **Online, przed końcem okresu bezpłatnego anulowania** (zobacz [Płatność pozostałej kwoty](../../02-core-configuration/payments.md#remaining-payment)), opcja zaliczki brzmi „Zapłać zaliczkę teraz, a pozostałą kwotę online przed końcem okresu bezpłatnego anulowania”. Opcja zaliczki nie jest oferowana, gdy do odbioru zostało mniej niż liczba godzin bezpłatnego anulowania plus 24 godziny; klient płaci wtedy pełną kwotę. Rezerwacja dokonana w ten sposób jest opłacana osobno: nie może znajdować się w koszyku razem z innymi produktami i nie można użyć kuponów.


## Funkcje

### 📱 Responsywny projekt
- **Urządzenia mobilne:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Warto wiedzieć

### Umowa wynajmu
Jeśli włączysz opcję **Wymagaj umowy wynajmu** (zobacz [Ustawienia rezerwacji](../../02-core-configuration/booking-settings.md)), formularz wyświetla sekcję **Umowa wynajmu** pod usługami dodatkowymi: przewijane pole tekstowe i pole wyboru **Przeczytałem/am i akceptuję umowę wynajmu.** Klient, który go nie zaznaczy, zobaczy komunikat „Aby dokończyć rezerwację, zaakceptuj umowę wynajmu.”, a rezerwacja zostanie odrzucona — w przeglądarce i ponownie na serwerze. Data i godzina akceptacji oraz wersja tekstu są zapisywane razem z rezerwacją. Komunikat pojawia się raz, pod polem, a fokus klawiatury przenosi się na niego.

Jeśli edytujesz tekst w czasie, gdy klient ma już otwartą stronę (lub jej kopię z pamięci podręcznej), jego zgłoszenie zostanie odrzucone z komunikatem „Umowa wynajmu uległa zmianie. Odśwież stronę i zapoznaj się z nią przed dokonaniem rezerwacji.”, a klient zapozna się z nowym tekstem. Umowa nie jest wyświetlana przy rezerwacjach transferów.

### Daty zwrotu i odbioru
- Jeśli zwrot pojazdu przypada przed odbiorem (lub w tym samym momencie), formularz wyświetla komunikat „Data zwrotu musi być późniejsza niż data odbioru.” i blokuje przycisk **Zarezerwuj**, dopóki daty nie zostaną poprawione.
- Klient nie może wycenić ani zarezerwować godziny odbioru, która już minęła: „Godzina odbioru już minęła. Wybierz późniejszą datę lub godzinę.” Administrator nadal może ręcznie wprowadzić rezerwację z przeszłości.

### Godziny i daty akceptowane przez formularz
- Godziny odbioru i zwrotu są wyświetlane co pół godziny, więc odbiór o 10:30 wybrany na stronie pojazdu zostaje zachowany.
- Jeśli formularz zostanie otwarty z datą odbioru, której nie można zarezerwować (miniona, ten sam dzień, gdy jest to wyłączone, lub zbyt odległa), formularz podaje przyczynę i startuje z pustymi datami.
- Data zwrotu może wykraczać poza limit rezerwacji z wyprzedzeniem, maksymalnie o maksymalną liczbę dni wynajmu. Długi wynajem, który zaczyna się w ramach limitu, nie jest skracany.
- Odwiedzający nie mogą wybrać [pojazdu przykładowego](../setup-wizard.md#sample-vehicles).

### Dni zajęte przez pojazd
Po wybraniu pojazdu kalendarze odbioru i zwrotu pokazują to samo co kalendarz na stronie pojazdu. Dni zajęte przez inną rezerwację oraz dni zamknięte przez ciebie ręcznie są czerwone, przekreślone i nie można ich wybrać.

- **Odbiór:** nie można wybrać dnia, w którym zaczyna się inny wynajem. Dzień, w którym wynajem się kończy („wolny po \<time>”), można wybrać.
- **Zwrot:** po wybraniu odbioru zakres nie może obejmować pierwszego zajętego dnia. Wolne dni za nim są szare: nie są zarezerwowane, tylko niedostępne przy tym odbiorze.
- Dzień, w którym zaczyna się inny wynajem, może być ostatnim dniem zwrotu, jeśli godzina zwrotu nie jest późniejsza niż godzina, do której kalendarz pokazuje ten dzień jako wolny: początek tamtego wynajmu albo wcześniej, jeśli ustawisz bufor między wynajmami.
- Dzień, w którym występuje tylko krótka blokada (kilka godzin, na przykład rezerwacja wprowadzona przez personel), pozostaje dostępny dla zwrotu przed tą blokadą i odbioru po niej.

Sprawdzanie konfliktów po stronie serwera pozostaje bez zmian.

### Gdy pojazd jest zajęty
Jeśli wybrany pojazd jest zarezerwowany w tych dniach, formularz wyświetla komunikat „Wybrany pojazd jest niedostępny, ale możemy zaproponować podobne pojazdy:” i wyświetla listę wolnych pojazdów w tych samych dniach, każdy z przyciskiem **Wybierz ten pojazd**, który zachowuje daty.

:::info Pamięć podręczna stron po aktualizacji do 6.4.0
Po aktualizacji wyczyść jednorazowo pamięć podręczną stron. Zobacz [Wydajność i pamięć podręczna](../../06-faq/performance-cache.md).
:::

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-booking-form-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Formularz rezerwacji została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 27.12.2026 | 6.8.0 | Godziny co pół godziny; odrzucona data odbioru otwiera pusty formularz z podaniem przyczyny; data zwrotu poza limitem rezerwacji z wyprzedzeniem; pojazdy przykładowe. |
| 15.12.2026 | 6.6.2 | Kalendarze odbioru i zwrotu pokazują dni zajęte przez inną rezerwację i dni zamknięte ręcznie. |
| 02.12.2026 | 6.5.1 | Komunikat dotyczący umowy jest wyświetlany raz pod polem i przejmuje fokus. |
| 18.11.2026 | 6.4.0 | Opisano umowę wynajmu, sprawdzanie dat i propozycje podobnych pojazdów. |
| 01.12.2026 | 6.5.0 | Treść i zasady opcji zaliczki przy płatności pozostałej kwoty online. |
| 11.10.2026 | 6.2.0 | Usunięto `min_days`, `max_days`, `show_payment_options` i `default_payment`: wersja 6.2.0 już ich nie odczytuje; ustawienia globalne nadal obowiązują. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
