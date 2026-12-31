---
id: payouts-ledger
title: "Wypłaty i księga rozliczeń"
sidebar_label: "Wypłaty i księga"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite z WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup wersję Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
MHM Rentiva korzysta z silnika finansowego o nazwie „Model B” — niezmiennego i zawsze możliwego do audytu. Ten dokument wyjaśnia, jak obliczane są zarobki sprzedawców i jak procesy wypłat są obsługiwane atomowo.
:::

# 💳 Silnik finansowy i cykl wypłat

System oblicza salda sprzedawców za pomocą księgi rozliczeń, do której wpisy są tylko dopisywane, a nie dynamicznego pola salda.

---

## 🏗️ 1. Struktura księgi rozliczeń Model B

Księga rozliczeń jest jedynym źródłem prawdy dla wszystkich danych finansowych w systemie.

### Zasada niezmienności
- **Zakaz aktualizacji/usuwania:** Żadnego wiersza księgi nie można zaktualizować ani usunąć.
- **Wpisy korygujące:** Błędną transakcję można skorygować wyłącznie wpisem stornującym.
- **Izolacja SaaS:** Każdy wpis jest powiązany z `tenant_id`.

### Typy wpisów
| Typ | Kierunek | Opis |
|---|---|---|
| `commission_credit` | `+` | Zarobek z jednego opłaconego zamówienia rezerwacji, zapisywany, gdy zamówienie ma status W trakcie realizacji (płatność przy dostawie: Zrealizowane). |
| `payout_debit` | `−` | Zmniejszenie salda w wyniku zatwierdzonego wniosku o wypłatę. |
| `refund` | `−` | Zwrot środków z anulowanej rezerwacji. |

### Kto otrzymuje uznanie i jak działają zwroty środków

- **Uznanie otrzymuje właściciel pojazdu.** Uznanie z tytułu prowizji jest zapisywane na rzecz sprzedawcy, który jest właścicielem wynajętego pojazdu, niezależnie od tego, kto utworzył rezerwację (klient przy finalizacji zamówienia czy administrator wprowadzający ją ręcznie). Kwota **Oczekujące (w rozliczeniu)** oraz **Rezerwacje, ostatnie 30 dni** w panelu sprzedawcy uwzględniają rezerwacje pojazdów tego sprzedawcy.
- **Twoja własna flota nie tworzy wierszy.** Pojazd należący do witryny, a nie do sprzedawcy, nie tworzy żadnego wiersza w księdze.
- **Zwrot środków odwraca uznanie, którego dotyczy.** Zwrot środków jest potrącany sprzedawcy, którego uznanie odwraca, według stawki prowizji tego uznania, nawet jeśli pojazd później zmienił właściciela.
- **Brak uznania, brak obciążenia.** Zwrot środków dla zamówienia, które nigdy nie zostało opłacone (na przykład przelew bankowy zwrócony, gdy był jeszcze przetwarzany), niczego nie zapisuje, a sprzedawca nie zostaje obciążony. Jeśli zamówienie zostanie opłacone później, uznanie i zwrot środków są zapisywane razem, według stawki prowizji uznania; zamówienie opłacane przelewem bankowym, zwrócone w całości przed opłaceniem, nie pozostawia niczego na koncie sprzedawcy.
- **Odznaka w profilu sprzedawcy** jest aktualizowana po zakończeniu wynajmu.
- **Wygasła licencja:** dopóki wersja Pro jest aktywna, księga jest nadal zapisywana, również gdy licencja wygasła lub jest odnawiana. Wypłaty czekają na licencję.

### Status uznania

| Status | Znaczenie |
|---|---|
| `pending` | Właśnie zapisane. Wyświetlane jako **Oczekujące (w rozliczeniu)** w panelu sprzedawcy; jeszcze nie do wypłaty. |
| `cleared` | Zadanie uruchamiane co godzinę rozlicza uznanie 7 dni po jego zapisaniu. Do **Dostępne saldo** wliczają się tylko rozliczone uznania. |
| `held` | Zamówienie przestało być opłacone bez pełnego zwrotu środków (zamówienie z płatnością przy dostawie cofnięte ze statusu Zrealizowane do W trakcie realizacji jest traktowane jako nieopłacone). Nie wlicza się ono do żadnego salda, kwoty oczekującej, sumy zarobków ani wypłaty; panel sprzedawcy pokazuje **Wstrzymane**. Możesz je zwolnić lub zwrócić środki za zamówienie w WooCommerce (pełny zwrot środków zwalnia je automatycznie). |

Zobacz [Zarządzanie sprzedawcami](/docs/vendor/vendor-management#commission-and-the-remainder), aby dowiedzieć się, kiedy zapisywane jest uznanie i jak działa powiadomienie.

:::info Zmiana w Pro 6.5.0
Przed wersją 6.5.0 prowizja mogła być uznawana na rzecz klienta, który dokonał rezerwacji, a zwrot środków za własny pojazd witryny mógł obciążyć klienta. Wiersze zapisane przed aktualizacją nie są korygowane.
:::

W panelu sprzedawcy każdy wpis księgi pokazuje swój status za pomocą przetłumaczonej nazwy i koloru, a nie surowego angielskiego słowa: wstrzymany wpis ma etykietę **Wstrzymane** (od Pro 6.8.1).

---

## ⚛️ 2. Atomowy proces wypłaty (`AtomicPayoutService`)

Zatwierdzanie wypłat odbywa się w ramach **transakcji** na poziomie bazy danych. Dzięki temu cały proces jest wycofywany, jeśli którykolwiek krok się nie powiedzie.

### Kroki procesu:
1. **Kontrola wstępna:** Weryfikacja salda i statusu (poza transakcją).
2. **START TRANSACTION:** Rozpoczęcie blokady w bazie danych.
3. **Ochrona współbieżności:** `post_status` jest ponownie odczytywany z bazy danych (zapobieganie wyścigom).
4. **Zapis w księdze:** Tworzony jest wpis `payout_pending_debit`.
5. **Aktualizacja CPT:** Wpis wypłaty otrzymuje status `publish`.
6. **COMMIT:** Jeśli wszystko się powiedzie, wszystkie operacje zostają utrwalone.

---

## 🛡️ 3. Warstwy zapobiegania podwójnemu wydatkowaniu

Istnieją cztery warstwy ochrony przed ryzykiem podwójnego wydatkowania:

| Warstwa | Mechanizm | Poziom |
|---|---|---|
| **L1: Aplikacja** | Sprawdzenie `vendor_has_pending_payout()`. | PHP / AJAX |
| **L2: Saldo** | Walidacja `Ledger::get_balance() >= amount`. | Logika domenowa |
| **L3: Transakcja** | Blokada wiersza InnoDB i ochrona statusu przy współbieżności. | Baza danych |
| **L4: Idempotentność** | Unikalny UUID w formacie `payout_{id}`. | Unikalny klucz w bazie danych |

---

## ⚙️ 4. Techniczna dokumentacja API

### Zapytanie o saldo
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Tworzenie wniosku o wypłatę
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Powiadomienia i hooki

| Hook | Wyzwalacz | Odbiorca |
|---|---|---|
| `mhmrentiva_payout_approved` | Gdy wypłata zostanie atomowo zatwierdzona. | Sprzedawca |
| `mhmrentiva_payout_rejected` | Gdy wypłata zostanie odrzucona przez administratora. | Sprzedawca |

## Podsumowanie sekcji
- Tabela księgi rozliczeń korzysta z architektury `APPEND-ONLY`.
- `AtomicPayoutService` gwarantuje spójność bazy danych dzięki transakcjom.
- Zapobieganie podwójnemu wydatkowaniu (idempotentność) jest egzekwowane na poziomie UUID.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | Księga sprzedawcy pokazuje każdy status pod przetłumaczoną nazwą; wstrzymany wpis ma etykietę **Wstrzymane**. |
| 03.12.2026 | Pro 6.7.2 | Księga zapisywana przy wygasłej licencji; płatność przy dostawie cofnięta do statusu W trakcie realizacji jest wstrzymywana. |
| 01.12.2026 | Pro 6.7.0 | Uznanie zapisywane dla każdego opłaconego zamówienia w statusie W trakcie realizacji; opisano status `held`. |
| 18.11.2026 | Pro 6.5.0 | Opisano uznawanie prowizji na rzecz właściciela pojazdu, zwroty środków względem pierwotnego uznania oraz brak wierszy dla własnej floty witryny. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły silnika Model B, transakcji atomowych i izolacji SaaS. |
