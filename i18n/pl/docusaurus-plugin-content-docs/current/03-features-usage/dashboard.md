---
id: dashboard
title: "Kokpit"
sidebar_label: "Kokpit"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Kokpit pokazuje twoją działalność w skrócie: dane o rezerwacjach, kwoty, które są jeszcze należne, najbliższe siedem dni i szybkie skróty. Otworzysz go w **MHM Rentiva > Kokpit**. Tytuł strony to „Kokpit” z podtytułem „MHM Rentiva · Przegląd”.

![MHM Rentiva Dashboard](/img/docs/screens/dashboard.webp)

Powiadomienia administracyjne pojawiają się pod tytułem strony, tak jak na każdym ekranie MHM Rentiva. Wyświetlają się tu również powiadomienia samego WordPressa o aktualizacjach, trybie konserwacji i wersji PHP (przed wersją 6.6.0 były ukryte). Gdy płatność online pozostałej kwoty wymaga decyzji (niezapłacona należność po odbiorze, wygasła blokada środków, płatność, która wpłynęła po anulowaniu itp.), powiadomienie podaje liczbę takich rezerwacji i prowadzi do nich; zobacz [Płatność pozostałej kwoty](../02-core-configuration/payments.md#remaining-payment). Na telefonie szerokie tabele, takie jak **Ostatnie rezerwacje**, przewijają się we własnym polu zamiast poszerzać stronę.

---

## 📊 Karty podsumowania

Na górze znajdują się cztery karty. Pokazują dane z całego okresu wraz z wartością z bieżącego miesiąca i zmianą względem poprzedniego miesiąca:

- **Łączna liczba rezerwacji:** wszystkie rezerwacje oprócz anulowanych i tych ze zwrotem środków, wraz z liczbą z bieżącego miesiąca.
- **Wartość rezerwacji:** cena rezerwacji potwierdzonych, w trakcie realizacji i zakończonych. To kwota zarezerwowana, a nie pobrane pieniądze; to, co jest jeszcze należne, znajdziesz w polu **Płatności**.
- **Aktywne pojazdy:** pojazdy, które są obecnie aktywne, w odniesieniu do ich łącznej liczby.
- **Wynajmy w tym miesiącu:** liczba różnych klientów, którzy dokonali rezerwacji w tym miesiącu (rezerwacje anulowane i ze zwrotem środków nie są liczone).

:::info Zmieniono w 6.4.0
Rezerwacje anulowane i ze zwrotem środków nie są już liczone w **Łączna liczba rezerwacji**, w liczbie z bieżącego miesiąca ani w **Wynajmy w tym miesiącu**; pojawiają się w polu **Statusy rezerwacji**. Karta „Total Revenue” to teraz **Wartość rezerwacji**, a niedziałający przełącznik „Ostatnie 30 dni” w prawym górnym rogu został usunięty.
:::

---

## 📈 Wykresy i listy

- **Wartość nowych rezerwacji (ostatnie 7 dni):** wykres słupkowy zarezerwowanej kwoty na każdy dzień z ostatnich siedmiu dni, z sumą pod **W tym tygodniu**. Dni są liczone według daty utworzenia rezerwacji, a nie daty wynajmu. Liczby na osi wykresu są zgodne z językiem panelu administracyjnego.
- **Ostatnie rezerwacje:** najnowsze rezerwacje, od ostatnio utworzonej, z kolumnami Pojazd, Klient, Data, Kwota i Status oraz stronicowaniem **← Poprzednie / Następne →**.
- **Nadchodzące operacje:** wynajmy (pojazd, numer rejestracyjny, daty odbioru → zwrotu, klient i status) oraz transfery (Pro), które rozpoczynają się w ciągu najbliższych 7 dni (gdy ich brak: „Brak nadchodzących operacji w ciągu najbliższych 7 dni.”).
- **Statusy rezerwacji:** liczba rezerwacji w każdym statusie, łącznie z anulowanymi i ze zwrotem środków.
- **Płatności:** dwie wartości.
  - **Oczekuje na płatność:** to, co rezerwacje jeszcze są winne, liczone tak, jak pokazuje to kolumna **Płatność** na liście rezerwacji: pozostałe saldo po zaliczce, rezerwacje, które nie zostały w ogóle opłacone (w tym rezerwacje offline), oraz rezerwacje oczekujące na płatność. Rezerwacje anulowane, ze zwrotem środków i w pełni opłacone nie mają należności.
  - **Zaliczka (zatrzymana):** zaliczki z rezerwacji potwierdzonych i w trakcie realizacji, które zostały opłacone zaliczką.

---

## ⚡ Szybkie akcje

Skróty do **Utwórz rezerwację**, **Wszystkie rezerwacje**, **Utwórz pojazd**, **Wszystkie pojazdy**, **Ustawienia**, **Klienci** i **Usługi dodatkowe** (od wersji 6.6.0 ten ostatni otwiera ekran usług dodatkowych). MHM Rentiva Pro dodaje skróty do własnych ekranów (Raporty, Sprzedawcy, Wiadomości, Eksport); każdy z nich pojawia się tylko wtedy, gdy twoja licencja obejmuje daną funkcję.

---

## Lite i Pro

Każde pole kokpitu działa w wersji Lite. Żadne pole nie jest zarezerwowane dla wersji Pro.

---

### Podsumowanie sekcji
- Karty i pola liczą to, co zostało **zarezerwowane**; **Oczekuje na płatność** pokazuje, co jest jeszcze należne.
- Rezerwacje anulowane i ze zwrotem środków są pomijane w sumach i pokazywane w **Statusy rezerwacji**.
- Kokpit to pierwszy ekran, który widzisz po zainstalowaniu wtyczki.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Powiadomienia WordPressa o aktualizacjach, trybie konserwacji i PHP wyświetlają się na ekranach wtyczki; skrót Usługi dodatkowe otwiera ekran usług dodatkowych. |
| 02.12.2026 | 6.5.1 | Oś liczbowa wykresu jest zgodna z językiem panelu administracyjnego. |
| 01.12.2026 | 6.5.0 | Powiadomienia pod tytułem, powiadomienia o płatności pozostałej kwoty, układ na telefonie. |
| 18.11.2026 | 6.4.0 | Kokpit opisany na nowo zgodnie z obecnym ekranem: karta Wartość rezerwacji, anulowane rezerwacje nie są już liczone, Oczekuje na płatność obejmuje salda po zaliczce i nieopłacone rezerwacje offline, najpierw najnowsze utworzone rezerwacje, usunięto przełącznik „Ostatnie 30 dni”. |
| 09.11.2026 | 6.3.1 | Korekta: wykres przychodów i Nadchodzące operacje nie są dostępne wyłącznie w Pro; każdy widżet kokpitu działa w wersji Lite. Opisano skróty szybkich akcji z Pro. |
| 10.05.2026 | 4.36.0 | Pełna migracja do React SPA. Usunięto starsze widżety PHP. |
| 19.03.2026 | 4.6.3 | Zaktualizowano przewodnik po kokpicie o rzeczywiste wskaźniki interfejsu. |
