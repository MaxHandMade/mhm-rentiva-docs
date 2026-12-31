---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Adres profilu dla zatwierdzonych sprzedawców, sprzedawcy na kartach pojazdów i zestawienia wypłat ze zwrotami środków w osobnej pozycji"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1 to niewielka aktualizacja marketplace’u sprzedawców. Zatwierdzony przez ciebie sprzedawca otrzymuje teraz adres swojego profilu, więc jego karta w katalogu prowadzi do jego strony, a zatwierdzony sprzedawca zachowuje rolę sprzedawcy, gdy zapisujesz jego profil użytkownika. Karty pojazdów do wynajęcia pokazują sprzedawcę, a zestawienie wypłat wyświetla zwroty środków dla klientów w osobnej pozycji. **Najpierw zaktualizuj MHM Rentiva (Lite) do wersji 6.5.1, a potem Pro:** przy starszej wersji Lite Pro 6.7.1 wyłącza się samo i wyświetla powiadomienie. Pro nie wykonuje przy tej aktualizacji żadnego kroku w bazie danych. Witryny z licencją widzą na ekranie Wtyczki pod MHM Rentiva Pro wiersz „Dostępna jest wersja 6.7.1”; pobierz plik ZIP ze swojego konta na wpalemi.com i wgraj go.

<!--truncate-->

## Sprzedawcy

- **Zatwierdzenie sprzedawcy nadaje mu adres profilu,** więc karta sprzedawcy w katalogu prowadzi do jego strony.
- **Zatwierdzony lub odwieszony sprzedawca zachowuje rolę sprzedawcy,** gdy administrator zapisuje jego profil użytkownika.
- **Karty pojazdów do wynajęcia pokazują sprzedawcę:** etykietę **Dealer**, nazwę sprzedawcy jako link oraz ocenę.
- **Rejestr sprzedawcy:** kolumna **Status** jest przetłumaczona.
- **Ekran wniosku sprzedawcy:** **Zaakceptowano umowę** pokazuje godzinę w strefie czasowej witryny.
- **Ostrzeżenie „Prowizje sprzedawców nie są rejestrowane”** jest ukryte w witrynie bez sprzedawców.

## Zestawienia wypłat

- **Zwroty środków dla klientów stanowią osobną pozycję „Zwroty środków w okresie”,** i nie są już liczone jako kary. Wcześniejsze zestawienia pokazują każdy zwrot środków jeden raz. Sumy pozostają bez zmian.

## Lokalizacje

- **Lokalizacje > Ostatni transfer** pokazuje datę ostatniej rezerwacji transferu.

## Licencja

- **Sprawdzanie witryny podczas aktywacji** odpowiada wyłącznie hashem witryny. Stała `MHM_RENTIVA_LICENSE_PING_SECRET` nie jest już odczytywana, więc możesz usunąć ją z `wp-config.php`.

## Edytory

- **Wiadomości:** opcja **Ukryj nawigację** została usunięta z edytorów. Nie miała żadnego działania, a istniejące strony pozostają bez zmian.
