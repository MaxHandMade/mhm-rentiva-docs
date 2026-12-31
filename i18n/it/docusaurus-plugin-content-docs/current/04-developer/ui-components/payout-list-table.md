---
id: payout-list-table
title: "Tabella elenco pagamenti ai venditori (interfaccia admin)"
sidebar_label: "Tabella pagamenti"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite e una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questo documento descrive le capacità tecniche e il flusso operativo della classe `PayoutListTable`, che gestisce la schermata "Richieste di pagamento al venditore" nel pannello di amministrazione.
:::

# 🧾 Tabella elenco pagamenti ai venditori

`PayoutListTable` è il principale componente dell'interfaccia lato amministrazione del livello di governance finanziaria di MHM Rentiva. Basato sulla classe `WP_List_Table`, presenta dati finanziari complessi in un formato leggibile e su cui è possibile agire.

---

## 🏗️ Responsabilità principali

1.  **Vista analitica:** visualizzazione in tempo reale dei saldi dei venditori e degli importi richiesti come pagamento al venditore.
2.  **Filtraggio sicuro:** elenca solo le richieste di pagamento al venditore in stati validi.
3.  **Gestione delle transazioni:** approvazione in blocco e integrazione dell'esportazione CSV.

---

## 📊 Struttura delle colonne e origini dei dati

Ogni colonna della tabella è alimentata da livelli diversi del database:

| Colonna | Origine dei dati | Descrizione |
| :--- | :--- | :--- |
| **Venditore** | `WP_User` | Nome visualizzato e ID del venditore che ha inviato la richiesta. |
| **Importo** | `post_meta` | Importo del pagamento al venditore richiesto (formattato con `wc_price`). |
| **Saldo** | `Ledger` | Saldo disponibile attuale del venditore nella tabella Ledger. |
| **Stato** | `post_status` | Stato della richiesta (In attesa, Approvata, Rifiutata). |
| **Richiesta il**| `post_date` | Data di creazione della richiesta (con normalizzazione GMT). |

---

## ⚡ Azioni di gruppo

### Approvazione in blocco
Gli amministratori possono selezionare più richieste e attivare il meccanismo centrale di approvazione:
- **Metodo:** `process_bulk_approve()`
- **Come funziona:** richiama `GovernanceService::process_approval` per ogni ID selezionato.
- **Idempotenza:** vengono elaborate solo le richieste `pending`; quelle già approvate vengono saltate (protezione dal doppio addebito).

---

## 🔄 Stati e codici colore

La tabella visualizza gli stati delle transazioni con colori dinamici:
- 🟡 **In attesa:** in attesa di approvazione.
- 🔵 **Approvata:** approvata (ordine di pagamento emesso).
- 🟢 **Confermata:** finalizzata (completata lato banca/processore di pagamento).
- 🔴 **Rifiutata / Non riuscita:** rifiutata o si è verificato un errore.

## 🛡️ Sicurezza e autorizzazioni

- **Capability:** per eseguire azioni di gruppo è richiesta la capability `mhmrentiva_approve_payout`.
- **Nonce:** tutte le azioni di gruppo passano attraverso la sicurezza standard di WP.
- **Protezione di idempotenza:** all'interno di `PayoutListTable`, prima di ogni operazione viene eseguito un controllo `post_status` per evitare elaborazioni duplicate a livello di codice.

## Riepilogo della sezione
- `PayoutListTable` è uno strumento di amministrazione interno che mostra il registro contabile (ledger).
- I dati vengono recuperati in modo ibrido da `Ledger` e `post_meta`.
- L'approvazione in blocco passa attraverso il filtro **GovernanceService**.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Classe PayoutListTable aggiornata con approvazione in blocco e integrazione del ledger. |
