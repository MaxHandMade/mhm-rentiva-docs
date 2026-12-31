---
title: "Formularz kontaktowy"
description: "Instrukcja obsługi i dokumentacja techniczna modułu Formularz kontaktowy."
sidebar_position: 10
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje moduł Formularz kontaktowy jako standardową dokumentację, obejmującą zarówno aspekty techniczne, jak i operacyjne.
:::

# 🚗 Formularz kontaktowy

## Spis treści
- Użycie
- Parametry
- Ochrona przed spamem
- Czytanie wiadomości
- Uwagi dla programistów

Formularz kontaktowy pozwala odwiedzającym napisać do ciebie bezpośrednio z twojej witryny. Każda wiadomość jest zapisywana w **MHM Rentiva > Wiadomości kontaktowe** i wysyłana do ciebie e-mailem.

## Użycie

![Widok tego shortcode'u na stronie](/img/docs/screens/sc-contact.webp)

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_contact]
```

Możesz go też wstawić wizualnie w edytorze blokowym Gutenberg, wybierając **„MHM Rentiva → Formularz kontaktowy”**. Kreator konfiguracji tworzy za ciebie stronę z formularzem kontaktowym.

### Parametry

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `type` | `general` | Typ formularza: `general`, `booking`, `support` lub `feedback`. |
| `show_topic_selector` | `1` | Pozwala odwiedzającemu wybrać temat. Ustaw na `0`, aby `type` pozostał stały. |
| `title` | puste | Własny tytuł. |
| `description` | puste | Własny opis. |
| `show_phone` | `1` | Pokazuje pole numeru telefonu. |
| `show_company` | `0` | Pokazuje pole nazwy firmy. |
| `show_vehicle_selector` | `0` | Pokazuje wybór pojazdu (dla zapytań o rezerwację). |
| `show_priority` | `0` | Pokazuje wybór priorytetu (dla zgłoszeń do wsparcia). |
| `show_attachment` | `1` | Pokazuje pole załącznika. |
| `show_booking_id_field` | `0` | Pokazuje pole numeru rezerwacji. |
| `show_company_info` | `1` | Pokazuje ramkę z danymi kontaktowymi (uzupełnianymi w **Ustawienia > Ogólne > Marka i dane kontaktowe**). |
| `redirect_url` | puste | Strona otwierana po pomyślnym wysłaniu (tylko w tej samej witrynie). |
| `success_message` | puste | Zastępuje domyślny komunikat o powodzeniu. |
| `email_to` | puste | Wysyła wiadomości z tego formularza na inny adres zamiast do domyślnego odbiorcy. |
| `auto_reply` | `1` | Wysyła odwiedzającemu automatyczną odpowiedź. |
| `theme` | `default` | `default`, `compact` lub `detailed`. |
| `class` | puste | Dodatkowa klasa CSS. |

## Ochrona przed spamem

Formularz nie wymaga konfiguracji i nie każe odwiedzającemu niczego rozwiązywać. Wiadomość, która wygląda na spam, jest zapisywana ze statusem **Spam** i nie jest wysyłany żaden e-mail ani automatyczna odpowiedź; odwiedzający widzi zwykły komunikat o „otrzymaniu”, więc bot niczego się nie dowiaduje. Wiadomość jest traktowana jako spam, gdy:

- wypełniono ukryte pole-pułapkę;
- została wysłana zbyt szybko po otwarciu strony;
- pasuje do listy WordPressa w **Ustawienia > Dyskusja > Niedozwolone słowa kluczowe w komentarzach**;
- zawiera więcej odnośników, niż jest dozwolone;
- ta sama wiadomość przyszła z tego samego adresu w ciągu ostatnich 10 minut;
- Akismet, jeśli jest zainstalowany i ma klucz, oznaczy ją jako spam.

Dwa limity ustawiasz w **MHM Rentiva > Ustawienia > Ogólne > Marka i dane kontaktowe**:

- **Minimalna liczba sekund przed wysłaniem** (domyślnie 3, 0 wyłącza): formularz lub nowa opinia wysłane szybciej niż po tym czasie od otwarcia strony są uznawane za bota.
- **Maksymalna liczba odnośników w wiadomości** (domyślnie 3): wiadomość z większą liczbą odnośników trafia do spamu. Przy wartości 0 trafia tam każda wiadomość z odnośnikiem.

W tej samej sekcji znajduje się **Zgoda na informację o prywatności**: gdy jest włączona, nadawcy muszą przed wysłaniem zaznaczyć pole informacji o prywatności.

## Czytanie wiadomości

Otwórz **MHM Rentiva > Wiadomości kontaktowe**. Wiadomości są wyświetlane jako Nowe, Przeczytane lub Z odpowiedzią; zatrzymane wiadomości znajdują się pod filtrem **Spam**, a przy każdej z nich widać powód. Jeśli wiadomość nie jest spamem, użyj **To nie spam**, a stanie się zwykłą nową wiadomością (w tym momencie nic nie jest wysyłane e-mailem). Filtr typu oferuje te same typy co formularz; Wsparcie techniczne pojawia się dopiero wtedy, gdy istnieje wiadomość tego typu. Wiadomość wysłana przez zalogowanego klienta w sprawie jednej z jego rezerwacji pokazuje wybraną rezerwację.

## Funkcje

### 📱 Responsywny wygląd
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** pełny widok z ustawioną liczbą kolumn lub szerokością.

### 🚀 Nastawienie na wydajność
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.
- Formularz zawiera token bezpieczeństwa, dlatego nie jest zapisywany w pamięci podręcznej stron HTML.

## Uwagi dla programistów

- **Struktura HTML:** wszystkie kontenery zaczynają się od klasy `.mhm-rentiva-contact-wrapper`.
- **Dostosowanie:** zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.
- **Filtry:** `mhmrentiva_contact_min_seconds`, `mhmrentiva_contact_max_links`, `mhmrentiva_contact_spam_reason` i `mhmrentiva_contact_attachment_max_bytes`.

## Podsumowanie sekcji
- Formularz jest chroniony przed spamem od razu po instalacji; jeśli wydaje ci się, że brakuje jakiejś wiadomości, sprawdź filtr **Spam**.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 18.11.2026 | 6.4.0 | Ochrona przed spamem, opcja zgody na prywatność, filtr spamu i powiązanie z rezerwacją w Wiadomościach kontaktowych; uzupełniona tabela parametrów. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
