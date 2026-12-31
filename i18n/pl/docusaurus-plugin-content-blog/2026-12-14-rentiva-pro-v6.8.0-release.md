---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — pojazdy sprzedawców na dokumentach wynajmu i dane przechowywane przez okres retencji"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

Wersja 6.8.0 współpracuje z dokumentami wynajmu i okresem retencji z MHM Rentiva 6.6.0. Dokumenty dotyczące pojazdu sprzedawcy wskazują twoją witrynę jako platformę pośredniczącą, a sprzedawcę jako właściciela pojazdu, natomiast usuwanie danych osobowych, opróżnianie kosza i automatyczne porządkowanie kont zachowują wszystko, co należy do rezerwacji objętej ustawionym przez ciebie okresem retencji. **Najpierw zaktualizuj MHM Rentiva (Lite) do wersji 6.6.0, a dopiero potem Pro:** przy starszej wersji Lite Pro 6.8.0 wyłącza się samoczynnie i wyświetla komunikat. Ta aktualizacja Pro nie wykonuje żadnego kroku w bazie danych. Witryny z licencją widzą na ekranie Wtyczki pod MHM Rentiva Pro wiersz „Dostępna jest wersja 6.8.0”; pobierz plik ZIP ze swojego konta wpalemi.com i prześlij go.

<!--truncate-->

## Pojazdy sprzedawców na dokumentach wynajmu

Gdy zarezerwowany pojazd należy do sprzedawcy, jego dokumenty — umowa wynajmu oraz protokoły odbioru i zwrotu pojazdu — nadal zawierają dane firmowe twojej witryny, teraz pod nagłówkiem **Platforma pośrednicząca**, i dodatkowo wiersz **Właściciel pojazdu** z danymi sprzedawcy: imieniem i nazwiskiem właściciela konta (lub nazwą wyświetlaną), miastem oraz urzędem skarbowym z 10-cyfrowym numerem podatkowym. Numer 11-cyfrowy jest osobistym numerem identyfikacyjnym i nigdy nie trafia do dokumentu najemcy. Każda pozycja to jeden zwykły wiersz o długości maksymalnie 120 znaków, utrwalany w chwili zapieczętowania dokumentu. Dane są oświadczeniem samego sprzedawcy i nie są weryfikowane.

Personel widzi w polu **Dokumenty** rezerwacji komunikat: „Ten pojazd należy do sprzedawcy. Dane firmowe na jego dokumentach są danymi witryny”. Witryny bez sprzedawców nie zauważą żadnej zmiany, a funkcja działa nadal po wygaśnięciu licencji. Zobacz [Zarządzanie sprzedawcami](/docs/vendor/vendor-management) i [Dokumenty wynajmu](/docs/features-usage/rental-documents).

## Przechowywane przez ustawiony przez ciebie okres retencji

- **Usuwanie danych osobowych** zachowuje wątki wiadomości rezerwacji objętej okresem retencji i zgłasza je jako zachowane: „N wątków wiadomości zostanie zachowanych do końca okresu retencji ich rezerwacji”. Nowe żądanie po upływie tego okresu je usuwa. Wątek, którego rezerwacji nie da się sprawdzić, również nie jest usuwany i zostaje odpowiednio zgłoszony.
- **Automatyczne opróżnianie kosza w WordPressie** zachowuje przeniesioną do kosza konwersację, której rezerwacja jest objęta okresem retencji; zostaje ona usunięta po upływie tego okresu. Ręczne trwałe usunięcie nadal działa.
- **Automatyczne porządkowanie kont** nie usuwa ani nie anonimizuje konta, którego rezerwacja jest objęta okresem retencji lub którego rezerwacji nie da się odczytać.

Zobacz [Wiadomości](/docs/features-usage/messages) i [Prywatność i dane osobowe](/docs/features-usage/privacy-personal-data).

## Nazwa

Teksty widoczne dla użytkowników podają pełną nazwę produktu, MHM Rentiva: komunikaty licencyjne, ekrany sprzedawcy i rola sprzedawcy. Rola sprzedawcy utworzona jako „Rentiva Vendor” zostaje jednorazowo przemianowana.

---

**Skąd ją pobrać.** MHM Rentiva Pro jest dostępna na twoim koncie [wpalemi.com](https://wpalemi.com). Poprzednia aktualizacja jest opisana w [informacjach o wydaniu Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).
