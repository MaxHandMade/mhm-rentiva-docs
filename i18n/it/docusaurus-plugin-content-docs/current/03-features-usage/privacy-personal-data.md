---
id: privacy-personal-data
title: "Privacy e dati personali"
sidebar_label: "Privacy e dati personali"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva si integra con gli strumenti di WordPress per i dati personali. Quando un cliente chiede quali dati conservi su di lui, o ne chiede la cancellazione, gestisci la richiesta da **Strumenti > Esporta dati personali** e **Strumenti > Cancella dati personali**, e MHM Rentiva aggiunge i propri dati a entrambi. Aggiunge inoltre una sezione già pronta alla guida per la privacy policy.

> Le parti contrassegnate con **(Pro)** richiedono **MHM Rentiva Pro**. Continuano a funzionare anche dopo la scadenza della licenza, perché i dati e i diritti del cliente su di essi restano.

---

## Esportare i dati personali

Inserisci l'indirizzo email del cliente; l'esportazione raccoglie quanto segue (gli strumenti di WordPress esportano l'account WordPress e quelli di WooCommerce i campi di fatturazione). Le conversazioni dei messaggi non fanno parte del file dei contenuti di **Strumenti > Esporta**; vengono esportate solo qui:

| Gruppo | Cosa include |
| :--- | :--- |
| **Prenotazioni di MHM Rentiva** | Ogni prenotazione della persona, comprese le prenotazioni come ospite (abbinate tramite indirizzo email): numero, stato, veicolo, date di ritiro e riconsegna, nome, email, telefono, note, totale, stato del pagamento, dettagli di cancellazione e rimborso, link e nota della ricevuta di pagamento, la riga **Contratto di noleggio accettato** (data e versione del testo) e le note di cronologia della prenotazione, incluse le note dello staff. Chi l'ha cancellata e il registro interno delle azioni sono esclusi. |
| **Messaggi di contatto di MHM Rentiva** | Data, tipo, nome, email, telefono, azienda, messaggio, consenso, indirizzo IP, browser e nome dell'allegato. |
| **Documenti di prenotazione di MHM Rentiva** | Ogni documento delle prenotazioni della persona come riga a sé, ad esempio "Documento di prenotazione: Verbale di consegna del veicolo (versione 1)": quando è stato sigillato, la sua impronta (sha256) e il suo contenuto, e una riga di consegna per ogni modalità con cui è stato fornito (inviato via email, consegnato su carta, impossibile da inviare o inviato in modalità di test; l'indirizzo di test non viene riportato). Se la prenotazione è stata sbloccata, sono inclusi la data e il motivo dello sblocco. "Conservato fino al" appare solo finché la prenotazione è conservata; una prenotazione sbloccata non mostra questa data. Lo staff che ha emesso o consegnato un documento e i conducenti aggiuntivi non vengono esportati. |
| **Registro email di MHM Rentiva** | Data e oggetto delle email inviate. |
| **Dettagli dell'account MHM Rentiva** | Telefono, indirizzo, veicoli preferiti, veicoli da confrontare, ultimo accesso e attività, e le preferenze di notifica (email di benvenuto, notifiche di prenotazione, email di marketing). |
| **Messaggi di MHM Rentiva Pro (Pro)** | Le conversazioni dei messaggi della persona: oggetto, numero di prenotazione e ogni messaggio, con chi l'ha scritto (la persona, il venditore o il sito), e la segnalazione della persona al sito, se presente. Una conversazione viene trovata tramite l'indirizzo dell'account e anche tramite l'ultimo indirizzo di un account che nel frattempo è stato eliminato. |
| **Messaggi ai clienti di MHM Rentiva Pro (Pro)** | Ciò che un venditore ha scritto ai clienti, con la data, e le segnalazioni del venditore stesso al sito. |
| **Dati del venditore di MHM Rentiva Pro (Pro)** | Profilo del venditore, ogni candidatura, ogni pagamento al venditore (compresi quelli rifiutati, con il loro stato) e i report, pagina per pagina. Il conto bancario (IBAN) appare **solo con le ultime 4 cifre**. |
| **Avvisi e ban del venditore di MHM Rentiva Pro (Pro)** | Gli avvisi del sito a un venditore (motivo, nota, data, la conversazione da cui provengono, quando il venditore li ha letti e quando sono stati ritirati) e il record del ban se il venditore è stato annullato e bloccato (data, motivo). Dopo la revoca di un ban, il record viene trovato tramite l'indirizzo e non mostra più l'indirizzo in chiaro. |
| **Registri del consenso di MHM Rentiva Pro (Pro)** | Quando il consenso alla privacy è stato dato o revocato. |

---

## Cancellare i dati personali

La cancellazione segue queste regole:

- **Prenotazioni:** le prenotazioni completate, cancellate, rimborsate e no-show vengono **anonimizzate**: nome, dati di contatto e note vengono rimossi; data, veicolo e importo restano per la tua contabilità, e anche la copia sulla riga dell'ordine WooCommerce collegato viene anonimizzata. I documenti della prenotazione e i registri di consegna vengono rimossi insieme a essa. Le prenotazioni in attesa, confermate o in corso vengono **conservate** ed elencate nel risultato, perché un noleggio in corso richiede ancora una persona da contattare. Esegui di nuovo la cancellazione quando terminano.
- **Prenotazioni sotto blocco di conservazione:** una prenotazione conservata integralmente dal periodo di conservazione che hai impostato (vedi [Documenti di noleggio](./rental-documents.md)) non viene anonimizzata. Il risultato indica "La prenotazione #N viene conservata integralmente fino alla fine del periodo di conservazione impostato (data). Richiedi di nuovo dopo tale data per farla anonimizzare." e la richiesta viene chiusa. Dopo quella data, o dopo che un amministratore rimuove il blocco, una nuova richiesta la anonimizza. I documenti sono registri sigillati, quindi la cancellazione non ne modifica mai uno; li rimuove soltanto insieme a una prenotazione anonimizzata. Se una prenotazione non può essere anonimizzata completamente, il risultato lo indica; eseguila di nuovo dopo 15 minuti.
- **Messaggi di contatto, registro email e registro dell'applicazione:** eliminati. Anche le voci del registro email di una prenotazione conservata vengono **conservate**, e il risultato indica "N voci del registro email vengono conservate fino alla fine del periodo di conservazione della relativa prenotazione." Questo riguarda le email dei documenti e le normali email di conferma e di stato.
- **Elaborazione pianificata:** se la prenotazione è in lavorazione quando arriva la richiesta (ad esempio è in corso l'invio di un documento), la prenotazione attende circa due minuti e la cancellazione viene eseguita di nuovo; il risultato ti invita a riprovare.
- **Dettagli dell'account:** i dettagli dell'account di MHM Rentiva vengono eliminati. L'account utente di WordPress **non** viene eliminato; eliminalo da **Utenti** se necessario. Se il cliente aveva **disattivato** una notifica email, quella scelta viene mantenuta, così l'account eliminato non ricomincia a ricevere email.
- **Gli ordini WooCommerce collegati** mantengono i dati di fatturazione in base alla tua impostazione sulla privacy di WooCommerce.
- **Messaggi (Pro):** le conversazioni della persona vengono eliminate completamente, comprese le tue risposte. Una conversazione con una segnalazione aperta resta finché non chiudi la segnalazione, e il risultato lo indica. Una conversazione il cui primo messaggio o una qualsiasi risposta appartiene a una prenotazione conservata dal periodo di conservazione impostato **non** viene eliminata: il risultato indica "N conversazioni di messaggi vengono conservate fino alla fine del periodo di conservazione della relativa prenotazione." (non si tratta di un errore). Una volta terminato il periodo, o rimosso il blocco, una nuova richiesta la elimina. Se la prenotazione non può essere verificata, anche la conversazione non viene eliminata e il risultato indica "non è stato possibile verificare la sua prenotazione".
- **Svuotamento automatico del cestino (Pro):** una conversazione nel cestino che appartiene a una prenotazione conservata non viene eliminata dallo svuotamento automatico del cestino di WordPress (30 giorni); resta nel cestino fino alla fine del blocco. Eliminarla manualmente con **Elimina definitivamente** è un'azione deliberata e non viene bloccata.
- **Pulizia automatica degli account (Pro):** la pulizia degli account clienti inattivi mantiene un cliente la cui prenotazione rientra nel periodo di conservazione impostato (incluse le prenotazioni nel cestino) o le cui prenotazioni non possono essere lette. Non elimina né anonimizza quell'account, anche quando l'anonimizzazione è attiva.
- **Messaggi ai clienti (Pro):** le conversazioni di un venditore restano ai clienti, chiuse, senza il nome e i dati di contatto del venditore.
- **Dati del venditore (Pro):** candidature, pagamenti al venditore, il registro contabile e i report vengono **conservati** per obblighi legali di conservazione, e il risultato lo indica.
- **Avvisi e ban del venditore (Pro):** gli avvisi vengono eliminati e il punteggio di affidabilità del venditore viene ricalcolato. Il record del ban viene **conservato** per prevenire abusi, così un indirizzo escluso non può candidarsi di nuovo, e il risultato lo indica. Se in quel momento non è possibile cancellare gli avvisi, il risultato ti chiede di eseguire di nuovo la cancellazione.
- **Registri del consenso (Pro):** cancellati. Il risultato ricorda inoltre che le copie nelle cache dei report vengono aggiornate entro 24 ore.

- **Cosa fa l'anonimizzazione di un account (Pro 6.8.1):** la pulizia automatica degli account sostituisce il nome utente con `anonymous_<id>`, l'email con `anonymous_<id>@anonymized.invalid` e il nome visualizzato con "Utente anonimo". Svuota il profilo (nome e cognome, nickname, descrizione, sito web), il telefono e l'indirizzo di MHM Rentiva, i campi di fatturazione e spedizione di WooCommerce e le carte di pagamento salvate, le password per le applicazioni, le sessioni e il carrello persistente, e cambia la password. Nessun messaggio "la tua email è cambiata" viene inviato al vecchio indirizzo. Una scelta "non inviarmi email" viene mantenuta. Su multisito viene anonimizzato solo un account che appartiene esclusivamente a questo sito e non è un super admin.
- **Quando un passaggio non riesce:** se WordPress rifiuta l'aggiornamento o un passaggio non viene completato, l'account non viene contrassegnato come anonimizzato, il log degli errori riporta "User anonymization failed" e la pulizia successiva riprova.
- **Venditori:** un account venditore sospeso o bannato (anche se il suo ruolo è tornato a cliente) non viene né eliminato né anonimizzato dalla pulizia; il record del venditore è soggetto a conservazione legale.
- **Account conservati nel log:** un account conservato per obblighi legali viene registrato al livello di log predefinito ("User retained…", una volta al giorno per utente).

---

## Testo per la guida alla privacy policy

In **Impostazioni > Privacy** (la guida alla policy) MHM Rentiva aggiunge due suggerimenti da copiare nella tua privacy policy. Mantieni ciò che si applica al tuo sito e adatta i periodi di conservazione:

- **MHM Rentiva:** sezioni per **Prenotazioni**, **Modulo di contatto**, **Email e log** e **Il tuo account**, più un promemoria che i backup del database creati con gli strumenti database di MHM Rentiva contengono questi dati e non vengono modificati da una richiesta di cancellazione: elimina tu i vecchi backup.
- **Paragrafo sulla conservazione:** finché **Conserva i documenti di prenotazione (anni)** è superiore a 0, la sezione **Prenotazioni** aggiunge un paragrafo: una prenotazione che ha avuto luogo viene conservata integralmente fino alla fine del periodo di conservazione, e una richiesta di cancellazione presentata prima viene chiusa con la prenotazione contrassegnata come conservata; occorre richiedere di nuovo dopo il periodo.
- **MHM Rentiva Pro (Pro):** sezioni per **Messaggi** (incluso il fatto che un venditore vede il nome e l'iniziale del cognome del cliente, e che i dati di contatto restano nascosti finché una prenotazione non viene confermata), **Venditori** (inclusi gli avvisi e il record del ban) e **Consenso**, più un promemoria che le cache dei report conservano copie dei nomi e degli indirizzi email dei clienti per un massimo di 24 ore, che i file CSV dei report salvati in `uploads/mhm-rentiva-exports/` non vengono eliminati automaticamente (eliminali quando non ti servono più) e che il registro di audit degli amministratori, che registra quale membro dello staff ha visualizzato dati bancari o dei documenti, viene conservato.

---

## Controlli della privacy in Il mio account (Pro)

I clienti li vedono in **Il mio account**:

- **Scheda del consenso alla privacy:** finché il cliente non ha dato il consenso, una scheda con **Accetta** e **Rifiuta** appare in cima alla bacheca di Il mio account, all'interno della pagina. Non è più un pop-up sopra le altre pagine.
- Sezione **Controlli della privacy**: **Richiedi esportazione dati**, **Richiedi cancellazione dati** e, solo dopo che il cliente ha dato il consenso, **Revoca consenso**.

**Richiedi esportazione dati** e **Richiedi cancellazione dati** aprono una richiesta standard di WordPress che il cliente conferma via email (è possibile inviare una nuova email di conferma ogni 10 minuti). Una volta confermata, elabori la richiesta dalle schermate **Strumenti** indicate sopra. Il consenso mostrato sulla scheda è la stessa risposta letta dalla verifica del consenso del modulo di prenotazione.

:::info Modificato nella 6.4.0
L'esportazione e la cancellazione dei dati personali, il testo per la guida alla policy e le richieste da Il mio account sono novità della 6.4.0. **Revoca consenso** ora appare solo dopo che il cliente ha dato il consenso, e la scheda del consenso si trova in cima alla bacheca di Il mio account invece di aprirsi in un riquadro sopra la pagina.
:::

---

### Paragrafo suggerito per la policy

Adattalo al tuo sito e al tuo periodo di conservazione:

> Se è impostato un periodo di conservazione, una prenotazione che ha avuto luogo (per la quale ti è stato fornito un documento, oppure che è stata pagata e confermata) viene conservata integralmente fino alla fine di tale periodo. Una richiesta di cancellazione presentata prima viene chiusa con la prenotazione contrassegnata come conservata; richiedi di nuovo dopo il periodo per farla anonimizzare.

---

## Pulizia del registro email e prenotazioni conservate

Con **Conservazione dei log (giorni)** nelle impostazioni email, il registro email elimina le voci vecchie dopo il numero di giorni impostato. Questa pulizia giornaliera salta le voci di una prenotazione conservata dal periodo di conservazione impostato; le ricontrolla ogni 30 giorni e le elimina quando termina il blocco. Vedi [Configurazione email](../02-core-configuration/email-configuration.md).

:::info Dalla 6.6.0
L'esportazione dei documenti di prenotazione, il blocco di conservazione sulla cancellazione e le voci del registro email conservate sono novità della 6.6.0; le conversazioni conservate e la pulizia degli account sono novità di MHM Rentiva Pro 6.8.0.
:::

### Riepilogo della sezione
- Usa **Strumenti > Esporta / Cancella dati personali**; MHM Rentiva aggiunge prenotazioni, messaggi di contatto, registro email, dettagli dell'account e il registro dell'applicazione (solo cancellazione). Pro aggiunge messaggi, dati del venditore, avvisi e record di ban dei venditori e registri del consenso.
- Le prenotazioni chiuse vengono anonimizzate, quelle in corso vengono conservate, così come le prenotazioni che rientrano nel periodo di conservazione impostato (con le relative voci del registro email e, con Pro, le relative conversazioni).
- Copia le sezioni della guida alla policy nella tua privacy policy.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | L'anonimizzazione degli account nella pulizia automatica sostituisce nome utente, email e nome visualizzato e cancella i dati del profilo, di MHM Rentiva, di WooCommerce e delle carte salvate dell'account; un passaggio non riuscito non viene contrassegnato come completato e viene ritentato; i venditori sospesi o bannati non vengono più eliminati né anonimizzati; gli account conservati vengono registrati nel log. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Documenti di prenotazione nell'esportazione; cancellazione, pulizia del registro email, conversazioni e pulizia degli account rispettano il periodo di conservazione impostato. |
| 01.12.2026 | Pro 6.7.0 | Le conversazioni non sono nel file di **Strumenti > Esporta** e vengono trovate tramite l'ultimo indirizzo di un account eliminato; strumenti di esportazione e cancellazione per gli avvisi ai venditori, il record del ban e i messaggi ai clienti. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Pagina creata: esportazione e cancellazione dei dati personali, testo per la guida alla policy, controlli della privacy in Il mio account. |
