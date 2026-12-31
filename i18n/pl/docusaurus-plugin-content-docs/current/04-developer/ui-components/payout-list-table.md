---
id: payout-list-table
title: "Tabela listy wypłat (interfejs administratora)"
sidebar_label: "Tabela listy wypłat"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ten dokument opisuje możliwości techniczne i przebieg działania klasy `PayoutListTable`, która zarządza ekranem „Wnioski o wypłatę” w panelu administracyjnym.
:::

# 🧾 Tabela listy wypłat

`PayoutListTable` to główny komponent interfejsu administratora w warstwie zarządzania finansami MHM Rentiva. Zbudowany na klasie `WP_List_Table`, przedstawia złożone dane finansowe w czytelnej formie, umożliwiającej podejmowanie działań.

---

## 🏗️ Główne zadania

1.  **Widok analityczny:** Wyświetlanie w czasie rzeczywistym sald sprzedawców i wnioskowanych kwot wypłat.
2.  **Bezpieczne filtrowanie:** Wyświetlanie wyłącznie wniosków o wypłatę w prawidłowych stanach.
3.  **Zarządzanie transakcjami:** Zbiorcze zatwierdzanie i integracja eksportu do CSV.

---

## 📊 Struktura kolumn i źródła danych

Każda kolumna tabeli pobiera dane z innej warstwy bazy danych:

| Kolumna | Źródło danych | Opis |
| :--- | :--- | :--- |
| **Sprzedawca** | `WP_User` | Nazwa wyświetlana i ID sprzedawcy, który złożył wniosek. |
| **Kwota** | `post_meta` | Wnioskowana kwota wypłaty (sformatowana za pomocą `wc_price`). |
| **Saldo** | `Ledger` | Bieżące dostępne saldo sprzedawcy w tabeli Ledger. |
| **Status** | `post_status` | Status wniosku (Oczekujący, Zatwierdzony, Odrzucony). |
| **Data wniosku**| `post_date` | Data utworzenia wniosku (z normalizacją do GMT). |

---

## ⚡ Działania zbiorcze

### Zbiorcze zatwierdzanie
Administratorzy mogą zaznaczyć wiele wniosków i uruchomić centralny mechanizm zatwierdzania:
- **Metoda:** `process_bulk_approve()`
- **Jak to działa:** Wywołuje `GovernanceService::process_approval` dla każdego zaznaczonego ID.
- **Idempotentność:** Przetwarzane są tylko wnioski `pending`; już zatwierdzone są pomijane (ochrona przed podwójnym obciążeniem).

---

## 🔄 Statusy i kody kolorów

Tabela wizualizuje statusy transakcji za pomocą dynamicznych kolorów:
- 🟡 **Oczekujący:** Czeka na zatwierdzenie.
- 🔵 **Zatwierdzony:** Zatwierdzony (wydano polecenie płatności).
- 🟢 **Potwierdzony:** Sfinalizowany (zakończony po stronie banku/operatora płatności).
- 🔴 **Odrzucony / Nieudany:** Odrzucony lub wystąpił błąd.

## 🛡️ Bezpieczeństwo i autoryzacja

- **Uprawnienie:** Do wykonywania działań zbiorczych wymagane jest uprawnienie `mhmrentiva_approve_payout`.
- **Nonce:** Wszystkie działania zbiorcze przechodzą przez standardowe zabezpieczenia WP.
- **Ochrona idempotentności:** Wewnątrz `PayoutListTable` przed każdą operacją wykonywane jest sprawdzenie `post_status`, aby zapobiec podwójnemu przetwarzaniu na poziomie kodu.

## Podsumowanie sekcji
- `PayoutListTable` to wewnętrzne narzędzie administratora, które wyświetla księgę finansową.
- Dane są pobierane hybrydowo z `Ledger` i `post_meta`.
- Zbiorcze zatwierdzanie przechodzi przez filtr **GovernanceService**.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano klasę PayoutListTable o zbiorcze zatwierdzanie i integrację z księgą. |
