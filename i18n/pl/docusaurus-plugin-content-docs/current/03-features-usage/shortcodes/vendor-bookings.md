---
title: "Lista rezerwacji sprzedawcy"
description: "Przewodnik i dokumentacja techniczna shortcode’u skrzynki rezerwacji po stronie sprzedawcy — wyświetla każdą rezerwację złożoną na pojazdy bieżącego sprzedawcy."
sidebar_position: 28
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje shortcode `[rentiva_vendor_bookings]` — skrzynkę po stronie sprzedawcy, która wyświetla każdą rezerwację złożoną przez klientów na pojazdy bieżącego sprzedawcy. Nie jest przeznaczony do umieszczania publicznie; panel sprzedawcy ma własną kartę rezerwacji.
:::

# 📥 Rezerwacje sprzedawcy (skrzynka panelu sprzedawcy)

## Spis treści
- Czym jest ten shortcode
- Uwierzytelnianie i kontrola roli
- Użycie na stronie
- Opis atrybutów
- Stany puste
- Miejsce w panelu sprzedawcy

## Czym jest ten shortcode

`[rentiva_vendor_bookings]` to **widżet panelu dostępny tylko dla sprzedawców**. Bieżący zalogowany użytkownik musi mieć rolę `rentiva_vendor`; w przeciwnym razie shortcode zwraca pusty ciąg. Wynikiem jest lista wpisów `mhmrentiva_booking`, których powiązany pojazd ma `post_author` zgodne z bieżącym użytkownikiem — innymi słowy każda rezerwacja złożona przez klienta na samochód należący do tego sprzedawcy.

To **nie jest** lista „moje rezerwacje” po stronie klienta (do tego służy `[rentiva_my_bookings]`). Klienckie „moje rezerwacje” odczytuje rezerwacje, które **złożył bieżący użytkownik**; rezerwacje sprzedawcy odczytują rezerwacje dotyczące **floty należącej do bieżącego użytkownika**. Są to celowo osobne shortcode’y, ponieważ zapytania po stronie sprzedawcy muszą też pokazywać tożsamość klienta, podczas gdy zapytania po stronie klienta pokazują pojazd i sprzedawcę.

Panel sprzedawcy już z niego nie korzysta (zobacz niżej). Jeśli tworzysz własną stronę sprzedawcy, możesz w razie potrzeby umieścić ten shortcode na stronie dostępnej w ramach Pro.

## Uwierzytelnianie i kontrola roli

Wynik chronią dwie warstwy:

1. **Wymagane uwierzytelnienie.** `requires_auth = true` w rejestrze — niezalogowani odwiedzający widzą komunikat „Auth error” przez filtr `mhmrentiva_shortcode_auth_error` (domyślnie: „Zaloguj się, aby zobaczyć tę treść.”).
2. **Wymagana rola.** Handler kończy działanie z `error => 'not_vendor'`, gdy bieżący użytkownik nie ma roli `rentiva_vendor`. W tej gałęzi szablon nic nie wyświetla.

Kontrola Pro jest **dziedziczona ze strony** — typowym miejscem jest strona dla sprzedawców, która wymaga funkcji Pro `vendor_marketplace`. Sprzedawcy w wersji Lite w ogóle nie mają dostępu do strony panelu.

## Użycie na stronie

```shortcode
[rentiva_vendor_bookings]
```

Shortcode odczytuje tylko jeden atrybut, `limit`:

```shortcode
[rentiva_vendor_bookings limit="10"]
```

Ścieżka zapytania:

1. Pobierz wszystkie identyfikatory `mhmrentiva_vehicle` należące do bieżącego sprzedawcy (`post_author = $user_id`, `post_status` w `[publish, pending]`).
2. Wykonaj zapytanie `mhmrentiva_booking` łączące je z tymi identyfikatorami pojazdów przez metadane `_mhmrentiva_vehicle_id`.
3. Wyświetl wynikową listę z tożsamością klienta, pojazdem, datami i statusem.

Paginacja odbywa się po stronie serwera i odczytuje `?paged=N` z żądania.

## Opis atrybutów

| Atrybut | Domyślnie | Typ | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Liczba rezerwacji wyświetlanych na stronie. |

## Stany puste

| Stan | Wyświetlanie |
| :--- | :--- |
| Sprzedawca bez żadnych pojazdów | Pusta lista ze wskazówką „brak floty” |
| Sprzedawca z pojazdami, ale bez rezerwacji | Pusta lista ze wskazówką „brak rezerwacji” |
| Użytkownik niebędący sprzedawcą | Pusty ciąg (bez komunikatu) |
| Niezalogowany użytkownik | Komunikat o błędzie uwierzytelnienia (filtrowany przez `mhmrentiva_shortcode_auth_error`) |

## Miejsce w panelu sprzedawcy

Panel sprzedawcy nie buduje już swojej karty **Rezerwacje** z tego shortcode’u: panel ma własną kartę rezerwacji (Wszystkie, Nadchodzące, Przeszłe, Anulowane, strona **Szczegóły** dla każdej rezerwacji), opisaną w [Zarządzanie sprzedawcami](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` pozostaje dostępny jako prosta lista dla własnej strony dla zalogowanych sprzedawców.

Odpowiednikiem po stronie klienta jest `[rentiva_my_bookings]` ([dokumentacja](./my-bookings)) — tamten działa na metadanych `_mhmrentiva_customer_user_id`, ten na autorze pojazdu.

## Zobacz także

- [Shortcode księgi sprzedawcy](./vendor-ledger) — lista transakcji finansowych sprzedawcy
- [Formularz zgłoszeniowy sprzedawcy](./vendor-apply) — wdrażanie
- [Publiczny profil sprzedawcy](./vendor-profile) — publiczna strona budująca zaufanie
- [Shortcode „moje rezerwacje” klienta](./my-bookings) — odpowiednik po stronie klienta (inna ścieżka zapytania)
- [Wdrażanie sprzedawców](/docs/vendor/onboarding) — przewodnik operacyjny
