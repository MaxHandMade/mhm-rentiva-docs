---
slug: rentiva-pro-v6.5.0-release
title: "MHM Rentiva Pro 6.5.0 — Commissione accreditata al venditore giusto, richieste privacy via e-mail, un contratto del venditore funzionante e report nel fuso orario del sito"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, security]
date: 2026-11-18T22:30
---

La 6.5.0 corregge la gestione del denaro dei venditori, degli annullamenti e dei dati personali. La commissione ora va al venditore proprietario del veicolo prenotato; prima poteva andare al cliente che aveva effettuato la prenotazione. Un rimborso storna solo una commissione effettivamente accreditata. Messaggi, dati dei venditori e registri dei consensi ora compaiono negli strumenti per la privacy di WordPress, e i pulsanti "Richiedi esportazione dati" e "Richiedi cancellazione dati" di Il mio account avviano una richiesta di privacy confermata via e-mail. Attivando "Richiedi il contratto del venditore" ora viene sempre mostrato un contratto, con un modello di partenza quando il testo è vuoto. I report e le analisi dei venditori seguono il fuso orario del sito. **Pro 6.5.0 richiede WordPress 7.0 o successivo e MHM Rentiva (Lite) 6.4.0 o successivo: aggiorna prima Lite, poi Pro.**

<!--truncate-->

:::caution Le righe di commissione scritte prima di questo aggiornamento non vengono corrette
La commissione ora va al proprietario del veicolo prenotato e i veicoli propri del sito non scrivono alcuna riga di commissione. Le righe scritte prima di questo aggiornamento non vengono corrette.
:::

:::caution I pulsanti per la privacy di Il mio account non agiscono più immediatamente
"Richiedi esportazione dati" e "Richiedi cancellazione dati" ora aprono una richiesta di privacy di WordPress che il cliente conferma via e-mail. Il pulsante non scarica né elimina nulla.
:::

## La commissione va al venditore giusto

- **La commissione viene accreditata al venditore proprietario del veicolo.** Veniva accreditata al cliente che aveva effettuato la prenotazione (o a nessuno), e un rimborso su un veicolo proprio del sito veniva addebitato al cliente. Ora un rimborso viene addebitato al venditore di cui storna l'accredito, e i guadagni e le "prenotazioni, ultimi 30 giorni" del pannello del venditore contano le prenotazioni giuste.
- **Un rimborso crea una riga solo a fronte di un accredito esistente.** Un rimborso arrivato prima che l'ordine fosse pagato (per esempio un bonifico bancario rimborsato mentre era ancora in elaborazione) lasciava al venditore un addebito per denaro mai accreditato. Un rimborso in attesa ora viene scritto al completamento del pagamento, con l'aliquota di commissione di quell'accredito.
- **I blocchi per annullamento si applicano solo ai veicoli dei venditori.** Un amministratore che annullava una prenotazione su un proprio veicolo dalla schermata di modifica della prenotazione bloccava le date di quel veicolo per 30 giorni. Il blocco ora si applica solo ai veicoli pubblicati da un venditore.
- **Il punteggio di affidabilità conta gli annullamenti giusti.** Contava qualsiasi annullamento che riportasse l'ID utente del venditore, compreso quello effettuato da un amministratore diventato poi venditore o da un venditore che annullava il proprio noleggio da Il mio account, e contava in base alla data di creazione della prenotazione, per cui una prenotazione effettuata sette mesi fa e annullata ieri veniva ignorata. Ora conta solo gli annullamenti effettuati in qualità di venditore, in base alla data dell'annullamento, nel fuso orario del sito. Le date non vengono più bloccate quando un venditore annulla il proprio noleggio da Il mio account.
- **Impostazioni nascoste:** "Periodo di nuovo blocco per prenotazioni annullate (giorni)" e "Punti detratti per annullamento" sono nascoste dalle impostazioni del Marketplace dei venditori, perché nessuna schermata consente ancora a un venditore di annullare la prenotazione di un cliente. I valori salvati vengono mantenuti e continuano ad applicarsi.
- **Giorni di penalità:** i giorni di penalità per annullamento del venditore ora contano come prenotati nella ricerca dei veicoli e vengono rimossi automaticamente dopo 30 giorni (il giorno dell'annullamento più 29). "Applica a tutti" e "Rimuovi da tutti" non copiano né cancellano più i giorni di penalità. Le date che hai bloccato manualmente vengono mantenute.

## Strumenti per la privacy

- **Tre voci Pro negli strumenti per la privacy di WordPress.** Strumenti > Esporta i dati personali e Cancella i dati personali ora includono Messaggi (le conversazioni del cliente), Dati del venditore (candidature, profilo, pagamenti ai venditori, report e punteggio di affidabilità, compresi i candidati respinti) e Registri dei consensi. Funzionano anche quando la licenza è scaduta. I conti bancari vengono esportati solo con le ultime quattro cifre. I record dei venditori vengono conservati durante la cancellazione (conservazione per obblighi di legge) e il risultato lo indica. Il testo suggerito per l'informativa sulla privacy si arricchisce di una sezione Pro.
- **L'esportazione dei dati del venditore è completa.** Ora scorre tutte le candidature, i pagamenti ai venditori e i report; prima si fermava a 20 candidature e a 500 pagamenti o report e indicava sempre di aver terminato, e i pagamenti respinti venivano esclusi.
- **Le richieste da Il mio account vengono confermate via e-mail** (vedi il riquadro sopra). L'e-mail di conferma non viene inviata di nuovo entro 10 minuti per lo stesso account e la stessa azione, e la vecchia esportazione che includeva anche i token di sessione e l'IBAN cifrato è stata rimossa.
- **Un'unica risposta di consenso.** La scheda del consenso privacy in Il mio account e il controllo della prenotazione leggevano risposte diverse, per cui un cliente che aveva accettato nella scheda poteva comunque essere considerato come non consenziente. Ora entrambi leggono un'unica risposta.
- **Turco:** l'avviso di consenso cita la KVKK (Legge n. 6698) invece del GDPR.

## Un contratto del venditore sempre visibile

Con "Richiedi il contratto del venditore" attivo e il testo vuoto, i candidati non vedevano alcun contratto e l'amministratore non vedeva alcun avviso. Un testo vuoto ora mostra un modello integrato e traducibile che copre annunci, prenotazioni, commissione e pagamenti ai venditori, annullamenti, danni e assicurazione, dati personali, sospensione e risoluzione, e modifiche. È un punto di partenza da rivedere, non una consulenza legale. Il contratto mostra inoltre una formattazione semplice (titoli #, **grassetto**, elenchi -, separatori ---) invece dei simboli grezzi.

## Report nel fuso orario del sito

Le date delle prenotazioni nei report Clienti e Prenotazioni e nell'esportazione CSV, i giorni prenotati del report dei veicoli, gli intervalli predefiniti dei report, la scadenza del blocco per annullamento e i raggruppamenti per giorno delle analisi dei venditori ora seguono il fuso orario del sito, così una prenotazione vicina alla mezzanotte non finisce più nel giorno sbagliato.

## Correzioni e riordino

- **Le barre rovesciate vengono mantenute.** Una barra rovesciata digitata nel modulo del veicolo del venditore (titolo, descrizione, marca, modello, colore, chilometraggio, targa, città), nei campi della candidatura del venditore e nella nota di rifiuto, nel riferimento esterno di un pagamento al venditore ("BANK\6" veniva salvato come "BANK6"), nelle righe dei servizi aggiuntivi del transfer e nella cronologia del punteggio del venditore andava persa al salvataggio.
- **La tabella dei venditori:** cambiando un filtro a pagina 2 veniva inviata la pagina 2 con il nuovo filtro e poi la pagina 1, e una risposta lenta poteva sovrascriverne una più recente. Pagina e filtri ora cambiano insieme in un'unica richiesta, la tabella e la paginazione restano visibili durante il caricamento e "Caricamento in corso…" compare solo prima della prima risposta.
- **Schermata di modifica del veicolo.** Mostra i riquadri Pro nell'ordine del nuovo design, dopo i riquadri laterali di Lite (a meno che tu non abbia disposto i riquadri a tuo piacimento), ciascuno con un'etichetta "Pro". Il riquadro Ciclo di vita mostra lo stato come una pillola colorata con un avviso quando mancano 10 giorni o meno, e i suoi colori sono leggibili su sfondo bianco. I riquadri Documenti e Transfer usano gli stessi stili, e "solo noleggio" nasconde immediatamente i campi del transfer invece di farli scorrere.
- **La scheda di un veicolo solo transfer** non ha più il pulsante di confronto, così il confronto contiene solo veicoli che possono essere noleggiati.
- **Funziona con Lite 6.4.0.** Pro funziona con il modulo di prenotazione, Il mio account, il confronto, il calendario, il contatto e le recensioni riprogettati di Lite 6.4.0. La finestra dei servizi aggiuntivi del transfer mostra il simbolo della valuta del sito da solo, e la pagina delle prenotazioni del venditore carica i propri stili. La modifica delle località o l'esecuzione di un'importazione di transfer aggiorna l'elenco delle località nella cache.
- **Promemoria della licenza.** Negli ultimi 14 giorni indica la data di scadenza, rimanda alla pagina della licenza e offre "Ricordamelo tra 3 giorni"; compare nelle schermate di MHM Rentiva, in Plugin e nella bacheca di WordPress invece che in ogni pagina di amministrazione.
- **Turco:** "Dettagli" è "Ayrıntı" ovunque, come in Lite, il titolo del pannello dei filtri della directory dei venditori è "Filtre" e il pulsante di applicazione del registro contabile del venditore è "Filtrele".

## Cosa controllare dopo l'aggiornamento

- **Ordine di aggiornamento:** prima MHM Rentiva (Lite) 6.4.0, poi Pro 6.5.0. Entrambi richiedono WordPress 7.0 o successivo (prima era 6.7).
- **Commissione:** le righe scritte prima di questo aggiornamento non vengono corrette; tienine conto quando esamini i guadagni passati dei venditori.
- **Contratto del venditore:** se "Richiedi il contratto del venditore" è attivo, leggi il testo che i candidati vedono ora, soprattutto se il tuo era vuoto.
- **Richieste di privacy:** informa i tuoi clienti che i pulsanti di Il mio account ora inviano un'e-mail di conferma.
- **Impostazioni del Marketplace dei venditori:** le due impostazioni sugli annullamenti sono nascoste, ma i valori salvati continuano ad applicarsi.

---

**Dove ottenerlo.** Pro 6.5.0 è disponibile nello stesso posto di prima, per i titolari di licenza su wpalemi.com. Aggiorna prima [MHM Rentiva alla 6.4.0](/blog/rentiva-v6.4.0-release). Il changelog completo è incluso nel plugin in entrambe le lingue.
