---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — prowizje sprzedawców zapisywane po wygaśnięciu licencji, opłacone rezerwacje pozostają u swojego sprzedawcy oraz poprawki e-maili i raportów"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

6.7.2 dba o kompletność konta sprzedawcy. Prowizje są zapisywane, gdy licencja wygasła lub jest odnawiana, opłacona rezerwacja pozostaje u swojego sprzedawcy, a zamówienie za pobraniem przywrócone do stanu Przetwarzanie wstrzymuje swoją prowizję. Zapisane e-maile Pro wyświetlają wartości tagów jako tekst, a raport klientów uwzględnia każdego klienta. **Najpierw zaktualizuj MHM Rentiva (Lite) do wersji 6.5.2, a dopiero potem Pro:** przy starszej wersji Lite Pro 6.7.2 wyłącza się samo i wyświetla powiadomienie. Ta aktualizacja Pro nie wykonuje żadnego kroku w bazie danych. Witryny z licencją widzą na ekranie Wtyczki pod MHM Rentiva Pro wiersz „Dostępna jest wersja 6.7.2”; pobierz plik ZIP ze swojego konta wpalemi.com i prześlij go.

<!--truncate-->

## Prowizje sprzedawców

- **Zapisywane po wygaśnięciu licencji.** Dopóki Pro jest aktywne, uznania, zwroty środków i blokady są zapisywane nawet wtedy, gdy licencja wygasła lub jest odnawiana, dzięki czemu zarobki sprzedawcy są kompletne po odnowieniu. Realizacja wypłat (wnioski o wypłatę, zestawienia, rozliczanie salda, panel sprzedawcy) nadal wymaga licencji. Zamówienia opłacone, gdy Pro jest dezaktywowane, nie są zapisywane.
- **Pozostała kwota nadal jest płatna online** w przypadku pojazdu sprzedawcy, gdy licencja wygasła, tak samo jak przy aktywnej licencji.
- **Opłacona rezerwacja pozostaje u swojego sprzedawcy.** Rezerwację, za którą zobowiązano się już zapłacić, można przenieść na inne pojazdy tego samego sprzedawcy, ale nie na pojazd innego sprzedawcy: „Opłaconej rezerwacji nie można przenieść na pojazd innego sprzedawcy. Anuluj ją i utwórz nową rezerwację.” Wymaga MHM Rentiva 6.5.2.
- **Płatność za pobraniem przywrócona do stanu Przetwarzanie.** Zamówienie przeniesione ze stanu Zrealizowane z powrotem do stanu Przetwarzanie wstrzymuje prowizję sprzedawcy i otrzymuje notatkę, aby zwolnić ją dopiero po otrzymaniu płatności. Ponowna realizacja zamówienia zwalnia prowizję.
- **Panel sprzedawcy:** oczekująca prowizja jest zwalniana 7 dni po płatności; wcześniej panel informował, że jest zwalniana po zakończeniu wynajmu.

## Bezpieczeństwo

- **Zapisane treści e-maili Pro** (e-maile dotyczące sprzedawców, wiadomości, wypłat i pojazdów) wyświetlają wartości tagów, takie jak imię i nazwisko klienta czy treść wiadomości, jako tekst. Wymaga MHM Rentiva 6.5.2.

## Sprzedawcy, raporty i strona Licencja

- **Awatary sprzedawców:** awatar z inicjałami jest prawdziwym plikiem w `uploads/mhm-rentiva-avatars/`. Awatar zalogowanego sprzedawcy w nagłówku nie wyświetla już uszkodzonego obrazu, a dane strukturalne witryny sprzedawcy nie zawierają już adresu `data:` jako obrazu.
- **Raport klientów:** w witrynie z ponad 100 klientami sumy, grupy oraz liczby nowych klientów i klientów wynajmujących ponownie obejmują każdego klienta z danego okresu. Lista pokazuje pierwszych 50.
- **Strona Licencja:** otwarcie opcji **Dezaktywuj w tej witrynie** nie ściska już tekstu karty przeniesienia; potwierdzenie otwiera się pod nią.

## Dla programistów

- **Filtruj** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: metody płatności, dla których stan **Przetwarzanie** oznacza, że pieniądze nie zostały jeszcze pobrane (domyślnie `cod`). Podlegają one opisanym wyżej zasadom dotyczącym płatności za pobraniem.
- **Usunięto:** nieużywany atrybut `hide_nav` z `[rentiva_vendor_bookings]`. Strony, które go ustawiają, wyświetlają się tak jak wcześniej.

---

**Skąd go pobrać.** MHM Rentiva Pro jest dostępne na Twoim koncie [wpalemi.com](https://wpalemi.com). Poprzednia aktualizacja jest opisana w [informacjach o wydaniu Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).
