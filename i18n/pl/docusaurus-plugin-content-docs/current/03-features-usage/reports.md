---
id: reports
title: "Raporty"
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Raporty zamieniają twoje rezerwacje w liczby i wykresy. Otwórz je z menu **MHM Rentiva > Raporty**. Ekran ma pięć zakładek (Przegląd, Przychód, Rezerwacje, Pojazdy, Klienci) i jedną kontrolkę **Okres**, która dotyczy ich wszystkich.

:::caution Różnica Lite / Pro
Ekran **Raporty** jest dostępny w MHM Rentiva Pro i otwiera się, gdy twoja licencja obejmuje funkcję zaawansowanych raportów. Lite nie ma ekranu Raporty; kokpit Lite ma własne karty statystyk, wykres przychodów i nadchodzące operacje.
:::

:::info Wartości mogą się różnić od wersji 6.6.0
Kilka wartości jest teraz obliczanych inaczej (zobacz [Jak obliczana jest każda wartość](#how-figures-are-computed)). Dla tego samego okresu średnia dzienna, średnie obłożenie, dni wynajmu, przychód z pojazdów i nowi klienci mogą różnić się od tego, co pokazywała wersja 6.6.0. Nowe wartości są prawidłowe.
:::

---

## Okres

Kontrolka **Okres** znajduje się obok zakładek. Wybierz **Ostatnie 7 dni**, **Ostatnie 30 dni**, **Ostatnie 90 dni**, **Ten rok** lub **Własny zakres…** (wybierz **Od** i **Do**, a następnie kliknij **Zastosuj**). Ekran otwiera się z ostatnimi 90 dniami.

- Okres to ciąg dni kalendarzowych twojej witryny, **włącznie z pierwszym i ostatnim dniem**.
- Wybrana zakładka i okres są zapisywane w adresie strony, więc możesz dodać widok do zakładek lub udostępnić jego link.
- Pierwsza karta większości zakładek pokazuje zmianę względem **poprzedniego okresu**: okresu o tej samej długości tuż przed bieżącym. Jeśli w tamtym wcześniejszym okresie nic nie zostało zaliczone do przychodu, karta zamiast wartości procentowej informuje, że nie ma z czym porównać.
- Jeśli w okresie nie złożono żadnej rezerwacji, Przegląd informuje o tym, podaje, kiedy złożono pierwszą rezerwację, i oferuje przycisk **Wróć do ostatnich 90 dni**.

## Zakładki

- **Przegląd:** karty Przychód, Rezerwacje (z liczbą zrealizowanych i anulowanych), Średnie obłożenie i Klienci; miesięczny przychód, status rezerwacji, pięć najlepiej zarabiających pojazdów i przychód według metody płatności. Linki prowadzą do pełnego raportu każdej części.
- **Przychód:** karty Łączny przychód, Średnia dzienna, Na rezerwację i Anulowane. Wykres przychodów, który możesz grupować według **Dzień**, **Tydzień** lub **Miesiąc**, przychód według metody płatności (z udziałem każdej metody) oraz tabela anulowanego przychodu według dni.
- **Rezerwacje:** karty Rezerwacje, Wskaźnik anulowań, Średni czas wynajmu i Oczekuje na zatwierdzenie; rezerwacje według statusu (każda liczba otwiera rezerwacje z tym statusem), według dnia tygodnia i według godziny dnia.
- **Pojazdy:** karty Pojazdy, Średnie obłożenie, Przychód na zarabiający pojazd i Najlepiej zarabiający; sortowalna tabela pojazdów z wyszukiwaniem (filtr według kategorii; rezerwacje, dni wynajmu, obłożenie, przychód) oraz tabela według kategorii.
- **Klienci:** karty Klienci, Wynajęli ponownie, Średnie wydatki i Nowi klienci; klienci wydający najwięcej, dwie grupy według wydatków oraz podsumowanie Nowi / Wynajęli ponownie. Ekran pokazuje tylko imiona i nazwiska klientów: adresy e-mail nie są już wysyłane do przeglądarki, a trasa REST raportów ich nie zwraca.

![Raporty, zakładka Przegląd](/img/docs/screens/reports-overview.webp)

*Raporty > Przegląd: kontrolka okresu, karty podsumowania i wykresy*

![Raporty, zakładka Przychód](/img/docs/screens/reports-revenue.webp)

*Raporty > Przychód: średnia dzienna, przychód na rezerwację, anulowany przychód i tabela metod płatności*

### Wykresy i tabele

Każdy wykres ma tekstowe podsumowanie dla czytników ekranu, a przycisk **Pokaż jako tabelę** pod nim otwiera te same wartości w formie tabeli.

![Raporty, zakładka Pojazdy](/img/docs/screens/reports-vehicles-table.webp)

*Raporty > Pojazdy: tabela pojazdów z rezerwacjami, dniami wynajmu, obłożeniem i przychodem*

---

## Jak obliczana jest każda wartość {#how-figures-are-computed}

Krótkie definicje, zgodne z tym, jak wtyczka oblicza je obecnie.

**Co jest liczone jako przychód:** łączna cena rezerwacji ze statusem **Potwierdzone** lub **Zrealizowano**. Rezerwacje anulowane, ze zwrotem środków, oczekujące i nieopłacone nie są przychodem. Przychód jest przypisywany do dnia **złożenia rezerwacji**, a nie do dnia odbioru.

| Wartość | Definicja |
| :--- | :--- |
| **Łączny przychód** | Suma rezerwacji przychodowych złożonych w okresie. |
| **Średnia dzienna** | Łączny przychód podzielony przez **wszystkie dni okresu**, w tym dni bez przychodu. (Wersja 6.6.0 dzieliła tylko przez dni, w których był przychód). |
| **Na rezerwację** | Łączny przychód podzielony przez liczbę rezerwacji przychodowych. |
| **Anulowane** | Cena anulowanych rezerwacji złożonych w okresie. Nie jest liczona jako przychód. |
| **Metoda płatności** | Metoda zapisana w rezerwacji. Rezerwacja potwierdzona bez zapisanej ścieżki płatności jest wyświetlana jako **Nie odnotowano**. |
| **Rezerwacje** | Rezerwacje **złożone** w okresie, niezależnie od ich statusu. |
| **Wskaźnik anulowań** | Anulowane rezerwacje podzielone przez wszystkie rezerwacje złożone w okresie. |
| **Średni czas wynajmu** | Średnia długość w dniach od odbioru do zwrotu pojazdu. |
| **Oczekuje na zatwierdzenie** | Rezerwacje oczekujące: czekające na twoje potwierdzenie. |
| **Dni wynajmu** (na pojazd) | Dni okresu, w których pojazd jest zajęty przez rezerwację oczekującą, potwierdzoną, w trakcie lub zrealizowaną. Pobyt jest przycinany do okresu, a każdy rozpoczęty dzień jest liczony, więc **ostatni dzień okresu jest uwzględniany**. Rezerwacje anulowane i ze zwrotem środków nie zajmują pojazdu. |
| **Obłożenie** (na pojazd) | Dni wynajmu podzielone przez liczbę dni okresu. |
| **Średnie obłożenie** | Średnie obłożenie **wszystkich opublikowanych pojazdów**, w tym tych, które nie były wynajmowane w okresie. (Wersja 6.6.0 je pomijała). |
| **Przychód z pojazdu** | Przychód z rezerwacji tego pojazdu złożonych w okresie. Suma obejmuje każdy pojazd; nie kończy się już na 20. |
| **Przychód na zarabiający pojazd** | Przychód z pojazdów podzielony przez liczbę pojazdów, które coś zarobiły w okresie. |
| **Najlepiej zarabiający** | Pojazd z największym przychodem w okresie. |
| **Klienci** | Klienci, liczeni według adresu e-mail, z rezerwacją przychodową złożoną w okresie. |
| **Wynajęli ponownie** | Odsetek tych klientów, którzy złożyli **więcej niż jedną** rezerwację przychodową w okresie. |
| **Średnie wydatki** | Łączne wydatki podzielone przez liczbę klientów. Anulowane rezerwacje nie są wydatkami. |
| **Nowi klienci** | Klienci, których **pierwsza** w historii rezerwacja przychodowa przypada na dany okres. (Wersja 6.6.0 liczyła także powracających klientów). Jeden klient może być jednocześnie nowy i należeć do tych, którzy wynajęli ponownie. |
| **Grupy według wydatków** | **Wysokie wydatki** to klienci, którzy wydali w okresie 5000 lub więcej; **Zwykłe wydatki** to klienci, którzy wydali od 1000 do 5000. Kwoty są w twojej walucie i na razie są stałe. |

:::note Zakładka Klienci
Sumy, grupy oraz liczby nowych klientów i tych, którzy wynajęli ponownie, obejmują każdego klienta z okresu (przed Pro 6.7.2 tylko 100 klientów, którzy wydali najwięcej). Lista pokazuje pierwszych 50.
:::

:::info Usunięto
Wartość „rozkład regionalny” była zawsze pusta. Nie jest już wyświetlana, a w wersji 7.0 zostanie usunięta z danych raportu.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>OBRAZ: PANELE RAPORTÓW I ANALITYKI</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Podsumowanie sekcji
- Jedna kontrolka **Okres** steruje wszystkimi zakładkami; pierwsza karta większości zakładek porównuje wartości z poprzednim okresem.
- Przychód oznacza rezerwacje Potwierdzone i Zrealizowane, przypisane do dnia ich złożenia.
- Wykresy mają podsumowanie dla czytników ekranu i formę tabeli.

## Dla deweloperów

Ekran jest stroną React. Dane pochodzą z `GET /wp-json/mhm-rentiva/v1/reports` (parametry `tab`, `start_date`, `end_date`; `manage_options` jest wymagany). Blok `kpis` każdej zakładki zawiera wartość każdej karty oraz tę samą wartość dla okresu `previous` (`null`, gdy nie ma z czym porównać). Trasa nie zwraca adresów e-mail klientów.

---

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Liczby przed rzeczownikiem (dni, rezerwacje, pojazdy) oraz komunikat o minimalnej długości używają form liczby pojedynczej i mnogiej we wszystkich dołączonych językach. |
| 03.12.2026 | Pro 6.7.2 | Wartości w zakładce Klienci obejmują każdego klienta z okresu. |
| 01.12.2026 | Pro 6.7.0 | Przebudowa raportów: jedna kontrolka okresu, porównanie z poprzednim okresem, wykresy z formą tabeli. Udokumentowano definicję każdej wartości; poprawiono średnią dzienną, średnie obłożenie, ostatni dzień, sumę przychodu z pojazdów i nowych klientów. |
| 09.11.2026 | 6.3.1 | Poprawka: uwaga Lite / Pro mówi teraz prawdę: ekran Raporty jest modułem Pro; wykres przychodów i nadchodzące operacje w kokpicie są w Lite. |
| 12.05.2026 | 4.49.0 | Poprawka pionowego układu filtra dat na urządzeniach mobilnych (punkt przerwania 782px). |
| 11.05.2026 | 4.48.0 | Dwukolumnowy układ siatki statystyk na urządzeniach mobilnych. |
| 06.05.2026 | 4.37.x | Pełna migracja do React SPA z Chart.js. Usunięto 9 starszych plików PHP/JS. ReportsRestController + 5 komponentów zakładek. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 27.03.2026 | 4.23.0 | Udokumentowano podział Lite/Pro (wykres przychodów + nadchodzące operacje), układ widżetu statystyk w siatce 2x2, poprawki strefy czasowej (`wp_date`), zbiór danych anulowań oraz poprawkę prefiksu klucza pamięci podręcznej. |
| 19.03.2026 | 4.21.2 | Strona Raporty zaktualizowana zgodnie z rzeczywistym interfejsem z 5 zakładkami i wszystkimi szczegółami wykresów. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |