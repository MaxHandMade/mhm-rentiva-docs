---
id: vehicles
title: "Zarządzanie pojazdami"
sidebar_label: "Lista pojazdów"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Pojazdy są podstawowymi elementami składowymi systemu MHM Rentiva. **MHM Rentiva > Pojazdy** to główny ekran zarządzania, na którym wyświetlane są wszystkie pojazdy z twojej floty, śledzone są ich statusy i dodawane są nowe pojazdy.

---

## Lista pojazdów i szybkie działania

Lista pojazdów zapewnia ogólny przegląd twojej floty. Nad nią znajdują się cztery karty: **Łączna liczba pojazdów** (z liczbą pojazdów zarezerwowanych w tym miesiącu), **Aktywne dzisiaj** (pojazdy, które są obecnie u klientów), **Obłożenie w tym miesiącu** oraz **Wartość rezerwacji w tym miesiącu** (w porównaniu z poprzednim miesiącem). Przełącznik **Lista / Karty / Kalendarz** zmienia sposób wyświetlania floty.

- **Kolumny listy:** Pojazd (zdjęcie, tytuł, a pod nimi numer rejestracyjny, kategoria i nazwa autora), Lokalizacja (tylko gdy funkcja Lokalizacje jest aktywna), Cechy (liczba miejsc, skrzynia biegów i paliwo), Cena/dzień, Ten tydzień (7-dniowy pasek dostępności), Dostępny, Cykl życia i Wyróżnione. W kolumnie **Ten tydzień** puste i zarezerwowane dni są rysowane w tym samym rozmiarze. Na szerokich ekranach (od 1700 px) kolumna **Dostępny** zwęża się do swojej zawartości, co zostawia miejsce dla kolumny **Cykl życia**.
- **Szybka edycja:** Użyj działania wiersza **„Szybka edycja”**, aby zaktualizować numer rejestracyjny, cenę, dostępność i inne szybkie pola bez przeładowywania strony.
- **Filtrowanie:** Filtruj pojazdy według kategorii, statusu dostępności, lokalizacji (gdy jest aktywna) lub stanu cyklu życia (Aktywny, Wstrzymany, Wygasły, Wycofany lub Archiwum).
- **Widok kalendarza:** pojazdy są wyświetlane według najbliższego nadchodzącego odbioru (oczekujące lub potwierdzone rezerwacje, łącznie z transferami), od najwcześniejszego, na wszystkich stronach; pojazdy bez nadchodzących rezerwacji są wyświetlane po nich, według nazwy.
- **Wartość rezerwacji:** Karta „Wartość rezerwacji w tym miesiącu” sumuje ceny potwierdzonych, trwających i zakończonych rezerwacji z tego miesiąca. Jest to zarezerwowana kwota, a nie pobrane pieniądze; anulowane rezerwacje i rezerwacje ze zwrotem środków nie są liczone.

![Lista pojazdów z kartami podsumowania i etykietami kategorii](/img/docs/screens/vehicles-list.webp)

## Etykiety stanu i przykładu

- **Stan:** pojazd, który nie jest opublikowany, ma na liście swój stan wyświetlany obok nazwy, na przykład **Szkic** lub **Oczekuje**.
- **Przykład:** pojazd dodany jako przykład przez pakiet motywu ma etykietę **Przykład**. Dopóki przykłady znajdują się na witrynie, komunikat nad listą informuje, ile ich jest i że odwiedzający nie mogą ich wynająć. Jego odnośnik **Usuń przykłady** otwiera ekran usuwania: zobacz [Przykładowe pojazdy](./setup-wizard.md#sample-vehicles).

---

## Dodawanie i edytowanie pojazdów

Ekran edycji pojazdu ma odnośnik **„← Pojazdy”** i nazwę pojazdu pod tytułem strony. W głównej kolumnie znajdują się, od góry do dołu, pola **Galeria pojazdu**, **Szczegóły pojazdu** i **Zablokowane daty**. W bocznej kolumnie znajdują się pola **Opublikuj**, **Wyróżnione**, **Kategorie pojazdów** i **Obrazek pojazdu**, a po nich pola (Pro) **Status cyklu życia**, **Dokumenty pojazdu** i **Ustawienia transferu (moduł VIP)**. Jeśli przeciągniesz pola we własnej kolejności, twoja kolejność zostanie zachowana.

Podczas dodawania nowego pojazdu lub edytowania istniejącego zaleca się wypełnienie wszystkich pól w polu **„Szczegóły pojazdu”**. To, które pola się w nim pojawiają, ustawisz w **Ustawienia pojazdów** (zobacz [Ustawienia pojazdów](./vehicle-settings.md)).

Możesz przeciągnąć szczegóły, cechy i wyposażenie w wybranej kolejności; kolejność zostaje zapisana przyciskiem **Aktualizuj**, osobno dla każdego pojazdu.

### 1. Podstawowe dane techniczne
- **Dostępność:** Czy pojazd jest w systemie aktywny, czy nieaktywny.
- **Lokalizacja:** Do którego biura lub regionu sprzedawcy należy pojazd.
- **Cena i finanse:** Dzienna opłata za wynajem i kwota zaliczki.
- **Dane identyfikacyjne:** Numer rejestracyjny, marka, model i rok modelowy.
- **Pojemność:** Liczba miejsc i liczba drzwi.
- **Mechanika:** Rodzaj skrzyni biegów (automatyczna/manualna), rodzaj paliwa (benzyna, diesel, hybryda, elektryczny, LPG, CNG lub wodór) i pojemność silnika.

---

## Cechy i wyposażenie

Dla każdego pojazdu dostępne są dwie główne listy kontrolne, których klienci mogą używać do filtrowania:

### Cechy pojazdu
Klimatyzacja, wspomaganie kierownicy, ABS, poduszki powietrzne, centralny zamek, elektryczne szyby/lusterka, światła przeciwmgielne, tempomat, Bluetooth, nawigacja, szyberdach i podgrzewane fotele.

### Wyposażenie pojazdu
Koło zapasowe, apteczka, gaśnica, trójkąt ostrzegawczy, pokrowiec na samochód, fotelik dziecięcy, lokalizator GPS, kamera samochodowa i zestaw do czyszczenia.

---

## Ustawienia transferu (moduł VIP) (Pro)

> Pole Ustawienia transferu jest częścią **MHM Rentiva Pro**.

MHM Rentiva Pro obsługuje, oprócz standardowego wynajmu, również transfery VIP. Skonfiguruj poniższe ustawienia w polu **Ustawienia transferu (moduł VIP)** w bocznej kolumnie pojazdu:

- **Rodzaj usługi:** Tylko wynajem, Tylko transfer lub Oba.
- **Liczba pasażerów:** Maksymalna liczba pasażerów.
- **Limity bagażu:** Maksymalna pojemność na duży i mały bagaż (do obliczeń punktowych).
- **Mnożnik ceny:** Przypisz mnożnik ceny określonym pojazdom (np. 1,2x dla pojazdów VIP).

---

## Zarządzanie galerią i obrazkami

- **Obrazek pojazdu:** Główne zdjęcie profilowe wyświetlane w wynikach wyszukiwania.
- **Galeria pojazdu:** Domyślnie do 50 zdjęć przedstawiających wnętrze i detale zewnętrzne pojazdu. Pole galerii podaje rzeczywisty limit (od wersji 6.6.0; wcześniej podawało 10).

---

## Dokumenty pojazdu (v4.23.1)

Formularz zgłoszenia pojazdu (`[rentiva_vehicle_submit]`) zawiera dwa pola przesyłania dokumentów:

### Dowód rejestracyjny pojazdu
Sprzedawca przesyła dowód rejestracyjny pojazdu za pomocą formularza. Administrator sprawdza go w celu weryfikacji.

### Dokument ubezpieczenia pojazdu
Dodano w v4.23.1. Ta sekcja, wyświetlana bezpośrednio po dowodzie rejestracyjnym, umożliwia przesłanie dokumentu ubezpieczenia pojazdu.

- **Klucz meta:** `_mhmrentiva_vehicle_insurance_doc`
- **Przetwarzanie:** Obsługiwane przez procedurę obsługi AJAX `VehicleSubmit.php` i przechowywane w bibliotece mediów WordPress.
- **Historia:** To pole znajdowało się wcześniej w formularzu zgłoszeniowym sprzedawcy. W v4.23.1 przeniesiono je do formularza zgłoszenia pojazdu, aby dokument ubezpieczenia można było przesłać dla każdego pojazdu osobno.

---

## Zablokowane daty

Użyj pola **Zablokowane daty**, aby zamknąć pojazd w określonych dniach. Kliknij dni w kalendarzu, aby je zamknąć (na komputerze kalendarz pokazuje obok siebie bieżący i następny miesiąc; na wąskim ekranie pokazuje jeden miesiąc); zamknięte dni są wyświetlane na czerwono, a plakietka pokazuje **„Zablokowanych dni: N”**. Każdy zamknięty dzień jest wymieniony w sekcji **Zablokowane dni** z opcjonalną notatką (**„Dodaj notatkę... (opcjonalnie)”**), a **Wyczyść wszystko** ponownie otwiera wszystkie dni tego pojazdu. Zmiany zostają zapisane przyciskiem **Aktualizuj**.

- **Zastosuj do wszystkich pojazdów:** zastępuje zamknięte dni każdego innego opublikowanego pojazdu zamkniętymi dniami tego pojazdu.
- **Usuń ze wszystkich pojazdów:** usuwa z każdego innego opublikowanego pojazdu tylko zamknięte dni tego pojazdu; ich pozostałe zamknięte dni zostają.

(Pro) Dni zamknięte w wyniku kary za anulowanie przez sprzedawcę nie są ani kopiowane, ani usuwane przez te przyciski; zostają odblokowane samoczynnie po 30 dniach. Daty zamknięte przez ciebie ręcznie są zachowywane.

Oba przyciski działają na całą flotę, dlatego są dostępne tylko dla użytkowników, którzy mogą edytować treści innych osób (administratorów).

Notatki mogą zawierać dowolne znaki, w tym tureckie litery i cudzysłowy.

### Szybkie blokowanie z miesięcznego kalendarza rezerwacji (v4.61.0)

Pojedynczy dzień możesz też zablokować lub otworzyć bezpośrednio w **miesięcznym kalendarzu rezerwacji**, bez otwierania pojazdu do edycji:

- **Kliknij pusty dzień**, aby zamknąć go dla nowych rezerwacji.
- **Kliknij zablokowany dzień**, aby go ponownie otworzyć.

Dni, które mają już rezerwację, pozostają bez zmian — zachowują okienko z rezerwacją i nie można ich w ten sposób zablokować.

---

## Ceny w okresach (Pro) {#period-prices}

W MHM Rentiva Pro 6.9.0 ekran edycji pojazdu ma pole **Ceny w okresach**. Zawiera ono listę sezonów i okresów specjalnych z [kalendarza cen](./pricing-calendar.md). Dla każdego z nich wybierz dla tego pojazdu **Użyj reguły ogólnej**, **Inny mnożnik** lub **Stała cena za dzień**, a następnie zapisz przyciskiem **Aktualizuj**. Stała cena jest stosowana bez mnożnika dnia tygodnia, a pojazd musi mieć własną cenę dzienną.

Przykład: pojazd kosztuje 1950 za dzień i ma stałą cenę letnią 2800. Pięć dni w lipcu kosztuje 14 000. Zobacz [Pro: minimalna liczba dni i ceny w okresach dla pojazdu](./pricing-calendar.md#pro).

---

## Przenoszenie pojazdu do kosza i przywracanie

Pojazd możesz przenieść do kosza za pomocą działania wiersza, działania zbiorczego lub z ekranu edycji. Pojazd, który ma jeszcze nadchodzące rezerwacje, nie jest odrzucany: rezerwacje zachowują pojazd, ale klienci nie mogą już otworzyć strony pojazdu. Dlatego po przeniesieniu takiego pojazdu do kosza lista Pojazdy wyświetla ostrzeżenie z liczbą nadchodzących rezerwacji, odnośnikiem do każdej rezerwacji (pierwszych pięciu, a potem „i N więcej”) oraz przyciskiem **Przywróć pojazd**.

**Przywróć pojazd** (oraz **Przywróć** w koszu) przywraca pojazd ze statusem, jaki miał przed przeniesieniem do kosza, więc opublikowany pojazd jest znowu opublikowany, a jego strona ponownie się otwiera.

---

## Zakres AssetManager w panelu administracyjnym

Od v4.22.0 `AssetManager::enqueue_admin_assets()` działa tylko na stronach administracyjnych MHM Rentiva (zabezpieczenie przez `is_rentiva_admin_page()`). W v4.22.1 do zabezpieczenia dodano również typy wpisów `mhmrentiva_vehicle`, `mhmrentiva_booking` i `mhmrentiva_addon`. Dzięki temu zmienne CSS (`css-variables.css`) wczytują się poprawnie, a karty KPI nie są uszkodzone.

---

### Podsumowanie sekcji
- Pojazdy są przechowywane jako **CPT** (niestandardowy typ wpisu), a każdy pojazd ma własny zestaw pól meta.
- Przyspiesz pracę dzięki **szybkiej edycji**.
- Zarządzaj pojemnością transferów i mnożnikami cen za pomocą **modułu VIP**.
- **Zablokowane daty** używają teraz danych JSON dla funkcji „Zastosuj do wszystkich”.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Stan wyświetlany obok nazwy pojazdu; etykieta Przykład i komunikat. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Pole **Ceny w okresach** (Pro). |
| 02.12.2026 | 6.5.1 | Widok kalendarza wyświetla pojazdy według najbliższego nadchodzącego odbioru. |
| 14.12.2026 | 6.6.0 | Pole galerii podaje rzeczywisty limit 50 obrazków. |
| 01.12.2026 | 6.5.0 | Kalendarz Zablokowane daty pokazuje na komputerze dwa miesiące; uwagi o kolumnach listy pojazdów. |
| 18.11.2026 | 6.4.0 | Udokumentowano karty i kolumny listy pojazdów, nowy układ ekranu edycji pojazdu, pole Zablokowane daty oraz ostrzeżenie po przeniesieniu do kosza z przyciskiem Przywróć pojazd. |
| 29.06.2026 | 4.61.0 | Udokumentowano kolumnę listy pojazdów „Dodane przez” (sprzedawca/operator) oraz szybkie blokowanie dni z miesięcznego kalendarza rezerwacji. |
| 23.04.2026 | 4.27.2 | Dokumentację zsynchronizowano z bieżącym wydaniem wtyczki. |
| 28.03.2026 | 4.23.1 | Dodano sekcję przesyłania dokumentu ubezpieczenia pojazdu. Wybór miasta przekształcono na SelectWoo. |
| 27.03.2026 | 4.23.0 | Udokumentowano poprawkę funkcji „Zastosuj do wszystkich” w Zablokowanych datach oraz zabezpieczenie AssetManager w panelu administracyjnym. |
| 19.03.2026 | 4.21.2 | Zaktualizowano szczegóły pojazdu, cechy, wyposażenie i moduł VIP zgodnie z rzeczywistym interfejsem. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
