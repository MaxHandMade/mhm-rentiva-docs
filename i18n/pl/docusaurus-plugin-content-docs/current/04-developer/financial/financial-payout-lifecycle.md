---
id: financial-payout-lifecycle
title: "Cykl życia wypłaty (maszyna stanów)"
sidebar_label: "Cykl życia wypłaty"
sidebar_position: 12
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Wersje — Lite i Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje stany przepływu pracy, reguły przejść i zabezpieczenia, przez które przechodzi żądanie wypłaty od utworzenia do finalizacji.
:::

# 🔄 Cykl życia wypłaty

MHM Rentiva do zarządzania procesami wypłat używa ścisłej **maszyny stanów zatwierdzania** (Approval State Machine). Każde przejście zależy zarówno od oceny ryzyka wyliczonej przez system, jak i od decyzji człowieka (Maker-Checker).

---

## 🏗️ Stany

Każde żądanie wypłaty w systemie znajduje się w jednym z poniższych stanów:

| Stan | Kod | Opis |
| :--- | :--- | :--- |
| **Oczekuje** | `pending` | Żądanie zostało właśnie utworzone i czeka na analizę ryzyka. |
| **W trakcie weryfikacji** | `under_review` | Etap ręcznej weryfikacji żądań o średnim ryzyku. |
| **Zatwierdzono – etap 1** | `approved_stage_1` | Uzyskano zatwierdzenie pierwszego poziomu (weryfikacja zakończona). |
| **Zatwierdzono – etap 2** | `approved_stage_2` | Etap ostatecznego zatwierdzenia (finalizacja). |
| **Zablokowano czasowo** | `time_locked` | Zatwierdzono, ale trwa oczekiwanie w ramach „okresu karencji”. |
| **Zrealizowano** | `executed` | Wypłata została pomyślnie zrealizowana (księga zamknięta). |
| **Odrzucono** | `rejected` | Żądanie odrzucono, saldo wróciło do sprzedawcy. |

---

## 🌳 Diagram przejść między stanami

```mermaid
stateDiagram-v2
    [*] --> Pending
    
    Pending --> UnderReview: Medium Risk
    Pending --> ApprovedStage2: Low Risk (Fast Track)
    Pending --> Rejected: Failed Check
    
    UnderReview --> ApprovedStage1: Reviewer Approved
    UnderReview --> Rejected: Reviewer Denied
    
    ApprovedStage1 --> ApprovedStage2: Finalizer Approved
    
    ApprovedStage2 --> TimeLocked: Locked for Cooling
    
    TimeLocked --> Executed: Lock Expired / Bypassed
    TimeLocked --> Rejected: Fraud Detected During Lock
    
    Executed --> [*]
    Rejected --> [*]
```

---

## 🛡️ Reguły przejść

### 1. Rozdzielenie ról Maker-Checker
Osoba zatwierdzająca wypłatę (`Checker`) nie może być tą samą osobą, która ją zainicjowała lub przygotowała (`Maker`). Ta reguła jest wymuszana na poziomie kodu (`ApprovalStateMachine::validate_transition`), aby zapobiegać nadużyciom wewnętrznym.

### 2. Ścieżka przyspieszona (Fast-Track)
Żądania z oceną ryzyka **LOW** (niskie) mogą przejść bezpośrednio z `Pending` do `Approved Stage 2`, z pominięciem `Under Review`. To udogodnienie stosowane wobec zaufanych sprzedawców, aby zmniejszyć nakład pracy operacyjnej.

### 3. Aktualizacje atomowe
Przejścia między stanami są wykonywane w bazie danych w sposób **atomowy**. Zapytanie `UPDATE ... WHERE current_state = old_state` uniemożliwia dwóm administratorom jednoczesne działanie na tym samym żądaniu wypłaty (race condition).

---

## ⏳ Blokada czasowa i finalizacja
Gdy zostanie udzielone `Approved Stage 2`, saldo jest atomowo odejmowane w księdze jako `payout_debit`, ale fizyczna płatność nie jest jeszcze wysyłana. Środki czekają w statusie `Time Locked`. Po upływie okresu blokady system automatycznie przenosi wypłatę do stanu `Executed`.

## Podsumowanie sekcji
- Przejścia między stanami są ograniczone przez **ścisłą macierz**; dowolne przejścia nie są możliwe.
- **Maker-Checker** to podstawowy filar bezpieczeństwa systemu.
- **Blokada czasowa** (Time-Lock) daje możliwość użycia opcji „Przywróć” w przypadku błędnych transakcji.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o macierz stanów ApprovalStateMachine i logikę blokady czasowej (Time-Lock). |
