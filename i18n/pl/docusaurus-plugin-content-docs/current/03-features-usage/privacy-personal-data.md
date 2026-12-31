---
id: privacy-personal-data
title: "Prywatność i dane osobowe"
sidebar_label: "Prywatność i dane osobowe"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva współpracuje z wbudowanymi narzędziami WordPressa do obsługi danych osobowych. Gdy klient zapyta, jakie dane o nim przechowujesz, albo poprosi o ich usunięcie, obsługujesz żądanie z poziomu **Narzędzia > Eksport danych osobistych** i **Narzędzia > Usuwanie danych osobistych**, a MHM Rentiva dodaje do obu swoje dane. Wtyczka dodaje też gotową sekcję do przewodnika po polityce prywatności.

> Elementy oznaczone **(Pro)** wymagają **MHM Rentiva Pro**. Działają nadal po wygaśnięciu licencji, ponieważ dane i prawa klienta do nich pozostają.

---

## Eksport danych osobowych

Wpisz adres e-mail klienta; eksport zbiera poniższe dane (wbudowane narzędzia WordPressa eksportują konto WordPress, a narzędzia WooCommerce — pola rozliczeniowe). Rozmowy w wiadomościach nie są częścią pliku z treścią z **Narzędzia > Eksport**; eksportuje się je wyłącznie tutaj:

| Grupa | Co zawiera |
| :--- | :--- |
| **Rezerwacje MHM Rentiva** | Wszystkie rezerwacje danej osoby, łącznie z rezerwacjami gości (dopasowanymi po adresie e-mail): numer, status, pojazd, daty odbioru i zwrotu, imię i nazwisko, e-mail, telefon, uwagi, suma, status płatności, szczegóły anulowania i zwrotu środków, link do potwierdzenia płatności i notatka, wiersz **Zaakceptowano umowę wynajmu** (data i wersja tekstu) oraz notatki z historii rezerwacji, łącznie z notatkami personelu. Pomijane są informacja, kto anulował rezerwację, oraz wewnętrzny dziennik działań. |
| **Wiadomości kontaktowe MHM Rentiva** | Data, typ, imię i nazwisko, e-mail, telefon, firma, wiadomość, zgoda, adres IP, przeglądarka i nazwa załącznika. |
| **Dokumenty rezerwacji MHM Rentiva** | Każdy dokument rezerwacji danej osoby jako osobny wiersz, na przykład „Dokument rezerwacji: Protokół przekazania pojazdu (wersja 1)”: kiedy został zapieczętowany, jego odcisk (sha256) i treść, a także wiersz doręczenia dla każdego sposobu przekazania (wysłany e-mailem, przekazany w formie papierowej, nie udało się go wysłać lub wysłany w trybie testowym; adres testowy nie jest zapisywany). Jeśli rezerwacja została odblokowana, dołączana jest data i powód odblokowania. „Przechowywany do” pojawia się tylko, dopóki rezerwacja jest przechowywana; odblokowana rezerwacja nie pokazuje takiej daty. Pracownicy, którzy wystawili lub przekazali dokument, oraz dodatkowi kierowcy nie są eksportowani. |
| **Dziennik e-maili MHM Rentiva** | Data i temat wysłanych e-maili. |
| **Dane konta MHM Rentiva** | Telefon, adres, ulubione pojazdy, pojazdy do porównania, ostatnie logowanie i aktywność oraz wybrane ustawienia powiadomień (e-mail powitalny, powiadomienia o rezerwacjach, e-maile marketingowe). |
| **Wiadomości MHM Rentiva Pro (Pro)** | Rozmowy danej osoby: temat, numer rezerwacji i każda wiadomość wraz z autorem (dana osoba, sprzedawca lub witryna) oraz zgłoszenie tej osoby do witryny, jeśli istnieje. Rozmowa jest wyszukiwana po adresie konta, a także po ostatnim adresie konta, które zostało później usunięte. |
| **Wiadomości MHM Rentiva Pro do klientów (Pro)** | To, co sprzedawca napisał do klientów, wraz z datą, oraz zgłoszenia samego sprzedawcy do witryny. |
| **Dane sprzedawcy MHM Rentiva Pro (Pro)** | Profil sprzedawcy, każdy wniosek, każda wypłata (łącznie z odrzuconymi, wraz z ich statusem) oraz raporty, strona po stronie. Konto bankowe (IBAN) jest widoczne **tylko jako 4 ostatnie cyfry**. |
| **Ostrzeżenia i blokada sprzedawcy MHM Rentiva Pro (Pro)** | Ostrzeżenia witryny dla sprzedawcy (powód, notatka, data, rozmowa, z której pochodzi, kiedy sprzedawca je przeczytał i kiedy zostało cofnięte) oraz zapis blokady, jeśli sprzedawca został usunięty i zablokowany (data, powód). Po zdjęciu blokady zapis jest wyszukiwany po adresie i nie pokazuje już adresu w postaci jawnej. |
| **Zapisy zgód MHM Rentiva Pro (Pro)** | Kiedy zgoda na przetwarzanie danych została udzielona lub wycofana. |

---

## Usuwanie danych osobowych

Usuwanie przebiega według tych zasad:

- **Rezerwacje:** rezerwacje zakończone, anulowane, ze zwrotem środków i niezrealizowane (klient się nie stawił) są **anonimizowane**: imię i nazwisko, dane kontaktowe i uwagi są usuwane; data, pojazd i kwota pozostają na potrzeby księgowości, a kopia w powiązanej pozycji zamówienia WooCommerce również jest anonimizowana. Dokumenty rezerwacji i zapisy doręczeń są usuwane razem z nią. Rezerwacje oczekujące, potwierdzone lub w trakcie są **zachowywane** i wymieniane w wyniku, ponieważ w trakcie trwającego wynajmu nadal trzeba mieć z kimś kontakt. Uruchom usuwanie ponownie, gdy się zakończą.
- **Rezerwacje objęte blokadą przechowywania:** rezerwacja przechowywana w całości ze względu na ustawiony przez ciebie okres przechowywania (zobacz [Dokumenty wynajmu](./rental-documents.md)) nie jest anonimizowana. Wynik brzmi „Rezerwacja #N jest przechowywana w całości do końca ustawionego okresu przechowywania (data). Poproś ponownie po tej dacie, aby ją zanonimizować.”, a żądanie zostaje zamknięte. Po tej dacie lub po zdjęciu blokady przez administratora nowe żądanie ją anonimizuje. Dokumenty są zapieczętowanymi zapisami, więc usuwanie nigdy ich nie edytuje; jedynie usuwa je razem z zanonimizowaną rezerwacją. Jeśli rezerwacji nie da się w pełni zanonimizować, wynik o tym informuje; uruchom usuwanie ponownie za 15 minut.
- **Wiadomości kontaktowe, dziennik e-maili i dziennik aplikacji:** usuwane. Wpisy dziennika e-maili rezerwacji, która jest przechowywana, również są **zachowywane**, a wynik brzmi „N wpisów dziennika e-maili jest przechowywanych do końca okresu przechowywania ich rezerwacji.” Dotyczy to e-maili z dokumentami oraz zwykłych e-maili z potwierdzeniem i zmianą statusu.
- **Zaplanowane przetwarzanie:** jeśli w chwili otrzymania żądania rezerwacja jest przetwarzana (na przykład trwa wysyłka dokumentu), rezerwacja czeka około dwóch minut, a usuwanie uruchamia się ponownie; wynik poinformuje cię, aby spróbować ponownie.
- **Dane konta:** dane konta MHM Rentiva są usuwane. Konto użytkownika WordPress **nie** jest usuwane; w razie potrzeby usuń je w sekcji **Użytkownicy**. Jeśli klient **wyłączył** powiadomienie e-mail, ten wybór jest zachowywany, aby usunięte konto nie zaczęło ponownie otrzymywać e-maili.
- **Powiązane zamówienia WooCommerce** zachowują dane rozliczeniowe zgodnie z ustawieniem prywatności WooCommerce.
- **Wiadomości (Pro):** rozmowy danej osoby są usuwane w całości, łącznie z twoimi odpowiedziami. Rozmowa z otwartym zgłoszeniem pozostaje, dopóki nie zamkniesz zgłoszenia, a wynik o tym informuje. Rozmowa, której pierwsza wiadomość lub dowolna odpowiedź należy do rezerwacji przechowywanej ze względu na ustawiony okres przechowywania, **nie** jest usuwana: wynik brzmi „N wątków wiadomości jest przechowywanych do końca okresu przechowywania ich rezerwacji.” (to nie jest błąd). Po zakończeniu okresu lub zdjęciu blokady nowe żądanie ją usuwa. Jeśli nie można sprawdzić rezerwacji, wątek również nie jest usuwany, a wynik brzmi „nie można było sprawdzić jego rezerwacji”.
- **Automatyczne opróżnianie kosza (Pro):** rozmowa w koszu należąca do przechowywanej rezerwacji nie jest usuwana przez automatyczne opróżnianie kosza WordPressa (30 dni); pozostaje w koszu do końca blokady. Ręczne usunięcie jej przyciskiem **Usuń trwale** jest świadomym działaniem i nie jest blokowane.
- **Automatyczne czyszczenie kont (Pro):** czyszczenie nieaktywnych kont klientów pomija klienta, którego rezerwacja jest objęta ustawionym okresem przechowywania (łącznie z rezerwacjami w koszu) lub którego rezerwacji nie da się odczytać. Takie konto nie jest ani usuwane, ani anonimizowane, także gdy anonimizacja jest włączona.
- **Wiadomości do klientów (Pro):** rozmowy sprzedawcy pozostają u klientów, zamknięte, bez nazwy i danych kontaktowych sprzedawcy.
- **Dane sprzedawcy (Pro):** wnioski, wypłaty, księga rozliczeń i raporty są **zachowywane** ze względu na prawny obowiązek przechowywania, a wynik o tym informuje.
- **Ostrzeżenia i blokada sprzedawcy (Pro):** ostrzeżenia są usuwane, a wskaźnik zaufania sprzedawcy jest przeliczany ponownie. Zapis blokady jest **zachowywany**, aby zapobiec nadużyciom, tak aby zablokowany adres nie mógł ponownie złożyć wniosku, a wynik o tym informuje. Jeśli ostrzeżeń nie da się w danej chwili usunąć, wynik prosi o ponowne uruchomienie usuwania.
- **Zapisy zgód (Pro):** usuwane. Wynik przypomina też, że kopie w pamięci podręcznej raportów są odświeżane w ciągu 24 godzin.

- **Co robi anonimizacja konta (Pro 6.8.1):** automatyczne czyszczenie kont zastępuje login wartością `anonymous_<id>`, e-mail wartością `anonymous_<id>@anonymized.invalid`, a nazwę wyświetlaną tekstem „Anonymous User”. Czyści profil (imię i nazwisko, pseudonim, opis, witrynę), telefon i adres MHM Rentiva, pola rozliczeniowe i wysyłkowe WooCommerce oraz zapisane karty płatnicze, hasła aplikacji, sesje i trwały koszyk, a także zmienia hasło. Na stary adres nie jest wysyłana wiadomość „twój e-mail został zmieniony”. Wybór „nie wysyłaj mi e-maili” jest zachowywany. W instalacji wielowitrynowej anonimizowane jest tylko konto, które należy wyłącznie do tej witryny i nie jest kontem superadministratora.
- **Gdy krok się nie powiedzie:** jeśli WordPress odrzuci aktualizację lub krok się nie zakończy, konto nie jest oznaczane jako zanonimizowane, dziennik błędów zawiera wpis „User anonymization failed”, a następne czyszczenie próbuje ponownie.
- **Sprzedawcy:** zawieszone lub zablokowane konto sprzedawcy (nawet jeśli jego rola wróciła do klienta) nie jest ani usuwane, ani anonimizowane przez czyszczenie; zapis sprzedawcy podlega prawnemu obowiązkowi przechowywania.
- **Zachowane konta w dzienniku:** konto zachowane ze względu na prawny obowiązek przechowywania jest rejestrowane na domyślnym poziomie dziennika („User retained…”, raz dziennie na użytkownika).

---

## Tekst przewodnika po polityce

W **Ustawienia > Prywatność** (przewodnik po polityce) MHM Rentiva dodaje dwie propozycje, które kopiujesz do własnej polityki prywatności. Zachowaj to, co dotyczy twojej witryny, i dostosuj okresy przechowywania:

- **MHM Rentiva:** sekcje **Rezerwacje**, **Formularz kontaktowy**, **E-maile i dzienniki** oraz **Twoje konto**, a także przypomnienie, że kopie zapasowe bazy danych wykonane narzędziami bazy danych MHM Rentiva zawierają te dane i nie są zmieniane przez żądanie usunięcia: stare kopie zapasowe usuń samodzielnie.
- **Akapit o przechowywaniu:** dopóki **Przechowuj dokumenty rezerwacji (lata)** ma wartość większą niż 0, sekcja **Rezerwacje** dodaje akapit: rezerwacja, która doszła do skutku, jest przechowywana w całości do końca okresu przechowywania, a żądanie usunięcia złożone wcześniej jest zamykane z rezerwacją oznaczoną jako zachowana; poproś ponownie po upływie tego okresu.
- **MHM Rentiva Pro (Pro):** sekcje **Wiadomości** (w tym informacja, że sprzedawca widzi imię i inicjał nazwiska klienta oraz że dane kontaktowe są ukryte do potwierdzenia rezerwacji), **Sprzedawcy** (w tym ostrzeżenia i zapis blokady) oraz **Zgoda**, a także przypomnienie, że pamięć podręczna raportów przechowuje kopie imion i nazwisk oraz adresów e-mail klientów przez maksymalnie 24 godziny, że pliki CSV raportów zapisane w `uploads/mhm-rentiva-exports/` nie są usuwane automatycznie (usuń je, gdy nie będą już potrzebne) oraz że dziennik audytu administratora, który rejestruje, który pracownik wyświetlał dane bankowe lub dane dokumentów, jest przechowywany.

---

## Ustawienia prywatności w Moje konto (Pro)

Klienci widzą je w **Moje konto**:

- **Karta zgody na prywatność:** dopóki klient nie wyrazi zgody, karta z przyciskami **Akceptuj** i **Odrzuć** pojawia się na górze kokpitu Moje konto, wewnątrz strony. Nie jest już wyskakującym oknem nad innymi stronami.
- Sekcja **Ustawienia prywatności**: **Poproś o eksport danych**, **Poproś o usunięcie danych** oraz, dopiero po wyrażeniu zgody przez klienta, **Wycofaj zgodę**.

**Poproś o eksport danych** i **Poproś o usunięcie danych** otwierają standardowe żądanie WordPressa, które klient potwierdza e-mailem (nowy e-mail z potwierdzeniem można wysłać co 10 minut). Po potwierdzeniu przetwarzasz żądanie na opisanych wyżej ekranach **Narzędzia**. Zgoda wyświetlana na karcie to ta sama odpowiedź, którą odczytuje sprawdzanie zgody w formularzu rezerwacji.

:::info Zmiany w 6.4.0
Eksport i usuwanie danych osobowych, tekst przewodnika po polityce i żądania z Moje konto są nowe w wersji 6.4.0. **Wycofaj zgodę** pojawia się teraz dopiero po wyrażeniu zgody przez klienta, a karta zgody znajduje się na górze kokpitu Moje konto zamiast otwierać się w oknie nad stroną.
:::

---

### Proponowany akapit polityki

Dostosuj go do swojej witryny i okresu przechowywania:

> Jeśli ustawiono okres przechowywania, rezerwacja, która doszła do skutku (taka, do której otrzymano dokument, lub taka, która została opłacona i potwierdzona), jest przechowywana w całości do końca tego okresu. Żądanie usunięcia złożone wcześniej jest zamykane z rezerwacją oznaczoną jako zachowana; poproś ponownie po upływie tego okresu, aby ją zanonimizować.

---

## Czyszczenie dziennika e-maili i zachowane rezerwacje

Dzięki ustawieniu **Przechowywanie dziennika (dni)** w ustawieniach e-maili dziennik e-maili usuwa stare wpisy po ustawionej liczbie dni. To codzienne czyszczenie pomija wpisy rezerwacji przechowywanej ze względu na ustawiony okres przechowywania; sprawdza je ponownie co 30 dni i usuwa po zakończeniu blokady. Zobacz [Konfiguracja e-maili](../02-core-configuration/email-configuration.md).

:::info Od wersji 6.6.0
Eksport dokumentów rezerwacji, blokada przechowywania przy usuwaniu i zachowywane wpisy dziennika e-maili są nowe w wersji 6.6.0; zachowywane rozmowy w wiadomościach i czyszczenie kont są nowe w MHM Rentiva Pro 6.8.0.
:::

### Podsumowanie sekcji
- Używaj **Narzędzia > Eksport / Usuwanie danych osobistych**; MHM Rentiva dodaje rezerwacje, wiadomości kontaktowe, dziennik e-maili, dane konta i dziennik aplikacji (tylko przy usuwaniu). Pro dodaje wiadomości, dane sprzedawców, ostrzeżenia i zapisy blokad sprzedawców oraz zapisy zgód.
- Zamknięte rezerwacje są anonimizowane, trwające są zachowywane, podobnie jak rezerwacje objęte ustawionym okresem przechowywania (wraz z ich wpisami w dzienniku e-maili oraz, z Pro, rozmowami w wiadomościach).
- Skopiuj sekcje przewodnika po polityce do swojej polityki prywatności.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Anonimizacja kont w automatycznym czyszczeniu kont zastępuje login, e-mail i nazwę wyświetlaną oraz usuwa dane profilu konta, MHM Rentiva, WooCommerce i zapisanych kart; nieudany krok nie jest oznaczany jako wykonany i jest ponawiany; zawieszeni lub zablokowani sprzedawcy nie są już usuwani ani anonimizowani; zachowane konta są rejestrowane w dzienniku. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Dokumenty rezerwacji w eksporcie; usuwanie, czyszczenie dziennika e-maili, rozmowy w wiadomościach i czyszczenie kont uwzględniają ustawiony okres przechowywania. |
| 01.12.2026 | Pro 6.7.0 | Rozmowy nie trafiają do pliku z **Narzędzia > Eksport** i są wyszukiwane po ostatnim adresie usuniętego konta; mechanizmy eksportu i usuwania dla ostrzeżeń sprzedawców, zapisu blokady i wiadomości do klientów. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Utworzono stronę: eksport i usuwanie danych osobowych, tekst przewodnika po polityce, ustawienia prywatności w Moje konto. |
