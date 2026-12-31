---
id: payment-troubleshooting
title: "Risoluzione dei problemi di pagamento e finanziari"
sidebar_label: "Problemi di pagamento"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Una guida tecnica per diagnosticare e risolvere le discrepanze tra i processi di pagamento (WooCommerce, iyzico, Stripe, ecc.) e il Ledger finanziario.
:::

# 💳 Risoluzione dei problemi di pagamento e finanziari

Gli errori di pagamento hanno in genere origine dalle connessioni API, dalle mappature degli stati o dai lock del database.

---

## 🛑 1. Codici di errore comuni e soluzioni

### HTTP 400 / 401 (Bad Request / Unauthorized)
- **Motivo:** chiavi API (Public/Private Key) inserite in modo errato oppure discrepanza tra modalità Test e Live.
- **Soluzione:** verifica le chiavi e la "Modalità operativa" nella scheda MHM Rentiva > Impostazioni di pagamento.

### HTTP 403 (Accesso negato)
- **Motivo:** gli indirizzi IP del fornitore di pagamento potrebbero essere bloccati dal firewall del server (WAF/Cloudflare).
- **Soluzione:** aggiungi alla whitelist gli intervalli IP del fornitore di pagamento (ad es. iyzico, Stripe).

### HTTP 500 (Errore del server)
- **Motivo:** un errore PHP o un conflitto del database durante il processo di callback.
- **Soluzione:** esamina il file `wp-content/debug.log` ed esegui il debug degli errori nel metodo `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Problemi di mappatura degli stati

### Pagamento "Completato" ma prenotazione ancora "In attesa"?
- **Verifica:** assicurati che lo stato dell'ordine WooCommerce sia `processing` o `completed`.
- **Dettaglio tecnico:** MHM Rentiva resta in ascolto degli hook di stato di WooCommerce (`woocommerce_order_status_changed`). Se l'attivazione automatica non avviene, potrebbe esserci un conflitto tra plugin.
- **Soluzione:** esegui un aggiornamento manuale dell'ordine e verifica se lo stato di MHM Rentiva si sincronizza.

---

## 📖 3. Incoerenze del Ledger

### Tentativi di doppia spesa
- **Situazione:** una richiesta di pagamento al venditore risulta approvata ma il saldo non è stato ridotto.
- **Motivo:** `AtomicPayoutService` potrebbe essersi bloccato su un lock di transazione.
- **Soluzione:** verifica tramite SQL se nella tabella `mhmrentiva_ledger` esiste un record con il relativo `UUID`.

### Credito della commissione non creato?
- **Motivo:** il motore delle commissioni (`CommissionEngine`) elabora solo le prenotazioni con stato `completed` (Viaggio terminato).
- **Soluzione:** verifica che la prenotazione sia effettivamente terminata e che il suo stato sia `completed`.

---

## 🛠️ 4. Test della connessione API (idempotenza)

In tutte le chiamate API viene utilizzata una chiave `idempotency`:
- **Diagnosi:** si impedisce che la stessa richiesta di pagamento venga inviata più volte.
- **Soluzione:** se ricevi un errore di callback, cerca il valore `transaction_id` del fornitore di pagamento in `AdvancedLogger` e verifica se è presente una voce duplicata.

## 🙋 5. Carrello, pagina di pagamento e ospiti: domande frequenti

### Perché il carrello o la pagina di pagamento appaiono "classici" quando uso il blocco Carrello/Pagamento?
Quando nel carrello c'è un noleggio, MHM Rentiva mostra il carrello classico di WooCommerce e la pagina di pagamento classica, così da visualizzare i passaggi della prenotazione, l'acconto e l'importo residuo. Un carrello che contiene solo prodotti del negozio mantiene il blocco Carrello. Per mantenere il blocco Carrello, disattiva **Pagina del carrello classica** in MHM Rentiva > Impostazioni > scheda Pagamento; vedi [Impostazioni di pagamento](../02-core-configuration/payments.md).

### Perché per un noleggio non è disponibile il "Pagamento alla consegna"?
Non viene mai offerto per una prenotazione: un acconto pagato alla consegna non è un acconto, e l'importo residuo viene comunque pagato al ritiro. Gli ordini con soli prodotti del negozio lo mantengono. Se il pagamento alla consegna è l'unico metodo abilitato, abilita la carta o il bonifico bancario in WooCommerce > Impostazioni > Pagamenti. Se viene comunque scelto (ad esempio nel blocco Pagamento con l'impostazione del carrello classico disattivata), viene elencato ma rifiutato al momento della scelta, con il messaggio "Il pagamento alla consegna non è disponibile per una prenotazione. Scegli un altro metodo di pagamento."

### Perché nel carrello ci sono due righe per lo stesso veicolo, o perché una riga è cambiata?
Se si sceglie di nuovo lo stesso veicolo per date sovrapposte (ad esempio dopo aver usato il pulsante Indietro del browser), la riga precedente viene sostituita e il cliente viene informato con "Il tuo carrello conteneva già ... Ora contiene la tua ultima scelta". L'importo non viene raddoppiato. Un veicolo diverso, o date consecutive, restano righe separate. Se un carrello contiene ancora lo stesso veicolo due volte per date sovrapposte, la pagina di pagamento indica "Il tuo carrello contiene ... più di una volta per date sovrapposte. Rimuovi la riga in eccesso per continuare." e il cliente rimuove la riga in eccesso.

### Un cliente dice che il veicolo è diventato non disponibile al momento del pagamento.
Un altro cliente ha prenotato quelle date per primo. Il cliente vede un messaggio che indica che il veicolo non è più disponibile per quelle date e, nella pagina del carrello, la riga viene rimossa con questa motivazione. Può scegliere altre date o un altro veicolo.

### Un pulsante riporta "Ho capito, non mostrarlo più". A cosa serve?
Nasconde l'avviso relativo alle pagine del carrello o di pagamento basate su blocchi solo per te; gli altri amministratori continuano a vederlo. L'avviso compare solo nelle schermate di MHM Rentiva e nella pagina Plugin.

### Il cliente è un ospite. Come può vedere la sua prenotazione?
Nella pagina di pagamento, un ospite vede la casella **Creare un account?** di WooCommerce quando nel carrello c'è un noleggio. Se crea un account, la prenotazione compare in **Il mio account**. Senza un account non ha una pagina Il mio account; la pagina di ringraziamento e le email riportano i dettagli della prenotazione.

## 🙋 6. Pagamento residuo online: domande frequenti {#remaining-payment-faq}

Queste domande valgono quando **Pagamento residuo** è impostato su **Online, entro la fine del periodo di cancellazione gratuita**. Vedi [Pagamento residuo](../02-core-configuration/payments.md#remaining-payment).

### Perché una prenotazione è stata annullata senza rimborso?
Il cliente non ha pagato l'importo residuo entro la scadenza (ritiro meno **Termine di annullamento (ore)**). Quanto pagato viene trattenuto e il cliente ha ricevuto l'e-mail di annullamento. La cronologia della prenotazione ne indica il motivo. Se vuoi annullare tu stesso una prenotazione di questo tipo dopo che il tempo del cliente è scaduto, usa **Annulla senza rimborso** nel riquadro **Gestione pagamenti**.

### La scadenza è passata e la prenotazione non è stata annullata.
MHM Rentiva non annulla automaticamente quando un bonifico bancario per l'importo residuo è **In sospeso** in WooCommerce (confermalo o usa **Annulla senza rimborso**), quando la prenotazione è stata modificata senza che il cliente lo abbia richiesto (il cliente ha almeno 24 ore dall'e-mail) oppure quando i suoi pagamenti non possono essere distinti (un ordine condiviso con altri articoli, più di una valuta o record non coerenti tra loro). Un avviso nell'elenco delle prenotazioni e nella bacheca conta queste prenotazioni e rimanda a esse.

### Il cliente ha pagato dopo l'annullamento della prenotazione.
Il pagamento non viene applicato e la prenotazione non viene riaperta. Un avviso sulla prenotazione propone **Rimborsa questo pagamento** o **Riapri la prenotazione** (se le date sono ancora libere). Il cliente viene informato che il pagamento è in fase di verifica.

### L'opzione di acconto non viene offerta per una prenotazione.
Con il pagamento residuo online, l'acconto viene offerto solo quando il ritiro è più lontano delle ore di cancellazione gratuita più 24 ore. Se è più vicino, il cliente paga l'intero importo.

### Un cliente non riesce ad aggiungere un altro articolo, o a usare un coupon, con una prenotazione.
Una prenotazione il cui importo residuo viene pagato online viene pagata separatamente e, per ora, non è possibile usare coupon con essa. Il cliente la completa prima, poi continua gli acquisti.

### Mancano Segna pagamento come ricevuto, Elabora importo residuo o il caricamento della ricevuta.
Non vengono offerti per una prenotazione il cui importo residuo viene pagato online, perché ogni pagamento passa attraverso un ordine WooCommerce. Usa **Invia link di pagamento** per riscuotere il resto.

### Una carta è stata rifiutata. La prenotazione viene annullata?
No. La prenotazione resta in attesa del pagamento e il cliente può pagare di nuovo dal link **Paga** di WooCommerce. Viene annullata automaticamente solo se non arriva alcun pagamento entro **Termine di pagamento (minuti)**.

### I visitatori non riescono a inviare una richiesta di noleggio (pagamento al ritiro).
Apri MHM Rentiva > Impostazioni > scheda Pagamento. La pagina di pagamento deve esistere ed essere pubblicata; la schermata ti avvisa se non lo è. Se il visitatore legge "Attendi la risposta alle tue richieste in sospeso prima di inviarne un’altra.", rispondi prima alle richieste in attesa. "Una tua richiesta precedente non è stata confermata in tempo. Contattaci per prenotare." significa che diverse sue richieste sono scadute senza risposta negli ultimi 7 giorni. Vedi [Pagamento al ritiro](../02-core-configuration/payments.md#pay-at-pickup).

### WooCommerce Analytics mostra più entrate di MHM Rentiva.
Con il pagamento al ritiro, WooCommerce Analytics conteggia anche le richieste non ancora pagate. Usa i report di MHM Rentiva: conteggiano una prenotazione solo dopo che ne hai segnato il pagamento come ricevuto.

## Checklist
1. Validità delle chiavi API (Test o Live).
2. Blocchi del firewall (WAF).
3. Correttezza dell'URL di Webhook/Callback.
4. Sincronizzazione degli stati di WooCommerce.
5. Per i noleggi è abilitato un metodo di pagamento diverso dal pagamento alla consegna.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 29.12.2026 | 6.9.0 | Domande sul pagamento al ritiro. |
| 01.12.2026 | 6.5.0 | Aggiunte domande sul pagamento residuo. |
| 01.12.2026 | 6.5.0 | Aggiunte domande sul pagamento residuo. |
| 18.11.2026 | 6.4.0 | Aggiunte domande su carrello, pagina di pagamento e ospiti. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti codici di errore API, mappatura degli stati e dettagli sulla coerenza del Ledger. |
