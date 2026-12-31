---
id: financial-commission-policy
title: "System prowizji i zasad"
sidebar_label: "Prowizje i zasady"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje, w jaki sposób ustalane są stawki prowizji, jak działają wersjonowane zasady (`PolicyService`) oraz jak funkcjonują zachęty za wyniki (`TierService`).
:::

# 🏷️ System prowizji i zasad

MHM Rentiva korzysta z wielopoziomowej, deterministycznej **hierarchii ustalania prowizji** do obliczania stawek prowizji. System obsługuje zarówno reguły globalne, jak i indywidualne umowy handlowe (nadpisania).

## 📉 Hierarchia ustalania

`CommissionResolver` określa, która stawka ma zastosowanie do rezerwacji, poprzez 4-poziomowe sprawdzenie — od najbardziej szczegółowego do najbardziej ogólnego:

| Priorytet | Poziom | Meta / źródło | Opis |
| :--- | :--- | :--- | :--- |
| **1** | **Nadpisanie dla pojazdu** | `_mhmrentiva_vendor_commission_rate` | Jeśli do samego pojazdu przypisano określoną stawkę, ma ona najwyższy priorytet. |
| **2** | **Nadpisanie dla sprzedawcy** | `_mhmrentiva_vendor_commission_rate` | Jeśli określoną stawkę przypisano użytkownikowi-sprzedawcy (i nie istnieje nadpisanie dla pojazdu), ma ona zastosowanie. |
| **3** | **Zachęta poziomu** | `TierService` | Na podstawie wyników sprzedawcy z ostatnich 30 dni do stawki globalnej stosowany jest dodatkowy rabat. |
| **4** | **Zasada globalna** | `CommissionPolicy` | Jeśli żadna inna reguła nie pasuje, stosowana jest domyślna stawka zasady systemowej. |

---

## 🌳 Drzewo decyzyjne ustalania prowizji

```mermaid
graph TD
    Start[Commission Calculation Started] --> V{Vehicle Override exists?}
    V -- Yes --> VR[Rate = Vehicle Rate]
    V -- No --> Vend{Vendor Override exists?}
    
    Vend -- Yes --> VendR[Rate = Vendor Rate]
    Vend -- No --> Tier{Eligible for Tier System?}
    
    Tier -- Yes --> TierR[Rate = Policy - Tier Discount]
    Tier -- No --> GP[Rate = Global Policy Rate]
    
    VR --> Result[CommissionResult]
    VendR --> Result
    TierR --> Result
    GP --> Result
```

---

## 📜 Wersjonowanie zasad i audyt

Każda stawka prowizji w systemie jest powiązana z obiektem **zasady** (`MHMRentiva\Core\Financial\CommissionPolicy`).

- **Niezmienny hash:** Przy każdej zmianie zasady generowany jest unikalny `version_hash`.
- **Spójność audytu:** Podczas tworzenia wpisu w księdze (Ledger) na rekordzie zapisywane są bieżące `policy_id` i `version_hash`. Dzięki temu nawet po 2 latach można udowodnić, dlaczego zastosowano daną stawkę.
- **Ustalanie na podstawie czasu:** Metoda `PolicyService::resolve_policy_at()` odnajduje zasadę, która obowiązywała w chwili utworzenia rezerwacji. Zmiany wprowadzane wstecz nie naruszają starych rekordów.

---

## 💎 System poziomów i zachęt

`TierService` ma na celu nagradzanie sprzedawców o dużej wartości sprzedaży:
- **Sprawdzenie przychodu netto:** Obliczane na podstawie salda „Rozliczono” z ostatnich 30 dni.
- **Rabat dodatkowy:** Rabat poziomu jest stosowany wyłącznie do **zasady globalnej**. Sprzedawcy z indywidualną umową (nadpisaniem) nie mogą dodatkowo korzystać z rabatu poziomu.

## Podsumowanie sekcji
- Kolejność ustalania: **Pojazd > Sprzedawca > Poziom > Globalna**.
- Wszystkie decyzje opierają się na **deterministycznych** i **wersjonowanych** zasadach.
- Przy każdym obliczeniu zapisywana jest migawka zasady na potrzeby audytu finansowego.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o 4-poziomową hierarchię i logikę rabatu poziomu. |
