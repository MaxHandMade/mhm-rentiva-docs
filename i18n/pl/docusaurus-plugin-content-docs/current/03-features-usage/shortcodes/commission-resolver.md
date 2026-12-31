---
title: "Commission Resolver"
description: "Przewodnik użytkowania i dokumentacja techniczna modułu Commission Resolver."
sidebar_position: 9
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Zobacz [Wersje — Lite i Pro](/docs/), aby poznać pełny podział, lub kup wersję Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł Commission Resolver jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Commission Resolver

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł Commission Resolver służy do zarządzania procesami dotyczącymi **konta** i prezentowania ich odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
Tutaj zostanie dodany zrzut ekranu pokazujący wygląd tego modułu na froncie (widoczny dla odwiedzających).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_commission_resolver]
```

Możesz go też wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **"MHM Rentiva → Commission Resolver"**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| - | - | Ten shortcode nie przyjmuje żadnych parametrów. |


## Funkcje

### 📱 Responsywny projekt
- **Urządzenia mobilne:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok z skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-commission-resolver-wrapper`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itp.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Commission Resolver została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
