---
id: tr-rental-regulation-2027
title: "Turecka regulacja dotycząca wynajmu pojazdów (2027) a MHM Rentiva"
sidebar_label: "Turecka regulacja wynajmu 2027"
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Zastrzeżenie
MHM Rentiva to oprogramowanie. Te narzędzia udostępniają pola, ustawienia i dokumenty związane z Twoimi obowiązkami wynikającymi z tureckiego rozporządzenia „Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik” (Rozporządzenie w sprawie wynajmu lądowych pojazdów silnikowych, Dziennik Urzędowy 33341, obowiązuje od 1.01.2027). Obowiązki te nadal spoczywają na Tobie. MHM Rentiva nie gwarantuje zgodności z prawem i nie udziela porad prawnych. Szablony i przykładowe teksty są punktem wyjścia; zleć ich weryfikację swojemu prawnikowi.
:::

Co MHM Rentiva 6.6.0 rejestruje dla tureckich firm zajmujących się wynajmem. Wszystko jest domyślnie wyłączone lub puste; aktualizacja niczego nie zmienia, dopóki tego nie włączysz.

- **Dane firmy** (Ustawienia > Zarządzanie rezerwacjami): nazwa prawna, adres, numery podatkowy i w rejestrze handlowym, dane kontaktowe; dokumenty rezerwacji identyfikują firmę za ich pomocą.
- **Informacja o przedpłacie (kapora):** opcjonalny tekst lub pole wyboru przed potwierdzeniem zamówienia; każde wyświetlenie jest zapisywane wraz z rezerwacją.
- **Pieczęć umowy:** tekst umowy zaakceptowany przez klienta jest pieczętowany odciskiem cyfrowym; kopia jest wysyłana e-mailem lub wydawana w formie drukowanej; późniejsze zmiany są dodawane jako aneks.
- **Protokoły wydania i zwrotu pojazdu:** wystawiane z ekranu rezerwacji, e-mailem lub w formie drukowanej; korekty tworzą nową wersję.
- **Blokada przechowywania:** przy okresie przechowywania dłuższym niż 0 lat udokumentowane lub opłacone rezerwacje są przechowywane w całości do końca ustawionego okresu. Administrator może zdjąć blokadę, podając zapisywany powód.
- **Pojazdy sprzedawców w wersji Pro:** dokumenty określają witrynę jako „Aracı platform” (Platforma pośrednicząca) i wskazują sprzedawcę jako „Araç sahibi” (Właściciel pojazdu) (oświadczenie samego sprzedawcy, niezweryfikowane).
- **Profil kraju Türkiye (osobny bezpłatny dodatek, MHM Türkiye Rental Pack):** dodaje kartę Türkiye z danymi certyfikatu i rejestru na potrzeby dokumentów, porównuje sześć ustawień z sugerowanymi wartościami i stosuje tylko te, które zaznaczysz, a także wyświetla brakujące dane w protokołach wydania i zwrotu pojazdu, nie blokując ich. Wymaga MHM Rentiva 6.6.0 lub nowszej. Pobierz go z jego [strony wydań w serwisie GitHub](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest).
- Nie obejmuje: opcji podpisu odręcznego ani numerów praw jazdy.

Jak pracować z tymi dokumentami na ekranie rezerwacji: [Dokumenty wynajmu](../03-features-usage/rental-documents.md).

Pełny przewodnik jest dostępny w języku tureckim: [Türkçe rehber](https://maxhandmade.github.io/mhm-rentiva-docs/tr/docs/core-configuration/tr-rental-regulation-2027).
