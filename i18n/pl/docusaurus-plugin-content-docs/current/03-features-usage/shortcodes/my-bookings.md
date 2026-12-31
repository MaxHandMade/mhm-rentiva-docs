---
title: "Rezerwacje na koncie"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu Account Bookings."
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Account Bookings jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Account Bookings

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł Account Bookings służy do zarządzania procesami rezerwacji powiązanymi z **kontem** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu w interfejsie frontowym (widocznym dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_my_bookings limit="10"]
```

Możesz go też wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **„MHM Rentiva → Account Bookings”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `limit` | `10` | Maksymalna liczba wyświetlanych elementów. |
| `status` | `(empty)` | Steruje zachowaniem modułu w zakresie **przepływu pracy**. |
| `order` | `DESC` | Steruje **ogólnym** kierunkiem sortowania w module. |
| `hide_nav` | `false` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |

Opcje **Ukryj nawigację** i **Pokaż zdjęcie pojazdu** nie są już dostępne w edytorach. Przy aktywnym WooCommerce (MHM Rentiva go wymaga) nigdy nie miały żadnego efektu, więc strony, które nadal je zawierają, wyświetlają się tak samo.


## Strona Moje konto {#my-account-page}

Ekrany rezerwacji, ulubionych, płatności i wiadomości znajdują się na stronie **Moje konto** WooCommerce. Menu ma postać **jednego rzędu kart nad treścią**. Karty, które nie mieszczą się w szerokości strony, trafiają do menu **Więcej**, a na telefonie rząd przewija się w poziomie. Karta pokazuje licznik, gdy jest co liczyć, na przykład „Moje rezerwacje (2)” dla nadchodzących rezerwacji.

### Szczegóły rezerwacji

Otwórz rezerwację, aby zobaczyć jej pojazd, daty, kwoty i oś czasu.

Zamówienia płatności pozostałej kwoty pojawiają się na osi czasu jako **Saldo opłacone** (od wersji 6.6.1).

- **Odbiór** i **Zwrot** pokazują datę i godzinę, a pod każdym z nich miejsce.
- W przypadku rezerwacji **transferu** drugi wiersz ma etykietę **Przyjazd**: wiersz odbioru pokazuje miejsce wyjazdu, a wiersz przyjazdu miejsce docelowe; oś czasu używa tych samych dwóch miejsc. Podsumowanie do druku pokazuje **Trasa** (miejsce początkowe → miejsce docelowe). Wynajem nadal pokazuje lokalizację pojazdu.
- Gdy rezerwacja ma pozostałą kwotę, przycisk **Zapłać pozostałą kwotę** otwiera płatność za nią. Jeśli pozostała kwota jest opłacana online, rezerwacja pokazuje też, do kiedy trzeba zapłacić i co się stanie, jeśli płatność nie zostanie dokonana (zobacz [Płatność pozostałej kwoty](../../02-core-configuration/payments.md#remaining-payment)). Dla takiej rezerwacji przesyłanie potwierdzenia płatności nie jest dostępne.
- Gdy pozostała kwota jest płacona przy odbiorze, a zaliczka nie została jeszcze pobrana, przycisk **Zapłać pozostałą kwotę** nie jest wyświetlany. Rezerwacja pokazuje komunikat „Twoja zaliczka nie została jeszcze otrzymana. Skontaktujemy się z Tobą w sprawie płatności.”
- Potwierdzenie przelewu bankowego może być plikiem JPG, PNG lub PDF o rozmiarze do 5 MB (lub do limitu przesyłania serwera, jeśli jest niższy).

![Szczegóły rezerwacji w Moje konto](/img/docs/screens/account-booking-remaining.webp)

*Moje konto > szczegóły rezerwacji z zaliczką, której pozostała kwota jest opłacana online*

## Funkcje

### 📱 Projekt responsywny
- **Telefon:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-my-bookings-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Account Bookings została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 15.12.2026 | 6.6.1 | Zamówienia płatności pozostałej kwoty są wyświetlane na osi czasu rezerwacji jako **Saldo opłacone**. |
| 03.12.2026 | 6.5.2 | Brak przycisku Zapłać pozostałą kwotę przed pobraniem zaliczki; limit rozmiaru potwierdzenia płatności. |
| 02.12.2026 | 6.5.1 | Opcje Ukryj nawigację i Pokaż zdjęcie pojazdu usunięte z edytorów (nie miały efektu). |
| 01.12.2026 | 6.5.0 | Menu Moje konto jako rząd kart z menu Więcej; miejsce początkowe i docelowe transferu w szczegółach rezerwacji; wiersze dotyczące płatności pozostałej kwoty. |
| 11.10.2026 | 6.2.0 | Usunięto `orderby`: wersja 6.2.0 już go nie odczytuje. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
