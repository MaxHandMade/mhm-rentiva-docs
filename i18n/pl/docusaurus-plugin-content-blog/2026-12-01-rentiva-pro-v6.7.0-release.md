---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — przebudowany panel sprzedawcy z wiadomościami, nowe ekrany Raporty, Eksport i Lokalizacje oraz pliki arkuszy kalkulacyjnych, które nie mogą uruchamiać formuł"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

Wersja 6.7.0 przebudowuje miejsca, w których pracują sprzedawcy i administratorzy. Panel sprzedawcy ma nową strukturę z przeglądem, ogłoszeniami, rezerwacjami, zarobkami, wskaźnikiem zaufania, profilem i wiadomościami; klienci i sprzedawcy piszą do siebie z poziomu Mojego konta i panelu sprzedawcy, a administratorzy mogą ostrzec, zawiesić lub zablokować sprzedawcę. Raporty, Eksport, Lokalizacje i Wnioski o wypłatę to nowe ekrany administracyjne, a ekran licencji ma nowy wygląd. Każdy plik CSV i XLS zapisywany przez Pro neutralizuje teraz formuły arkusza kalkulacyjnego, a ekran Eksport wymaga uprawnienia do zarządzania opcjami. W przypadku pojazdu sprzedawcy pozostała kwota jest opłacana online przed końcem okresu bezpłatnego anulowania, a prowizja sprzedawcy jest zapisywana dla każdego opłaconego zamówienia. **Najpierw zaktualizuj MHM Rentiva (Lite) do wersji 6.5.0, a dopiero potem Pro:** przy starszej wersji Lite Pro 6.7.0 wyłącza się i wyświetla powiadomienie. Pro nie wykonuje przy tej aktualizacji żadnego kroku w bazie danych. Witryny z licencją widzą na ekranie Wtyczki pod MHM Rentiva Pro wiersz „Dostępna jest wersja 6.7.0”; pobierz plik ZIP ze swojego konta na wpalemi.com i prześlij go.

<!--truncate-->

:::caution Pytania klientów o pojazd sprzedawcy trafiają teraz do tego sprzedawcy
Po aktualizacji pytanie klienta o pojazd sprzedawcy trafia do sprzedawcy. Aby nadal otrzymywać je samodzielnie, ustaw Ustawienia > Wiadomości > Pytania klientów na witrynę. Bez marketplace'u sprzedawców wszystko nadal trafia do witryny.
:::

:::caution Dane w raportach za ten sam okres mogą różnić się od wersji 6.6.0
Kilka obliczeń w raportach było błędnych i zostało poprawionych (zobacz Raporty poniżej), więc ten sam okres może pokazywać inne liczby niż wcześniej.
:::

:::caution Ekran Eksport wymaga uprawnienia „manage options”
Rola, która ma tylko uprawnienie „export”, otrzymuje teraz odmowę (403) na ekranie Eksport, przy jego plikach do pobrania i jego trasach REST.
:::

## Bezpieczeństwo

- **Każdy plik CSV i XLS zapisywany przez Pro** (eksporty, pliki raportów, plik CSV wypłat) neutralizuje formuły arkusza kalkulacyjnego, także po separatorze lub znaku nowego wiersza w ustawieniach regionalnych z separatorem ; takich jak turecki i niemiecki.
- **Ekran Eksport, jego pliki do pobrania i jego trasy REST wymagają uprawnienia „manage options”** (zobacz ramkę powyżej).
- **Typ zdjęcia profilowego sprzedawcy jest odczytywany z pliku,** a nie z tego, co zgłasza przeglądarka, a miasto, lokalizacja i trasa ogłoszenia są ograniczone do miasta sprzedawcy także po stronie serwera.

## Wiadomości między klientami a sprzedawcami

- **Klienci (Moje konto) i sprzedawcy (panel sprzedawcy) mają wiadomości:** lista i rozmowa obok siebie, nowa wiadomość, pytanie do sprzedawcy, zgłoszenie do witryny oraz e-mail o nowej wiadomości. Pod polem rezerwacji na stronie pojazdu wiersz informuje, kto odpowiada, a „Zapytaj o ten pojazd” otwiera formularz pytania.
- **Limity:** klient może rozpocząć 5 nowych rozmów i wysłać 30 wiadomości na godzinę, każdą do 2000 znaków. Drugie pytanie o ten sam pojazd lub tę samą rezerwację dołącza do otwartej rozmowy. Przed dokonaniem rezerwacji numery telefonów, adresy e-mail i linki w wiadomościach są ukrywane.
- **Ekran administracyjny Wiadomości ma sześć pól:** Wszystkie, Własne pojazdy, Pytania ogólne, Rozmowy ze sprzedawcami, Zgłoszone i Bez odpowiedzi od 24 godzin. W przypadku rozmów bez odpowiedzi przez 24 godziny wysyłany jest e-mail z przypomnieniem.
- **Rozmowy nie są już uwzględniane w pliku eksportu WordPressa** (Narzędzia > Eksport). Rozmowy usuniętego klienta można odnaleźć na podstawie żądania dotyczącego prywatności po jego ostatnim adresie e-mail.

## Przebudowany panel sprzedawcy

- **Nowa struktura:** tytuł strony to nazwa sekcji, nazwa i ocena sprzedawcy znajdują się nad nim, menu to rząd kart nad treścią (jak w Moim koncie), „+ Nowe ogłoszenie” otwiera formularz wewnątrz panelu, a obok znajduje się „Wyloguj się”.
- **Przegląd, ogłoszenia i rezerwacje zostały przerysowane:** karty salda, lista zadań, godziny odbioru i zwrotu pojazdu, strona szczegółów rezerwacji i „zgłoś problem”. Nowe ekrany pokazują wskaźnik zaufania, Mój profil (zdjęcie, publiczny adres, telefon, miasto, informacje) oraz archiwum rezerwacji (Wszystkie, Nadchodzące, Minione, Anulowane).
- **Nowy IBAN do wypłat, bezpiecznie:** sprzedawca prosi o inny IBAN w Moim profilu; 6-cyfrowy kod jest wysyłany e-mailem, właściciel witryny zatwierdza zmianę, a do tego czasu wypłaty nadal trafiają na zapisany IBAN.
- **Katalog sprzedawców, strony profilu i wniosku zostały przerysowane** i w motywach blokowych znajdują się między nagłówkiem a stopką motywu. Profil sprzedawcy wyświetla każdy aktywny pojazd (pojazdy, których nikt nie ocenił, były pomijane), a karta Zostań sprzedawcą w Moim koncie ma taką samą szerokość jak pozostałe karty.
- **Poprawki w panelu:** okno zgłoszenia i odwołania nigdy się nie otwierało; po odrzuconej wypłacie odwołanie mogło pozostać otwarte i nadal naliczać karę; tę samą karę można było zwrócić dwukrotnie; zaakceptowane zgłoszenie trwale zwalniało ogłoszenie z konsekwencji; sprzedawca mógł zgłosić ogłoszenie, rezerwację lub karę innego sprzedawcy albo przejąć stary adres profilu innego sprzedawcy. Tabela rezerwacji nie ucina już przycisków, strona szczegółów rezerwacji ma swoje style i format kwot sklepu, operacje w rejestrze pokazują czytelne nazwy, formularz wypłaty nie jest wyświetlany dla wniosku, który zostałby odrzucony, komunikaty formularza nowego ogłoszenia można tłumaczyć, drugie zdjęcie nie usuwa już pierwszego, a pusta pojemność silnika nie jest już wyświetlana jako „0”.

## Wypłaty i konta sprzedawców

- **Ekran Wnioski o wypłatę.** Wnioski są zatwierdzane pojedynczo z numerem przelewu z banku, który jest drukowany na potwierdzeniu, lub odrzucane z podaniem powodu; zarządzanie sprzedawcami zawiera opcję „Zresetuj IBAN”. Sprzedawca widzi link do potwierdzenia i powód odrzucenia, a jednocześnie może mieć tylko jeden otwarty wniosek o wypłatę.
- **Ostrzeż sprzedawcę** z poziomu rozmowy lub strony sprzedawcy: sprzedawca otrzymuje e-mail i widzi ostrzeżenie w panelu, a ostrzeżenia są liczone przez dwanaście miesięcy na potrzeby sugestii zawieszenia. Zawieszenie działa tylko dla aktywnego sprzedawcy, a jego cofnięcie tylko dla zawieszonego; w przeciwnym razie żądanie jest odrzucane (409).
- **Anuluj i zablokuj konto sprzedawcy:** ogłoszenia są zdejmowane, otwarte rozmowy zamykane, pozostałe saldo trafia do jednego wniosku o wypłatę, a sprzedawca otrzymuje e-mail. Karta Zablokowani wyświetla te konta, zablokowany sprzedawca nie może ponownie złożyć wniosku, a Narzędzia > Eksport danych osobistych obejmuje ostrzeżenia i zapis blokady.
- **Poprawki:** ustawienie „wstrzymaj wszystkie wypłaty dla sprzedawców” teraz faktycznie zatrzymuje wypłaty, wniosek o wypłatę można odrzucić, oczekujący wniosek pokazuje prawidłową datę, a szablon e-maila, który nigdy nie był wysyłany, jest teraz wysyłany.

## Pieniądze przy rezerwacjach u sprzedawców

- **W przypadku pojazdu sprzedawcy pozostała kwota jest zawsze opłacana online przed końcem okresu bezpłatnego anulowania;** ustawienie płatności pozostałej kwoty w wersji Lite dotyczy własnych pojazdów witryny. Transfer u sprzedawcy zarezerwowany zbyt późno na zaliczkę jest opłacany w całości. Strona rezerwacji w panelu sprzedawcy pokazuje stan pozostałej kwoty (do zapłaty do określonej daty, przelew bankowy w toku, wstrzymana, nieopłacona, opłacona) zamiast „Do zapłaty przy odbiorze”.
- **Prowizja sprzedawcy jest zapisywana dla każdego opłaconego zamówienia** w ramach rezerwacji (zaliczka, pozostała kwota, zmiana ceny), gdy zamówienie ma status W trakcie realizacji, a nie dopiero gdy jest Zrealizowane; płatność za pobraniem nadal jest zapisywana przy statusie Zrealizowane.
- **Opłacone zamówienie, które traci status opłaconego bez pełnego zwrotu środków,** ma prowizję wyłączoną z salda sprzedawcy, kwot oczekujących i wypłat, a powiadomienie administracyjne proponuje jej zwolnienie lub zwrot środków za zamówienie w WooCommerce.
- **Rezerwacji z dokonaną lub trwającą płatnością nie można przenieść** między pojazdami witryny a pojazdami sprzedawców; w obrębie tej samej strony zachowuje swoje warunki.
- **Sprzedawcy otrzymują e-mail**, gdy na ich pojazd zostanie dokonana rezerwacja lub zmieni się jej status, także gdy zmiana następuje podczas wizyty sprzedawcy na jego własnej stronie w witrynach z `ALTERNATE_WP_CRON`. E-mail zawiera tylko imię i nazwisko klienta, widoczny numer rezerwacji i walutę sklepu, nie pokazuje już „Status płatności: Nieznane”, a treść zapisana w edytorze szablonów nie utrwala już kwoty, stanu płatności ani „Wynajem samochodów” jako stałego tekstu.

## Raporty

- **Ekran Raporty został przebudowany:** jeden wybór okresu dla wszystkich kart, porównanie z poprzednim okresem oraz wykresy z podsumowaniem dla czytników ekranu i wersją w formie tabeli.
- **Poprawione obliczenia:** średni dzienny przychód był dzielony tylko przez dni z przychodem; średnie obłożenie pomijało pojazdy, które nigdy nie zostały wynajęte; ostatni dzień okresu nie był liczony jako dzień wynajmu; suma przychodów z pojazdów kończyła się na 20 pojazdach; „nowy klient” obejmował powracających klientów; niezarejestrowana metoda płatności wyświetlała nieprzetłumaczone „Unknown”.

## Eksport

- **Ekran Eksport został przebudowany** i zawiera karty Rezerwacje, Pojazdy i Logi aplikacji, filtry, podgląd, pole pliku oraz historię. Daty w plikach CSV są podawane w czasie witryny zamiast GMT; pliki rezerwacji zawierają dodatkowo pojazd, godziny odbioru i zwrotu pojazdu oraz miejsca transferu; nagłówki CSV są w języku witryny. Historia przechowuje 50 ostatnich eksportów zamiast eksportów z jednego tygodnia. Administrator z licencją ma skrót do Eksportu na liście rezerwacji.
- **Poprawki:** pliki JSON pojazdów nie zawierają już pól logów aplikacji, eksporty JSON nie są już ucinane na 50 wierszach, liczba w podglądzie odpowiada plikowi, a eksport bez rekordów niczego nie pobiera i informuje o tym.
- **Przestarzałe:** w eksportach JSON stare klucze daty i danych kontaktowych pozostają obok nowych kluczy `created` i `customer_*` i zostaną usunięte w wersji 7.0. Pusta wartość raportu „rozkład regionalny” również zostanie usunięta w wersji 7.0.

## Lokalizacje, trasy i transfery VIP

- **Lokalizacje i Trasy transferów to jeden ekran z dwiema kartami;** stara pozycja menu Trasy transferów zniknęła, a jej adres otwiera kartę Trasy. Trasa może dodać drogę powrotną, pokazuje podgląd ceny za km i wyświetla swoje pojazdy.
- **Poprawki:** można było usunąć lokalizację lub trasę, z której nadal korzystały ogłoszenia, pojazdy, sprzedawcy lub minione rezerwacje, a te traciły nazwę miejsca; teraz opcja Usuń jest wyłączona, a serwer odrzuca takie żądanie. Druga trasa między tymi samymi dwoma miejscami oraz trasa, która zaczyna się tam, gdzie się kończy, są odrzucane. Trasa zapisana z pustą ceną nie jest już wyświetlana jako bezpłatna.
- **Pasek wyszukiwania transferów VIP, wyniki, okno usług dodatkowych i popularne trasy zostały przerysowane,** z ustawieniem fotelika dziecięcego i wierszem sprzedawcy. Usługę dodatkową transferu można wybrać więcej niż raz, do jej własnego maksimum.
- **Transfery lotniskowe zawierają numer lotu i bezpłatny czas oczekiwania.** Zgłoszone opóźnienie lotu przesuwa odbiór w ramach rezerwacji, powiadamia administratora i sprzedawcę, ostrzega o nakładaniu się terminów i jest widoczne w polu na kokpicie. Gdy opóźnienie nachodzi na kolejną rezerwację tego samego pojazdu, administrator lub sprzedawca może przydzielić tej rezerwacji inny pojazd tej samej lub wyższej klasy, a klient akceptuje lub odrzuca zmianę za pomocą linku przesłanego e-mailem.

## Ekran licencji, tłumaczenia i wygląd panelu administracyjnego

- **Ekran licencji ma nowy wygląd** z zamaskowanym kluczem, dziesięcioma czytelnymi stanami (brak, aktywna, wygasająca, okres karencji, wygasła i inne) oraz układem dopasowanym do telefonu. Nie pokazuje już wygasłego klucza jako „Aktywna wersja Lite”, a po okresie karencji informuje, że witryna była zbyt długo offline, zamiast „jeszcze 0 dni”.
- **Tłumaczenia na niemiecki, hiszpański, francuski, włoski i portugalski (Brazylia) są dostarczane z Pro,** obok tureckiego.
- **Ekrany administracyjne Pro mają wspólny wygląd panelu MHM Rentiva:** karty 4 px, okrągłe plakietki statusu, jednolite odstępy między blokami i powiadomienia pod tytułem strony. Na telefonie szerokie tabele przewijają się wewnątrz swojego pola, a kwoty w Raportach nie wychodzą już poza nie. W motywach z wąską kolumną treści ekran Wiadomości w panelu sprzedawcy pokazuje listę albo rozmowę, zamiast ściskać rozmowę do jednego słowa w wierszu.
- **Ponadto:** zalecenie, aby dla numerów IBAN i dokumentów tożsamości ustawić osobny klucz szyfrowania, można ukryć („Rozumiem, nie pokazuj tego ponownie”) i pozostaje ono w Narzędzia > Kondycja witryny. Tekst wpisany przez osobę (marka w ogłoszeniu, notatki, wiadomości, zgłoszenia, powody odrzucenia, potwierdzenia, tekst O mnie) zachowuje „%10” i ukośniki wsteczne; tekst zapisany wcześniej nie jest przywracany. Po imporcie WordPressa panel administracyjny nie wyświetla już powiadomienia wskazującego na stronę „Transfer Import”, która nigdy nie istniała, a niemiecki ekran licencji nie wyświetla już dwukrotnie słowa „noch”.

## Dla programistów i właścicieli witryn

- **Usunięto:** trasy REST `/customer/messages*` i `/customer/bookings`. Lokalizacje i trasy w panelu administracyjnym korzystają z nowych tras REST `admin/places`; stare procedury obsługi formularzy pozostają w tym wydaniu.
- **Nowy filtr** `mhmrentiva_pro_unpaid_processing_methods` określa metody płatności, których prowizja czeka na status Zrealizowane (domyślnie płatność za pobraniem). Wiersze rejestru mogą mieć nowy status `held`, którego nie uwzględnia żadne saldo ani wypłata.
- **Przy aktualizacji:** historia eksportów jest przenoszona z jednotygodniowej pamięci podręcznej do zapisanej opcji przy pierwszym odczycie, pamięci podręczne raportów są odbudowywane przy pierwszym wyświetleniu, a cogodzinne zadanie przypomnień o rozmowach bez odpowiedzi jest planowane przy następnym załadowaniu strony.
