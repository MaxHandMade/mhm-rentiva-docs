---
id: financial-operations-runbook
title: "Runbook delle operazioni finanziarie (L1/L2)"
sidebar_label: "Runbook operativo"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa guida definisce le routine quotidiane e i passaggi di intervento critici per il team delle operazioni finanziarie e gli amministratori di sistema di MHM Rentiva.
:::

# 📖 Runbook delle operazioni finanziarie

Le operazioni finanziarie consistono in passaggi sequenziali progettati per mantenere il flusso di cassa e l'integrità dei dati del sistema.

---

## 🕒 Riconciliazione giornaliera

I seguenti controlli devono essere eseguiti all'inizio di ogni giornata lavorativa:
1. **Pagamenti ai venditori in sospeso:** controlla l'anzianità delle richieste in sospeso tramite `Payout List Table`. Segnala per la revisione tutte le richieste più vecchie di 48 ore.
2. **Saldo del registro contabile:** verifica che il saldo totale dare/avere nelle tabelle del registro contabile (Ledger) sia coerente con `Net Balance` riportato dal sistema.
3. **Webhook non riusciti:** esamina la tabella `WebhookLog` per individuare le notifiche di pagamento non riuscite.

---

## ⚖️ Operazioni di governance

Procedure di intervento tramite `GovernanceService` per le situazioni critiche:

### ❄️ Blocco del venditore
Quando viene rilevata un'attività sospetta:
- Inserisci l'ID del venditore nel pannello `Governance`.
- Attiva il flag **Freeze**.
- Questa azione sospende tutti i pagamenti in sospeso del venditore e gli impedisce di creare nuove richieste.

### 🔓 Ciclo di approvazione dei pagamenti ai venditori (Maker-Checker)
- **Maker:** il responsabile delle operazioni esamina la richiesta e la inserisce nell'elenco.
- **Checker:** il responsabile finanziario esegue l'azione `Bulk Approve` dopo aver verificato che il responsabile delle operazioni non abbia approvato un pagamento sul proprio conto.

---

## 📝 Verifica del registro di audit

In caso di qualsiasi controversia finanziaria:
1. Individua l'ID della transazione nella tabella `mhmrentiva_ledger`.
2. Verifica che corrisponda al record di audit creato da `GovernanceService::log_decision()`.
3. Conferma l'integrità forense controllando la coerenza di timestamp e indirizzo IP.

---

## 🔄 Gestione degli storni

Per pagamenti errati o duplicati:
- Usa il metodo `Ledger::record_reversal()` per aggiungere una nuova voce di "Storno" (Reversal).
- **Non** eliminare né aggiornare **mai** un record esistente del registro contabile.

## Riepilogo della sezione
- L'autorizzazione "Elimina" non esiste a nessun livello nei passaggi operativi.
- Ogni intervento deve lasciare un record di audit.
- La riconciliazione giornaliera è obbligatoria per la salute finanziaria del sistema.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con la riconciliazione e i passaggi operativi di governance. |
