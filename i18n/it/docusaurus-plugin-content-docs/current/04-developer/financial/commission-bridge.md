---
id: commission-bridge
title: "Bridge commissioni WooCommerce"
sidebar_label: "Bridge commissioni"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive come il componente `CommissionBridge` gestisce il flusso di dati tra gli ordini WooCommerce e il nucleo finanziario di MHM Rentiva (Ledger).
:::

# 🌉 Bridge commissioni WooCommerce

`CommissionBridge` funge da traduttore tra il livello e-commerce (WooCommerce) e il livello di registrazione finanziaria (Ledger). Ascolta gli eventi degli ordini e li converte in voci finanziarie del Ledger.

## 🚀 Eventi di attivazione (hook)

Il bridge funziona monitorando i seguenti eventi critici di WooCommerce:

- **`woocommerce_payment_complete`**: attivato quando il pagamento viene completato con successo.
- **`woocommerce_order_status_processing`**: attivato quando un ordine passa a In lavorazione. La commissione viene scritta qui, non appena il denaro è disponibile.
- **`woocommerce_order_status_completed`**: attivato quando un ordine viene contrassegnato come completato, manualmente o automaticamente.
- **`woocommerce_order_status_changed`**: usato per trattenere un credito quando un ordine pagato smette di risultare pagato.
- **`woocommerce_order_refunded`**: usato per creare una voce di storno per le operazioni di rimborso.

### Quando viene scritta la commissione

Viene scritto un credito per **ogni ordine pagato** di una prenotazione su un veicolo di un venditore (acconto, saldo, variazione di prezzo), ciascuno con il proprio UUID, quando l'ordine è In lavorazione, Completato o Rimborsato. I metodi di pagamento elencati nel filtro `mhmrentiva_pro_unpaid_processing_methods` (predefinito `array( 'cod' )`, pagamento alla consegna) raggiungono lo stato In lavorazione prima che il denaro venga incassato, quindi la loro commissione viene scritta solo quando l'ordine è **Completato**.

### Crediti trattenuti

Se un ordine pagato passa a `cancelled`, `on-hold`, `pending` o `failed` senza un rimborso completo, non viene scritta alcuna riga di storno. Lo stato del credito nel ledger diventa `held`, che non viene conteggiato da alcun saldo, importo in sospeso, totale dei guadagni o pagamento al venditore, e che il processo di maturazione salta. Un avviso per l'amministratore (**Rilascia la commissione**, **Rimborsa l'ordine**, **Apri l'ordine**) ne decide l'esito; un rimborso completo tramite WooCommerce rilascia la trattenuta non appena le relative righe di rimborso annullano il credito. Un ordine che contiene una prenotazione pagata online insieme ad altri articoli non può essere attribuito: non viene scritto alcun credito e l'avviso offre **Chiudi senza commissione**.

---

## 🔄 Flusso di elaborazione finanziaria

Quando un ordine viene pagato, il sistema segue questi passaggi:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Funzionalità e logica principali

### 1. Idempotenza (prevenzione delle voci duplicate)
Per ogni voce viene generato un **UUID** univoco nel formato `pay_cmp_{order_id}_{booking_id}`. Anche se WooCommerce attiva lo stesso evento più volte, la classe `Ledger` impedisce le voci duplicate grazie a questo UUID.

### 2. Gestione di rimborsi e voci di storno
Quando un ordine viene rimborsato (`on_order_refunded`), invece di eliminare la voce esistente, il sistema crea una nuova **voce di rimborso** con valori opposti (saldo `-`). Questo è necessario per l'integrità della traccia di audit finanziario.

### 3. Sincronizzazione delle metriche
Non appena una voce finanziaria viene scritta nel Ledger, viene attivato `MetricCacheManager` in modo che i grafici delle prestazioni per venditore e per veicolo vengano aggiornati immediatamente.

---

## 📋 Mappatura dei dati

| Campo WooCommerce | Campo Ledger | Descrizione |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Indica che l'origine è un ordine WC. |
| `order_total` | `gross_amount` | Importo totale tasse incluse. |
| `currency` | `currency` | Valuta dell'ordine. |
| `_mhmrentiva_booking_id` | `reference_id` | Riferimento della prenotazione MHM Rentiva. |

## Riepilogo della sezione
- `CommissionBridge` converte gli eventi di WooCommerce in strutture Transaction finanziarie.
- La **logica delle voci di storno** impedisce l'eliminazione dei dati.
- L'uso dell'**UUID** garantisce la coerenza dei dati (idempotenza).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Commissione scritta allo stato In lavorazione per ogni ordine pagato; crediti trattenuti. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con la logica dei rimborsi e i dettagli sull'idempotenza. |
