---
title: "Rejestr finansowy sprzedawcy"
description: "Przewodnik i dokumentacja techniczna shortcode’u rejestru finansowego po stronie sprzedawcy — historia transakcji z podziałem na strony i filtrowaniem."
sidebar_position: 29
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje shortcode `[rentiva_vendor_ledger]` — rejestr finansowy po stronie sprzedawcy, który wyświetla każdą transakcję (uznania z prowizji od rezerwacji, zwroty środków, wypłaty) na koncie bieżącego sprzedawcy. Nie jest przeznaczony do umieszczania publicznie; panel sprzedawcy ma własną kartę **Zarobki i wypłaty**.
:::

# 📊 Rejestr sprzedawcy (transakcje finansowe)

## Spis treści
- Czym jest ten shortcode
- Uwierzytelnianie i weryfikacja roli
- Wyświetlane rodzaje transakcji
- Użycie na froncie (filtry w adresie URL)
- Podział na strony
- Stany puste
- Miejsce w panelu sprzedawcy

## Czym jest ten shortcode

`[rentiva_vendor_ledger]` wyświetla historię transakcji finansowych sprzedawcy — uznania naliczone za każdą rezerwację, cofnięte zwroty środków i zrealizowane wypłaty — w oparciu o centralną usługę `Ledger`. Każdy wiersz pokazuje typ transakcji, powiązaną rezerwację (jeśli dotyczy), kwotę (sformatowaną zgodnie z ustawieniami waluty WooCommerce) oraz znacznik czasu. Kolumna **Status** jest wyświetlana w języku witryny.

To **przejrzysty zapis** stojący za kwotą zarobków sprzedawcy na kokpicie. Gdy klient zarezerwuje i opłaci jeden z pojazdów sprzedawcy, wpis uznania pojawia się tu automatycznie; uznanie zawsze trafia do sprzedawcy, który jest właścicielem pojazdu. Gdy administrator zrealizuje wypłatę, pojawia się tu odpowiedni wpis obciążenia. Gdy dla rezerwacji zostanie wykonany zwrot środków, wpis odwrotny jest zapisywany na koncie sprzedawcy, którego uznanie cofa, dzięki czemu rejestr nigdy nie traci równowagi. Zwrot środków dla zamówienia, które nigdy nie zostało opłacone, nie zapisuje niczego, dopóki zamówienie nie zostanie opłacone (wtedy uznanie i zwrot środków są zapisywane razem), a własne pojazdy witryny nie zapisują żadnych wierszy.

## Uwierzytelnianie i weryfikacja roli

Shortcode wykonuje dwie kontrole:

1. `is_user_logged_in()` — anonimowi odwiedzający otrzymują pusty ciąg znaków.
2. Bieżący użytkownik musi mieć rolę `rentiva_vendor` — użytkownicy niebędący sprzedawcami widzą komunikat „Odmowa dostępu. Tylko sprzedawcy mogą przeglądać rejestr finansowy.”.

Wymóg wersji Pro jest **dziedziczony ze strony** — typowym miejscem jest strona dla sprzedawców, która wymaga funkcji Pro `vendor_marketplace`.

## Wyświetlane rodzaje transakcji

| Rodzaj | Źródło | Kierunek |
| :--- | :--- | :--- |
| Prowizja od rezerwacji | Zapisywana dla każdego opłaconego zamówienia rezerwacji (zaliczka, pozostała kwota, zmiana ceny), gdy zamówienie ma status „W trakcie realizacji” (płatność za pobraniem: „Zrealizowane”), na rzecz właściciela wynajętego pojazdu. Uznanie, którego zamówienie przestaje być opłacone, ma status **Wstrzymane** i nie jest nigdzie uwzględniane, dopóki go nie zwolnisz | Uznanie (+) |
| Zwrot środków | Zapisywany, gdy dla zamówienia zostanie wykonany zwrot środków, względem uznania, które cofa | Obciążenie (−) |
| Wypłata | Realizacja wypłaty przez administratora zapisuje wpis przez `Ledger::debit()` | Obciążenie (−) |
| Korekta ręczna | Ręczne wpisy w rejestrze dodawane przez administratora (rzadko) | Oba |

Bieżące saldo wyświetlane na kokpicie sprzedawcy to `SUM(credits) - SUM(debits)` z rejestru sprzedawcy.

## Użycie na froncie

```shortcode
[rentiva_vendor_ledger]
```

Brak atrybutów shortcode’u — zamiast tego shortcode odczytuje filtry z ciągu zapytania w adresie URL, dzięki czemu każdą kombinację filtrów można udostępnić, dodać do zakładek lub podlinkować z kontrolki podziału na strony sprzedawcy:

| Parametr zapytania | Cel |
| :--- | :--- |
| `paged` | Numer strony (po stronie serwera, domyślnie 1) |
| Inne argumenty filtrów | Typ, zakres dat, ID rezerwacji — obsługiwane wewnątrz `Ledger::query()` |

Shortcode weryfikuje każdy parametr zapytania za pomocą dedykowanych funkcji pomocniczych `get_query_int()` / `get_query_string()`; w bloku dokumentacji znajduje się uwaga „complex shortcode wrappers limiting inputs securely via GET processing.”

## Podział na strony

Po stronie serwera. Domyślny rozmiar strony to **15 wpisów**; `?paged=N` przechodzi dalej. Kontrolka podziału na strony na dole wyświetlonej siatki przenosi wszystkie aktywne filtry z adresu URL, więc przejście na stronę 2 zachowuje zakres dat lub filtr typu zastosowany przez użytkownika na stronie 1.

## Stany puste

| Stan | Wyświetlana treść |
| :--- | :--- |
| Sprzedawca bez żadnych transakcji | Komunikat zastępczy „Brak transakcji” (np. zupełnie nowy sprzedawca) |
| Filtr wyklucza wszystkie wiersze | „Żadne transakcje nie pasują do tych filtrów” z linkiem „Wyczyść filtry” |
| Użytkownik niebędący sprzedawcą | Komunikat „Odmowa dostępu. Tylko sprzedawcy mogą przeglądać rejestr finansowy.” |
| Wylogowany użytkownik | Pusty ciąg znaków (bez komunikatu) |

## Miejsce w panelu sprzedawcy

Panel sprzedawcy nie buduje już swojego ekranu finansowego z tego shortcode’u: jego karta **Zarobki i wypłaty** zawiera karty salda, formularz wniosku o wypłatę, historię wypłat z potwierdzeniami oraz ruchy na koncie, opisane w [Zarządzanie sprzedawcami](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` pozostaje dostępny jako zwykła lista transakcji na niestandardowej stronie sprzedawcy.

Odpowiednikiem historii transakcji po stronie klienta jest `[rentiva_payment_history]` ([dokumentacja](./payment-history)), który pokazuje płatności klienta, a nie zarobki sprzedawcy.

## Powiązana architektura

- **Usługa `Ledger`** (`MHMRentiva\Core\Financial\Ledger`) — jedyne źródło prawdy o transakcjach sprzedawców. Wszystkie zapisy w rejestrze przechodzą przez tę klasę, więc bieżące saldo nigdy się nie rozjeżdża.
- **`CommissionBridge`** — nasłuchuje zdarzeń płatności, realizacji i zwrotu środków w WooCommerce i zapisuje uznania oraz wpisy zwrotu środków w przeciwnym kierunku, dzięki czemu ścieżka audytu pozostaje dwukierunkowa.

## Zobacz także

- [Shortcode rezerwacji sprzedawcy](./vendor-bookings) — skrzynka rezerwacji po stronie sprzedawcy
- [Shortcode historii płatności klienta](./payment-history) — odpowiednik po stronie klienta
- [Wdrażanie sprzedawców](/docs/vendor/onboarding) — przewodnik operacyjny
- [Dokumentacja rejestru wypłat](/docs/vendor/payouts-ledger) — proces wypłat po stronie administratora + model księgowy


## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Kolumna Status jest tłumaczona. |
| 01.12.2026 | Pro 6.7.0 | Prowizja zapisywana dla każdego opłaconego zamówienia przy statusie „W trakcie realizacji”; wstrzymane uznania; shortcode nie jest już częścią panelu sprzedawcy. |
| 18.11.2026 | Pro 6.5.0 | Uznanie trafia do właściciela wynajętego pojazdu; zwroty środków podążają za pierwotnym uznaniem; poprawiono źródła. |