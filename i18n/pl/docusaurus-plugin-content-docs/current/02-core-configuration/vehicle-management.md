---
id: vehicle-management
title: "Zarządzanie pojazdami (Ustawienia)"
sidebar_label: "Zarządzanie pojazdami"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Zakładka Zarządzanie pojazdami zawiera zasady rezerwacji Twojej floty: na jak długo, z jakim wyprzedzeniem i gdzie można wynająć pojazd. Otwórz ją w **MHM Rentiva > Ustawienia > Zarządzanie pojazdami**.

---

## 💰 Ceny znajdują się w kalendarzu cen

Od wersji 6.7.0 ta zakładka nie zawiera pól cen. Mnożnik ceny bazowej, mnożniki dni tygodnia (dawny mnożnik weekendowy), sezony i okresy specjalne znajdują się na jednej stronie: [Kalendarz cen](../03-features-usage/pricing-calendar.md). Aktualizacja przeniosła tam Twoje dotychczasowe wartości; ceny się nie zmieniły.

Podatki pochodzą z WooCommerce (**WooCommerce > Ustawienia > Podatek**).

---

## 📅 Ustawienia dostępności pojazdów

Tutaj definiujesz zasady określające, na jak długo i na jakich warunkach klienci mogą wynajmować pojazdy.

- **Minimalny / maksymalny czas wynajmu:** Minimalna i maksymalna liczba dni, na jaką można wynająć pojazdy (domyślnie: 1–30 dni). Zasada jest sprawdzana w formularzu rezerwacji, w koszyku i przy realizacji zamówienia, przy rezerwacjach ręcznych oraz podczas edycji rezerwacji. Personel może zrobić wyjątek, zobacz [Rezerwacje](../03-features-usage/bookings.md).
- **Rezerwacja z wyprzedzeniem (dni):** Z jakim maksymalnym wyprzedzeniem od dzisiaj klienci mogą dokonać rezerwacji (np. 365 dni).
- **Zezwalaj na rezerwacje tego samego dnia:** Po zaznaczeniu klienci mogą utworzyć zapytanie o rezerwację na bieżący dzień (wynajem awaryjny).
- **Domyślne miejsce wynajmu (zapasowe):** Jeśli dla pojazdu lub jego właściciela (sprzedawcy) nie zdefiniowano konkretnego miejsca, system używa tego miejsca „zapasowego”.

Od wersji 6.8.0 opcje **Rezerwacja z wyprzedzeniem (dni)** i **Zezwalaj na rezerwacje tego samego dnia** są sprawdzane przez serwer, a nie tylko przez kalendarz: w formularzu rezerwacji, przy cenie, w odpowiedziach o dostępności (również przez REST), w wyszukiwarce oraz w koszyku i przy realizacji zamówienia. Wynajem, który czekał w koszyku, aż jego termin przestał być dozwolony, zostaje usunięty z komunikatem. Rezerwację dokonaną w terminie, która nadal ma zarezerwowane daty, wciąż można opłacić. Nie dotyczy to transferów.

Rezerwacja wprowadzona przez Twój personel na ekranie rezerwacji **nie** podlega ograniczeniom. Administrator witryny korzystający z publicznego formularza rezerwacji podlega ograniczeniom jak każdy odwiedzający.

---

### Podsumowanie sekcji
- Ustawiaj ceny w [kalendarzu cen](../03-features-usage/pricing-calendar.md).
- Użyj **Limitów dostępności**, aby określić granice operacyjne (min./maks. liczba dni).

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Zasady rezerwacji tego samego dnia i z wyprzedzeniem są sprawdzane przez serwer na każdej ścieżce klienta. |
| 23.12.2026 | 6.7.0 | Pola cen przeniesiono do kalendarza cen; limity dni wynajmu są sprawdzane na każdej ścieżce. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Zarządzania pojazdami (Ustawienia) na podstawie zrzutu ekranu panelu i analizy kodu. |
