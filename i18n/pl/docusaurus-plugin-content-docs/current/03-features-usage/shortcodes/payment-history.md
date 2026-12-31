---
title: "Płatności konta"
description: "Przewodnik użytkowania i dokumentacja techniczna modułu Płatności konta."
sidebar_position: 5
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Płatności konta jako standardową dokumentację referencyjną, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Płatności konta

## Spis treści
- Użycie
- Funkcje
- Uwagi dla programistów

Moduł Płatności konta służy do zarządzania historią płatności **konta** i prezentowania jej odwiedzającym na platformie MHM Rentiva.

## Użycie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode’u:

```shortcode
[rentiva_payment_history limit="20"]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Account Payments”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `limit` | `20` | Maksymalna liczba wyświetlanych elementów. |
| `hide_nav` | `false` | Przełącznik widoczności. `1` (włączone) lub `0` (wyłączone). |

Opcja **Ukryj nawigację** nie jest już dostępna w edytorach. Przy aktywnym WooCommerce (wymaganym przez MHM Rentiva) nigdy nie miała żadnego efektu, więc strony, które nadal ją zawierają, wyświetlają się tak samo.

Płatność dokonana poza WooCommerce ma jako metodę **Płatność offline**; e-maile dotyczące rezerwacji używają tej samej etykiety.


## Funkcje

### 📱 Responsywny wygląd
- **Urządzenia mobilne:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-payment-history-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Płatności konta została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 03.12.2026 | 6.5.2 | Płatność offline zamiast surowego klucza metody. |
| 02.12.2026 | 6.5.1 | Usunięto opcję Ukryj nawigację z edytorów (nie miała efektu). |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
