---
slug: rentiva-pro-v6.1.0-release
title: "MHM Rentiva Pro 6.1.0 — Przycisk usuwania, który może nacisnąć tylko klient"
authors: [maxhandmade]
tags: [release, rentiva, pro, privacy, gdpr, security, money]
date: 2026-09-08T02:00
---

To wydanie dotyczy głównie jednego pytania: co się dzieje, gdy konto zostaje usunięte. W wersji 6.0.0 odpowiedź była gorsza, niż powinna, w trzech osobnych miejscach — a jedno z nich niszczyło wiadomości klienta w witrynach, które w ogóle nie kupiły funkcji zgodności. **Najpierw zaktualizuj MHM Rentiva do wersji 6.1.4, a potem Pro.** Tym razem nie ma migracji danych ani zmian nazw hooków.

<!--truncate-->

## Przycisk samodzielnego usuwania był dostępny dla każdego

Narzędzia RODO w Pro umieszczają w obszarze konta klienta przycisk „usuń moje dane”. Jedynym warunkiem dostępu było zalogowanie — nic więcej.

Docierał do niego każdy zalogowany użytkownik — redaktor, kierownik sklepu, **administrator**. Wpisanie DELETE i potwierdzenie uruchamiało usuwanie konta WordPressa na koncie z bieżącej sesji. Razem z nim znikało wszystko, czego to konto było autorem, a załączniki nie trafiają do kosza, chyba że witryna wyraźnie to włączy, więc przesłane pliki były niszczone bezpowrotnie, a nie możliwe do odzyskania. Każdy inny typ treści, którego autorem było to konto — w tym szablony Elementor — był usuwany w ten sam sposób.

Procedura obsługi odrzuca teraz każde konto, które nie ma roli klienta jako jedynej roli. Administrator, który naciśnie przycisk, otrzyma informację, że tego konta nie można usunąć samodzielnie.

## Zabezpieczenie przed utratą danych za niewłaściwą licencją

Pro wyłącza sprzedawców, wypłaty i wiadomości z usuwania konta. Ta ochrona była jednak powiązana z funkcją narzędzi RODO — a typ treści, który chroni przede wszystkim, czyli **wiadomości**, jest rejestrowany przez inną funkcję licencji.

W efekcie witryna z licencją na wiadomości, ale *bez* licencji na narzędzia RODO, rejestrowała typ treści wiadomości i nie podpinała żadnego zabezpieczenia. Wiadomość ma autora i nie jest ani wpisem, ani stroną, więc WordPress usuwa ją od razu, zamiast przenosić do kosza. Usunięcie takiego klienta na ekranie Klienci darmowej wtyczki niszczyło jego część każdej rozmowy, w której brał udział — bez niczego w koszu do przywrócenia — i zostawiało odpowiedzi drugiej strony w wątku, który przestawał być zrozumiały.

Zabezpieczenie jest teraz podpinane zawsze, gdy Pro się ładuje, niezależnie od licencji. To osłona przed utratą danych, a nie funkcja — musi obejmować także usunięcia, których Pro sam nie inicjuje.

## Czyszczenie po okresie przechowywania nie sprawdzało, do kogo należy konto

Pro może usuwać dane nieaktywnych klientów po okresie przechowywania. W wersji 6.0.0 zapytanie wybierające konta sprawdzało trzy rzeczy: czy konto jest nieaktywne wystarczająco długo, czy zostało zarejestrowane wystarczająco dawno i czy nie ma rezerwacji. Nie sprawdzało **czyje to konto** i nigdzie w pętli nie było też sprawdzania roli.

Nieaktywne konto bez rezerwacji było więc kandydatem do usunięcia bez względu na to, czym było: kontem sprzedawcy, kierownika sklepu czy administratora.

Zapytanie zawęża teraz wybór w ten sam sposób, a drugi przebieg zostawia tylko konta, których jedyną rolą jest rola klienta. W razie wątpliwości kod skłania się ku nieusuwaniu — i to właściwy kierunek dla kodu, którego zadaniem jest niszczenie danych.

Trzy kolejne zmiany w tym samym podsystemie:

- **Okres przechowywania nie może być krótszy niż rok.** Każda mniejsza wartość, skonfigurowana lub przekazana, jest podnoszona do 365 dni, a zamiana jest zapisywana w logu.
- **Zaplanowane usuwanie naprawdę teraz usuwa.** Funkcja usuwania kont WordPressa znajduje się w pliku dostępnym tylko w panelu administracyjnym, którego zaplanowane zadanie nigdy nie ładuje, więc w ścieżce cron krok usuwania po cichu nie robił nic. Zmierzono w rzeczywistym kontekście cron: przed poprawką funkcji nie było, po niej jest dostępna.
- **Adres e-mail usuniętego klienta nie jest już zapisywany w logach czyszczenia.** Rejestrowany jest tylko identyfikator konta. Ponadto dwa ostrzeżenia bezpieczeństwa — w tym to, które pojawia się, gdy konta nie udało się usunąć i zamiast tego je zanonimizowano — były zapisywane na poziomie, który domyślna konfiguracja odrzuca. Teraz są błędami, więc faktycznie trafiają do logu.

## W sieci multisite usuwanie kończy się teraz uczciwym błędem

WordPress nie potrafi usunąć konta z sieci z poziomu pojedynczej witryny — jego wywołanie usuwające usuwa użytkownika tylko z tej jednej witryny, a konto i jego adres pozostają w całej sieci.

Na żądanie odpowiadano tak, jakby zostało wykonane. Teraz jest odrzucane z komunikatem o błędzie, że usuwanie konta nie jest dostępne w tej instalacji.

To zmiana zachowania: osoba, która wcześniej widziała „Usuwanie danych zakończone”, zobaczy teraz błąd. Błąd jest prawdziwą odpowiedzią. Wcześniej i tak nic nie było usuwane.

**Jedna rzecz, która się nie zmieniła i o której warto wiedzieć:** gdy klient usuwa swoje dane, jego własne rezerwacje znikają razem z kontem. To on jest podmiotem żądania, więc są usuwane, a nie zachowywane — trwale, nie do kosza. Opisane wyżej zabezpieczenie obejmuje sprzedawców, wypłaty i wiadomości, a nie własne rezerwacje osoby składającej żądanie. W wersji 6.1.0 nie ma dla tego przełącznika na poziomie witryny. Wersja, która anonimizuje rezerwację zamiast ją usuwać, to kolejny etap tych prac.

## Jedno źródło waluty

Dziesięć miejsc w Pro samodzielnie ustalało walutę, gdy WooCommerce nie był dostępny — i nie zgadzały się ze sobą. Sześć wskazywało TRY, jedno USD; symbol był zapisany dwukrotnie jako znak liry i raz jako znak dolara.

To wartości awaryjne, więc działają dokładnie wtedy, gdy zachodzi warunek, przed którym chronią: przy zaplanowanym zadaniu, wyłączonym sklepie, wywołaniu zwrotnym płatności, które dociera, zanim WooCommerce się uruchomi. W takim oknie pojedyncza wypłata mogła zostać oznaczona jako USD, podczas gdy eksport CSV, wpis kary w księdze, wywołanie zwrotne webhooka i drukowane zestawienie dotyczące tych samych pieniędzy wskazywały TRY.

Wszystkie dziesięć miejsc korzysta teraz z tej samej funkcji pomocniczej, która sprawdza WooCommerce, gdy jest aktywny, a w przeciwnym razie ustawienie waluty samej wtyczki. Audyt przed wydaniem znalazł potem pięć kolejnych miejsc tego samego rodzaju — panel analityki sprzedawcy, własną wartość awaryjną drukowanego zestawienia na wypadek braku waluty, wpis w księdze dotyczący cofnięcia kary, e-mail o gotowym zestawieniu oraz podpowiedź ceny w formularzu pojazdu sprzedawcy — i one również korzystają teraz z tej funkcji.

Przy okazji naprawiono dwa błędy dotyczące pieniędzy i oba dotknęły sprzedawców:

- **Kara wysłana sprzedawcy e-mailem wyglądała jak uznanie.** Gdy WooCommerce był niedostępny, powiadomienie samo formatowało kwotę i brało jej wartość bezwzględną. Kary są zapisywane jako kwoty ujemne, więc sprzedawca otrzymywał wysokość potrącenia bez znaku — taki sam tekst, jaki generuje płatność.
- **Drukowane zestawienie wypłaty mogło być błędne o czynnik tysiąca.** Jego wartości pochodzą z zapisanych danych, a wartość już sformatowana jako `1.234.567,89` była rzutowana bezpośrednio na liczbę, co daje `1.234` — po cichu, w dokumencie, który sprzedawca przechowuje.

## Cztery skróty wróciły na kokpit

Raporty, Sprzedawcy, Wiadomości i Eksport zniknęły z kokpitu wraz z rozdzieleniem darmowej wtyczki na potrzeby WordPress.org 8 sierpnia i nic nie mogło ich przywrócić, dopóki darmowa wtyczka nie udostępniła do tego punktu rozszerzenia. Strony przez cały czas pozostawały w menu administracyjnym; straciły jedynie swoje skróty.

Każdy z nich jest dodawany osobno dla danej funkcji licencji, więc licencja, która nie pozwala otworzyć ekranu, nie dostaje do niego linku, a instalacja bez licencji nie dodaje żadnego. Transfer celowo nie jest wśród nich — prowadzi do lokalizacji i tras, które konfiguruje się raz i zostawia.

Dlatego też **Pro wymaga teraz MHM Rentiva w wersji 6.1.4 lub nowszej** — wymóg podniesiono z 6.1.3 podczas audytu przed wydaniem: skróty podpinają filtr, którego darmowa wtyczka nie udostępnia przed wersją 6.1.4. W witrynie z wersją 6.1.3 połączenie zostałoby zaakceptowane, a skróty po prostu nigdy by się nie pojawiły, bez żadnej informacji dlaczego. Jeśli Pro wykryje starszą darmową wtyczkę, wyłącza się z powiadomieniem i nie narusza żadnych danych.

## Również w tym wydaniu

Usunięto podsystem monitorowania — logger wiadomości, menedżer monitorowania i monitor wydajności, około 1400 wierszy, do których nie prowadziła żadna ścieżka kodu. Wspólna biblioteka interfejsu MHM została zaktualizowana z wersji 0.4 do 0.9.4, zgodnie z darmową wtyczką.

---

Pełny dziennik zmian jest dołączony do wtyczki w obu językach.
