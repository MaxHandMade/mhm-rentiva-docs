---
slug: rentiva-pro-v6.3.0-release
title: "MHM Rentiva Pro 6.3.0 — szyfrowane numery IBAN i dokumenty sprzedawców, wiadomości przebudowane w rozmowy i wszystkie ustawienia sprzedawców w jednym miejscu"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, messages, admin]
date: 2026-10-11T06:30
---

 Wersja 6.3.0 chroni to, co przekazują sprzedawcy: numery IBAN, dokumenty tożsamości i dokumenty pojazdów są szyfrowane i przechowywane poza biblioteką mediów. Wiadomości zostały przebudowane w rozmowy, a Zarządzanie sprzedawcami zyskuje stronę szczegółów sprzedawcy i jedno miejsce na wszystkie ustawienia sprzedawców. **Najpierw zaktualizuj MHM Rentiva (Lite) do wersji 6.2.0, a dopiero potem Pro.** MHM Rentiva Pro 6.1.0 lub starsza zatrzymuje się z błędem w panelu sprzedawcy obok MHM Rentiva 6.2.0, więc wykonaj obie aktualizacje jedna po drugiej.

<!--truncate-->

## Numery IBAN i dokumenty sprzedawców są szyfrowane w spoczynku

- **Numery IBAN i dokumenty tożsamości** (dowód osobisty, prawo jazdy, potwierdzenie adresu) są szyfrowane i przechowywane poza biblioteką mediów. Dokumenty są przyjmowane wyłącznie w formatach JPG, PNG lub PDF i sprawdzane pod kątem typu i rozmiaru. Administratorzy odsłaniają numer IBAN za pomocą opcji Pokaż / Kopiuj / Ukryj i otwierają dokumenty przez ścieżki, które rejestrują, kto je przeglądał; zestawienia wypłat pokazują zamaskowany numer IBAN.
- **Dowody rejestracyjne i dokumenty ubezpieczeniowe pojazdów** również opuszczają publiczną bibliotekę mediów. Ekran edycji pojazdu ma pole Dokumenty pojazdu z rejestrowaniem osób przeglądających, a administrator otrzymuje e-mail, gdy sprzedawca odnowi dokument.
- **Podczas aktualizacji istniejące numery IBAN i dokumenty są konwertowane, a stare załączniki dokumentów są usuwane z biblioteki mediów po ich skopiowaniu** do zaszyfrowanego magazynu. Wpisy galerii lub okładki, które wskazywały na taki plik, są usuwane.

**Zalecane:** bez dodatkowej konfiguracji klucze szyfrowania pochodzą z kluczy WordPressa w `wp-config.php`, więc zmiana tych kluczy sprawia, że zapisane numery IBAN i dokumenty stają się nieczytelne. Zdefiniuj `MHM_RENTIVA_SENSITIVE_KEY` w `wp-config.php`, aby nadać danym własny klucz — powiadomienie administratora zaleca to, wyjaśnia, gdzie należy go umieścić, i wyświetla gotową linię `define()` z nowym kluczem.

:::caution Znane ograniczenie
Sprzedawca, którego numeru IBAN nie udało się odczytać po aktualizacji — na przykład dlatego, że klucze WordPressa w `wp-config.php` zostały zmienione po zatwierdzeniu sprzedawcy — **nie może zażądać wypłaty, dopóki numer IBAN nie zostanie wprowadzony ponownie, a wersja 6.3.0 nie ma formularza do jego wprowadzenia.** Powiadomienie administratora wymienia każdego takiego sprzedawcę z nazwy i zawiera do niego odnośnik.
:::

## Wiadomości przebudowane w rozmowy

Rozmowa to jedna pierwsza wiadomość wraz z odpowiedziami. Jest nowa skrzynka odbiorcza administratora i widok wątku — priorytet, ostatnia aktywność, klient, status i powiązana rezerwacja — z bocznymi kartami, które można zwinąć i które zapamiętują swój stan. Klienci widzą tylko własne rozmowy, jako zwykły tekst. Zasady wysyłania e-maili są jasne: e-mail o zmianie statusu tylko przy pojedynczej zmianie dokonanej przez administratora, dokładnie jeden e-mail na każdą odpowiedź administratora, żadnych e-maili przy działaniach zbiorczych ani podczas aktualizacji, a automatyczna odpowiedź tylko przy nowej rozmowie. Wiadomości mają własne uprawnienia. Istniejące wiadomości są konwertowane jednorazowo, podczas aktualizacji, bez wysyłania e-maili. Powiadomienia e-mail o wiadomościach można teraz naprawdę wyłączyć.

## Zarządzanie sprzedawcami

- **Strona szczegółów sprzedawcy:** liczby, dane kontaktowe (z edytowalnym miastem), płatności i podatki z audytowanym odsłanianiem numeru IBAN, zatwierdzony wniosek i jego dokumenty, wiarygodność i odznaka, obowiązująca prowizja i jej źródło, rezerwacje i opinie dotyczące pojazdów sprzedawcy oraz zawieszanie / ponowne aktywowanie.
- **Zarządzanie sprzedawcami otwiera się na zakładce Aktywni sprzedawcy**, z adresem e-mail, miastem, liczbą pojazdów, obowiązującą prowizją i oceną dla każdego sprzedawcy, paskiem liczników oraz kartą „Przychód według miast”. Działania zatwierdzania, odrzucania, IBAN i zawieszania są potwierdzane na stronie zamiast w wyskakującym oknie przeglądarki. Wniosek jest odrzucany, jeśli nie dołączono do niego trzech dokumentów.
- **Wszystkie ustawienia sprzedawców przenoszą się do Ustawienia wtyczki > Platforma sprzedawców**, a Zarządzanie sprzedawcami traci zakładkę Ustawienia. Nowy przełącznik „Przyjmuj nowe wnioski sprzedawców” jest domyślnie włączony. Ustawienia opłat za ogłoszenia są teraz faktycznie zapisywane. Osiem rozproszonych opcji sprzedawców jest tam przenoszonych podczas aktualizacji.
- Na ekranie **Klienci** w MHM Rentiva sprzedawcy mają odznakę „Sprzedawca” lub „Zawieszony sprzedawca”, a ekran **Rezerwacje** zyskuje filtr i kolumnę Sprzedawca.

## Poprawki

- **Świeża instalacja bez zapisanej stawki prowizji nie psuje już płatności, realizacji ani zwrotów środków w WooCommerce.** Prowizja jest wstrzymywana z notatką do zamówienia i zapisywana według stawki zapisanej później; powiadomienie administratora pokazuje, ile prowizji jest wstrzymanych.
- Jeden oczekujący wniosek sprzedawcy nie opróżnia już kokpitu wszystkim pozostałym zalogowanym klientom.
- E-maile do sprzedawców (13 szablonów i zestawienie wypłat) prowadzą do odpowiedniej sekcji Panelu sprzedawcy zamiast odsyłać sprzedawców do Mojego konta.
- Raporty klientów, pojazdów i przychodów uwzględniają tylko zakończone i potwierdzone rezerwacje, a jednoczesne zmiany stawki globalnej nie nadpisują się już nawzajem.
- Wszystkie sześć widżetów Elementora w wersji Pro stosuje zapisane w nich ustawienia, a ustawienia, które były zapisywane, ale ignorowane, są teraz stosowane — na przykład układ „Pionowy” w Wyszukiwarce transferów i filtr typu miejsca początkowego w Popularnych trasach, który teraz wyświetla zapisane przez ciebie typy lokalizacji. Ustawienia, które nigdy niczego nie robiły, zostały usunięte z bloku Wiadomości, Wyników transferów, Wyszukiwarki transferów i Popularnych tras.

## Dla programistów

Usunięto: akcję `mhmrentiva_message_read`, filtr `mhmrentiva_account_vendor_panel`, stare procedury obsługi formularza wiadomości i metody takie jak `Message::mark_as_read()`, `VendorApplicationManager::encrypt_iban()` / `decrypt_iban()` oraz ścieżki REST `GET/POST /vendors/settings`. `mhmrentiva_message_status_changed` przekazuje teraz identyfikator pierwszej wiadomości rozmowy i `array( 'actor' => … )`. **Zapisane numery IBAN zmieniają format:** kod odczytujący bezpośrednio metadane IBAN przestaje działać. Pięć kroków bazy danych jest wykonywanych jednorazowo podczas aktualizacji.

---

**Gdzie ją pobrać.** Wersja Pro 6.3.0 jest opublikowana na GitHubie jako `v6.3.0` i udostępniana przez pobieranie MHM Rentiva Pro na wpalemi.com. Najpierw zaktualizuj [MHM Rentiva do wersji 6.2.0](/blog/rentiva-v6.2.0-release). Pełny dziennik zmian jest dołączony do wtyczki w obu językach.
