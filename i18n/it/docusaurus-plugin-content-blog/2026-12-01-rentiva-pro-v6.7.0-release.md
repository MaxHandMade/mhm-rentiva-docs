---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Un pannello venditore ricostruito con messaggistica, nuove schermate Report, Esportazione e Località, e file di foglio di calcolo che non possono eseguire formule"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

La 6.7.0 ricostruisce gli strumenti con cui lavorano venditori e amministratori. Il pannello venditore ha una nuova struttura con panoramica, annunci, prenotazioni, guadagni, punteggio di affidabilità, profilo e messaggi; clienti e venditori si scrivono da Il mio account e dal pannello venditore, e gli amministratori possono ammonire, sospendere o escludere un venditore. Report, Esportazione, Località e Richieste di pagamento sono nuove schermate di amministrazione, e la schermata della licenza è stata ridisegnata. Ogni file CSV e XLS scritto da Pro ora neutralizza le formule del foglio di calcolo, e la schermata Esportazione richiede il permesso di gestione delle opzioni. Sul veicolo di un venditore l'importo residuo viene pagato online prima della fine della cancellazione gratuita, e la commissione del venditore viene registrata per ogni ordine pagato. **Aggiorna prima MHM Rentiva (Lite) alla 6.5.0, poi Pro:** accanto a una versione Lite precedente, Pro 6.7.0 si disattiva mostrando un avviso. Pro non esegue alcun passaggio sul database con questo aggiornamento. I siti con licenza vedono una riga "6.7.0 è disponibile" sotto MHM Rentiva Pro nella schermata Plugin; scarica lo ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

:::caution Le domande dei clienti sul veicolo di un venditore ora vanno a quel venditore
Dopo l'aggiornamento, la domanda di un cliente sul veicolo di un venditore raggiunge il venditore. Per continuare a riceverle tu, imposta Impostazioni > Messaggi > Domande dei clienti sul sito. Senza il marketplace dei venditori tutto continua ad andare al sito.
:::

:::caution I dati dei report per lo stesso periodo possono differire dalla 6.6.0
Diversi calcoli dei report erano errati e sono stati corretti (vedi Report più avanti), quindi lo stesso periodo può mostrare numeri diversi rispetto a prima.
:::

:::caution La schermata Esportazione richiede il permesso "manage options"
Un ruolo che ha solo il permesso "export" ora viene rifiutato (403) nella schermata Esportazione, nei suoi download e nelle sue route REST.
:::

## Sicurezza

- **Ogni file CSV e XLS scritto da Pro** (esportazioni, file dei report, il CSV dei pagamenti ai venditori) neutralizza le formule del foglio di calcolo, anche dopo un separatore o un'interruzione di riga nelle lingue che usano il separatore ;, come il turco e il tedesco.
- **La schermata Esportazione, i suoi download e le sue route REST richiedono il permesso "manage options"** (vedi il riquadro sopra).
- **Il tipo della foto profilo di un venditore viene letto dal file,** non da quanto riportato dal browser, e la città, la località e il percorso di un annuncio sono limitati alla città del venditore anche sul server.

## Messaggi tra clienti e venditori

- **Clienti (Il mio account) e venditori (pannello venditore) hanno i messaggi:** l'elenco e la conversazione affiancati, un nuovo messaggio, una domanda a un venditore, la segnalazione al sito e un'e-mail per ogni nuovo messaggio. Sotto il riquadro di prenotazione nella pagina di un veicolo, una riga indica chi risponde, e "Fai una domanda su questo veicolo" apre il modulo per le domande.
- **Limiti:** un cliente può aprire 5 nuove conversazioni e inviare 30 messaggi all'ora, ciascuno fino a 2.000 caratteri. Una seconda domanda sullo stesso veicolo o sulla stessa prenotazione si aggiunge alla conversazione aperta. Prima di una prenotazione, numeri di telefono, indirizzi e-mail e link nei messaggi vengono nascosti.
- **La schermata Messaggi di amministrazione ha sei riquadri:** Tutti, Veicoli propri, Domande generali, Conversazioni con i venditori, Segnalati e Senza risposta da 24 ore. Viene inviata un'e-mail di promemoria per le conversazioni senza risposta da 24 ore.
- **Le conversazioni non sono più incluse nel file di esportazione di WordPress** (Strumenti > Esporta). Le conversazioni di un cliente eliminato si possono trovare tramite una richiesta di privacy usando il suo ultimo indirizzo e-mail.

## Un pannello venditore ricostruito

- **Una nuova struttura:** il titolo della pagina è il nome della sezione, il nome e la valutazione del venditore stanno sopra di esso, il menu è una fila di schede sopra il contenuto (come in Il mio account), "+ Nuovo annuncio" apre il modulo all'interno del pannello ed "Esci" si trova accanto.
- **Panoramica, annunci e prenotazioni sono ridisegnati:** schede del saldo, un elenco di cose da fare, orari di ritiro e riconsegna, una pagina dei dettagli della prenotazione e "segnala un problema". Nuove schermate mostrano il punteggio di affidabilità, Il mio profilo (foto, indirizzo pubblico, telefono, città, informazioni) e un archivio delle prenotazioni (Tutte, Prossime, Passate, Cancellate).
- **Un nuovo IBAN per i pagamenti, in sicurezza:** un venditore richiede un altro IBAN da Il mio profilo; viene inviato via e-mail un codice di 6 cifre, il proprietario del sito approva e fino ad allora i pagamenti continuano ad andare all'IBAN registrato.
- **Le pagine dell'elenco dei venditori, del profilo e della candidatura sono ridisegnate** e si trovano tra l'header e il footer del tema nei temi a blocchi. Il profilo di un venditore elenca tutti i veicoli attivi (i veicoli che nessuno aveva valutato venivano esclusi), e la scheda Diventa venditore in Il mio account è larga quanto le altre schede.
- **Corretto nel pannello:** la finestra di segnalazione e ricorso non si apriva mai; dopo un prelievo rifiutato un ricorso poteva restare aperto e generare comunque una penale; la stessa penale poteva essere rimborsata due volte; una segnalazione accettata rendeva l'annuncio esonerato in modo permanente; un venditore poteva segnalare l'annuncio, la prenotazione o la penale di un altro venditore, oppure prendere il vecchio indirizzo del profilo di un altro venditore. La tabella delle prenotazioni non taglia più i suoi pulsanti, la pagina dei dettagli della prenotazione ha i suoi stili e il formato degli importi del negozio, i movimenti del registro mostrano nomi leggibili, non viene mostrato alcun modulo di pagamento per una richiesta che verrebbe rifiutata, i messaggi del modulo del nuovo annuncio sono traducibili, una seconda foto non elimina più la prima e una cilindrata vuota non viene più mostrata come "0".

## Pagamenti ai venditori e account dei venditori

- **La schermata Richieste di pagamento.** Le richieste vengono approvate una per una con il numero del bonifico della banca, che viene stampato sulla ricevuta, oppure rifiutate con una motivazione; la gestione dei venditori ha "Reimposta l'IBAN". Il venditore vede il link alla ricevuta e la motivazione del rifiuto, e un venditore può avere una sola richiesta di pagamento aperta alla volta.
- **Ammonisci un venditore** da una conversazione o dalla pagina del venditore: il venditore riceve un'e-mail e vede l'ammonimento nel pannello, e gli ammonimenti contano per dodici mesi ai fini di un suggerimento di sospensione. La sospensione funziona solo su un venditore attivo e la sua revoca solo su uno sospeso; altrimenti la richiesta viene rifiutata (409).
- **Chiudi ed escludi l'account di un venditore:** gli annunci vengono rimossi, le conversazioni aperte vengono chiuse, il saldo residuo confluisce in un'unica richiesta di pagamento e il venditore riceve un'e-mail. Una scheda Esclusi elenca questi account, un venditore escluso non può candidarsi di nuovo, e Strumenti > Esporta i dati personali include gli ammonimenti e il registro dell'esclusione.
- **Corretto:** l'impostazione "blocca tutti i pagamenti ai venditori" ora blocca davvero i pagamenti, una richiesta di pagamento può essere rifiutata, una richiesta in attesa mostra la data corretta e un template e-mail che non veniva mai inviato ora viene inviato.

## Denaro sulle prenotazioni dei venditori

- **Sul veicolo di un venditore l'importo residuo viene sempre pagato online prima della fine della cancellazione gratuita;** l'impostazione Pagamento residuo di Lite si applica ai veicoli propri del sito. Un transfer di un venditore prenotato troppo tardi per un acconto viene pagato per intero. La pagina della prenotazione nel pannello venditore mostra la situazione dell'importo residuo (da pagare entro una data, bonifico bancario in attesa, in sospeso, non pagato, pagato) invece di "Da pagare al ritiro".
- **La commissione del venditore viene registrata per ogni ordine pagato** di una prenotazione (acconto, importo residuo, variazione di prezzo) quando l'ordine è In lavorazione, invece che solo quando è Completato; il pagamento alla consegna viene comunque registrato a Completato.
- **Un ordine pagato che esce dallo stato pagato senza un rimborso completo** ha la sua commissione trattenuta dal saldo del venditore, dagli importi in attesa e dai pagamenti, e un avviso di amministrazione propone di sbloccarla o di rimborsare l'ordine in WooCommerce.
- **Una prenotazione con un pagamento effettuato o in corso non può essere spostata** tra i veicoli del sito e quelli dei venditori; sullo stesso lato mantiene le sue condizioni.
- **I venditori ricevono un'e-mail** quando viene effettuata una prenotazione sul loro veicolo o ne cambia lo stato, anche quando la modifica avviene durante la visita del venditore alla propria pagina sui siti con `ALTERNATE_WP_CRON`. L'e-mail riporta solo il nome del cliente, il numero di prenotazione visibile e la valuta del negozio, non dice più "Stato pagamento: Sconosciuto", e un corpo salvato nell'editor dei template non fissa più come testo statico l'importo, lo stato del pagamento o "Noleggio auto".

## Report

- **La schermata Report è ricostruita:** un unico controllo del periodo per tutte le schede, un confronto con il periodo precedente e grafici con un riepilogo per lettori di schermo e una versione in tabella.
- **Calcoli corretti:** il ricavo medio giornaliero veniva diviso solo per i giorni con incassi; l'occupazione media ignorava i veicoli mai noleggiati; l'ultimo giorno del periodo non veniva conteggiato come noleggiato; il totale dei ricavi per veicolo si fermava a 20 veicoli; "nuovo cliente" conteggiava i clienti abituali; un metodo di pagamento non registrato mostrava "Unknown" non tradotto.

## Esportazione

- **La schermata Esportazione è ricostruita** con le schede Prenotazioni, Veicoli e Log dell'app, filtri, un'anteprima, un riquadro dei file e una cronologia. Le date nei CSV sono nell'ora del sito invece che in GMT; i file delle prenotazioni includono il veicolo, gli orari di ritiro e riconsegna e i luoghi del transfer; le intestazioni dei CSV seguono la lingua del sito. La cronologia conserva le ultime 50 esportazioni invece di una settimana. Un amministratore con licenza ha una scorciatoia Esportazione nell'elenco delle prenotazioni.
- **Corretto:** i file JSON dei veicoli non contengono più campi dei log dell'app, le esportazioni JSON non vengono più troncate a 50 righe, il conteggio dell'anteprima corrisponde al file e un'esportazione senza record non scarica nulla e lo segnala.
- **Deprecato:** nelle esportazioni JSON le vecchie chiavi di data e contatto restano accanto alle nuove chiavi `created` e `customer_*` e verranno rimosse nella 7.0. Anche il dato vuoto "distribuzione regionale" dei report verrà rimosso nella 7.0.

## Località, percorsi e transfer VIP

- **Località e Percorsi transfer sono un'unica schermata con due schede;** la vecchia voce di menu Percorsi transfer non c'è più e il suo indirizzo apre la scheda Percorsi. Un percorso può aggiungere il proprio ritorno, mostra un'anteprima del prezzo al km ed elenca i suoi veicoli.
- **Corretto:** una località o un percorso ancora usati da annunci, veicoli, venditori o prenotazioni passate potevano essere eliminati, e questi perdevano il nome del luogo; ora Elimina è disattivato e il server rifiuta l'operazione. Un secondo percorso tra gli stessi due luoghi e un percorso che parte dove finisce vengono rifiutati. Un percorso salvato con un prezzo vuoto non viene più mostrato come gratuito.
- **La barra di ricerca dei transfer VIP, i risultati, la finestra dei servizi aggiuntivi e i percorsi popolari sono ridisegnati,** con un'impostazione per il seggiolino per bambini e una riga del venditore. Un servizio aggiuntivo del transfer può essere scelto più di una volta, fino al suo massimo.
- **I transfer aeroportuali includono un numero di volo e una finestra di attesa gratuita.** Un ritardo del volo segnalato sposta il ritiro all'interno della prenotazione, avvisa l'amministratore e il venditore, segnala le sovrapposizioni e compare in un riquadro della bacheca. Quando un ritardo si sovrappone alla prenotazione successiva sullo stesso veicolo, un amministratore o il venditore può assegnare a quella prenotazione un altro veicolo della stessa classe o superiore, e il cliente approva o rifiuta da un link ricevuto via e-mail.

## Schermata della licenza, traduzioni e aspetto dell'amministrazione

- **La schermata della licenza è ridisegnata,** con la chiave mostrata mascherata, dieci stati chiari (nessuna, attiva, in scadenza, periodo di tolleranza, scaduta e altri) e un layout adatto al telefono. Non mostra più una chiave scaduta come "Edizione Lite attiva" e, dopo il periodo di tolleranza, indica che il sito è rimasto offline troppo a lungo invece di "ancora 0 giorni".
- **Le traduzioni in tedesco, spagnolo, francese, italiano e portoghese brasiliano sono incluse in Pro,** accanto al turco.
- **Le schermate di amministrazione di Pro condividono l'aspetto dell'amministrazione di MHM Rentiva:** schede da 4 px, badge di stato arrotondati, una spaziatura dei blocchi uniforme e avvisi sotto il titolo della pagina. Sul telefono, le tabelle larghe scorrono all'interno del loro riquadro e gli importi dei Report non escono più dai bordi. Nei temi con una colonna di contenuto stretta, la schermata Messaggi del pannello venditore mostra l'elenco o la conversazione invece di comprimere la conversazione a una parola per riga.
- **Inoltre:** il consiglio di assegnare a IBAN e documenti d'identità una chiave di crittografia dedicata può essere nascosto ("Ho capito, non mostrarlo più") e resta in Strumenti > Salute del sito. Il testo scritto da una persona (marca dell'annuncio, note, messaggi, segnalazioni, motivazioni di rifiuto, ricevute, il testo Informazioni) conserva "%10" e le barre rovesciate; il testo salvato in precedenza non viene ripristinato. Dopo un'importazione di WordPress l'amministrazione non mostra più un avviso che rimanda a una pagina "Transfer Import" mai esistita, e la schermata Licenza in tedesco non dice più "noch" due volte.

## Per sviluppatori e proprietari di siti

- **Rimosse:** le route REST `/customer/messages*` e `/customer/bookings`. Le località e i percorsi dell'amministrazione usano nuove route REST `admin/places`; i vecchi gestori dei moduli restano per questa versione.
- **Il nuovo filtro** `mhmrentiva_pro_unpaid_processing_methods` elenca i metodi di pagamento la cui commissione attende lo stato Completato (pagamento alla consegna per impostazione predefinita). Le righe del registro possono avere il nuovo stato `held`, che non viene conteggiato da alcun saldo né pagamento.
- **All'aggiornamento:** la cronologia delle esportazioni passa dalla sua cache di una settimana a un'opzione salvata alla prima lettura, le cache dei report si ricostruiscono alla prima visualizzazione e un'attività oraria di promemoria per le conversazioni senza risposta viene pianificata al caricamento della pagina successivo.
