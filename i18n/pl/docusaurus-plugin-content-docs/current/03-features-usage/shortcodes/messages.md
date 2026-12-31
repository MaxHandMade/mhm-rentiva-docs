---
title: "Wiadomości konta"
description: "Instrukcja obsługi i dokumentacja techniczna modułu Wiadomości konta."
sidebar_position: 4
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w artykule [Wersje — Lite i Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł Wiadomości konta: ekran, na którym zalogowany klient czyta i pisze wiadomości w rozmowach. Jest to zakładka **Wiadomości** w sekcji Moje konto i można go też umieścić na dowolnej stronie.
:::

# 🚗 Wiadomości konta

## Spis treści
- Użycie
- Co widzi klient
- Funkcje
- Uwagi dla programistów

Moduł Wiadomości konta pokazuje klientowi jego rozmowy ze sprzedawcami, do których skierował pytania, oraz z administracją witryny. Administratorzy czytają te same rozmowy w **MHM Rentiva > Wiadomości**; zobacz [System wiadomości](../messages.md).

## Użycie

:::tip OBRAZ WKRÓTCE
W tym miejscu zostanie dodany zrzut ekranu pokazujący wygląd tego modułu na froncie (po stronie klienta).
:::

Aby dodać ten moduł do dowolnej strony lub wpisu, użyj poniższego shortcode'u:

```shortcode
[rentiva_messages]
```

Możesz go też wstawić wizualnie w edytorze bloków Gutenberg, wybierając **„MHM Rentiva → Wiadomości konta”**, albo za pomocą widżetu Elementor **Moje wiadomości**. Niezalogowany odwiedzający zostanie najpierw poproszony o zalogowanie się.

### Parametry

W shortcodzie dostępne są następujące parametry:

| Parametr | Domyślnie | Opis |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` ukrywa nawigację Moje konto nad wiadomościami. |
| `show_thread_preview` | `0` | `1` pokazuje pierwsze słowa ostatniej wiadomości pod każdym tematem. |
| `class` | `(empty)` | Dodaje do modułu twoją własną klasę CSS. |

Opcja **Ukryj nawigację** nie jest już dostępna w edytorach. Przy aktywnym WooCommerce (MHM Rentiva go wymaga) nigdy nie działała, więc strony, które nadal ją zawierają, wyświetlają się tak samo.

## Co widzi klient

- **Lista i rozmowa** są wyświetlane obok siebie; na telefonie klient widzi jedną z nich naraz. Każdy wiersz pokazuje, z kim toczy się rozmowa, temat, jak dawno temu coś się w niej zmieniło, oraz etykietę (na przykład **Nowa odpowiedź**, **Oczekuje na odpowiedź**, **Odpowiedziano** lub **Zamknięty**). Filtry **Wszystko**, **Sprzedawcy** i **Administracja witryny** zawężają listę.
- **Nowa wiadomość:** klient wybiera pole **Do** spośród swoich rezerwacji (rezerwacja pojazdu sprzedawcy trafia do sprzedawcy, a rezerwacja jednego z własnych pojazdów witryny do administracji witryny) albo temat ogólny. Pole **Kategoria** jest wymagane tylko przy temacie ogólnym. Pytanie z profilu sprzedawcy lub ze strony pojazdu otwiera krótszy formularz **Pytanie do** sprzedawcy lub administracji witryny z opcjonalną listą **Który pojazd?**.
- **Wewnątrz rozmowy** klient może odpowiedzieć, użyć opcji **Zgłoś administracji witryny** (krótka notatka, którą czyta tylko administracja witryny) i zamknąć rozmowę. W zamkniętej rozmowie nie można już pisać.
- **Numery telefonów, adresy e-mail i linki** wpisane przez drugą stronę są ukryte, dopóki klient nie ma potwierdzonej rezerwacji u tego sprzedawcy; niewielka etykieta, np. „telefon ukryty”, wskazuje, gdzie coś zostało usunięte.
- **Limity:** wiadomość może mieć maksymalnie 2000 znaków, a klient może w ciągu godziny rozpocząć 5 nowych rozmów i wysłać 30 wiadomości. Kolejne pytanie dotyczące tego samego pojazdu lub tej samej rezerwacji dołącza do otwartej rozmowy. Każde pole tekstowe pokazuje swój limit („Do 2000 znaków.”).

## Funkcje

### 📱 Responsywny projekt
- **Telefon:** układ jednokolumnowy.
- **Tablet (poniżej 782px):** zoptymalizowany widok.
- **Komputer:** lista i rozmowa obok siebie.

### 🚀 Nastawienie na wydajność
- **Bez pamięci podręcznej:** ekran pokazuje rozmowy jednej osoby, więc jest generowany na serwerze przy każdej wizycie i nigdy nie jest przechowywany jako HTML w pamięci podręcznej.
- **Warunkowe ładowanie:** zasoby statyczne są dołączane tylko na stronach, na których używany jest moduł.

## Uwagi dla programistów

- **Struktura HTML:** główny element modułu ma klasę `.rvs-msgs`.
- **Dostosowywanie:** zmienne CSS (`--mhm-color-primary` itd.) są dziedziczone z globalnego pliku `css-variables.css`.
- **REST:** ekran klienta nie korzysta już z tras REST; stare trasy `/customer/messages*` zostały usunięte. Zobacz [REST wiadomości](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` jest wywoływany, gdy klient lub sprzedawca zgłasza rozmowę. Jego argumentami są ID rozmowy i strona, która dokonała zgłoszenia.

## Podsumowanie sekcji
- Wiadomości konta to własny ekran wiadomości klienta: lista, rozmowa, nowa wiadomość i zgłoszenie.
- Dane kontaktowe pozostają ukryte do potwierdzenia rezerwacji, a limity chronią sprzedawców przed zalewem wiadomości.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Usunięto opcję Ukryj nawigację z edytorów (nie działała). |
| 01.12.2026 | Pro 6.7.0 | Przebudowano ekran: lista i rozmowa obok siebie, formularze nowej wiadomości i pytania do sprzedawcy, zgłaszanie, limity. Udokumentowano parametry `hide_nav` i `show_thread_preview`. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
