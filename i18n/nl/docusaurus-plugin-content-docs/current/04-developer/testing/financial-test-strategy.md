---
id: financial-test-strategy
title: "Financiële teststrategie en borging"
sidebar_label: "Financiële teststrategie"
sidebar_position: 1
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Kritieke waarschuwing
Tests in de financiële laag moeten slagen met 100% dekking. Elke mislukking zorgt ervoor dat het volledige betaalsysteem wordt vergrendeld.
:::

# 🛡️ Financiële teststrategie

De financiële laag van MHM Rentiva gebruikt een teststrategie met meerdere lagen om geldstromen te volgen en foutieve transacties te voorkomen. De kernprincipes van deze strategie zijn **onveranderlijkheid** (Immutability) en **atomiciteit** (Atomicity).

---

## 🏗️ Testlagen

### 1. Grootboektests
`LedgerTest.php` controleert dat grootboekrecords nooit verwijderd of bijgewerkt kunnen worden.
- **Regel:** Alleen `INSERT`-bewerkingen zijn toegestaan.
- **Verificatie:** Controles op negatief saldo en consistentie van het totaalsaldo (checksum).

### 2. Atomiciteit en regressie (`AtomicPayoutServiceTest`)
Zorgt ervoor dat het systeem consistent blijft wanneer een betaaltransactie wordt onderbroken (race condition).
- **Testscenario:** De transactie wordt volledig teruggedraaid wanneer de databaseverbinding wegvalt.
- **Idempotentie:** Hetzelfde betaalverzoek kan niet twee keer worden verwerkt.

### 3. Tenant-isolatie (`TenantIsolationTest`)
Controleert dat overdrachts- en betaalgegevens nooit worden vermengd tussen verschillende aanbieders (tenants).
- **Controle:** Toegang door `vendor_a` tot grootboekgegevens van `vendor_b` wordt geblokkeerd.

---

## 🔒 Beveiligingstests (Forensic Hardening)

`ForensicHardeningTest.php` controleert de gegevensbeveiliging volgens forensische normen:
- **Detectie van manipulatie:** Detectie van elke ongeautoriseerde wijziging van historische records.
- **Auditconsistentie:** Of governancebeslissingen overeenkomen met de forensische logs.

---

## 🧪 Governance- en bevriezingstests

De klassen `GovernanceFreezeTest.php` en `GovernanceAuthorizationTest.php` controleren:
- **Bevriezing:** Het direct blokkeren van betaalverzoeken van een aanbieder met een hoog risico.
- **Autorisatie:** Dat het Maker-Checker-principe (niet zelf kunnen goedkeuren) niet is geschonden.

---

## 🔄 Testflowdiagram

```mermaid
graph TD
    A[Start Transaction] --> B{Atomic Lock?}
    B -- Yes --> C[Ledger Entry]
    B -- No --> D[Error & Rollback]
    C --> E{Governance Filter}
    E -- Approved --> F[Payout Executed]
    E -- Denied --> G[Ledger Reversal]
```

## Samenvatting van de sectie
- Alle financiële tests staan in de map `tests/Core/Financial`.
- **Forensic Hardening** behoudt de forensische bewijswaarde van het systeem.
- Regressietests worden automatisch uitgevoerd vóór elke release.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt volgens de tests voor Forensic Hardening en Tenant-isolatie. |
