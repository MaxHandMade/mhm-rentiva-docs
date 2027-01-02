---
id: common-issues
title: "Typowe problemy i rozwiązania"
sidebar_label: "Typowe problemy"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona omawia najczęstsze problemy techniczne i operacyjne, z jakimi mogą się spotkać użytkownicy i administratorzy MHM Rentiva, wraz z krokami ich szybkiego rozwiązania.
:::

# 🛠️ Typowe problemy i rozwiązania

Poniższe tematy uporządkowano według scenariuszy najczęściej pojawiających się w zgłoszeniach do pomocy technicznej.

---

## 📅 1. Problemy z rezerwacjami i kalendarzem

### Rezerwacja została utworzona, ale nie pojawia się w kalendarzu?
- **Powód:** Kalendarz pokazuje rezerwacje o statusie `pending`, `confirmed`, `in_progress` lub `completed`. Rezerwacja anulowana, ze zwrotem środków, oznaczona jako niestawienie się klienta lub przeniesiona do kosza nie jest wyświetlana.
- **Rozwiązanie:** Sprawdź status na liście rezerwacji. Jeśli rezerwacja powinna zajmować termin w kalendarzu, otwórz ją ponownie lub przywróć.

### Pojawia się błąd „Selected dates are not available”?
- **Powód:** W tych dniach istnieje inna potwierdzona rezerwacja lub pojazd jest w trybie „Serwis”.
- **Rozwiązanie:** Sprawdź niestandardowe ograniczenia w `Vehicle Settings > Availability` lub przejrzyj konflikty `Util::has_overlap()`.

### Odwiedzający widzą komunikat „Obecnie nie można obliczyć cen. Spróbuj ponownie.”?
- **Powód:** Nie udało się odczytać kalendarza cen. Zamiast błędnej ceny nie jest wyświetlana żadna cena i nic nie zostaje zarezerwowane.
- **Rozwiązanie:** Zwykle jest to krótkotrwały problem z bazą danych, który mija samoistnie. Jeśli się utrzymuje, otwórz **MHM Rentiva > Kalendarz cen**, sprawdź wartości i kliknij **Zapisz zmiany** – zapisanie naprawia kalendarz. Zobacz [Jeśli nie można obliczyć cen](../03-features-usage/pricing-calendar.md#if-prices-cannot-be-calculated).

### Rezerwacja jest odrzucana z powodu liczby dni?
- **Powód:** Wynajem jest krótszy lub dłuższy niż limity ustawione w **Ustawienia > Zarządzanie pojazdami** albo krótszy niż minimalna liczba dni okresu w kalendarzu cen (Pro).
- **Rozwiązanie:** Zmień limity albo wprowadź rezerwację samodzielnie i zaznacz **Zapisz z pominięciem zasad wynajmu**. Zobacz [Limity dni wynajmu](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Płatności i integracja z WooCommerce

### Płatność się powiodła, ale status rezerwacji się nie zmienił?
- **Powód:** Sygnał webhooka WooCommerce lub IPN (Instant Payment Notification) nie dociera do MHM Rentiva.
- **Rozwiązanie:**
    1. Sprawdź logi błędów w WooCommerce > Status > Logi.
    2. Użyj `Order > Actions > Re-send Payment Notification`, aby wywołać ręcznie.
    3. Zweryfikuj mapowania statusów w klasie `WooCommerceBridge`.

### Błąd „No payment methods available” na stronie płatności?
- **Powód:** Waluta zdefiniowana dla pojazdu nie zgadza się z walutą akceptowaną przez metodę płatności.
- **Rozwiązanie:** Sprawdź ustawienia `CurrencyHelper` oraz ograniczenia metod płatności WooCommerce.

### Brakuje opcji zaliczki, kupon jest odrzucany lub rezerwacja została anulowana z powodu nieopłaconej pozostałej kwoty?
- **Powód:** W **Ustawienia > Zarządzanie rezerwacjami** opcja **Płatność pozostałej kwoty** jest ustawiona na **Online**. Zaliczka jest oferowana tylko wtedy, gdy jest czas na zapłatę reszty, rezerwacja opłacana online jest opłacana osobno, bez kuponów, a nieopłacona pozostała kwota powoduje anulowanie rezerwacji po upływie terminu.
- **Rozwiązanie:** Zobacz [Płatność pozostałej kwoty: najczęstsze pytania](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Problemy ze sprzedawcami

### Brak dostępu do panelu sprzedawcy (błąd 403)?
- **Powód:** Użytkownikowi nie przypisano roli `rentiva_vendor` lub konto ma status „Zawieszony”.
- **Rozwiązanie:** Aktywuj konto w profilu użytkownika i zweryfikuj rolę.

### Saldo sprzedawcy wynosi 0?
- **Powód:** Rezerwacja nie przeszła jeszcze w status `completed` lub wpis w księdze (Ledger) nie został jeszcze `cleared`.
- **Rozwiązanie:** Zapoznaj się z sekcją „Cykl zarobków” w dokumentacji `Payouts & Ledger`.

---

## ⚡ 4. Problemy z wydajnością i interfejsem

### Zmiany nie są widoczne na stronie (frontend)?
- **Powód:** Agresywne buforowanie stron (WP Rocket, LiteSpeed itp.) lub pamięć podręczna przeglądarki.
- **Rozwiązanie:**
    1. Wykonaj „Opróżnienie pamięci podręcznej” w ustawieniach MHM Rentiva.
    2. Spróbuj użyć parametru `cache="false"` w shortcode'ach.

### Na stronie z Polylang lub WPML odwiedzający widzą nazwy w innym języku?
- **Od wersji 6.4.0:** komunikat o dostępności na stronie pojazdu oraz nazwy rodzajów paliwa, skrzyń biegów i kategorii w pasku bocznym wyszukiwania są wyświetlane w języku danego odwiedzającego. Współdzielone pamięci podręczne MHM Rentiva nie przechowują tekstu; nazwy kategorii są odczytywane z terminów Twojej wtyczki tłumaczeniowej.
- **Rozwiązanie, jeśli w jednym języku nadal widać błędne nazwy:** przetłumacz kategorie pojazdów we wtyczce tłumaczeniowej i wyczyść pamięć podręczną stron.

### Jak skonfigurować witrynę w więcej niż jednym języku? {#multilingual-site}
Od wersji 6.10.0 odnośniki, adresy pojazdów, menu języków i hreflang prowadzą do strony w języku odwiedzającego. Przetestowano to z Polylang.
1. **Strony:** utwórz każdą stronę MHM Rentiva osobno dla każdego języka i połącz te strony jako swoje tłumaczenia we wtyczce językowej.
2. **Pojazdy:** nie tłumacz ich. Zachowaj jedną kopię każdego pojazdu; jest ona wyświetlana w każdym języku. Jeśli Twoja wtyczka językowa przechowuje kopię dla każdego języka, każda kopia ma własny kalendarz i ten sam pojazd może zostać wynajęty dwa razy. MHM Rentiva ostrzega o tym.
3. **Koszyk, strona płatności i Moje konto:** te strony należą do WooCommerce, więc przypisuje je dodatek WooCommerce do Twojej wtyczki językowej. Z samym darmowym Polylang strona płatności pojawia się w języku głównym.
4. **Strony sprzedawców (Pro):** katalog sprzedawców i każda strona sprzedawcy mają adres w każdym języku. Słowo w adresie jest takie samo we wszystkich językach.

### Mapa lub usługi lokalizacji nie działają?
- **Powód:** Nieprawidłowy klucz API Google Maps lub ograniczony HTTP referer.
- **Rozwiązanie:** Przetestuj klucz w MHM Rentiva > Ustawienia > karta API.

---

## 📝 Lista kontrolna rozwiązywania problemów
Jeśli problem nie ustępuje, wykonaj następujące kroki:
1. Włącz tryb `WP_DEBUG`.
2. Przejrzyj zapisy `AdvancedLogger` (logi systemowe).
3. Tymczasowo wyłącz inne wtyczki, aby sprawdzić, czy nie występują konflikty.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 02.01.2027 | 6.10.0 | Konfiguracja witryny wielojęzycznej. |
| 23.12.2026 | 6.7.0 | Ceny, których nie można obliczyć, oraz rezerwacje odrzucane z powodu liczby dni. |
| 01.12.2026 | 6.5.0 | Dodano pytanie dotyczące płatności pozostałej kwoty. |
| 18.11.2026 | 6.4.0 | Dodano uwagę o wielojęzyczności (Polylang/WPML). |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegółowe punkty rozwiązywania problemów z rezerwacjami, płatnościami i sprzedawcami. |
