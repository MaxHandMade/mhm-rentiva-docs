---
id: payouts-ledger
title: "Pagamenti ai venditori e registro contabile"
sidebar_label: "Pagamenti e registro"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite e una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
MHM Rentiva usa un motore finanziario chiamato "Model B", immutabile e sempre verificabile. Questo documento spiega come vengono calcolati i guadagni dei venditori e come i processi di pagamento al venditore vengono gestiti in modo atomico.
:::

# 💳 Motore finanziario e ciclo dei pagamenti ai venditori

Il sistema calcola i saldi dei venditori usando un registro contabile di sola aggiunta (append-only) anziché un campo di saldo dinamico.

---

## 🏗️ 1. Struttura del registro contabile Model B

Il registro contabile è l'unica fonte di verità per tutti i dati finanziari del sistema.

### Principio di immutabilità
- **Aggiornamento/eliminazione vietati:** nessuna riga del registro può essere aggiornata o eliminata.
- **Voci di correzione:** una transazione errata può essere corretta solo tramite una voce di storno.
- **Isolamento SaaS:** ogni voce è associata a un `tenant_id`.

### Tipi di voce
| Tipo | Direzione | Descrizione |
|---|---|---|
| `commission_credit` | `+` | Guadagno da un ordine pagato di una prenotazione, registrato quando l'ordine è In lavorazione (pagamento alla consegna: Completato). |
| `payout_debit` | `−` | Riduzione del saldo dovuta a una richiesta di pagamento al venditore approvata. |
| `refund` | `−` | Rimborso da una prenotazione annullata. |

### Chi riceve l'accredito e come funzionano i rimborsi

- **L'accredito va al proprietario del veicolo.** L'accredito della commissione viene registrato al venditore proprietario del veicolo noleggiato, indipendentemente da chi ha aperto la prenotazione (un cliente al checkout o un amministratore che la inserisce manualmente). L'importo **In attesa (in maturazione)** e il valore **Prenotazioni, ultimi 30 giorni** nel pannello del venditore contano le prenotazioni dei veicoli di quel venditore.
- **La tua flotta non registra alcuna riga.** Un veicolo che appartiene al sito anziché a un venditore non produce alcuna riga nel registro.
- **Un rimborso storna l'accredito a cui si riferisce.** Un rimborso viene detratto dal venditore di cui storna l'accredito, con l'aliquota di commissione di quell'accredito, anche se in seguito il veicolo ha cambiato proprietario.
- **Nessun accredito, nessun addebito.** Un rimborso su un ordine mai pagato (per esempio un bonifico bancario rimborsato mentre era ancora in lavorazione) non registra nulla e al venditore non viene addebitato nulla. Se l'ordine viene pagato in seguito, l'accredito e il rimborso vengono registrati insieme, con l'aliquota di commissione dell'accredito; un ordine con bonifico bancario rimborsato per intero prima del pagamento non lascia nulla sul conto del venditore.
- **Il badge del profilo del venditore** viene aggiornato quando un noleggio è completato.
- **Licenza scaduta:** finché Pro è attivo, il registro continua a essere scritto, anche quando la licenza è scaduta o in fase di rinnovo. I pagamenti ai venditori attendono la licenza.

### Stato dell'accredito

| Stato | Significato |
|---|---|
| `pending` | Appena registrato. Mostrato come **In attesa (in maturazione)** nel pannello del venditore; non ancora pagabile. |
| `cleared` | Un processo orario fa maturare un accredito 7 giorni dopo la sua registrazione. Solo gli accrediti maturati rientrano nel **Saldo disponibile**. |
| `held` | L'ordine ha smesso di risultare pagato senza un rimborso completo (un ordine con pagamento alla consegna riportato da Completato a In lavorazione conta come non pagato). Nessun saldo, importo in attesa, totale dei guadagni o pagamento al venditore lo conteggia; il pannello del venditore mostra **In sospeso**. Puoi sbloccarlo oppure rimborsare l'ordine in WooCommerce (un rimborso completo lo sblocca automaticamente). |

Consulta [Gestione venditori](/docs/vendor/vendor-management#commission-and-the-remainder) per sapere quando viene registrato un accredito e come funziona l'avviso.

:::info Modificato in Pro 6.5.0
Prima della 6.5.0 la commissione poteva essere accreditata al cliente che aveva effettuato la prenotazione, e un rimborso su un veicolo del sito poteva essere addebitato al cliente. Le righe registrate prima dell'aggiornamento non vengono corrette.
:::

Nel pannello del venditore ogni voce del registro mostra il proprio stato con un nome tradotto e un colore, non con la parola inglese grezza: una voce sospesa appare come **In sospeso** (da Pro 6.8.1).

---

## ⚛️ 2. Processo atomico di pagamento al venditore (`AtomicPayoutService`)

Le approvazioni dei pagamenti ai venditori avvengono all'interno di una **transazione** a livello di database. Questo garantisce che l'intero processo venga annullato (rollback) se un qualsiasi passaggio fallisce.

### Passaggi del processo:
1. **Controllo preliminare:** verifica del saldo e dello stato (fuori dalla transazione).
2. **START TRANSACTION:** avvio del blocco del DB.
3. **Protezione dalla concorrenza:** `post_status` viene riletto dal DB (prevenzione delle race condition).
4. **Scrittura nel registro:** viene creata la voce `payout_pending_debit`.
5. **Aggiornamento del CPT:** il post del pagamento al venditore viene impostato sullo stato `publish`.
6. **COMMIT:** tutte le operazioni vengono rese permanenti in caso di successo.

---

## 🛡️ 3. Livelli di prevenzione della doppia spesa

Esistono quattro livelli di protezione contro il rischio di doppia spesa:

| Livello | Meccanismo | Ambito |
|---|---|---|
| **L1: Applicazione** | Controllo `vendor_has_pending_payout()`. | PHP / AJAX |
| **L2: Saldo** | Validazione `Ledger::get_balance() >= amount`. | Logica di dominio |
| **L3: Transazione** | Blocco di riga InnoDB e protezione dello stato dalla concorrenza. | Database |
| **L4: Idempotenza** | UUID univoco in formato `payout_{id}`. | Chiave univoca del DB |

---

## ⚙️ 4. Riferimento API tecnico

### Interrogazione del saldo
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Creazione di una richiesta di pagamento al venditore
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Notifiche e hook

| Hook | Attivazione | Destinatario |
|---|---|---|
| `mhmrentiva_payout_approved` | Quando il pagamento al venditore viene approvato in modo atomico. | Venditore |
| `mhmrentiva_payout_rejected` | Quando il pagamento al venditore viene rifiutato dall'amministratore. | Venditore |

## Riepilogo della sezione
- La tabella del registro contabile usa un'architettura `APPEND-ONLY`.
- `AtomicPayoutService` garantisce la coerenza del database tramite transazioni.
- La prevenzione della doppia spesa (idempotenza) è applicata a livello di UUID.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | Il registro del venditore mostra ogni stato con il suo nome tradotto; una voce sospesa appare come **In sospeso**. |
| 03.12.2026 | Pro 6.7.2 | Registro scritto anche con licenza scaduta; il pagamento alla consegna riportato a In lavorazione viene sospeso. |
| 01.12.2026 | Pro 6.7.0 | Accredito registrato per ogni ordine pagato in stato In lavorazione; documentato lo stato `held`. |
| 18.11.2026 | Pro 6.5.0 | Documentati: commissione accreditata al proprietario del veicolo, rimborsi a fronte dell'accredito originale, nessuna riga per la flotta del sito. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti i dettagli su motore Model B, transazioni atomiche e isolamento SaaS. |
