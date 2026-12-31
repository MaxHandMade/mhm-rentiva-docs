---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — raporty gotowe na płatność przy odbiorze i teksty, które zachowują podziały wierszy"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


Wersja 6.9.1 przygotowuje Pro na typ płatności **Płatność przy odbiorze** wprowadzony w [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Zaktualizuj Pro, zanim włączysz ten typ płatności.** Pro 6.9.1 wymaga MHM Rentiva 6.7.0 lub nowszej, więc obie wtyczki możesz zaktualizować w dowolnej kolejności. Nie jest uruchamiany żaden krok aktualizacji bazy danych. Witryny z licencją widzą na ekranie Wtyczki, pod MHM Rentiva Pro, wiersz „Dostępna jest wersja 6.9.1”; pobierz plik ZIP ze swojego konta na wpalemi.com i prześlij go.

<!--truncate-->

## Przychód jest liczony, gdy pieniądze faktycznie wpłyną

Raporty, dane klientów i aktywność sprzedawcy uwzględniają rezerwację opłacaną przy odbiorze **dopiero po oznaczeniu jej płatności**, a nie w momencie zatwierdzenia zapytania. Pozostałe rezerwacje są liczone tak jak dotychczas.

Ustawienie **Płatność przy odbiorze** informuje teraz również, że pojazdy sprzedawców i transfery są opłacane w zwykły sposób. Zobacz [Płatność przy odbiorze](/docs/core-configuration/payments#pay-at-pickup).

## Twoje teksty zachowują podziały wierszy

Umowa sprzedawcy, adres firmy na zestawieniach i stopka zestawienia nie tracą już podziałów wierszy, gdy wszystkie ustawienia są zapisywane jednocześnie, na przykład przez kreator konfiguracji. Jeśli tekst zdążył już zamienić się w jeden długi wiersz, dodaj ponownie podziały wierszy i zapisz.

## PHP 8.2

Pro wymaga teraz PHP 8.2 lub nowszego, tak jak samo MHM Rentiva od wersji 6.7.1.

---

**Skąd ją pobrać.** MHM Rentiva Pro jest dostępna na Twoim koncie [wpalemi.com](https://wpalemi.com). Poprzednią aktualizację opisują [informacje o wydaniu Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).
