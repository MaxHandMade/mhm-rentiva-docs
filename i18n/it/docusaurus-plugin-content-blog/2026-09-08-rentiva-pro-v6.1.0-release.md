---
slug: rentiva-pro-v6.1.0-release
title: "MHM Rentiva Pro 6.1.0 — Un pulsante di eliminazione che solo un cliente può premere"
authors: [maxhandmade]
tags: [release, rentiva, pro, privacy, gdpr, security, money]
date: 2026-09-08T02:00
---

Questa versione ruota soprattutto attorno a una domanda: cosa succede quando un account viene eliminato. Nella 6.0.0 la risposta era peggiore di quanto avrebbe dovuto in tre punti distinti — e uno di questi distruggeva i messaggi di un cliente anche su siti che non avevano mai acquistato la funzionalità di conformità. **Aggiorna prima MHM Rentiva alla 6.1.4, poi Pro.** Questa volta non ci sono migrazioni di dati né hook rinominati.

<!--truncate-->

## Il pulsante di eliminazione self-service era attivo per tutti

Gli strumenti GDPR di Pro aggiungono un pulsante "elimina i miei dati" nell'area account del cliente. L'unica condizione per accedervi era aver effettuato l'accesso, nient'altro.

Qualsiasi utente connesso poteva raggiungerlo — un editore, uno shop manager, **un amministratore**. Digitando DELETE e confermando, veniva eseguita l'eliminazione dell'account di WordPress sull'account della sessione corrente. Tutto ciò che quell'account aveva creato veniva eliminato con esso e, poiché gli allegati non vengono spostati nel cestino a meno che un sito non lo abiliti esplicitamente, i file caricati venivano distrutti definitivamente invece di restare recuperabili. Qualsiasi altro tipo di contenuto creato dall'account — compresi i template di Elementor — veniva eliminato allo stesso modo.

Ora il gestore rifiuta qualsiasi account che non abbia il ruolo di cliente e nessun altro. A un amministratore che lo preme viene comunicato che l'account non può essere cancellato tramite self-service.

## Una protezione contro la perdita di dati legata alla licenza sbagliata

Pro esclude venditori, pagamenti ai venditori e messaggi dall'eliminazione di un account. Questa protezione era vincolata alla funzionalità degli strumenti GDPR — ma il tipo di contenuto che protegge di più, i **messaggi**, è registrato da un'altra funzionalità della licenza.

Così un sito con licenza per la messaggistica e *non* per gli strumenti GDPR registrava il tipo di contenuto dei messaggi senza attivare alcuna protezione. Un messaggio ha un autore e non è né un articolo né una pagina, il che significa che WordPress lo elimina definitivamente invece di spostarlo nel cestino. Eliminare quel cliente dalla schermata Clienti del plugin gratuito distruggeva la parte del cliente in ogni conversazione a cui aveva partecipato, senza nulla da ripristinare nel cestino, e lasciava le risposte dell'altra parte in una discussione che non si leggeva più come tale.

Ora la protezione viene attivata ogni volta che Pro si carica, qualunque cosa dica la licenza. È uno scudo contro la perdita di dati, non una funzionalità — deve coprire anche le eliminazioni che non sono avviate da Pro.

## La pulizia per conservazione non verificava a chi appartenesse l'account

Pro può eliminare i dati dei clienti inattivi dopo un periodo di conservazione. Nella 6.0.0 la query che sceglieva gli account poneva tre domande: l'account è inattivo da abbastanza tempo, è stato registrato abbastanza tempo fa e non ha prenotazioni? Non chiedeva **di chi fosse l'account**, e non c'era alcun controllo del ruolo nemmeno nel ciclo.

Un account inattivo senza prenotazioni era quindi un candidato qualunque cosa fosse: un venditore, uno shop manager, un amministratore.

Ora la query restringe la selezione allo stesso modo e un secondo passaggio mantiene solo gli account il cui ruolo è quello di cliente e nessun altro. Nel dubbio non elimina, che è la direzione giusta per un codice il cui compito è distruggere dati.

Altre tre modifiche nello stesso sottosistema:

- **Il periodo di conservazione non può essere inferiore a un anno.** Qualsiasi valore più basso, configurato o passato come parametro, viene portato a 365 giorni e la sostituzione viene registrata nel log.
- **La cancellazione pianificata ora cancella davvero.** La funzione di eliminazione account di WordPress si trova in un file riservato all'amministrazione che un'esecuzione pianificata non carica mai, quindi nel percorso cron il passaggio di eliminazione non faceva assolutamente nulla, senza segnalarlo. Misurato in un contesto cron reale: la funzione era assente prima della correzione e presente dopo.
- **L'indirizzo e-mail del cliente cancellato non fa più parte di ciò che la pulizia registra nei log.** Viene registrato solo l'ID dell'account. Inoltre, due avvisi di sicurezza — incluso quello che scatta quando un account non può essere eliminato ed è stato invece anonimizzato — venivano scritti a un livello che la configurazione predefinita scarta. Ora sono errori, quindi vengono effettivamente registrati.

## Su una rete multisito l'eliminazione ora fallisce in modo trasparente

WordPress non può rimuovere un account da una rete dall'interno di un singolo sito — la sua chiamata di eliminazione rimuove l'utente solo da quel sito, mentre l'account e il suo indirizzo sopravvivono nell'intera rete.

La richiesta riceveva una risposta come se fosse stata eseguita. Ora viene rifiutata, con un errore che indica che l'eliminazione dell'account non è disponibile su questa installazione.

Si tratta di un cambiamento di comportamento: chi prima vedeva "Eliminazione dei dati completata" ora vedrà un errore. L'errore è la risposta veritiera. Anche prima non veniva eliminato nulla.

**Una cosa che non è cambiata e che vale la pena sapere:** quando un cliente si cancella, le sue prenotazioni vengono eliminate insieme all'account. Sono oggetto della richiesta, quindi vengono eliminate anziché conservate — in modo permanente, non nel cestino. La protezione descritta sopra copre venditori, pagamenti ai venditori e messaggi, non le prenotazioni del richiedente. Nella 6.1.0 non c'è un'opzione per sito per questo comportamento. Una versione che anonimizza la prenotazione invece di rimuoverla è il prossimo passo di questo lavoro.

## Un'unica fonte per la valuta

Dieci punti di Pro decidevano autonomamente la valuta quando WooCommerce non era disponibile — ed erano in disaccordo tra loro. Sei indicavano TRY e uno USD; il simbolo era scritto due volte come segno della lira e una volta come segno del dollaro.

Si tratta di fallback, quindi entrano in funzione proprio quando la condizione che gestiscono si verifica: un'esecuzione pianificata, un negozio disattivato, un callback di pagamento che arriva prima che WooCommerce sia stato avviato. In quella finestra un singolo pagamento al venditore poteva essere registrato in USD mentre l'esportazione CSV, la voce di penale nel registro, il callback del webhook e l'estratto conto stampato relativi alla stessa somma indicavano tutti TRY.

Ora tutti e dieci interrogano lo stesso helper, che consulta WooCommerce quando è attivo e l'impostazione della valuta del plugin quando non lo è. L'audit pre-rilascio ha poi individuato altre cinque superfici della stessa categoria — il pannello di analisi del venditore, il fallback per la valuta mancante dell'estratto conto stampato, la voce di storno della penale nel registro, l'e-mail di estratto conto pronto e l'indicazione del prezzo nel modulo del veicolo del venditore — e anche queste sono passate all'helper.

Nel frattempo sono stati corretti due bug relativi agli importi, ed entrambi arrivavano fino al venditore:

- **Una penale inviata via e-mail a un venditore sembrava un accredito.** Quando WooCommerce non era disponibile, la notifica formattava da sé l'importo e ne prendeva il valore assoluto. Le penali sono registrate come importi negativi, quindi al venditore veniva inviata l'entità della detrazione senza segno — la stessa stringa prodotta da un pagamento.
- **L'estratto conto stampato dei pagamenti al venditore poteva essere sbagliato di un fattore mille.** I suoi valori provengono da dati memorizzati, e un valore già formattato come `1.234.567,89` veniva convertito direttamente in numero, il che produce `1.234` — senza alcun avviso, sul documento che il venditore conserva.

## Quattro scorciatoie tornano nella bacheca

Report, Venditori, Messaggi ed Esportazione erano scomparsi dalla bacheca con la separazione del plugin gratuito per WordPress.org dell'8 agosto, e nulla poteva ripristinarli finché il plugin gratuito non avesse aperto un punto di aggancio apposito. Le pagine sono rimaste sempre nel menu di amministrazione; avevano semplicemente perso le loro scorciatoie.

Ognuna viene aggiunta in base alla funzionalità della licenza, così una licenza che non può aprire una schermata non riceve un link verso di essa e un'installazione senza licenza non ne aggiunge nessuna. Transfer è volutamente escluso — porta a località e percorsi, che si configurano una volta e poi non si toccano più.

Per questo motivo **Pro ora richiede MHM Rentiva 6.1.4 o successiva**, requisito innalzato dalla 6.1.3 durante l'audit pre-rilascio: le scorciatoie si agganciano a un filtro che il plugin gratuito apre solo dalla 6.1.4. Su un sito con la 6.1.3 l'abbinamento sarebbe stato accettato e le scorciatoie semplicemente non sarebbero mai comparse, senza alcuna spiegazione. Se Pro rileva una versione precedente del plugin gratuito, si disattiva mostrando un avviso e non tocca alcun dato.

## Inoltre in questa versione

È stato rimosso il sottosistema di monitoraggio — un logger dei messaggi, un gestore del monitoraggio e un monitor delle prestazioni, circa 1.400 righe che nessun percorso del codice poteva raggiungere. La libreria di interfaccia condivisa MHM è passata dalla 0.4 alla 0.9.4, in linea con il plugin gratuito.

---

Il changelog completo è incluso nel plugin in entrambe le lingue.
