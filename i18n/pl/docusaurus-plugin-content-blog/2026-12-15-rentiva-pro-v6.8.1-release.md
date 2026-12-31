---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Pełna anonimizacja kont, nazwy statusów w księdze sprzedawcy, notatka o foteliku dziecięcym i liczba mnoga w licznikach raportów"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

Wersja 6.8.1 sprawia, że anonimizacja kont w ramach automatycznego czyszczenia kont jest kompletna i rzetelnie raportowana. Wyklucza z tego czyszczenia zawieszonych lub zablokowanych sprzedawców, nadaje nazwę każdemu statusowi w księdze sprzedawcy, zachowuje ukośniki wsteczne w notatce o foteliku dziecięcym i stosuje formy liczby pojedynczej i mnogiej w licznikach raportów. **Pro nie wykonuje przy tej aktualizacji żadnych operacji na bazie danych.** **Razem z nią zaktualizuj MHM Rentiva (Lite) do wersji 6.6.1:** Pro 6.8.1 wymaga MHM Rentiva 6.6.0 lub nowszej. Witryny z licencją widzą na ekranie Wtyczki, pod MHM Rentiva Pro, wiersz „Dostępna jest wersja 6.8.1”. Pobierz plik ZIP ze swojego konta wpalemi.com i prześlij go.

<!--truncate-->

## Anonimizacja kont

- **Rzetelny wynik.** Czyszczenie nie oznacza już konta jako zanonimizowanego, gdy WordPress odrzucił aktualizację. Zapisuje w dzienniku „User anonymization failed” i ponawia próbę przy następnym czyszczeniu.
- **Kompletność.** Anonimizacja konta zastępuje login (`anonymous_<id>`), adres e-mail (`anonymous_<id>@anonymized.invalid`) i nazwę wyświetlaną („Anonymous User”). Czyści profil (imię i nazwisko, pseudonim, opis, witrynę), numer telefonu i adres z MHM Rentiva, pola rozliczeniowe i wysyłkowe WooCommerce oraz zapisane karty płatnicze, hasła aplikacji, sesje i trwały koszyk, a także zmienia hasło. Na stary adres nie trafia żadna wiadomość „Twój adres e-mail został zmieniony”, a wybór „nie wysyłaj mi e-maili” zostaje zachowany.
- **Multisite.** Anonimizowane jest tylko konto, które należy wyłącznie do tej witryny i nie jest kontem superadministratora.
- **Zachowane konta są zapisywane w dzienniku.** Konto zachowane ze względu na prawny obowiązek przechowywania danych jest zapisywane w dzienniku na domyślnym poziomie logowania („User retained…”, raz dziennie na użytkownika).
- **Sprzedawcy zostają.** Konto zawieszonego lub zablokowanego sprzedawcy, nawet jeśli jego rola wróciła do klienta, nie jest przez czyszczenie ani usuwane, ani anonimizowane; rekord sprzedawcy podlega prawnemu obowiązkowi przechowywania.

Zobacz [Prywatność i dane osobowe](/docs/features-usage/privacy-personal-data).

## Sprzedawcy, usługi dodatkowe i raporty

- **Księga sprzedawcy.** Każdy status jest wyświetlany pod przetłumaczoną nazwą i w odpowiednim kolorze; wstrzymany wpis ma status **Wstrzymane**.
- **Notatka o foteliku dziecięcym.** Notatka usługi dodatkowej zachowuje przy zapisie ukośniki wsteczne.
- **Liczniki w raportach.** Liczby przed rzeczownikiem (dni, rezerwacje, pojazdy) oraz komunikat o minimalnej długości w raporcie sprzedawcy używają form liczby pojedynczej i mnogiej we wszystkich dołączonych językach.
- **Hiszpański.** „Transfer” (usługa transferu pojazdów) brzmi teraz „Traslado”; sformułowania dotyczące przelewu bankowego pozostają bez zmian.

---

**Gdzie ją pobrać.** MHM Rentiva Pro jest dostępna na Twoim koncie [wpalemi.com](https://wpalemi.com). Poprzednia aktualizacja jest opisana w [informacjach o wydaniu Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).
