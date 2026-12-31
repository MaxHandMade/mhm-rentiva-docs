---
slug: rentiva-pro-v6.0.0-release
title: "MHM Rentiva Pro 6.0.0 — spójne nazewnictwo wszędzie, a zawieszenie wreszcie oznacza zawieszenie"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendors, security, breaking]
date: 2026-08-29T05:00
---

To duże wydanie i pierwsza wersja Pro opublikowana od czasu 5.2.3 z końca lipca. Większości właścicieli witryn wystarczą dwa zdania: **najpierw zaktualizuj MHM Rentiva do 6.1.3, potem Pro**, a twoje dane przeniosą się same przy następnym otwarciu panelu administracyjnego. Wszyscy pozostali — każdy, kto ma własny kod podpięty pod Pro — powinni najpierw przeczytać krótką listę, ponieważ zmieniło się 70 nazw hooków i nic nie ostrzega, gdy któryś przestaje się wywoływać.

<!--truncate-->

## Przeczytaj to najpierw, jeśli masz własny kod

Identyfikatory Pro przeszły na jeden spójny prefiks, tak samo jak identyfikatory darmowej wtyczki w jej własnej wersji 6.0.0. Dobrze to zrobić raz, ale źle odkryć przypadkiem, więc oto całość.

**Reguła dla hooków to jeden krok.** Zamień `mhm_rentiva_` na `mhmrentiva_`. Tak więc `mhm_rentiva_payout_approved` staje się `mhmrentiva_payout_approved`. Trzy hooki wiadomości używały zwykłego prefiksu `mhm_` i podlegają tej samej regule: `mhm_message_created`, `mhm_message_read` i `mhm_message_status_changed`.

**Jeden hook, którego reguła nie opisuje.** `mhm_rentiva/currency_symbol` używał ukośnika tam, gdzie wszystkie inne nazwy używały podkreślnika. Teraz jest to `mhmrentiva_currency_symbol`.

**Jeden filtr zniknął, zamiast zmienić nazwę.** `mhm_rentiva_vendor_apply_endpoint_slug` został przeniesiony na nowy prefiks jak wszystko inne, a teraz całkowicie usunięty — ponieważ nigdy nie działał. Był stosowany tylko tam, gdzie budowane jest przekierowanie po wysłaniu formularza, podczas gdy kod, który *rejestruje* endpoint zgłoszeń sprzedawców, nigdy go nie odczytywał — ani w tej wersji, ani w 5.2.3. Każdy, kto go ustawił, był przekierowywany na adres, o którym WordPress nic nie wiedział, i trafiał na błąd 404. Usunęliśmy go, zamiast go podłączyć, ponieważ adres endpointu jest tu identyfikatorem powiązanym z językiem twojej witryny, a nie etykietą, którą inny kod mógłby przepisywać.

**Pułapką nie są nasze nazwy hooków.** Zmieniono nazwy trzech typów treści Pro, co zmienia pochodzące od nich hooki WordPressa:

| Było | Jest teraz |
| --- | --- |
| `mhm_message` | `mhmrentiva_message` |
| `mhm_payout` | `mhmrentiva_payout` |
| `mhm_vendor_app` | `mhmrentiva_vendor` |

Tak więc `save_post_mhm_payout` to teraz `save_post_mhmrentiva_payout`, a to samo dotyczy rodzin `add_meta_boxes_*` i `manage_*_posts_columns`. Każde sprawdzenie `WP_Query`, `get_posts` lub `pre_get_posts` odwołujące się do starego typu nie dopasuje teraz niczego — po cichu.

Zwróć uwagę na trzeci wiersz. `mhm_vendor_app` **nie** stał się `mhmrentiva_vendor_app` — ta nazwa ma 21 znaków, a WordPress przechowuje typ treści w kolumnie o długości 20 znaków, więc jego rejestracja kończy się błędem, a typ treści po prostu przestałby istnieć. Jest to `mhmrentiva_vendor`.

**Przed aktualizacją przeszukaj swój własny kod pod kątem** `mhm_rentiva`, `mhm_message_`, `save_post_mhm_payout` oraz wartości w cudzysłowach `'mhm_message'`, `'mhm_payout'` i `'mhm_vendor_app'`.

**Twoje shortcody celowo pozostawiono bez zmian.** `rentiva_vendor_profile`, `rentiva_vendor_directory`, `rentiva_vendor_ledger`, `rentiva_transfer_search`, `rentiva_transfer_results`, `rentiva_popular_routes` i `rentiva_messages` zachowują nazwy, które miały zawsze, ponieważ te nazwy są zapisane w treści twoich stron. Zmiana ich nazw wyczyściłaby działające strony. Strony zbudowane z ich użyciem nie wymagają żadnej uwagi.

## Twoje dane przenoszą się same

Dwadzieścia ustawień, cztery tabele bazy danych — rejestr prowizji, polityka prowizji, raporty sprzedawców i kolejka zadań w tle — dziesięć zaplanowanych zadań oraz pola własne typów treści Pro są przenoszone na nowe nazwy przez migrację, która uruchamia się jednorazowo, gdy po aktualizacji do witryny po raz pierwszy dotrze administrator, WP-CLI lub zaplanowane zadanie. Nic nie jest usuwane i niczego nie trzeba wprowadzać ponownie.

## Najpierw zaktualizuj darmową wtyczkę

Pro zawsze deklarowała, jakiej wersji MHM Rentiva potrzebuje. Do tej pory nigdy tego nie sprawdzała: jedyny test pytał, czy darmowa wtyczka jest zainstalowana, a nigdy, czy jest wystarczająco nowa.

Teraz to sprawdza i wymaga wersji **6.1.1 lub nowszej**. Poniżej tej wersji Pro niczego nie rejestruje, nie dotyka żadnych danych i wyświetla komunikat z nazwami obu wersji — dlatego też aktualizacja w złej kolejności jest bezpieczna, a nie destrukcyjna. Wtyczka po prostu czeka. W wersji 5.2.3 ta sama niezgodność powodowała zamiast komunikatu błąd krytyczny w panelu sprzedawcy.

## Zawieszenie oznacza teraz zawieszenie

Tu jednocześnie źle działały trzy rzeczy, które razem sprawiały, że zawieszony sprzedawca był mniej zawieszony, niż twierdził ekran.

Zawieszony sprzedawca **zachowywał możliwość edytowania i usuwania własnych ogłoszeń pojazdów**. Zawieszenie odbiera rolę sprzedawcy i zmienia te ogłoszenia w szkice, ale filtr uprawnień przywracał prawa edycji i usuwania do każdego pojazdu, którego autorem był wywołujący. Łącznie z historią rezerwacji. Część filtra, która nadaje uprawnienia, sprawdza teraz, czy sprzedawca jest aktywny; część, która je ogranicza, pozostaje dokładnie tak szeroka jak wcześniej.

Zawieszenie było też **drogą w jedną stronę**. Działało, a każda późniejsza próba jego zniesienia kończyła się błędem „nie znaleziono sprzedawcy” — na stałe — podczas gdy ekran nadal pokazywał sprzedawcę jako zawieszonego i nadal oferował przycisk. Pięć endpointów żądało roli, którą zawieszenie odbiera. Operator nie mógł też poprawić miasta ani stawki prowizji zawieszonego sprzedawcy.

Ponadto **oczekujący wniosek zawieszonego sprzedawcy o zmianę konta bankowego znikał** z karty operatora i jej licznika, ponieważ one również filtrowały listę według roli. Wniosek, który wpłynął tuż przed zawieszeniem, można teraz nadal rozpatrzyć.

Niezależnie od tego dwa starsze handlery formularzy pobierały identyfikator użytkownika bezpośrednio z żądania i zapisywały na nim status sprzedawcy — po wskazaniu dowolnego konta można było oznaczyć obcą osobę jako zawieszonego sprzedawcę i zmienić w szkice wszystko, czego była autorem. Nic we wtyczce nie generuje tokenów wymaganych przez te handlery, więc w praktyce były nieosiągalne, ale wykonywały tę samą operację za słabszym zabezpieczeniem niż faktycznie używane trasy. Oba teraz weryfikują cel i jawnie odmawiają.

## Pięć ekranów administracyjnych, które nie działały

Pięć ekranów administracyjnych Pro odczytywało listę endpointów REST darmowej wtyczki, która nie opisuje endpointów samej Pro — więc każdy ekran się ładował, a potem kończył błędem. Pro dostarcza teraz własną mapę, a test porównuje ją z faktycznie zarejestrowanymi trasami. Dwa kolejne ekrany, które przy braku danych stawały się puste zamiast pokazać błąd, są teraz odizolowane, więc reszta strony działa dalej.

Naprawiono też panel sprzedawcy: sprzedawca z ważną licencją był rozpoznawany jako klient, przez co tracił nawigację i swój panel, a wskaźniki finansowe na górze pokazywały zero zamiast odczytywać rejestr prowizji.

## Teraz dowiesz się, gdy pojawi się nowa wersja Pro

Pro jest dystrybuowana z wpalemi.com, a nie z katalogu WordPress.org, więc własny mechanizm sprawdzania aktualizacji WordPressa nigdy nie miał o niej nic do powiedzenia — i do tej pory my również nie. Ekran Wtyczki wyświetla teraz naszą własną informację, gdy dostępna jest nowsza wersja. Nie włącza się ona do procesu aktualizacji WordPressa; po prostu cię informuje.

## Naprawiono również

Grupa płatnych funkcji przestała działać, gdy darmowa wtyczka usunęła kod, który Pro pożyczała: klaster kontekstu usług dodatkowych, klaster niezawodności pojazdów i kar, treści e-maili z powiadomieniami o wiadomościach, przeniesione szablony e-maili wraz z zapisanymi przez ciebie nadpisaniami, definicje atrybutów płatnych shortcodów, arkusz stylów wyników transferów premium oraz sama rola sprzedawcy.

Pro nie wczytywała też własnego katalogu tłumaczeń, więc jej wersja turecka nigdy się nie pojawiała. Usługi dodatkowe przeznaczone wyłącznie dla transferów były oferowane przy wynajmie. Ekran raportów zapisywał przetłumaczoną etykietę w polu statusu rezerwacji. Migracje bazy danych działają teraz zarówno w MySQL 8, jak i w MariaDB.

---

Pełny dziennik zmian jest dostarczany z wtyczką w obu językach. Jeśli aktualizujesz z wersji 5.2.3, wszystko powyższe wydarzyło się w międzyczasie.
