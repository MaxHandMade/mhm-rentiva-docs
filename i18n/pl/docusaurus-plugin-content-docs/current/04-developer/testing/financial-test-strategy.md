---
id: financial-test-strategy
title: "Strategia testów finansowych i zapewnienie jakości"
sidebar_label: "Strategia testów finansowych"
sidebar_position: 1
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Krytyczne ostrzeżenie
Testy warstwy finansowej muszą przechodzić przy 100% pokryciu. Każde niepowodzenie powoduje zablokowanie całego systemu płatności.
:::

# 🛡️ Strategia testów finansowych

Warstwa finansowa MHM Rentiva korzysta z wielowarstwowej strategii testów, aby śledzić przepływ pieniędzy i zapobiegać błędnym transakcjom. Podstawowymi zasadami tej strategii są **niezmienność** (Immutability) i **atomowość** (Atomicity).

---

## 🏗️ Warstwy testów

### 1. Testy księgi (Ledger)
`LedgerTest.php` sprawdza, czy wpisów w księdze nigdy nie można usunąć ani zaktualizować.
- **Zasada:** dozwolone są wyłącznie operacje `INSERT`.
- **Weryfikacja:** kontrole salda ujemnego i spójności salda całkowitego (suma kontrolna).

### 2. Atomowość i regresja (`AtomicPayoutServiceTest`)
Zapewnia spójność systemu, gdy transakcja płatnicza zostanie przerwana (sytuacja wyścigu).
- **Scenariusz testowy:** po zerwaniu połączenia z bazą danych transakcja jest w całości wycofywana.
- **Idempotentność:** to samo żądanie płatności nie może zostać przetworzone dwukrotnie.

### 3. Izolacja najemców (`TenantIsolationTest`)
Sprawdza, czy dane transferów i płatności nigdy nie mieszają się między różnymi sprzedawcami (najemcami).
- **Kontrola:** dostęp `vendor_a` do danych księgi `vendor_b` jest zablokowany.

---

## 🔒 Testy wzmocnienia bezpieczeństwa (Forensic Hardening)

`ForensicHardeningTest.php` audytuje bezpieczeństwo danych zgodnie ze standardami informatyki śledczej:
- **Wykrywanie manipulacji:** wykrywanie wszelkich nieautoryzowanych modyfikacji historycznych wpisów.
- **Spójność audytu:** czy decyzje zarządcze są zgodne z logami śledczymi.

---

## 🧪 Testy zarządzania i zamrażania

Klasy `GovernanceFreezeTest.php` i `GovernanceAuthorizationTest.php` sprawdzają:
- **Zamrożenie:** natychmiastowe blokowanie żądań płatności od sprzedawcy wysokiego ryzyka.
- **Autoryzację:** czy nie naruszono zasady Maker-Checker (brak możliwości samodzielnego zatwierdzenia).

---

## 🔄 Diagram przepływu testów

```mermaid
graph TD
    A[Start Transaction] --> B{Atomic Lock?}
    B -- Yes --> C[Ledger Entry]
    B -- No --> D[Error & Rollback]
    C --> E{Governance Filter}
    E -- Approved --> F[Payout Executed]
    E -- Denied --> G[Ledger Reversal]
```

## Podsumowanie sekcji
- Wszystkie testy finansowe znajdują się w katalogu `tests/Core/Financial`.
- **Forensic Hardening** zachowuje wartość dowodową systemu w analizie śledczej.
- Testy regresji są uruchamiane automatycznie przed każdym wydaniem.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę zgodnie z testami Forensic Hardening i izolacji najemców. |
