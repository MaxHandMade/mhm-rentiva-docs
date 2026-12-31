---
id: export
title: "Eksport"
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na stronie [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Ekran Eksport zapisuje dane wynajmu do pliku na potrzeby analiz, księgowości lub kopii zapasowej. Otwórz go z menu **MHM Rentiva > Eksport** albo przyciskiem **Eksport** w prawym górnym rogu listy rezerwacji.

:::info Kto może eksportować
Tylko użytkownicy z uprawnieniem **manage options** (administratorzy) mogą otworzyć ekran, pobrać plik lub korzystać z jego tras REST. Rola, która ma jedynie uprawnienie WordPress „export”, otrzymuje odmowę z błędem 403.
:::

---

## Wybierz, co eksportować

Trzy karty, każda z liczbą zawartych w niej rekordów:

1. **Rezerwacje:** rekordy rezerwacji z danymi klienta, pojazdu i płatności.
2. **Pojazdy:** flota pojazdów, ich specyfikacje i ceny.
3. **Dzienniki aplikacji:** rekordy dziennika aplikacji.

Wybrana karta jest zapamiętywana w adresie strony.

![Ekran eksportu](/img/docs/screens/export-screen.webp)

*Eksport: karty, filtry, podgląd, pole pliku i historia eksportów*

---

## Filtry

Pole **Które rezerwacje / Które pojazdy / Które rekordy** zawęża zawartość pliku. Pusty filtr obejmuje wszystkie rekordy.

| Karta | Filtry |
| :--- | :--- |
| **Rezerwacje** | **Utworzono w okresie** (Dowolny czas, Dzisiaj, Wczoraj, Ostatnie 7 dni, Ostatnie 30 dni, Ten miesiąc, Poprzedni miesiąc, Ten rok, Poprzedni rok lub Zakres niestandardowy z datą początkową i końcową), **Status rezerwacji**, **Status płatności**, **Metoda płatności** |
| **Pojazdy** | **Kategoria**, **Status publikacji** (Opublikowane lub Dowolny status), **Właściciel** (Wszyscy właściciele, Ta witryna lub Sprzedawcy) |
| **Dzienniki aplikacji** | **Utworzono w okresie** |

Filtr daty działa według dnia utworzenia rekordu, w strefie czasowej twojej witryny. Data początkowa późniejsza niż data końcowa jest odrzucana, zanim cokolwiek zostanie wysłane. Na telefonie pole filtrów można zwinąć.

## Podgląd

**Podgląd** pokazuje, ile rekordów pasuje, oraz próbkę pięciu wierszy (próbka rezerwacji nie zawiera danych kontaktowych). Zmiana dowolnego filtra czyści podgląd, więc stara liczba nigdy nie pojawia się obok nowych filtrów.

Jeśli nic nie pasuje, ekran o tym informuje (w przypadku rezerwacji podaje też, kiedy dokonano pierwszej potwierdzonej rezerwacji), a przycisk pobierania ma etykietę **Brak danych do pobrania**. Pusty plik nigdy nie jest pobierany; jeśli mimo to wyślesz pusty wybór, wrócisz na ekran z powiadomieniem.

## Pole pliku

- **Format:** **CSV** (otwiera się w Excelu, Numbers i Arkuszach Google) lub **JSON** (do przenoszenia danych do innego systemu).
- **Kolumny w pliku:** lista kolumn, które będzie zawierał plik.
- **Pobierz:** po wygenerowaniu podglądu przycisk pokazuje, ile rekordów zawiera plik.

### Pliki CSV

- UTF-8 ze znacznikiem kolejności bajtów (BOM), dzięki czemu Excel poprawnie odczytuje litery ze znakami diakrytycznymi.
- **Nagłówki są w języku witryny.** Daty i godziny są podawane w **czasie witryny**, w zapisie `2026-11-30 14:30`. Kwoty mają dwa miejsca po przecinku; identyfikatory i kwoty pozostają liczbami.
- Pliki rezerwacji zawierają: ID, Utworzono, Status, Status płatności, Bramka, Pojazd, Odbiór, Zwrot, Miejsce odbioru, Miejsce zwrotu, Lokalizacja pojazdu (dzisiaj), Suma, Kwota zapłacona, Waluta, Imię i nazwisko klienta, E-mail klienta i Telefon klienta. **Miejsca** odbioru i zwrotu są wypełniane tylko dla rezerwacji transferów. **Lokalizacja pojazdu (dzisiaj)** to dzisiejsza lokalizacja wynajmu pojazdu, a nie ta z chwili rezerwacji, i jest pusta w przypadku transferów.
- **Neutralizacja formuł:** komórka, którą arkusz kalkulacyjny mógłby wykonać jako formułę (zaczyna się od `=`, `+`, `-` lub `@`, z niewidocznymi znakami przed nim lub bez nich), otrzymuje na początku `'`, dzięki czemu otwiera się jako zwykły tekst. To samo sprawdzenie jest wykonywane po `;`, `,`, tabulatorze, `|` lub podziale wiersza wewnątrz komórki, ponieważ arkusze kalkulacyjne w niektórych językach (np. tureckim i niemieckim) dzielą plik CSV na `;`. Dotyczy to każdego pliku CSV i XLS zapisywanego przez Pro: eksportów, plików raportów i pliku CSV wypłat.

### Pliki JSON

- Nazwy pól są w języku angielskim i stałe. Daty są w formacie ISO 8601 z przesunięciem strefy czasowej witryny; liczby są liczbami.
- Eksport JSON nie jest obcinany do 50 wierszy, a liczba jego rekordów jest równa liczbie w podglądzie.

:::caution Przestarzałe klucze JSON, usuwane w wersji 7.0
Pliki JSON rezerwacji i dzienników nadal zawierają stary klucz `date` (a w przypadku rezerwacji także stary blok `contact`) obok nowych kluczy `created` oraz `customer_name`, `customer_email`, `customer_phone`. Stare klucze zostaną usunięte w wersji 7.0; odczytuj nowe.
:::

---

## Historia

Każdy pobrany plik jest dodawany do tabeli **Historia**: jego data, typ rekordów, format, liczba wierszy i użytkownik. Tabela przechowuje **ostatnie 50** eksportów. **Usuń** usuwa wpis tylko z historii; sam plik nie jest usuwany.

---

## Dla programistów

Trasy w `/wp-json/mhm-rentiva/v1/admin/export/` (wszystkie wymagają `manage_options`):

- `GET history` zwraca historię.
- `DELETE {id}` usuwa jeden wpis historii.
- `POST preview` zwraca liczbę rekordów i próbkę pięciu wierszy dla wybranego typu i filtrów.

Sam plik jest pobierany zwykłym żądaniem POST formularza do `admin-post.php` (akcja `mhmrentiva_export`) z nonce.

---

### Podsumowanie sekcji
- Eksportuj Rezerwacje, Pojazdy lub Dzienniki aplikacji jako CSV lub JSON, z filtrami i podglądem.
- Eksportować mogą tylko administratorzy (manage options); każdy plik arkusza kalkulacyjnego ma neutralizowane formuły.
- Puste wybory niczego nie pobierają; historia przechowuje ostatnie 50 eksportów.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Przebudowa eksportu: karty Rezerwacje, Pojazdy i Dzienniki aplikacji, filtry, podgląd, pole pliku, historia ostatnich 50 eksportów. Wymagane uprawnienie manage options. Daty CSV w czasie witryny, nowe kolumny rezerwacji, nagłówki w języku witryny, poprawki JSON, neutralizacja formuł w każdym pliku CSV i XLS. Przycisk Eksport na liście rezerwacji. |
| 12.05.2026 | 4.52.0 | Pełna migracja do React SPA. Podgląd rekordów na żywo, historia eksportów oparta na REST z usuwaniem pojedynczych wpisów, zachowane pobieranie CSV przez admin-post.php. Usunięto ok. 780 wierszy starszego kodu renderującego PHP. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 26.03.2026 | 4.23.0 | Naprawiono 4 krytyczne błędy eksportu (post_type, liczba rekordów, usuwanie historii, błąd typu w PHP 8). |
| 19.03.2026 | 4.21.2 | Moduły eksportu, opcje filtrów i historia eksportów opisane na podstawie rzeczywistego interfejsu. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |