---
id: financial-operations-runbook
title: "Podręcznik operacji finansowych (L1/L2)"
sidebar_label: "Podręcznik operacji"
sidebar_position: 1
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten przewodnik określa codzienne procedury oraz kroki interwencji w sytuacjach krytycznych dla zespołu operacji finansowych MHM Rentiva i administratorów systemu.
:::

# 📖 Podręcznik operacji finansowych

Operacje finansowe składają się z następujących po sobie kroków, których celem jest utrzymanie przepływów pieniężnych i integralności danych w systemie.

---

## 🕒 Codzienne uzgadnianie

Na początku każdego dnia roboczego należy wykonać następujące kontrole:
1. **Oczekujące wypłaty:** Sprawdź wiek oczekujących wniosków za pomocą `Payout List Table`. Oznacz do weryfikacji wszystkie wnioski starsze niż 48 godzin.
2. **Saldo księgi:** Sprawdź, czy łączne saldo debetowe/kredytowe w tabelach księgi (Ledger) jest zgodne z wartością `Net Balance` raportowaną przez system.
3. **Nieudane webhooki:** Przejrzyj tabelę `WebhookLog`, aby zidentyfikować nieudane powiadomienia o płatnościach.

---

## ⚖️ Operacje nadzorcze

Procedury interwencji w sytuacjach krytycznych za pośrednictwem `GovernanceService`:

### ❄️ Zamrożenie sprzedawcy
Gdy zostanie wykryta podejrzana aktywność:
- Wprowadź identyfikator sprzedawcy (Vendor ID) w panelu `Governance`.
- Aktywuj flagę **Zamrożenie**.
- Ta czynność wstrzymuje wszystkie oczekujące wypłaty sprzedawcy i uniemożliwia mu tworzenie nowych wniosków.

### 🔓 Cykl zatwierdzania wypłat (zasada czterech oczu, Maker-Checker)
- **Wykonujący (Maker):** Pracownik operacyjny weryfikuje wniosek i umieszcza go na liście.
- **Zatwierdzający (Checker):** Kierownik finansowy wykonuje akcję `Bulk Approve` po upewnieniu się, że pracownik operacyjny nie zatwierdził wypłaty na własne konto.

---

## 📝 Weryfikacja dziennika audytu

W przypadku jakiegokolwiek sporu finansowego:
1. Znajdź identyfikator transakcji w tabeli `mhmrentiva_ledger`.
2. Sprawdź, czy jest zgodny z wpisem audytu utworzonym przez `GovernanceService::log_decision()`.
3. Potwierdź integralność dowodową, sprawdzając spójność znaczników czasu i adresów IP.

---

## 🔄 Zarządzanie stornami

W przypadku błędnych lub zduplikowanych płatności:
- Użyj metody `Ledger::record_reversal()`, aby dodać nowy wpis „Storno” (Reversal).
- **Nigdy** nie usuwaj ani nie aktualizuj istniejącego wpisu w księdze (Ledger).

## Podsumowanie sekcji
- Uprawnienie „Usuń” nie istnieje na żadnym poziomie w krokach operacyjnych.
- Każda interwencja musi pozostawić wpis audytu.
- Codzienne uzgadnianie jest obowiązkowe dla kondycji finansowej systemu.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o kroki operacyjne dotyczące uzgadniania i nadzoru (Governance). |
