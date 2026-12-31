---
title: "Formularz zgłoszeniowy sprzedawcy"
description: "Przewodnik użytkowania i dokumentacja techniczna modułu Formularz zgłoszeniowy sprzedawcy."
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje możliwość dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Wersje — Lite i Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł Formularz zgłoszeniowy sprzedawcy jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Formularz zgłoszeniowy sprzedawcy

## Spis treści
- Użytkowanie
- Funkcje
- Uwagi dla programistów

Moduł Formularz zgłoszeniowy sprzedawcy służy do zarządzania procesem dołączania **sprzedawców** i prezentowania go odwiedzającym na platformie MHM Rentiva.

## Użytkowanie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu przedstawiający wygląd tego modułu na froncie (od strony odwiedzającego).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_vendor_apply]
```

Możesz też wstawić go wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Vendor Application Form”**.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| - | - | Ten shortcode nie przyjmuje żadnych parametrów. |


## Funkcje

### 📱 Responsywny projekt
- **Telefon:** Układ jednokolumnowy.
- **Tablet (poniżej 782px):** Zoptymalizowany widok.
- **Komputer:** Pełny widok ze skonfigurowaną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Inteligentne buforowanie:** Zapytania do bazy danych są optymalizowane i buforowane przez system.
- **Warunkowe ładowanie:** Zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

### 📜 Umowa sprzedawcy

Gdy opcja **Wymagaj umowy sprzedawcy** jest włączona (**Ustawienia → Platforma sprzedawców → Umowa sprzedawcy**), formularz wyświetla treść umowy oraz wymagane pole wyboru zgody; bez jego zaznaczenia nie można wysłać wniosku. Jeśli treść jest pusta, zamiast niej wyświetlany jest wbudowany szablon. Jest to punkt wyjścia, a nie porada prawna: przejrzyj go i dostosuj do swojej działalności oraz lokalnych przepisów. Treść obsługuje `# Heading`, `**bold**`, `- list item` i `---`. Zobacz [Dołączanie sprzedawców](/docs/vendor/onboarding).

### 📝 Sekcje i stany formularza

Formularz zawiera sekcje **Dane osobowe** (imię i nazwisko oraz e-mail pochodzą z konta; pytamy o telefon i miasto), **Dane finansowe** (**Imię i nazwisko właściciela konta**, **IBAN**, opcjonalnie **Urząd skarbowy** i **Numer podatkowy**), **O tobie** (**Krótki opis**), **Wymagane dokumenty** oraz, gdy umowa jest włączona, **Umowa sprzedawcy**. Numer IBAN jest sprawdzany podczas wysyłania formularza. Ten sam formularz otwiera się w zakładce **Zostań sprzedawcą** w sekcji Moje konto.

Co odwiedzający widzi zamiast formularza: prośbę o zalogowanie (gdy nie jest zalogowany); *Twój wniosek jest rozpatrywany.* po wysłaniu; *Jesteś już sprzedawcą w tej witrynie.* z przyciskiem **Przejdź do panelu sprzedawcy**; *Twoje konto sprzedawcy zostało zawieszone.*; komunikat, że przyjmowanie nowych wniosków jest zamknięte; oraz, w przypadku konta, które anulowałeś i zablokowałeś, *To konto nie może ubiegać się o status sprzedawcy.* z przyciskami **Przeglądaj pojazdy** i **Napisz do administracji witryny**. Zobacz [Dołączanie sprzedawców](/docs/vendor/onboarding).

## Uwagi dla programistów

- **Struktura HTML:** Wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-vendor-apply-wrapper`.
- **Dostosowywanie:** Zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.

## Podsumowanie sekcji
- Strona Formularz zgłoszeniowy sprzedawcy została dostosowana do standardowej struktury dokumentacji ze spójnymi nagłówkami referencyjnymi.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Udokumentowano sekcje formularza i stany widoczne dla odwiedzającego. |
| 18.11.2026 | Pro 6.5.0 | Udokumentowano umowę sprzedawcy wyświetlaną w formularzu wraz z wbudowanym szablonem dla pustej treści. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
