---
id: governance-controls
title: "Controlli di governance e sicurezza"
sidebar_label: "Controlli di governance"
sidebar_position: 7
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite più una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive l'analisi del rischio, la gerarchia di approvazione e i meccanismi di audit nel processo finanziario di pagamento al venditore.
:::

# ⚖️ Controlli di governance

`GovernanceService` è un livello di governance intelligente progettato per garantire la correttezza e la sicurezza delle transazioni finanziarie. Indipendentemente dai meccanismi finanziari, risponde a un'unica domanda: "Chi può approvare cosa, e con quale rischio?"

## 🛡️ Livelli di sicurezza principali

### 1. Controlli di blocco
Prima che venga avviata qualsiasi transazione, il sistema esegue un controllo di blocco in due fasi:
- **Blocco globale:** se l'impostazione `mhmrentiva_global_payout_freeze` è attiva, tutti i pagamenti ai venditori si interrompono immediatamente.
- **Blocco del venditore:** le richieste dei venditori con il meta `_mhmrentiva_vendor_payout_freeze` vengono rifiutate.

### 2. Motore di rischio (analisi deterministica del rischio)
Il sistema genera un punteggio di rischio per ogni richiesta di pagamento al venditore in base ai seguenti criteri:
- **Anzianità del venditore:** i venditori più recenti ricevono un punteggio di rischio più alto.
- **Tasso di cancellazione:** i venditori con un tasso elevato di rimborsi/cancellazioni vengono segnalati per la revisione.
- **Limite di importo:** i pagamenti ai venditori superiori a determinate soglie vengono contrassegnati automaticamente come "Rischio elevato".

### 3. Maker-Checker (principio della doppia approvazione)
Per prevenire le frodi interne, nessun amministratore può approvare unilateralmente un pagamento al venditore che ha avviato o creato:
- **Maker:** la persona che ha creato la richiesta o eseguito la revisione iniziale.
- **Checker:** un'altra persona autorizzata che fornisce l'approvazione finale.
- *Eccezione:* solo gli amministratori senior con la capability `mhmrentiva_override_maker_checker` possono aggirare questa regola (e l'azione viene registrata nel log forense).

---

## 🔄 Flusso di lavoro della governance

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

## 🏛️ Traccia di audit

Tutte le decisioni di governance vengono archiviate in modo **immutabile** nella tabella `wp_mhmrentiva_payout_audit`:
- **Hash IP:** la traccia IP dell'attore viene archiviata come SHA-256 per tutelare la privacy.
- **Costanti di azione:** vengono registrate azioni come `submit_payout`, `review_payout`, `finalize_payout`, `bypass_time_lock`.
- **Metadati JSON:** il punteggio di rischio attuale, lo stato del flusso di lavoro e i dettagli contestuali vengono impressi su ogni evento.

---

## ⏳ Blocchi temporali
I pagamenti ai venditori di valore elevato approvati vengono posti nella fase `STATE_TIME_LOCKED`. Durante questo periodo, i fondi sono riservati ma non vengono inviati immediatamente al canale di pagamento (Webhook). Questo "periodo di raffreddamento" è l'ultima linea di difesa per annullare transazioni errate o sospette.

## Riepilogo della sezione
- Gerarchia di sicurezza: **Blocco > Motore di rischio > Maker-Checker > Blocco temporale**.
- Tutte le decisioni sono tracciabili in modo permanente nella tabella **payout_audit**.
- `GovernanceService` previene l'abuso dei processi, non gli errori finanziari.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere il motore di rischio e la struttura Maker-Checker di GovernanceService. |
