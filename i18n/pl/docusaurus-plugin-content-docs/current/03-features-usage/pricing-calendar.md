---
id: pricing-calendar
title: "Kalendarz cen"
sidebar_label: "Kalendarz cen"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Kalendarz cen określa, ile kosztuje pojazd w każdym dniu. Sezony, jednorazowe terminy i dopłaty za dni tygodnia ustawiasz tutaj, na jednej stronie, a podgląd pokazuje wynik, zanim zapiszesz zmiany. Otwórz go w **MHM Rentiva > Kalendarz cen**.

Jest częścią MHM Rentiva od wersji 6.7.0. Dwie z jego opcji, minimalna liczba dni dla okresu i ceny w okresach dla poszczególnych pojazdów, wymagają [MHM Rentiva Pro](#pro).

Ekran z czterema sezonami i dwoma okresami specjalnymi. Podgląd pokazuje, która reguła wyznacza cenę każdego dnia (kliknij obraz, aby go powiększyć):

[![Ekran kalendarza cen: podgląd dwunastu miesięcy, sprawdzanie dnia, sezony, okresy specjalne i mnożniki dni tygodnia](/img/docs/screens/pricing-calendar-en.webp)](/img/docs/screens/pricing-calendar-en.webp)

---

## Jak obliczana jest cena dnia

Każdy dzień wynajmu jest wyceniany osobno, a następnie dni są sumowane:

1. Cena dzienna pojazdu × **Mnożnik ceny bazowej**.
2. × mnożnik **okresu specjalnego**, w którym wypada dzień; w przeciwnym razie mnożnik jego **sezonu**; jeśli nie ma żadnego z nich, 1,00.
3. × mnożnik **dnia tygodnia**.

**Przykład.** Pojazd kosztuje 1000 za dzień, Lato ma mnożnik 1,30, a sobota 1,20. Sobota w lipcu kosztuje 1000 × 1,30 × 1,20 = **1560**. Jeśli ta sobota wypada również w okresie specjalnym z mnożnikiem 1,50, okres specjalny zastępuje sezon: 1000 × 1,50 × 1,20 = 1800.

W wynajmie, który przechodzi z jednego sezonu w drugi, każdy dzień jest płatny według własnej reguły. Zaliczka i pozostała kwota są obliczane na podstawie tej sumy.

---

## Sezony

Sezony powtarzają się co roku i zaczynają się oraz kończą w dowolnie wybranym dniu. Kliknij **Dodaj sezon**, podaj nazwę, początek, koniec (dzień końcowy jest wliczony) i mnożnik, a następnie kliknij **Zastosuj zmiany**.

- Sezon może obejmować Nowy Rok, na przykład od 1 grudnia do 28 lutego.
- Sezony nie mogą na siebie nachodzić.
- W dni bez sezonu pojazdy są wynajmowane po swojej cenie dziennej.

Lista sezonów:

![Tabela sezonów: Wiosna, Lato, Jesień i Zima z datami, mnożnikiem, efektem i minimalną liczbą dni](/img/docs/screens/pricing-calendar-seasons-en.webp)

Formularz sezonu. **Minimalna liczba dni** wymaga wersji Pro:

![Formularz sezonu Lato: nazwa, początek, koniec, mnożnik i minimalna liczba dni](/img/docs/screens/pricing-calendar-season-form-en.webp)

## Okresy specjalne

Okres specjalny ma jednorazowe terminy: święto, targi, Nowy Rok. W te dni zastępuje sezon; mnożnik dnia tygodnia nadal jest naliczany dodatkowo. Okresy specjalne nie mogą na siebie nachodzić. Miniony okres pozostaje na liście jako **Miniony** i nie wpływa już na żadną cenę.

## Dni tygodnia i mnożnik ceny bazowej

- **Dni tygodnia:** jeden mnożnik dla każdego dnia tygodnia. 1,00 oznacza brak zmiany. Dawny mnożnik weekendowy jest teraz ustawiony na sobotę i niedzielę.
- **Mnożnik ceny bazowej:** stosowany jako pierwszy, do każdego pojazdu. 1,00 pozostawia ceny bez zmian, 1,10 podnosi wszystkie o 10%.

## Włączanie i wyłączanie cen sezonowych

**Stosuj ceny sezonów i okresów specjalnych** włącza lub wyłącza sezony i okresy specjalne bez ich usuwania. Mnożnik bazowy i mnożniki dni tygodnia są stosowane zawsze.

---

## Sprawdź przed zapisaniem

- **Podgląd** pokazuje dwanaście miesięcy oraz to, która reguła wyznacza cenę każdego dnia, łącznie ze zmianami, których jeszcze nie zapisano.
- **Sprawdź dzień** pokazuje obliczenie dla jednej daty i przykładową cenę dzienną.
- Nic nie trafia do klientów, dopóki nie klikniesz **Zapisz zmiany**. Jeśli formularz okresu jest nadal otwarty, najpierw go zastosuj lub anuluj.
- Jeśli ktoś inny zapisał kalendarz w czasie twojej pracy, twój zapis zostanie odrzucony, aby żadne z was nie nadpisało zmian drugiej osoby. **Odrzuć i wczytaj ponownie** wczytuje jej wersję.

Tutaj sprawdzono 17 lipca 2027, sobotę: 1000 × Lato 1,30 × sobota 1,20 = 1560.

![Podgląd dwunastu miesięcy z kolorem dla każdego sezonu oraz Sprawdź dzień: 17 lipca 2027 kosztuje 1560](/img/docs/screens/pricing-calendar-preview-en.webp)

---

## Co widzą klienci

- Karty pojazdów bez dat pokazują cenę bazową. Wyszukiwanie z datami, formularz rezerwacji i koszyk pokazują rzeczywistą cenę w tych dniach.
- Pojazd, który jest już w koszyku, podlega aktualnemu kalendarzowi. Jeśli jego suma się zmieniła, strona płatności pokazuje nową sumę i prosi klienta o ponowne jej potwierdzenie.
- Przez maksymalnie pięć minut po zapisaniu strony mogą pokazywać starą cenę z powodu pamięci podręcznej wtyczki. Twoja własna pamięć podręczna stron może przechowywać ją dłużej; wyczyść ją po zmianie cen.
- **Istniejące rezerwacje zachowują swoją cenę.** Rezerwacja jest wyceniana ponownie tylko wtedy, gdy zmienisz jej pojazd, daty lub usługi.

Przykład: pojazd kosztujący 1950 za dzień, wynajęty od czwartku 15 do poniedziałku 19 lipca. Cztery dni w cenie letniej (× 1,30) dają 10 140; sobota i niedziela (× 1,20) dodają **Różnicę dni** w wysokości 1014:

![Podsumowanie formularza rezerwacji: wynajem na 4 dni, różnica dni, suma i zaliczka](/img/docs/screens/pricing-calendar-customer-price-en.webp)

---

## Pro: minimalna liczba dni i ceny w okresach dla pojazdu {#pro}

Te dwie funkcje wymagają MHM Rentiva Pro 6.9.0 wraz z MHM Rentiva 6.7.0.

**Minimalna liczba dni okresu.** Formularze sezonu i okresu specjalnego zawierają pole **Minimalna liczba dni**. Obowiązuje ono, gdy choćby jeden płatny dzień wynajmu wypada w danym okresie. Gdy wynajem obejmuje więcej niż jeden okres, obowiązuje najwyższe minimum. Pozostaw pole puste, aby użyć ogólnego minimum z ustawień. Przykład: przy 3 dniach dla Lata dwudniowy wynajem w lipcu zostanie odrzucony.

Co widzi klient przy minimum 3 dni w Lecie i dwudniowym wynajmie:

![Formularz rezerwacji odrzucający dwudniowy wynajem w lipcu: minimalny okres wynajmu wynosi 3 dni](/img/docs/screens/pricing-calendar-min-days-en.webp)

**Ceny w okresach dla jednego pojazdu.** Edytuj pojazd i znajdź pole **Ceny w okresach**. Dla każdego okresu wybierz:

| Opcja | Działanie |
| --- | --- |
| **Użyj reguły ogólnej** | Mnożnik z kalendarza cen. |
| **Inny mnożnik** | Mnożnik tylko dla tego pojazdu, od 0,1 do 100. |
| **Stała cena za dzień** | Ta cena za dzień. Mnożnik dnia tygodnia nie jest stosowany. Pojazd musi mieć własną cenę dzienną. |

Przykład: pojazd kosztuje 1950 za dzień i ma stałą cenę letnią 2800. Pięć dni w lipcu kosztuje 14 000.

Pole ze stałą ceną dla Lata i innym mnożnikiem dla Bożego Narodzenia. **Jeden dzień** pokazuje wynik podczas wpisywania:

![Pole Ceny w okresach pojazdu: stała cena za dzień w Lecie i własny mnożnik w Boże Narodzenie](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Gdy usuniesz okres, jego wiersze w pojazdach również zostaną usunięte. Gdy ceny sezonowe są wyłączone, żadna z tych opcji nie jest stosowana.

---

## Po aktualizacji z wersji 6.6

Twoje dotychczasowe ustawienia sezonów i weekendów są automatycznie przenoszone do kalendarza, a ceny pozostają bez zmian. Warto znać dwa przypadki:

- Jeśli serwer i witryna używają różnych stref czasowych, dni na samym początku lub końcu miesiąca mogły wcześniej być wyceniane według niewłaściwego miesiąca. Kalendarz używa samej daty rezerwacji, więc te dni mogą mieć teraz inną, prawidłową cenę. Powiadomienie poinformuje cię, jeśli dotyczy to twojej witryny.
- Jeśli programista zapisał mnożnik bazowy spoza zakresu od 0,1 do 100, zostanie on ustawiony na najbliższą wartość graniczną.

Jeśli wrócisz do wersji 6.6, zmienisz tam ustawienia sezonów, a następnie ponownie przeprowadzisz aktualizację, zostanie zachowany kalendarz z pierwszej aktualizacji.

---

## Jeśli nie można obliczyć cen {#if-prices-cannot-be-calculated}

| Komunikat | Co zrobić |
| --- | --- |
| „Nie można odczytać kalendarza cen, więc nie można obliczyć cen, a rezerwacje są wstrzymane.” | Otwórz kalendarz cen, sprawdź wartości, wprowadź ponownie swoje sezony i zapisz. Zapisanie naprawia kalendarz. |
| „Nie znaleziono kalendarza cen, więc obowiązują ceny standardowe.” | Otwórz kalendarz cen i zapisz go raz. |
| „Obecnie nie można obliczyć cen. Spróbuj ponownie.” (wyświetlany klientom) | Zazwyczaj chwilowy problem z bazą danych. Jeśli się utrzymuje, sprawdź w panelu administracyjnym dwa powyższe komunikaty. |

---

## Dla programistów

- Filtr `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): zmienia regułę jednego dnia dla jednego pojazdu.
- Filtr `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): zmienia minimalną liczbę dni.
- REST, tylko dla administratorów: `GET` i `PUT mhm-rentiva/v1/pricing-calendar` oraz `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Utworzono stronę. |
