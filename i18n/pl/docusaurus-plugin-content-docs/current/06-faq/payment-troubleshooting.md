---
id: payment-troubleshooting
title: "Rozwiązywanie problemów z płatnościami i finansami"
sidebar_label: "Problemy z płatnościami"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Techniczny przewodnik po diagnozowaniu i usuwaniu niezgodności między procesami płatności (WooCommerce, iyzico, Stripe itp.) a finansową księgą (Ledger).
:::

# 💳 Rozwiązywanie problemów z płatnościami i finansami

Błędy płatności zwykle wynikają z połączeń API, mapowania statusów lub blokad bazy danych.

---

## 🛑 1. Najczęstsze kody błędów i rozwiązania

### HTTP 400 / 401 (Bad Request / Unauthorized)
- **Powód:** Nieprawidłowo wprowadzone klucze API (klucz publiczny/prywatny) lub niezgodność trybu testowego/produkcyjnego.
- **Rozwiązanie:** Sprawdź klucze i „Tryb działania” na karcie MHM Rentiva > Ustawienia płatności.

### HTTP 403 (Access Denied)
- **Powód:** Adresy IP dostawcy płatności mogą być blokowane przez zaporę serwera (WAF/Cloudflare).
- **Rozwiązanie:** Dodaj zakresy IP dostawcy płatności (np. iyzico, Stripe) do białej listy.

### HTTP 500 (Server Error)
- **Powód:** Błąd PHP lub konflikt w bazie danych podczas obsługi wywołania zwrotnego (callback).
- **Rozwiązanie:** Przejrzyj plik `wp-content/debug.log` i zdebuguj błędy w metodzie `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Problemy z mapowaniem statusów

### Płatność ma status „Zrealizowano”, a rezerwacja wciąż „Oczekuje”?
- **Sprawdź:** Upewnij się, że status zamówienia WooCommerce to `processing` lub `completed`.
- **Szczegóły techniczne:** MHM Rentiva nasłuchuje hooków statusów WooCommerce (`woocommerce_order_status_changed`). Jeśli automatyczne wyzwalanie nie następuje, może występować konflikt wtyczek.
- **Rozwiązanie:** Zaktualizuj zamówienie ręcznie i sprawdź, czy status w MHM Rentiva się synchronizuje.

---

## 📖 3. Niespójności w księdze (Ledger)

### Próby podwójnego wydania środków
- **Sytuacja:** Wniosek o wypłatę wygląda na zatwierdzony, ale saldo nie zostało pomniejszone.
- **Powód:** `AtomicPayoutService` mógł utknąć na blokadzie transakcji.
- **Rozwiązanie:** Sprawdź zapytaniem SQL, czy w tabeli `mhmrentiva_ledger` istnieje rekord z odpowiednim `UUID`.

### Nie utworzono uznania prowizji?
- **Powód:** Mechanizm prowizji (`CommissionEngine`) przetwarza tylko rezerwacje o statusie `completed` (Podróż zakończona).
- **Rozwiązanie:** Upewnij się, że rezerwacja faktycznie się zakończyła, a jej status to `completed`.

---

## 🛠️ 4. Test połączenia API (idempotencja)

We wszystkich wywołaniach API używany jest klucz `idempotency`:
- **Diagnoza:** Zapobiega wielokrotnemu wysłaniu tego samego żądania płatności.
- **Rozwiązanie:** Jeśli otrzymujesz błąd wywołania zwrotnego, wyszukaj wartość `transaction_id` od dostawcy płatności w `AdvancedLogger` i sprawdź, czy nie ma zduplikowanego wpisu.

## 🙋 5. Koszyk, strona płatności i goście: częste pytania

### Dlaczego mój koszyk lub strona płatności wygląda „klasycznie”, choć używam bloku Koszyk/Zamówienie?
Gdy w koszyku jest wynajem, MHM Rentiva wyświetla klasyczny koszyk WooCommerce i klasyczną stronę płatności, aby pokazać kroki rezerwacji, zaliczkę i pozostałą kwotę. Koszyk zawierający wyłącznie produkty sklepu zachowuje blok Koszyk. Aby zachować blok Koszyk, wyłącz opcję **Klasyczna strona koszyka** w MHM Rentiva > Ustawienia > karta Płatność; zobacz [Ustawienia płatności](../02-core-configuration/payments.md).

### Dlaczego przy wynajmie nie ma opcji „Płatność przy dostawie”?
Nigdy nie jest oferowana przy rezerwacji: zaliczka zapłacona przy drzwiach nie jest zaliczką, a pozostała kwota i tak jest płacona przy odbiorze. Zamówienia zawierające wyłącznie produkty sklepu ją zachowują. Jeśli płatność przy dostawie jest jedyną włączoną metodą, włącz płatność kartą lub przelew bankowy w WooCommerce > Ustawienia > Płatności. Jeśli mimo to zostanie wybrana (na przykład w bloku Zamówienie przy wyłączonym ustawieniu klasycznego koszyka), jest widoczna na liście, ale po wybraniu zostaje odrzucona z komunikatem „Płatność przy dostawie nie jest dostępna dla rezerwacji. Wybierz inną metodę płatności.”

### Dlaczego w koszyku są dwie pozycje z tym samym pojazdem albo dlaczego jedna pozycja się zmieniła?
Ponowne wybranie tego samego pojazdu na nakładające się daty (na przykład po użyciu przycisku Wstecz w przeglądarce) zastępuje wcześniejszą pozycję, a klient widzi komunikat „Twój koszyk zawierał już ... Teraz zawiera Twój ostatni wybór”. Kwota nie jest podwajana. Inny pojazd lub daty następujące bezpośrednio po sobie pozostają osobnymi pozycjami. Jeśli koszyk nadal zawiera ten sam pojazd dwukrotnie na nakładające się daty, strona płatności wyświetla komunikat „Twój koszyk zawiera ... więcej niż raz na nakładające się daty. Usuń dodatkową pozycję, aby kontynuować.”, a klient usuwa dodatkową pozycję.

### Klient twierdzi, że pojazd stał się niedostępny podczas płatności.
Inny klient zarezerwował te daty wcześniej. Klient widzi jeden komunikat, że pojazd nie jest już dostępny w tych datach, a na stronie koszyka pozycja zostaje usunięta z podaniem tego powodu. Może wybrać inne daty lub inny pojazd.

### Przycisk ma etykietę „Rozumiem, nie pokazuj tego ponownie”. Co robi?
Ukrywa powiadomienie o blokowych stronach koszyka lub płatności tylko dla ciebie; pozostali administratorzy nadal je widzą. Powiadomienie pojawia się wyłącznie na ekranach MHM Rentiva i na stronie Wtyczki.

### Klient jest gościem. Jak może zobaczyć swoją rezerwację?
Na stronie płatności gość widzi pole WooCommerce **Utworzyć konto?**, gdy w koszyku jest wynajem. Jeśli utworzy konto, rezerwacja pojawi się w sekcji **Moje konto**. Bez konta nie ma dla niego strony Moje konto; szczegóły rezerwacji zawierają strona z podziękowaniem i wiadomości e-mail.

## 🙋 6. Płatność pozostałej kwoty online: częste pytania {#remaining-payment-faq}

Te pytania dotyczą sytuacji, gdy opcja **Płatność pozostałej kwoty** jest ustawiona na **Online, przed końcem okresu bezpłatnego anulowania**. Zobacz [Płatność pozostałej kwoty](../02-core-configuration/payments.md#remaining-payment).

### Dlaczego rezerwacja została anulowana bez zwrotu środków?
Klient nie zapłacił pozostałej kwoty w terminie (czas odbioru minus **Termin anulowania (godziny)**). To, co zostało zapłacone, zostaje zatrzymane, a klient otrzymał wiadomość e-mail o anulowaniu. Powód jest zapisany w historii rezerwacji. Jeśli chcesz samodzielnie anulować taką rezerwację po upływie czasu klienta, użyj opcji **Anuluj bez zwrotu środków** w polu **Zarządzanie płatnościami**.

### Termin minął, a rezerwacja nie została anulowana.
MHM Rentiva nie anuluje rezerwacji samodzielnie, gdy przelew bankowy za pozostałą kwotę ma w WooCommerce status **Wstrzymane** (potwierdź go lub użyj opcji **Anuluj bez zwrotu środków**), gdy rezerwacja została zmieniona bez prośby klienta (klient ma co najmniej 24 godziny od wysłania wiadomości e-mail) albo gdy nie da się rozróżnić jej płatności (zamówienie wspólne z innymi pozycjami, więcej niż jedna waluta lub niezgodne ze sobą rekordy). Powiadomienie na liście rezerwacji i w kokpicie podaje liczbę takich rezerwacji i zawiera do nich odnośniki.

### Klient zapłacił po anulowaniu rezerwacji.
Płatność nie zostaje zaksięgowana, a rezerwacja nie jest przywracana. Ostrzeżenie przy rezerwacji oferuje opcje **Zwróć środki za tę płatność** lub **Przywróć rezerwację** (jeśli daty są nadal wolne). Klient otrzymuje informację, że płatność jest weryfikowana.

### Opcja zaliczki nie jest oferowana dla rezerwacji.
Przy płatności pozostałej kwoty online zaliczka jest oferowana tylko wtedy, gdy do odbioru zostało więcej czasu niż liczba godzin bezpłatnego anulowania plus 24 godziny. Jeśli odbiór jest bliżej, klient płaci całą kwotę.

### Klient nie może dodać innej pozycji ani użyć kuponu razem z rezerwacją.
Rezerwacja, której pozostała kwota jest płacona online, jest opłacana osobno i na razie nie można do niej użyć kuponów. Klient najpierw ją finalizuje, a potem kontynuuje zakupy.

### Brakuje opcji Oznacz płatność jako otrzymaną, Przetwórz pozostałą kwotę lub przesyłania potwierdzenia płatności.
Nie są one oferowane dla rezerwacji, której pozostała kwota jest płacona online, ponieważ każda płatność przechodzi przez zamówienie WooCommerce. Aby pobrać resztę, użyj opcji **Wyślij odnośnik do płatności**.

### Karta została odrzucona. Czy rezerwacja jest anulowana?
Nie. Rezerwacja czeka na płatność, a klient może zapłacić ponownie za pomocą odnośnika WooCommerce **Zapłać**. Zostaje anulowana automatycznie tylko wtedy, gdy płatność nie wpłynie w ciągu czasu określonego w **Termin płatności (minuty)**.

### Odwiedzający nie mogą wysłać zapytania o wynajem (płatność przy odbiorze).
Otwórz MHM Rentiva > Ustawienia > karta Płatność. Strona zamówienia musi istnieć i być opublikowana; ekran ostrzeże cię, jeśli tak nie jest. Jeśli odwiedzający widzi komunikat „Poczekaj, aż Twoje oczekujące zapytania otrzymają odpowiedź, zanim wyślesz kolejne.”, najpierw odpowiedz na oczekujące zapytania. Komunikat „Jedno z Twoich wcześniejszych zapytań nie mogło zostać potwierdzone na czas. Skontaktuj się z nami, aby dokonać rezerwacji.” oznacza, że w ciągu ostatnich 7 dni kilka jego zapytań wygasło bez odpowiedzi. Zobacz [Płatność przy odbiorze](../02-core-configuration/payments.md#pay-at-pickup).

### WooCommerce Analytics pokazuje wyższy przychód niż MHM Rentiva.
Przy płatności przy odbiorze WooCommerce Analytics liczy także zapytania, które nie zostały jeszcze opłacone. Korzystaj z raportów MHM Rentiva: uwzględniają rezerwację dopiero wtedy, gdy oznaczysz jej płatność jako otrzymaną.

## Lista kontrolna
1. Poprawność kluczy API (test a produkcja).
2. Blokady zapory (WAF).
3. Poprawność adresu URL webhooka/wywołania zwrotnego.
4. Synchronizacja statusów WooCommerce.
5. Dla wynajmu włączona jest metoda płatności inna niż płatność przy dostawie.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 29.12.2026 | 6.9.0 | Pytania dotyczące płatności przy odbiorze. |
| 01.12.2026 | 6.5.0 | Dodano pytania dotyczące płatności pozostałej kwoty. |
| 01.12.2026 | 6.5.0 | Dodano pytania dotyczące płatności pozostałej kwoty. |
| 18.11.2026 | 6.4.0 | Dodano pytania dotyczące koszyka, strony płatności i gości. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano kody błędów API, mapowanie statusów i szczegóły spójności księgi (Ledger). |
