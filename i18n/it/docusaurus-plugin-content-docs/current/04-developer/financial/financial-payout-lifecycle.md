---
id: financial-payout-lifecycle
title: "Ciclo di vita della liquidazione (macchina a stati)"
sidebar_label: "Ciclo di vita liquidazione"
sidebar_position: 12
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive gli stati del flusso di lavoro, le regole di transizione e le barriere di sicurezza che una richiesta di liquidazione attraversa dalla creazione alla finalizzazione.
:::

# 🔄 Ciclo di vita della liquidazione

MHM Rentiva utilizza una rigorosa **macchina a stati di approvazione** per gestire i processi di liquidazione. Ogni transizione è soggetta sia al punteggio di rischio del sistema sia all'intervento umano (Maker-Checker).

---

## 🏗️ Stati

Ogni richiesta di liquidazione nel sistema si trova in uno dei seguenti stati:

| Stato | Codice | Descrizione |
| :--- | :--- | :--- |
| **In attesa** | `pending` | Richiesta appena creata, in attesa dell'analisi del rischio. |
| **In revisione** | `under_review` | Fase di revisione manuale per le richieste a rischio medio. |
| **Approvata fase 1** | `approved_stage_1` | Ottenuta l'approvazione di primo livello (revisione completata). |
| **Approvata fase 2** | `approved_stage_2` | Fase di approvazione finale (Finalize). |
| **Bloccata temporalmente** | `time_locked` | Approvata ma in attesa all'interno del "periodo di raffreddamento". |
| **Eseguita** | `executed` | Liquidazione completata con successo (Ledger chiuso). |
| **Rifiutata** | `rejected` | Richiesta rifiutata, saldo restituito al venditore. |

---

## 🌳 Diagramma delle transizioni di stato

```mermaid
stateDiagram-v2
    [*] --> Pending
    
    Pending --> UnderReview: Medium Risk
    Pending --> ApprovedStage2: Low Risk (Fast Track)
    Pending --> Rejected: Failed Check
    
    UnderReview --> ApprovedStage1: Reviewer Approved
    UnderReview --> Rejected: Reviewer Denied
    
    ApprovedStage1 --> ApprovedStage2: Finalizer Approved
    
    ApprovedStage2 --> TimeLocked: Locked for Cooling
    
    TimeLocked --> Executed: Lock Expired / Bypassed
    TimeLocked --> Rejected: Fraud Detected During Lock
    
    Executed --> [*]
    Rejected --> [*]
```

---

## 🛡️ Regole di transizione

### 1. Separazione Maker-Checker
La persona che approva una liquidazione (`Checker`) non può essere la stessa che l'ha avviata o preparata (`Maker`). Questa regola è applicata a livello di codice (`ApprovalStateMachine::validate_transition`) per prevenire comportamenti illeciti interni.

### 2. Corsia preferenziale (Fast-Track)
Le richieste con un punteggio di rischio **LOW** possono passare direttamente da `Pending` a `Approved Stage 2`, saltando `Under Review`. Si tratta di una facilitazione applicata ai venditori affidabili per ridurre il carico operativo.

### 3. Aggiornamenti atomici
Le transizioni di stato vengono eseguite in modo **atomico** nel database. La query `UPDATE ... WHERE current_state = old_state` impedisce che due amministratori agiscano contemporaneamente sulla stessa richiesta di liquidazione (race condition).

---

## ⏳ Blocco temporale e finalizzazione
Quando viene concesso `Approved Stage 2`, il saldo viene detratto in modo atomico dal Ledger come `payout_debit`, ma il pagamento effettivo non viene ancora inviato. I fondi restano in attesa nello stato `Time Locked`. Alla scadenza del periodo di blocco, il sistema sposta automaticamente la liquidazione a `Executed`.

## Riepilogo della sezione
- Le transizioni di stato sono vincolate da **una matrice rigorosa**; non sono possibili transizioni arbitrarie.
- **Maker-Checker** è il pilastro fondamentale della sicurezza del sistema.
- Il **blocco temporale** offre la possibilità di un "rollback" per le transazioni errate.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con la matrice degli stati di ApprovalStateMachine e la logica del blocco temporale. |
