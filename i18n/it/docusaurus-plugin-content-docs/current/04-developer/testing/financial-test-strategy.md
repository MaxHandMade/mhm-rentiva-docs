---
id: financial-test-strategy
title: "Strategia di test e garanzia finanziaria"
sidebar_label: "Strategia di test finanziari"
sidebar_position: 1
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Avviso critico
I test del livello finanziario devono essere superati con una copertura del 100%. Qualsiasi errore causa il blocco dell'intero sistema di pagamento.
:::

# 🛡️ Strategia di test finanziari

Il livello finanziario di MHM Rentiva utilizza una strategia di test multilivello per tracciare il denaro e prevenire transazioni errate. I principi fondamentali di questa strategia sono l'**immutabilità** e l'**atomicità**.

---

## 🏗️ Livelli di test

### 1. Test del registro contabile
`LedgerTest.php` verifica che i record del registro contabile non possano mai essere eliminati o aggiornati.
- **Regola:** sono consentite solo operazioni `INSERT`.
- **Verifica:** controlli sul saldo negativo e coerenza del saldo totale (checksum).

### 2. Atomicità e regressione (`AtomicPayoutServiceTest`)
Garantisce che il sistema rimanga coerente quando una transazione di pagamento viene interrotta (race condition).
- **Scenario di test:** la transazione viene completamente annullata (rollback) quando la connessione al database si interrompe.
- **Idempotenza:** la stessa richiesta di pagamento non può essere elaborata due volte.

### 3. Isolamento dei tenant (`TenantIsolationTest`)
Verifica che i dati di trasferimento e di pagamento non si mescolino mai tra venditori (tenant) diversi.
- **Controllo:** l'accesso da parte di `vendor_a` ai dati del registro contabile di `vendor_b` è bloccato.

---

## 🔒 Test di rafforzamento della sicurezza (Forensic Hardening)

`ForensicHardeningTest.php` verifica la sicurezza dei dati secondo standard forensi:
- **Rilevamento delle manomissioni:** rilevamento di qualsiasi modifica non autorizzata ai record storici.
- **Coerenza dell'audit:** verifica che le decisioni di governance corrispondano ai log forensi.

---

## 🧪 Test di governance e di congelamento

Le classi `GovernanceFreezeTest.php` e `GovernanceAuthorizationTest.php` verificano:
- **Congelamento:** il blocco immediato delle richieste di pagamento da parte di un venditore ad alto rischio.
- **Autorizzazione:** che il principio Maker-Checker (impossibilità di autoapprovazione) non sia stato violato.

---

## 🔄 Diagramma del flusso di test

```mermaid
graph TD
    A[Start Transaction] --> B{Atomic Lock?}
    B -- Yes --> C[Ledger Entry]
    B -- No --> D[Error & Rollback]
    C --> E{Governance Filter}
    E -- Approved --> F[Payout Executed]
    E -- Denied --> G[Ledger Reversal]
```

## Riepilogo della sezione
- Tutti i test finanziari si trovano nella directory `tests/Core/Financial`.
- Il **Forensic Hardening** preserva il valore probatorio forense del sistema.
- I test di regressione vengono eseguiti automaticamente prima di ogni release.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata in base ai test di Forensic Hardening e di isolamento dei tenant. |
