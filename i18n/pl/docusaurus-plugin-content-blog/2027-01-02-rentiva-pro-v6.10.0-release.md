---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Transfery płatne w pojeździe i strony sprzedawców w każdym języku"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Od wersji 6.10.0 za transfer można płacić w pojeździe, a przy zamawianiu pada pytanie, skąd odebrać pasażera. Strony sprzedawców działają w każdym języku wielojęzycznej witryny. **Najpierw zaktualizuj Pro, a potem [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 wymaga MHM Rentiva 6.7.0 lub nowszej; część językowa, płatność w pojeździe i zwroty ze wspólnego zamówienia wymagają MHM Rentiva 6.10.0. Dwa kroki w bazie danych wykonują się same i zachowują Twoje dane. Witryny z licencją widzą na ekranie Wtyczki, pod MHM Rentiva Pro, wiersz „Dostępna jest wersja 6.10.0”; pobierz plik ZIP ze swojego konta na wpalemi.com i prześlij go.

<!--truncate-->

## Transfery

- **Płatność w pojeździe:** nowy rodzaj płatności za transfery Twoimi własnymi pojazdami. Odwiedzający wysyła zapytanie, Ty je zatwierdzasz, a pasażer płaci w pojeździe. Jest wyłączony, dopóki go nie wybierzesz; pojazdy sprzedawców są opłacane tak jak wcześniej.
- **Adres pasażera:** przy transferze pada pytanie o adres na każdym końcu, który nie jest lotniskiem. Widzisz go na ekranie rezerwacji i na liście transferów.
- **Podpowiedzi adresów:** z Twoim własnym kluczem Geoapify adresy są podpowiadane, gdy pasażer pisze. Przeglądarka odwiedzającego nigdy nie dostaje klucza, a Geoapify nigdy nie dostaje adresu IP odwiedzającego.
- **Wyszukiwanie, które proponuje to, co można dostać:** bez minionych godzin i pojazdów w serwisie, tylko miejsca połączone trasą. W witrynie z wieloma pojazdami odpowiada w ułamku sekundy.
- **Bagaż prostymi słowami:** karty podają, ile mieści się dużych i małych walizek. Pasażerowie, bagaż i numer lotu są widoczne w koszyku, w zamówieniu i w jego e-mailach.

Zobacz [Ustawienia transferu](/docs/core-configuration/transfer-settings).

## Sprzedawcy i języki

- Katalog sprzedawców i strony sprzedawców mają adres w każdym języku, a menu języków prowadzi do tego samego sprzedawcy.
- W menu wtyczki językowej Pro wyglądała na wyłączoną, ponieważ licencja uznawała język w adresie za inną witrynę. Zostało to naprawione, a witryny mające dziś licencję ją zachowują.
- Pro jest teraz dostarczana w dziewięciu językach oprócz angielskiego: niderlandzki, polski i rosyjski są nowe.

## Rezerwacje

- Zmiana pojazdu, opóźnienie lotu lub sprzedaż zapisane w tej samej chwili nie mogą już umieścić dwóch rezerwacji na jednym pojeździe.
- Gdy anulowana rezerwacja dzieli zamówienie z rezerwacją innego sprzedawcy, jej część nie jest zwracana automatycznie; decydujesz Ty.
- Lokalizacja może mieć adres, numer telefonu, godziny otwarcia i położenie na mapie dla odwiedzających. Zobacz [Lokalizacje](/docs/features-usage/locations).

---

**Skąd ją pobrać.** MHM Rentiva Pro jest dostępna na Twoim koncie [wpalemi.com](https://wpalemi.com). Poprzednią aktualizację opisują [informacje o wydaniu Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).
