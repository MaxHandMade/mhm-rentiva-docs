---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Ceny w okresach dla jednego pojazdu i minimalna liczba dni w okresie"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

Wersja 6.9.0 rozwija kalendarz cen z MHM Rentiva 6.7.0: jeden pojazd może mieć własną cenę w sezonie lub okresie specjalnym, a okres może wymagać minimalnej liczby dni wynajmu. **Najpierw zaktualizuj MHM Rentiva (Lite) do wersji 6.7.0, a dopiero potem Pro:** przy starszej wersji Lite Pro 6.9.0 sam się wyłącza i wyświetla powiadomienie. Ta aktualizacja Pro nie wykonuje żadnych operacji na bazie danych. Witryny z licencją widzą na ekranie Wtyczki, pod MHM Rentiva Pro, wiersz „Dostępna jest wersja 6.9.0”; pobierz plik ZIP ze swojego konta wpalemi.com i prześlij go.

<!--truncate-->

## Ceny w okresach dla jednego pojazdu

Ekran edycji pojazdu ma nowe pole **Ceny w okresach**. Dla każdego sezonu i nadchodzącego okresu specjalnego pojazd stosuje regułę ogólną, ma własny mnożnik (od 0,1 do 100) albo stałą cenę dzienną. **Jeden dzień** pokazuje wynik już podczas wpisywania.

![Pole Ceny w okresach pojazdu: stała cena dzienna latem i własny mnożnik w Boże Narodzenie](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Przykład: pojazd kosztuje 1950 za dzień i ma stałą cenę letnią 2800. Pięć dni w lipcu kosztuje 14 000. Mnożnik dnia tygodnia nie dotyczy stałej ceny, a pojazd musi mieć własną cenę dzienną.

## Minimalna liczba dni w okresie

Formularze sezonu i okresu specjalnego mają pole **Minimalna liczba dni**. Wynajem, który ma co najmniej jeden płatny dzień w danym okresie, musi trwać co najmniej tyle dni; jeśli obejmuje więcej niż jeden okres, obowiązuje najwyższa wartość. Przy 3 dniach dla lata dwudniowy wynajem w lipcu zostanie odrzucony.

Obie funkcje działają tylko wtedy, gdy ceny sezonowe są włączone w kalendarzu. Zobacz [Pro: minimalna liczba dni i ceny w okresach dla pojazdu](/docs/features-usage/pricing-calendar#pro).

## Zamiana pojazdów

Zamiana zostaje odrzucona, gdy nowy pojazd narusza minimalną lub maksymalną liczbę dni wynajmu, którą spełniał poprzedni. Komunikat wskazuje ekran edycji rezerwacji, gdzie personel może zapisać zmiany z pominięciem reguł. Transfery są z tego wyłączone.

---

**Gdzie ją pobrać.** MHM Rentiva Pro jest dostępna na Twoim koncie [wpalemi.com](https://wpalemi.com). Poprzednia aktualizacja jest opisana w [informacjach o wydaniu Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).
