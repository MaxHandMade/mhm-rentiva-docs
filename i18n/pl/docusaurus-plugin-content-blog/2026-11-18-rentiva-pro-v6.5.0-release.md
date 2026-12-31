---
slug: rentiva-pro-v6.5.0-release
title: "MHM Rentiva Pro 6.5.0 — prowizja trafia do właściwego sprzedawcy, wnioski o prywatność potwierdzane e-mailem, działająca umowa sprzedawcy i raporty w strefie czasowej witryny"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, security]
date: 2026-11-18T22:30
---

Wersja 6.5.0 poprawia obsługę pieniędzy sprzedawców, anulowań i danych osobowych. Prowizja trafia teraz do sprzedawcy, który jest właścicielem zarezerwowanego pojazdu; wcześniej mogła trafić do klienta, który dokonał rezerwacji. Zwrot środków cofa wyłącznie prowizję, która faktycznie została zaksięgowana. Wiadomości, dane sprzedawców i zapisy zgód pojawiają się teraz w narzędziach prywatności WordPressa, a przyciski „Poproś o eksport danych” i „Poproś o usunięcie danych” w Moim koncie uruchamiają wniosek dotyczący prywatności potwierdzany e-mailem. Włączenie opcji „Wymagaj umowy sprzedawcy” zawsze wyświetla teraz umowę, a gdy jej treść jest pusta — szablon wyjściowy. Raporty i analityka sprzedawców korzystają ze strefy czasowej witryny. **Pro 6.5.0 wymaga WordPressa 7.0 lub nowszego oraz MHM Rentiva (Lite) 6.4.0 lub nowszego: najpierw zaktualizuj Lite, a potem Pro.**

<!--truncate-->

:::caution Wiersze prowizji zapisane przed tą aktualizacją nie są korygowane
Prowizja trafia teraz do właściciela zarezerwowanego pojazdu, a dla własnych pojazdów witryny nie jest zapisywany żaden wiersz prowizji. Wiersze zapisane przed tą aktualizacją nie są korygowane.
:::

:::caution Przyciski prywatności w Moim koncie nie działają już natychmiast
„Poproś o eksport danych” i „Poproś o usunięcie danych” otwierają teraz wniosek dotyczący prywatności w WordPressie, który klient potwierdza e-mailem. Kliknięcie przycisku niczego nie pobiera ani nie usuwa.
:::

## Prowizja trafia do właściwego sprzedawcy

- **Prowizja jest księgowana na rzecz sprzedawcy, który jest właścicielem pojazdu.** Wcześniej była księgowana na rzecz klienta, który dokonał rezerwacji (albo nikogo), a zwrot środków za własny pojazd witryny obciążał klienta. Teraz zwrot środków obciąża sprzedawcę, którego uznanie cofa, a zarobki i licznik „rezerwacje, ostatnie 30 dni” w panelu sprzedawcy uwzględniają właściwe rezerwacje.
- **Zwrot środków tworzy wiersz tylko wtedy, gdy istnieje uznanie.** Zwrot środków, który nadszedł przed opłaceniem zamówienia (np. przelew bankowy zwrócony jeszcze w trakcie przetwarzania), zostawiał sprzedawcy obciążenie za pieniądze, które nigdy nie zostały zaksięgowane. Oczekujący zwrot środków jest teraz zapisywany po zakończeniu płatności, według stawki prowizji tego uznania.
- **Blokady po anulowaniu dotyczą tylko pojazdów sprzedawców.** Administrator anulujący rezerwację własnego pojazdu na ekranie edycji rezerwacji blokował daty tego pojazdu na 30 dni. Blokada dotyczy teraz wyłącznie pojazdów wystawionych przez sprzedawcę.
- **Wskaźnik wiarygodności liczy właściwe anulowania.** Liczył każde anulowanie z identyfikatorem użytkownika sprzedawcy, w tym anulowanie dokonane przez administratora, który później został sprzedawcą, albo przez sprzedawcę anulującego własny wynajem w Moim koncie, a liczył według daty utworzenia rezerwacji, więc rezerwacja złożona siedem miesięcy temu i anulowana wczoraj była pomijana. Teraz liczy tylko anulowania dokonane jako sprzedawca, według daty anulowania, w strefie czasowej witryny. Daty nie są już blokowane, gdy sprzedawca anuluje własny wynajem w Moim koncie.
- **Ukryte ustawienia:** „Okres ponownej blokady anulowanej rezerwacji (dni)” i „Punkty odejmowane za anulowanie” są ukryte w ustawieniach Marketplace sprzedawców, ponieważ żaden ekran nie pozwala jeszcze sprzedawcy anulować rezerwacji klienta. Zapisane wartości są zachowywane i nadal obowiązują.
- **Dni kary:** dni kary za anulowanie przez sprzedawcę są teraz traktowane w wyszukiwarce pojazdów jako zarezerwowane i znoszone automatycznie po 30 dniach (dzień anulowania plus 29). „Zastosuj do wszystkich” i „Usuń ze wszystkich” nie kopiują już ani nie czyszczą dni kary. Daty zablokowane ręcznie są zachowywane.

## Narzędzia prywatności

- **Trzy pozycje Pro w narzędziach prywatności WordPressa.** Narzędzia > Eksport danych osobistych i Usuwanie danych osobistych obejmują teraz Wiadomości (wątki klienta), Dane sprzedawcy (wnioski, profil, wypłaty, raporty i wskaźnik wiarygodności, w tym odrzuconych kandydatów) oraz Zapisy zgód. Działają nawet po wygaśnięciu licencji. Konta bankowe są eksportowane wyłącznie jako ostatnie cztery cyfry. Przy usuwaniu dane sprzedawców są zachowywane (obowiązek prawny przechowywania), o czym informuje wynik. Proponowany tekst polityki prywatności zyskuje sekcję Pro.
- **Eksport danych sprzedawcy jest kompletny.** Teraz przechodzi stronami przez wszystkie wnioski, wypłaty i raporty; wcześniej zatrzymywał się na 20 wnioskach i 500 wypłatach lub raportach, zawsze zgłaszał zakończenie, a odrzucone wypłaty były pomijane.
- **Wnioski z Mojego konta są potwierdzane e-mailem** (patrz ramka powyżej). E-mail z potwierdzeniem nie jest wysyłany ponownie w ciągu 10 minut dla tego samego konta i tej samej czynności, a stary eksport, który obejmował również tokeny sesji i zaszyfrowany IBAN, został usunięty.
- **Jedna odpowiedź dotycząca zgody.** Karta zgody na przetwarzanie danych w Moim koncie i sprawdzanie przy rezerwacji odczytywały różne odpowiedzi, więc klient, który zaakceptował kartę, mógł nadal być traktowany jak osoba, która nie wyraziła zgody. Teraz obie odczytują jedną odpowiedź.
- **Turecki:** informacja o zgodzie powołuje się na KVKK (ustawa nr 6698) zamiast RODO.

## Umowa sprzedawcy, która zawsze się wyświetla

Przy włączonej opcji „Wymagaj umowy sprzedawcy” i pustej treści kandydaci nie widzieli żadnej umowy, a administrator żadnego ostrzeżenia. Pusta treść wyświetla teraz wbudowany, przetłumaczalny szablon obejmujący oferty, rezerwacje, prowizję i wypłaty, anulowania, szkody i ubezpieczenie, dane osobowe, zawieszenie i rozwiązanie umowy oraz zmiany. To punkt wyjścia do przejrzenia, a nie porada prawna. Umowa wyświetla też proste formatowanie (nagłówki #, **pogrubienie**, listy -, linie ---) zamiast surowych symboli.

## Raporty w strefie czasowej witryny

Daty rezerwacji w raportach klientów i rezerwacji oraz w eksporcie CSV, zarezerwowane dni w raporcie pojazdów, domyślne zakresy raportów, wygaśnięcie blokady po anulowaniu i dzienne przedziały analityki sprzedawców korzystają teraz ze strefy czasowej witryny, więc rezerwacja złożona około północy nie trafia już do niewłaściwego dnia.

## Poprawki i porządki

- **Ukośniki wsteczne są zachowywane.** Ukośnik wsteczny wpisany w formularzu pojazdu sprzedawcy (tytuł, opis, marka, model, kolor, przebieg, numer rejestracyjny, miasto), w polach wniosku sprzedawcy i notatce o odrzuceniu, w zewnętrznym numerze referencyjnym wypłaty („BANK\6” był zapisywany jako „BANK6”), w wierszach usług dodatkowych transferu oraz w historii wskaźnika sprzedawcy był tracony przy zapisie.
- **Tabela sprzedawców:** zmiana filtra na stronie 2 wysyłała stronę 2 z nowym filtrem, a potem stronę 1, a wolna odpowiedź mogła nadpisać nowszą. Strona i filtry zmieniają się teraz razem w jednym żądaniu, tabela i paginacja pozostają widoczne podczas wczytywania, a „Wczytywanie…” wyświetla się tylko przed pierwszą odpowiedzią.
- **Ekran edycji pojazdu.** Wyświetla pola Pro w kolejności nowego projektu, po bocznych polach Lite (chyba że samodzielnie ułożyłeś pola), każde z etykietą „Pro”. Pole cyklu życia pokazuje status jako kolorową plakietkę z ostrzeżeniem, gdy zostało 10 dni lub mniej, a jego kolory są czytelne na białym tle. Pola Dokumenty i Transfer korzystają z tych samych stylów, a „tylko wynajem” ukrywa pola transferu natychmiast zamiast je zwijać.
- **Karta pojazdu tylko do transferu** nie ma już przycisku porównania, więc porównanie zawiera wyłącznie pojazdy, które można wynająć.
- **Współpraca z Lite 6.4.0.** Pro współpracuje z przeprojektowanym formularzem rezerwacji, Moim kontem, porównaniem, kalendarzem, formularzem kontaktowym i opiniami w Lite 6.4.0. Okno usług dodatkowych transferu pokazuje sam symbol waluty witryny, a strona rezerwacji sprzedawcy wczytuje własne style. Zmiana lokalizacji lub uruchomienie importu transferów odświeża zapisaną w pamięci podręcznej listę lokalizacji.
- **Przypomnienie o licencji.** W ostatnich 14 dniach podaje datę wygaśnięcia, zawiera odnośnik do strony licencji i oferuje „Przypomnij mi za 3 dni”; wyświetla się na ekranach MHM Rentiva, na stronie Wtyczki i w kokpicie WordPressa zamiast na każdej stronie panelu administracyjnego.
- **Turecki:** „Szczegóły” to wszędzie „Ayrıntı”, tak jak w Lite, nagłówek panelu filtrów w katalogu sprzedawców brzmi „Filtre”, a przycisk zastosowania w rejestrze sprzedawcy „Filtrele”.

## Co sprawdzić po aktualizacji

- **Kolejność aktualizacji:** najpierw MHM Rentiva (Lite) 6.4.0, potem Pro 6.5.0. Obie wymagają WordPressa 7.0 lub nowszego (wcześniej 6.7).
- **Prowizja:** wiersze zapisane przed tą aktualizacją nie są korygowane; przejrzyj z tą świadomością wcześniejsze zarobki sprzedawców.
- **Umowa sprzedawcy:** jeśli opcja „Wymagaj umowy sprzedawcy” jest włączona, przeczytaj tekst, który teraz widzą kandydaci, zwłaszcza jeśli Twój był pusty.
- **Wnioski dotyczące prywatności:** poinformuj klientów, że przyciski w Moim koncie wysyłają teraz e-mail z potwierdzeniem.
- **Ustawienia Marketplace sprzedawców:** dwa ustawienia dotyczące anulowania są ukryte, ale ich zapisane wartości nadal obowiązują.

---

**Skąd ją pobrać.** Pro 6.5.0 jest dostępna w tym samym miejscu co wcześniej, dla posiadaczy licencji na wpalemi.com. Najpierw zaktualizuj [MHM Rentiva do 6.4.0](/blog/rentiva-v6.4.0-release). Pełny dziennik zmian jest dołączony do wtyczki w obu językach.
