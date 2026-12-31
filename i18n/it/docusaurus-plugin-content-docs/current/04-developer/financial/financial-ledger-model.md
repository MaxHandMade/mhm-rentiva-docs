---
id: financial-ledger-model
title: "Modello dati del registro contabile (schema e logica)"
sidebar_label: "Modello del registro"
sidebar_position: 11
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive in dettaglio lo schema dati del registro contabile immutabile (Immutable Ledger), le regole di archiviazione e la logica finanziaria che costituiscono la base del sistema finanziario di MHM Rentiva.
:::

# 🧾 Modello dati del registro contabile

La tabella `wp_mhmrentiva_ledger` è l'archivio definitivo di tutti gli eventi finanziari. Questa tabella è **Append-Only** (solo aggiunta): le righe esistenti non vengono mai aggiornate né eliminate.

---

## 🏗️ Schema SQL (schema tecnico)

Di seguito è mostrata la struttura della tabella principale usata dal sistema. `DECIMAL(12,2)` viene usato per calcoli finanziari precisi.

```sql
CREATE TABLE wp_mhmrentiva_ledger (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    tenant_id BIGINT UNSIGNED NOT NULL DEFAULT 1,
    transaction_uuid CHAR(36) NOT NULL, -- Idempotency Key
    vendor_id BIGINT UNSIGNED NOT NULL,
    booking_id BIGINT UNSIGNED NULL,
    order_id BIGINT UNSIGNED NULL,
    type VARCHAR(30) NOT NULL,          -- Transaction Type
    amount DECIMAL(12,2) NOT NULL,      -- Net Impact Amount
    gross_amount DECIMAL(12,2) NULL,    -- WC Order Total
    status VARCHAR(30) NOT NULL,        -- 'pending', 'cleared', 'reserved', 'revoked', 'held'
    policy_id BIGINT UNSIGNED NULL,     -- Associated Policy ID
    policy_version_hash CHAR(64) NULL,  -- Policy Hash for Auditing
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY (transaction_uuid),      -- Duplicate Entry Prevention
    INDEX (vendor_id, status, created_at)
) ENGINE=InnoDB;
```

---

## 🔄 Tipi di transazione e impatto sul saldo

La colonna `type` determina in che modo la transazione influisce sul saldo del venditore:

| Tipo di transazione (`type`) | Impatto sul saldo | Descrizione |
| :--- | :--- | :--- |
| `commission_credit` | **Positivo (+)** | Guadagno da una vendita completata. |
| `commission_refund` | **Negativo (-)** | Registrazione di storno per un ordine rimborsato. |
| `payout_debit` | **Negativo (-)** | Pagamento al venditore eseguito con successo (uscita). |
| `payout_reversal` | **Positivo (+)** | Storno di un pagamento al venditore non riuscito/restituito. |

---

## 🛡️ Regole di dominio e sicurezza

### 1. Immutabilità
In base agli standard di revisione finanziaria, le operazioni `UPDATE` o `DELETE` su questa tabella sono severamente vietate. Se è necessaria una correzione, deve essere aggiunta una nuova registrazione di storno (Correzione/Rimborso) che neutralizzi l'errore.

### 2. UUID della transazione (idempotenza)
Ogni evento finanziario (pagamento di un ordine, approvazione di un pagamento al venditore) genera un UUID alla sua origine. Il vincolo `UNIQUE` a livello di database impedisce al sistema di elaborare due volte lo stesso evento a livello hardware.

### 3. Audit temporale
Tutte le transazioni vengono marcate in UTC tramite la colonna `created_at`. I campi `policy_id` e `policy_version_hash` permettono di verificare la politica di commissione attiva al momento della transazione anche a distanza di 2 anni.

---

## 📊 Logica di calcolo del saldo

Il saldo disponibile di un venditore si ottiene sommando le righe "cleared" e "reserved". Un credito `pending` non è ancora pagabile (un job lo rende disponibile 7 giorni dopo la sua registrazione), e un credito `held` (il cui ordine ha smesso di risultare pagato senza un rimborso completo) non viene conteggiato in alcun saldo, importo in sospeso, totale dei guadagni o pagamento al venditore finché un amministratore non lo sblocca:

```sql
SELECT SUM(amount) FROM wp_mhmrentiva_ledger 
WHERE vendor_id = %d AND status IN ('cleared', 'reserved');
```

## Riepilogo della sezione
- Il tipo di dato è sempre **DECIMAL** (Float è vietato).
- La struttura della tabella è **Append-Only** e **Tenant-Isolated** (isolata per tenant).
- Ogni registrazione ha un **UUID** univoco.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Corretti i valori di stato, incluso `held`, e la regola del saldo. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con lo schema LedgerMigration e la matrice di impatto sul saldo. |
