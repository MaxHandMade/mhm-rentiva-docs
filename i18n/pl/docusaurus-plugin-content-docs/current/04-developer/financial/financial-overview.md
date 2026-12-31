---
id: financial-overview
title: "Przegląd systemu finansowego"
sidebar_label: "Przegląd finansów"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona podsumowuje rdzeń finansowy (Financial Core) MHM Rentiva, logikę obliczania prowizji oraz standardy bezpieczeństwa danych.
:::

# 💰 Przegląd systemu finansowego

System finansowy będący sercem MHM Rentiva opiera się na obliczeniach o wysokiej precyzji i strukturze danych umożliwiającej audyt. System rejestruje każdą transakcję zgodnie z podejściem **niezmiennej księgi (Immutable Ledger)**.

## 🏗️ Główne komponenty

Operacje finansowe są obsługiwane przez następujące silniki:

| Komponent | Zadanie |
| :--- | :--- |
| `CommissionResolver` | Silnik decyzyjny, który określa najodpowiedniejszą politykę prowizji dla rezerwacji. |
| `Ledger` | Usługa, która atomowo zapisuje wszystkie ruchy pieniężne w tabeli `wp_mhmrentiva_ledger`. |
| `PayoutService` | Warstwa, która oblicza zarobki sprzedawców i zarządza żądaniami wypłat. |
| `GovernanceService` | Kontroluje limity finansowe, mechanizmy kontroli ryzyka i autoryzacje. |
| `PolicyRepository` | Przechowuje wersjonowane polityki prowizji i umowy korporacyjne. |

---

## 🔄 Przepływ danych finansowych

Po zakończeniu rezerwacji system finansowy jest uruchamiany w następującej kolejności:

```mermaid
graph TD
    A[Booking Completed] --> B[CommissionResolver]
    B --> C{Policy Found?}
    C -- Yes --> D[Calculate Commission]
    D --> E[Ledger::record]
    E --> F[Financial Ledger Entry]
    F --> G[Update Vendor Balance]
    G --> H[Payout Request Can Be Created]
```

---

## 📉 Hierarchia ustalania prowizji (kolejność decyzji)

System określa, którą stawkę zastosować do rezerwacji, według następującej kolejności priorytetów:

1.  **Na podstawie pojazdu (Vehicle Override):** Jeśli w ustawieniach pojazdu zdefiniowano niestandardową stawkę prowizji, zostanie ona użyta.
2.  **Na podstawie sprzedawcy (Vendor Override):** Jeśli dla sprzedawcy istnieje indywidualna umowa, zostanie ona zastosowana.
3.  **System poziomów (Tier Discount):** W zależności od wyników sprzedawcy może zostać zastosowana obniżka lub podwyżka.
4.  **Polityka globalna (Global Policy):** Jeśli żadna reguła nie pasuje, stosowana jest domyślna stawka z globalnych ustawień systemu.

---

## 🛡️ Zasady bezpieczeństwa finansowego (niezmienniki)

- **Niezmienność:** Rekord w tabeli `ledger` nigdy nie jest usuwany ani modyfikowany operacją `UPDATE`. Błędne transakcje są korygowane za pomocą „zapisu kompensującego” (Offsetting Entry).
- **Operacje atomowe:** Obliczenie prowizji i zapis w księdze (Ledger) odbywają się jako jedna całość (transakcja atomowa).
- **Ścieżka audytu:** Każdy ruch finansowy jest oznaczany użytkownikiem, który go wykonał, oraz znacznikiem czasu.
- **Idempotentność:** Tworzenie zduplikowanych wpisów prowizji dla tej samej rezerwacji jest blokowane na poziomie aplikacji.

## Podsumowanie sekcji
- System finansowy działa zgodnie z zasadą **„najpierw księga” (Ledger-first)**.
- Decyzje są podejmowane hierarchicznie przez modułowy `CommissionResolver`.
- Wszystkie dane są przechowywane zgodnie z wymogami audytu finansowego.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano przegląd finansów, aby odzwierciedlał hierarchię v1.9 i architekturę księgi (Ledger). |
