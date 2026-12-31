---
id: governance-controls
title: "Kontrole nadzoru i bezpieczeństwa"
sidebar_label: "Kontrole nadzoru"
sidebar_position: 7
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje analizę ryzyka, hierarchię zatwierdzania oraz mechanizmy audytu w finansowym procesie wypłat.
:::

# ⚖️ Kontrole nadzoru

`GovernanceService` to inteligentna warstwa nadzoru zaprojektowana w celu zapewnienia poprawności i bezpieczeństwa transakcji finansowych. Niezależnie od mechaniki finansowej odpowiada wyłącznie na pytanie: „Kto może zatwierdzić co i przy jakim ryzyku?”

## 🛡️ Podstawowe warstwy bezpieczeństwa

### 1. Kontrole zamrożenia
Przed zainicjowaniem jakiejkolwiek transakcji system przeprowadza dwuetapową kontrolę zamrożenia:
- **Zamrożenie globalne:** Jeśli ustawienie `mhmrentiva_global_payout_freeze` jest aktywne, wszystkie wypłaty zostają natychmiast wstrzymane.
- **Zamrożenie sprzedawcy:** Żądania od sprzedawców z metadanymi `_mhmrentiva_vendor_payout_freeze` są odrzucane.

### 2. Silnik ryzyka (deterministyczna analiza ryzyka)
System generuje ocenę ryzyka dla każdego żądania wypłaty na podstawie następujących kryteriów:
- **Staż sprzedawcy:** Nowsi sprzedawcy otrzymują wyższą ocenę ryzyka.
- **Wskaźnik anulowań:** Sprzedawcy z wysokim wskaźnikiem zwrotów środków/anulowań są oznaczani do weryfikacji.
- **Limit kwoty:** Wypłaty powyżej określonych progów są automatycznie oznaczane jako „Wysokie ryzyko”.

### 3. Maker-Checker (zasada podwójnego zatwierdzania)
Aby zapobiec nadużyciom wewnętrznym, żaden administrator nie może samodzielnie zatwierdzić wypłaty, którą zainicjował lub utworzył:
- **Maker:** Osoba, która utworzyła żądanie lub przeprowadziła wstępną weryfikację.
- **Checker:** Inna upoważniona osoba, która udziela ostatecznego zatwierdzenia.
- *Wyjątek:* Tylko starsi administratorzy z uprawnieniem `mhmrentiva_override_maker_checker` mogą pominąć tę zasadę (a działanie jest zapisywane w dzienniku śledczym).

---

## 🔄 Przepływ pracy nadzoru

```mermaid
graph TD
    A[Payout Request] --> B{Freeze Check}
    B -- Active --> Error[Transaction Rejected]
    B -- Inactive --> C[Risk Engine: Score Context]
    
    C --> D{Risk Level?}
    D -- High Risk --> E[Auto-Flag & Freeze]
    D -- Mid/Low --> F{Level 1 Approval}
    
    F --> G{Maker == Checker?}
    G -- Yes --> H{Bypass Capability?}
    H -- No --> Error
    H -- Yes --> I[Level 2 Final Approval]
    G -- No --> I
    
    I --> J[Time-Lock: Cooling Period]
    J --> K[Atomic Execute]
```

---

## 🏛️ Ścieżka audytu

Wszystkie decyzje nadzorcze są przechowywane w sposób **niezmienny** w tabeli `wp_mhmrentiva_payout_audit`:
- **Skrót IP:** Ślad IP osoby wykonującej działanie jest przechowywany jako SHA-256 w celu ochrony prywatności.
- **Stałe działań:** Zapisywane są działania takie jak `submit_payout`, `review_payout`, `finalize_payout`, `bypass_time_lock`.
- **Metadane JSON:** Bieżąca ocena ryzyka, stan przepływu pracy i szczegóły kontekstowe są dołączane do każdego zdarzenia.

---

## ⏳ Blokady czasowe
Zatwierdzone wypłaty o wysokiej wartości są umieszczane w fazie `STATE_TIME_LOCKED`. W tym okresie środki są zarezerwowane, ale nie są od razu wysyłane do kanału płatności (Webhook). Ten „okres karencji” jest ostatnią linią obrony umożliwiającą wycofanie błędnych lub podejrzanych transakcji.

## Podsumowanie sekcji
- Hierarchia bezpieczeństwa: **Zamrożenie > Silnik ryzyka > Maker-Checker > Blokada czasowa**.
- Wszystkie decyzje są trwale możliwe do prześledzenia w tabeli **payout_audit**.
- `GovernanceService` zapobiega nadużyciom procesu, a nie błędom finansowym.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała silnik ryzyka i strukturę Maker-Checker w GovernanceService. |
