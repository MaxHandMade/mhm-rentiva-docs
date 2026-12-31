---
id: financial-overview
title: "Panoramica del sistema finanziario"
sidebar_label: "Panoramica finanziaria"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina riassume il Financial Core di MHM Rentiva, la logica di calcolo delle commissioni e gli standard di sicurezza dei dati.
:::

# 💰 Panoramica del sistema finanziario

Il sistema finanziario al centro di MHM Rentiva si basa su calcoli ad alta precisione e su una struttura dei dati verificabile. Il sistema registra ogni transazione con un approccio a **registro immutabile** (Immutable Ledger).

## 🏗️ Componenti principali

Le operazioni finanziarie sono gestite dai seguenti motori:

| Componente | Responsabilità |
| :--- | :--- |
| `CommissionResolver` | Motore decisionale che determina la politica di commissione più appropriata per una prenotazione. |
| `Ledger` | Servizio che scrive in modo atomico tutti i movimenti monetari nella tabella `wp_mhmrentiva_ledger`. |
| `PayoutService` | Livello che calcola i guadagni dei venditori e gestisce le richieste di pagamento al venditore. |
| `GovernanceService` | Verifica i limiti finanziari, i controlli del rischio e le autorizzazioni. |
| `PolicyRepository` | Archivia le politiche di commissione con versioni e gli accordi aziendali. |

---

## 🔄 Flusso dei dati finanziari

Quando una prenotazione viene completata, il sistema finanziario viene attivato nel seguente ordine:

```mermaid
graph TD
    A[Booking Completed] --> B[CommissionResolver]
    B --> C{Policy Found?}
    C -- Yes --> D[Calculate Commission]
    D --> E[Ledger::record]
    E --> F[Financial Ledger Entry]
    F --> G[Update Vendor Balance]
    G --> H[Payout Request Can Be Created]
```

---

## 📉 Gerarchia di risoluzione delle commissioni (ordine decisionale)

Il sistema determina quale tariffa applicare a una prenotazione in base al seguente ordine di priorità:

1.  **Per veicolo (Vehicle Override):** se nelle impostazioni del veicolo è definita una percentuale di commissione personalizzata, viene utilizzata quella.
2.  **Per venditore (Vendor Override):** se esiste un accordo personalizzato per il venditore, viene applicato.
3.  **Sistema a livelli (Tier Discount):** può essere applicato uno sconto o un aumento in base alle prestazioni del venditore.
4.  **Politica globale (Global Policy):** se nessuna regola corrisponde, viene applicata la tariffa predefinita delle impostazioni globali del sistema.

---

## 🛡️ Principi di sicurezza finanziaria (invarianti)

- **Immutabilità:** un record nella tabella `ledger` non viene mai eliminato né sottoposto a `UPDATE`. Le transazioni errate vengono corrette tramite una "scrittura di storno" (Offsetting Entry).
- **Operazioni atomiche:** il calcolo della commissione e la scrittura nel registro (Ledger) avvengono come un'unica unità (transazione atomica).
- **Traccia di audit:** ogni movimento finanziario viene firmato con l'utente che lo esegue e una marca temporale.
- **Idempotenza:** la creazione di voci di commissione duplicate per la stessa prenotazione viene impedita a livello applicativo.

## Riepilogo della sezione
- Il sistema finanziario opera secondo il principio **Ledger-first** (prima il registro).
- Le decisioni vengono prese in modo gerarchico dal modulo `CommissionResolver`.
- Tutti i dati vengono archiviati in conformità ai requisiti di revisione finanziaria.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Panoramica finanziaria aggiornata per riflettere la gerarchia v1.9 e l'architettura del Ledger. |
