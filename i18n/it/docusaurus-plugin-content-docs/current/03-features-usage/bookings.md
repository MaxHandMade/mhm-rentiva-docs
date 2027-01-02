---
id: bookings
title: "Gestione delle prenotazioni"
sidebar_label: "Prenotazioni"
sidebar_position: 6
slug: /features-usage/bookings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Le prenotazioni sono il cuore operativo e finanziario del sistema MHM Rentiva. Usa **MHM Rentiva > Prenotazioni** per monitorare tutto il flusso di prenotazioni, creare nuovi record e gestire i flussi finanziari.

Per le pagine del carrello e del checkout che vede il cliente (le etichette "Paga ora" e dell'acconto, gli account ospite, perché un ordine non pagato non può essere pagato), consulta [Pagamenti](../02-core-configuration/payments.md).

---

## 📊 Elenco delle prenotazioni e filtri

In cima alla pagina, quattro schede mostrano lo stato attuale della tua flotta:
- **Prenotazioni totali:** tutte le prenotazioni che non sono nel cestino, con quante ne sono state create questo mese.
- **In attesa:** prenotazioni ancora in attesa di approvazione o di pagamento, con quante ne sono state create questa settimana.
- **Completato:** noleggi conclusi, con quanti ne sono stati conclusi questo mese.
- **Valore prenotazioni questo mese:** il prezzo prenotato (non l'incasso effettivo) delle prenotazioni confermate, in corso e completate create questo mese, e la variazione rispetto al mese precedente.

Sotto le schede, una riga di chip di stato filtra l'elenco: **Tutto**, **In attesa**, **Confermato**, **In corso**, **Completato** e **Annullato** sono sempre visibili, ciascuno con il proprio conteggio. Gli altri stati (ad esempio Rimborsato) compaiono solo quando almeno una prenotazione li ha.

Accanto ai chip, i menu a discesa **Tutti i pagamenti** e **Tutti i metodi di pagamento**, insieme ai campi **ID prenotazione** e **Targa**, restringono ulteriormente l'elenco.
- Il filtro del pagamento offre gli stessi stati mostrati nella colonna **Pagamento**: Non pagato, In attesa, Pagato, Parzialmente pagato, Parzialmente rimborsato, Rimborsato, Annullato e così via. Sono elencati solo gli stati che almeno una prenotazione ha.
- **Pagato** non restituisce le prenotazioni con acconto che devono ancora un saldo; queste si trovano sotto **Parzialmente pagato**.
- Il filtro del pagamento si combina con il chip di stato e funziona anche nella vista del cestino.

**Colonne dell'elenco:** Cliente, ID prenotazione, Veicolo, Date, Totale, Importo dell'acconto, Importo residuo, Pagamento, Stato e Tipo di prenotazione. Una piccola **M** accanto al tipo indica una prenotazione inserita manualmente. La colonna **Pagamento** indica anche il metodo di pagamento effettivo dell'ordine, ad esempio il tuo gateway per il bonifico bancario (dalla 6.6.0). Nella colonna Pagamento il badge indica Non pagato o In attesa (giallo), Pagato (verde), Parzialmente pagato (blu) oppure Rimborsato / Non riuscito / Annullato (rosso). Le colonne **ID prenotazione**, **Tipo di prenotazione** e **Importo dell'acconto** sono nascoste per impostazione predefinita; puoi mostrarle da **Impostazioni schermo** in cima alla pagina. L'**Importo residuo** di una prenotazione annullata o rimborsata è mostrato barrato.

Su una prenotazione **In attesa** la riga ha un link **Approva** che la conferma senza aprire la prenotazione.

Finché è impostato un periodo di conservazione, le azioni di gruppo **Sposta nel cestino**, **Elimina definitivamente** e **Svuota il cestino** saltano le prenotazioni conservate, e l'elenco indica quante ne sono state conservate e la data più vicina in cui potranno essere eliminate (consulta [Documenti di noleggio](../03-features-usage/rental-documents.md)).

(Pro) Quando la tua licenza include l'esportazione, gli amministratori vedono anche un pulsante **Esporta** nella barra degli strumenti dell'elenco. Apre la schermata di esportazione. Gli editor e i siti senza la funzione di esportazione non lo vedono.

### Vista calendario

Il selettore **Elenco** / **Calendario** sopra la tabella mostra le stesse prenotazioni come calendario della flotta: una riga per veicolo, una colonna per ogni giorno del mese selezionato. Usa le frecce del mese per spostarti tra i mesi; anche i chip di stato e i filtri si applicano al calendario. I veicoli sono ordinati in base al ritiro imminente più vicino (prenotazioni in attesa o confermate, transfer compresi), dal più vicino, su tutte le pagine; seguono, in ordine di nome, i veicoli senza nulla in programma.

**Colori delle celle (legenda):**
- <span style={{color: '#f0c33c'}}>●</span> **In attesa**
- <span style={{color: '#2f80c4'}}>●</span> **Confermato**
- <span style={{color: '#37a24a'}}>●</span> **In corso**
- <span style={{color: '#b8bbc0'}}>●</span> **Completato** (grigio chiaro)
- Strisce diagonali rosse: **Giorno bloccato** (un giorno chiuso nella schermata di modifica del veicolo)
- Bianco: **Disponibile**

Le prenotazioni annullate e rimborsate non occupano un veicolo, quindi non vengono colorate. Se scegli il chip **Annullato** nel calendario, la pagina ti invita a passare alla vista Elenco.

Fai clic su una cella colorata per aprire un riepilogo con cliente, veicolo, targa, orari di ritiro e riconsegna, prezzo totale e un pulsante **Modifica prenotazione**. Quando più prenotazioni cadono nello stesso giorno, vengono elencate tutte.

![Prenotazioni > Vista calendario, calendario mensile di occupazione](/img/docs/screens/bookings-calendar.webp)

![Riepilogo della prenotazione aperto da un giorno prenotato: cliente, veicolo, ritiro e riconsegna con orari, totale e data di creazione](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Nuova prenotazione

Usa **Aggiungi nuova prenotazione** per inserire le richieste ricevute per telefono o di persona. L'intestazione della pagina riporta "← Prenotazioni · Nuovo record · aggiunto da un amministratore". Il modulo ha queste sezioni:

1.  **Veicolo e cliente:** seleziona il veicolo, poi un cliente esistente, oppure scegli **+ Crea nuovo cliente** e compila nome, cognome, email e telefono.
2.  **Date e durata:** data e ora di ritiro e di riconsegna. La riconsegna deve essere successiva al ritiro.
3.  **Servizi aggiuntivi:** spunta i servizi aggiuntivi richiesti dal cliente e imposta le quantità. Un servizio con prezzo giornaliero viene mostrato moltiplicato per il numero di giorni di noleggio.
4.  **Pagamento e note:** scegli il **Tipo di pagamento** (**Pagamento completo** o **Acconto**; Acconto è preselezionato), il **Metodo di pagamento** (**Offline** è preselezionato, oppure **Online**), lo **Stato** (**In attesa** o **Confermato**; Confermato è preselezionato) ed eventuali note. Con **Online** una nota indica che il link di pagamento viene inviato separatamente.

Fai clic su **Calcola prezzo**. Il pannello del prezzo mostra il totale del veicolo, i servizi aggiuntivi e il totale complessivo; con un acconto mostra anche le righe **Acconto** e **Residuo**. Poi fai clic su **Crea prenotazione**. Non c'è un campo per il numero di ospiti.

**Paese e provincia di un nuovo cliente.** La scheda del nuovo cliente ha i campi facoltativi **Paese** e provincia. L'elenco dei paesi proviene da WooCommerce (i paesi in cui vende il tuo negozio, con il paese del negozio preselezionato). Per un paese con un elenco di province scegli da quell'elenco; per un paese senza elenco digiti la regione; per un paese che non usa le province, o il cui checkout nasconde il campo della provincia (ad esempio Cipro, Bosnia ed Erzegovina, Botswana), il campo non viene mostrato. I valori vengono salvati nel paese e nella provincia di fatturazione WooCommerce del cliente.

**Account cliente.** Quando qui viene creato un nuovo cliente, il cliente riceve un'email per impostare la propria password, e il messaggio di conferma lo indica.

### Prenotazioni pagate fuori dal sito

Una prenotazione che inserisci manualmente con il metodo di pagamento **Offline** (contanti o carta al ritiro, un bonifico che verifichi tu) non ha una scadenza di pagamento. Non viene annullata automaticamente quando scade il periodo di pagamento o passa il giorno del ritiro, e al cliente non viene inviata un'email di "periodo di pagamento scaduto". Una prenotazione inserita manualmente con il metodo **Online**, e ogni prenotazione effettuata sul sito, mantiene la propria scadenza di pagamento (**Termine di pagamento (minuti)** in **Impostazioni › Prenotazione**, usato con **Abilita annullamento automatico**).

:::info Modificato nella 6.4.0
Le prenotazioni offline inserite manualmente venivano annullate dalla procedura automatica. Con l'aggiornamento, quelle più vecchie annullate in quel modo occupano di nuovo il proprio veicolo. Se nel frattempo un altro cliente ha preso quelle date, la prenotazione viene lasciata com'è e nei **Log** compare un avviso collegato a quella prenotazione.
:::

### Limiti dei giorni di noleggio e pannello del prezzo {#rental-day-limits}

Dalla 6.7.0 i giorni di noleggio minimi e massimi (**Impostazioni › Gestione veicoli** e, con MHM Rentiva Pro, i **Giorni minimi** di un periodo nel [calendario dei prezzi](./pricing-calendar.md)) si applicano anche alle prenotazioni inserite dallo staff:

- **Calcola prezzo** mostra un avviso quando le date sono fuori dai limiti, e **Crea prenotazione** viene rifiutato.
- Se l'hai concordato con il cliente, spunta **Salva al di fuori delle regole di noleggio** sotto le date e salva di nuovo. La cronologia della prenotazione registra chi l'ha salvata e quale regola non è stata rispettata.
- Su una prenotazione esistente lo stesso controllo viene eseguito quando cambi il veicolo, le date o gli orari. Un aggiornamento che modifica solo una nota o lo stato non è interessato.

Il pannello del prezzo mostra una riga **Differenza giornaliera** quando una stagione, un periodo speciale o un moltiplicatore per giorno della settimana modifica il prezzo giornaliero. Sostituisce la precedente riga del fine settimana.

---

## 📝 Modifica prenotazione (layout della schermata)

Apri una prenotazione dall'elenco per modificarla. L'intestazione riporta "← Prenotazioni · Dettagli di cliente, veicolo e pagamento". Il layout predefinito è:

**Colonna destra**
- **Stato prenotazione:** un breve riepilogo (veicolo, giorni, totale), il pulsante **Annulla prenotazione** con la nota "L'annullamento avvia il rimborso dell'importo pagato e invia una notifica al cliente.", e i consueti pulsanti **Aggiorna** e **Sposta nel cestino**. Per un ordine che contiene anche altre prenotazioni o prodotti, viene rimborsata solo la quota di questa prenotazione (consulta [più sotto](#shared-orders)).
- **Account cliente:** nome ed email del cliente, un link **Visualizza il profilo del cliente** e una riga **Paese / provincia** (il paese e la provincia di fatturazione WooCommerce del cliente). Se non è collegato alcun account e la prenotazione ha un'email, **Crea account cliente** ne crea uno e il cliente riceve un'email per impostare la password. Il riquadro mostra anche la riga **Contratto di noleggio**: **Accettato** con la data e la versione del testo, oppure "Nessuna accettazione (prenotazione dell'amministratore)" per una prenotazione che hai inserito manualmente.
- **Ricevuta di pagamento:** mostrato solo quando il cliente ha caricato una ricevuta di bonifico bancario. Consulta [Ricevuta del cliente](#customer-receipt).
- **Rimborso:** lo stato del rimborso e le azioni di rimborso. Consulta [Annullamento e rimborso](#cancellation-and-refund).
- **Invia email al cliente:** consulta [Invia email al cliente](#send-email-to-customer).

**Colonna sinistra**
- **Modifica dettagli prenotazione:** riferimento e tipo della prenotazione, veicolo, data e ora di ritiro e riconsegna, stato, servizi aggiuntivi con quantità e note speciali. Non c'è un campo per il numero di ospiti (un valore già salvato viene mantenuto).
- **Gestione pagamenti:** importi, stato del pagamento, scadenze, cronologia dei pagamenti, cronologia della prenotazione e inserimento delle note (più sotto).
- **Documenti** e **Consegna e restituzione** (dalla 6.6.0): il contratto di noleggio della prenotazione, le registrazioni dell'avviso di pagamento anticipato, le registrazioni di consegna e riconsegna e il blocco di conservazione. Consulta [Documenti di noleggio](../03-features-usage/rental-documents.md). Non sono disponibili su una prenotazione non ancora salvata.

I riquadri possono essere trascinati e il layout viene memorizzato per ogni utente; l'ordine sopra vale finché non li riorganizzi.

**Badge dello stato del pagamento** nel riquadro Gestione pagamenti: Pagato è verde; Parzialmente pagato, In attesa e In attesa di verifica sono gialli; Non pagato, Non riuscito e Annullato sono rossi; Rimborsato e Parzialmente rimborsato sono blu.

### Il veicolo è nel cestino

Se il veicolo della prenotazione è stato spostato nel cestino o non è più pubblicato, l'elenco dei veicoli lo mostra ancora come selezionato con "— Nel cestino" accanto al nome, e una nota sotto indica che i clienti non possono più aprire la sua pagina e che puoi ripristinarlo dall'elenco Veicoli o scegliere un altro veicolo. Scegliendo un altro veicolo la nota scompare.

### Cambiare il veicolo

Puoi spostare una prenotazione su un altro veicolo con **Aggiorna**. Cosa succede dipende dal denaro:

- **Nessun pagamento ancora effettuato:** la prenotazione viene trattata come effettuata sul nuovo veicolo e ne assume le condizioni di pagamento del residuo. Su un veicolo il cui importo residuo si paga online, diventa una prenotazione con pagamento completo pagata tramite link di pagamento.
- **Un pagamento incassato o in corso** (ad esempio un bonifico bancario in sospeso, un checkout non ancora completato o un pagamento con carta che può essere ritentato): la prenotazione mantiene le condizioni con cui è stata pagata e l'importo residuo non va perso. Puoi spostarla su un altro veicolo dello stesso tipo: i tuoi veicoli tra loro, oppure i veicoli dei venditori tra loro. Con MHM Rentiva Pro 6.7.2 la prenotazione di un venditore si sposta solo sui veicoli dello stesso venditore; uno spostamento sul veicolo di un altro venditore viene rifiutato con "Una prenotazione pagata non può essere spostata sul veicolo di un altro venditore. Annullala e crea una nuova prenotazione." (oppure, mentre un pagamento è in corso, con un avviso che invita ad attendere il pagamento o ad annullarne l'ordine).
- **Tra i tuoi veicoli e quelli dei venditori**, una prenotazione con denaro incassato o in arrivo non viene spostata. Il veicolo resta invariato, il resto del modulo viene salvato e un avviso invita ad attendere il pagamento o ad annullarne l'ordine oppure, per una prenotazione pagata, ad annullarla e crearne una nuova.

### Date e giorni di chiusura

La data e l'ora di riconsegna devono essere successive al ritiro. In caso contrario il browser blocca il salvataggio e, se un intervallo errato arriva comunque al server, non viene salvato e le date restano invariate. Se il veicolo ha giorni di chiusura nel periodo, la prenotazione viene salvata e un avviso li indica.

### Ricevuta del cliente {#customer-receipt}

Quando il cliente ha caricato una ricevuta di bonifico bancario, il riquadro **Ricevuta di pagamento** mostra il file (**Visualizza / Scarica**), il suo stato (Inviata, Approvata o Rifiutata), una **Nota dell'amministratore** e i pulsanti **Approva ricevuta** e **Rifiuta ricevuta**.

---

## 🔄 Quando il prezzo viene ricalcolato

**Aggiorna** ricalcola il prezzo solo quando è cambiato qualcosa che lo influenza: il veicolo, la data o l'ora di ritiro o riconsegna, oppure i servizi aggiuntivi e le loro quantità. Se su una prenotazione pagata modifichi solo lo stato o una nota, il totale e le righe dei servizi aggiuntivi restano invariati.

Quando il prezzo cambia:
- **L'importo già incassato viene mantenuto.** Se prolunghi una prenotazione pagata o la rendi più costosa, diventa una prenotazione con acconto: quanto già pagato è l'acconto, la differenza è l'**Importo residuo**, e lo incassi con **Elabora importo residuo** o inviando un link di pagamento.
- **Un nuovo totale inferiore a quanto incassato non viene salvato.** Veicolo, date e servizi aggiuntivi restano come salvati (le note e gli altri campi vengono salvati) e un messaggio ti invita ad annullare la prenotazione, rimborsare il pagamento e creare una nuova prenotazione.
- **Il totale non può essere modificato** mentre esiste un link di pagamento del residuo per la prenotazione, quando una prenotazione rimborsata otterrebbe un totale più alto, quando la prenotazione è stata pagata in più di una valuta o in una valuta diversa da quella del negozio, oppure quando è stata pagata in un ordine che contiene anche altre prenotazioni o prodotti. Il messaggio indica quale caso si applica; per modificare il prezzo in questi casi, annulla la prenotazione e creane una nuova.

Per una prenotazione con acconto non ancora pagata affatto (nessun pagamento incassato, nessun ordine WooCommerce), un acconto percentuale segue il nuovo totale con la percentuale con cui è stata effettuata la prenotazione: un acconto del 10% resta il 10% del nuovo totale, e l'importo residuo viene aggiornato di conseguenza. La percentuale di acconto attualmente impostata non viene applicata a una prenotazione esistente.

**Negozi che inseriscono i prezzi al netto delle tasse.** Quando una prenotazione di questo tipo viene ricalcolata dopo il pagamento dell'acconto, l'importo residuo tiene conto delle tasse dell'acconto, e la schermata di modifica accetta ogni nuovo totale valido. Quando MHM Rentiva calcola quanto denaro ha trattenuto dopo un rimborso, conta il rimborso al netto delle tasse. Un acconto a importo fisso, una prenotazione collegata a un ordine o una prenotazione con un pagamento mantiene il proprio acconto invariato; solo l'importo residuo segue il nuovo totale.

---

## 💰 Acconto e pagamento del residuo

Il riquadro **Gestione pagamenti** mostra il **Tipo di pagamento** (Acconto o Pagamento completo), il **Metodo di pagamento** (Online o Offline), l'**Importo totale**, l'**Importo dell'acconto**, l'**Importo residuo**, i **Giorni di noleggio** e il **Tipo di acconto**, seguiti dallo stato del pagamento, dalla **Politica di cancellazione** (il termine e se la prenotazione può ancora essere annullata) e dalla **Scadenza del pagamento**.

Una prenotazione con acconto il cui acconto è stato pagato ma che deve ancora un saldo mostra **Parzialmente pagato** nel riquadro e nell'elenco. Una prenotazione creata prima dell'esistenza del sistema di acconto mostra una nota che indica che le informazioni sull'acconto non sono disponibili.

**Pulsanti:**
- **Segna pagamento come ricevuto:** per una prenotazione In attesa o Confermata e non ancora pagata (ad esempio un bonifico bancario che hai verificato). Segna il pagamento come ricevuto e conferma la prenotazione.
- **Elabora importo residuo:** per una prenotazione con acconto il cui acconto è stato pagato e resta un saldo. Registra il saldo come incassato; la prenotazione diventa Confermata, oppure Completata se il noleggio è già terminato.
- **Invia link di pagamento:** invia al cliente via email un link di pagamento per l'importo residuo. Non è disponibile quando l'acconto è stato pagato fuori da WooCommerce; in quel caso usa **Elabora importo residuo**.
- **Annulla senza rimborso:** solo su una prenotazione il cui importo residuo si paga online (consulta [Pagamento del residuo](../02-core-configuration/payments.md#remaining-payment)), una volta scaduto il tempo a disposizione del cliente per pagare. Devi inserire un motivo per la cronologia della prenotazione; una richiesta senza motivo viene rifiutata ("Inserisci prima il motivo per la cronologia della prenotazione."). Quanto pagato dal cliente viene trattenuto e il cliente riceve l'email di annullamento.

Su una prenotazione il cui importo residuo si paga online, **Segna pagamento come ricevuto** ed **Elabora importo residuo** non vengono mostrati, e il cliente non può caricare una ricevuta: ogni pagamento passa da un ordine WooCommerce. Se dopo la consegna del veicolo è ancora dovuto del denaro, il riquadro mostra una riga **Debito non pagato**; invia al cliente un link di pagamento.

**Prenotazioni annullate e chiuse** (dalla 6.6.1)

- **Elabora importo residuo** e **Segna pagamento come ricevuto** sono nascosti su una prenotazione annullata, rimborsata, con mancata presentazione o nel cestino, e una richiesta inviata comunque viene rifiutata. Riapri prima la prenotazione.
- Quando **Elabora importo residuo** registra il residuo, una prenotazione consegnata (in corso) o completata mantiene il proprio stato; una prenotazione in attesa o confermata diventa Confermata, oppure Completata se il noleggio è già terminato. Una prenotazione in attesa viene confermata solo se il veicolo è ancora libero per le sue date.
- **Segna pagamento come ricevuto** compare anche mentre una prenotazione attende il pagamento e mentre una ricevuta di pagamento attende la verifica. Viene nascosto quando la prenotazione è consegnata o chiusa.

### Richieste di noleggio: pagamento al ritiro {#rental-requests}

Con [Pagamento al ritiro](../02-core-configuration/payments.md#pay-at-pickup), una prenotazione dal sito arriva come richiesta e nulla viene pagato online.

| Nell'elenco | Significato |
| :--- | :--- |
| **In attesa**, con "fino al …" sotto | La richiesta attende la tua risposta. La riga ha **Approva** e **Rifiuta**. |
| **Da pagare al ritiro** | Non è stato ancora pagato nulla. L'intero importo è sotto **Importo residuo**. |
| **Pagamento non segnato** | L'orario di ritiro è passato e nessuno ha segnato il pagamento. |
| **Pagato** | Hai segnato il pagamento come ricevuto. |

Il riquadro **Gestione pagamenti** mostra solo ciò che serve alla prenotazione come passo successivo: **Approva richiesta** e **Rifiuta richiesta**, poi **Segna pagamento come ricevuto**, poi **Annulla il segno di pagamento**.

- **Le prenotazioni che inserisci manualmente** per i tuoi veicoli seguono le stesse regole mentre è scelto questo tipo di pagamento: l'intero importo è dovuto al ritiro e non viene offerto alcun acconto né link di pagamento. Non hanno limiti di tempo; una prenotazione In attesa occupa il veicolo finché non la modifichi.
- **Una richiesta pagata che non è stato possibile approvare.** Se segni l'ordine come pagato in WooCommerce mentre le date sono già occupate, la prenotazione resta In attesa e il riquadro spiega perché. Cambia le date o il veicolo mantenendo lo stesso prezzo e approvala, oppure rifiutala e restituisci il denaro manualmente.
- **Uno tra più veicoli:** rifiutare o annullare una prenotazione di una richiesta non tocca le altre.

### Il cliente paga l'importo residuo

Per una prenotazione con acconto, il cliente può fare clic su **Paga importo residuo** in **Il mio account**, nel dettaglio della prenotazione. Viene creato un piccolo ordine WooCommerce per l'importo dovuto e il cliente lo paga con qualsiasi metodo di pagamento attivo sul tuo sito. Se l'acconto è stato pagato fuori dal sito, la pagina indica invece che contatterai il cliente per incassare il saldo. Se l'importo residuo si paga al ritiro e l'acconto non è ancora stato incassato (nessun pagamento registrato e nessun ordine WooCommerce pagato), il pulsante non viene mostrato e il cliente legge "Il tuo acconto non è ancora stato ricevuto. Ti contatteremo per il pagamento."; puoi comunque inviare un link di pagamento dal riquadro dell'acconto.

- Solo il link di pagamento attuale della prenotazione accetta un pagamento. Un link più vecchio indica che l'importo non è più attuale e che il cliente deve chiederne uno nuovo. Una carta rifiutata può essere ritentata sullo stesso link.
- Se l'ordine del pagamento residuo non va a buon fine o viene annullato, la prenotazione non viene annullata. Se un ordine residuo pagato viene annullato in seguito, il denaro resta su quell'ordine; rimborsarlo o ripristinarlo spetta a te.
- Un pagamento tramite il link attuale chiude il saldo solo quando copre l'intero importo dovuto. Un ordine pagato in precedenza che torna allo stato pagato (ad esempio da In sospeso o Annullato) non azzera mai un debito aggiunto successivamente; un avviso indica che il suo pagamento è stato incassato prima del cambio di stato. Un link creato dalla 6.3 o precedente segue la stessa regola; su un negozio con tasse, un link così vecchio può generare questo avviso.
- Se arriva un pagamento per un importo non più attuale, l'importo residuo non viene azzerato. Un avviso resta sulla schermata di modifica della prenotazione con il numero dell'ordine, l'importo incassato e l'importo residuo, finché non fai clic su **L'ho controllato**; correggi il saldo manualmente.

:::info Modificato nella 6.4.0
Un link di pagamento del residuo creato prima dell'aggiornamento può essere rifiutato al checkout a causa di differenze di tasse o di valuta. In tal caso il cliente chiede un nuovo link.
:::

**Denaro da un link di pagamento sostituito** (dalla 6.6.1)

- Quando una prenotazione il cui residuo si paga al ritiro viene ricalcolata, viene creato un nuovo link di pagamento e quello vecchio non viene annullato. Un pagamento tramite il vecchio link viene comunque rifiutato, ma se un pagamento era già iniziato e si completa in seguito, quel denaro viene conteggiato nell'importo pagato e rimborsabile della prenotazione.
- Lo staff vede un avviso che indica l'ordine ("è arrivato un pagamento tramite l'ordine #N, che non ha più un link di pagamento; controllalo"). Un ordine pagato di questo tipo sostituisce un pagamento registrato manualmente, quindi controllalo quando vedi l'avviso.
- Finché quell'ordine resta pagato, il denaro che hai registrato manualmente sulla prenotazione non viene più conteggiato, e un rimborso effettuato sull'ordine sostituisce un rimborso registrato manualmente. L'avviso lo indica.
- Rimborsando entrambi gli ordini in WooCommerce, il totale viene registrato nel record di rimborso della prenotazione.
- Un vecchio link non pagato e abbandonato non impedisce più di cambiare il veicolo o il venditore. Un vecchio ordine in attesa di bonifico bancario invece sì: annulla quell'ordine se il bonifico non arriverà.
- In **Il mio account**, la cronologia della prenotazione elenca gli ordini di pagamento del residuo come **Saldo pagato**, anche quando a essere pagato è stato il primo ordine.

---

## 🧾 Cronologia della prenotazione

Il riquadro **Gestione pagamenti** termina con la **Cronologia della prenotazione**.

- **Aggiungi nota:** scrivi una nota, scegli il **Tipo** (**Nota** o **Contatto con il cliente**) e fai clic su **Aggiungi nota**. Una nota vuota viene rifiutata senza bloccare **Aggiorna**, e il risultato viene mostrato all'interno del riquadro. MHM Rentiva scrive autonomamente le righe di stato, pagamento e sistema.
- **Cronologia:** dalla più recente, ogni riga con il suo tipo (Nota, Cambio di stato, Aggiornamento del pagamento, Contatto con il cliente, Sistema), la data e il nome "Da". Le righe scritte dai processi automatici mostrano **Sistema**. Solo le ultime cinque sono aperte; le altre sono raccolte sotto "+ N altre voci".
- Ogni modifica del pagamento corrisponde a una riga, ad esempio "Pagamento: In attesa → Parzialmente pagato". L'approvazione dell'acconto, il pagamento del residuo, un ordine WooCommerce, un rimborso, un annullamento automatico, un ricalcolo del prezzo con **Aggiorna** e un cambio del tipo di pagamento scrivono tutti una riga di questo tipo.
- Altre righe: la chiusura della consegna a mano di un rimborso, il motivo per cui non è dovuto alcun rimborso, un'email inviata al cliente e la creazione o l'invio via email del link di pagamento del residuo.
- Le note sono incluse nell'esportazione dei dati personali del cliente. La cronologia in Il mio account del cliente non mostra le righe di pagamento.

---

## ❌ Annullamento e rimborso {#cancellation-and-refund}

**Annulla prenotazione** nel riquadro **Stato prenotazione** annulla una prenotazione In attesa o Confermata. Avvia il rimborso di quanto pagato (tranne in un [ordine condiviso](#shared-orders)) e invia una notifica al cliente e all'amministratore. Un noleggio già iniziato non può essere annullato qui.

Scegliere **Annullato** nell'elenco **Stato** e premere **Aggiorna** produce esattamente lo stesso effetto. Le altre modifiche apportate contemporaneamente nel modulo non vengono salvate, e la schermata lo indica ("modifica prima la prenotazione, poi annullala"). Un utente senza permessi sui pagamenti non vede **Annullato** nell'elenco degli stati.

**Termine di annullamento.** Il termine viene calcolato a ritroso dal ritiro (**Impostazioni › Prenotazione › Termine di annullamento (ore)**). Un cliente non può annullare dopo tale termine. L'annullamento da parte dell'amministratore ignora il termine e rimborsa l'intero saldo rimborsabile, tranne in un [ordine condiviso](#shared-orders). Nel riquadro Gestione pagamenti le frasi "Questa prenotazione può essere annullata." e "Periodo di cancellazione scaduto." compaiono solo sulle prenotazioni aperte; quelle annullate, completate e rimborsate mantengono solo le righe del termine.

**Riquadro Rimborso.** La prima riga è **Stato del rimborso:** (ad esempio Rimborso in corso, In attesa di consegna a mano, Consegna a mano confermata, Rimborsato tramite il gateway di pagamento, Nessun rimborso era dovuto).
- **Elabora rimborso** compare per una prenotazione annullata con un saldo rimborsabile; completa il rimborso o lo ritenta. Se parte del denaro è già stata restituita, offre il resto.
- Una prenotazione WooCommerce pagata e non annullata mostra "Può essere rimborsato dalla schermata dell'ordine WooCommerce."
- Per il denaro offline il riquadro elenca **Canale**, **Pagato**, **Già rimborsato** e **Residuo rimborsabile**.

**Consegna a mano (contanti, bonifico bancario).** Quando il rimborso viene restituito manualmente, lo stato indica **In attesa di consegna a mano**. Dopo aver consegnato il denaro, inserisci un eventuale **Riferimento del pagamento (facoltativo)** e fai clic su **Conferma consegna a mano**. La cronologia della prenotazione lo registra e, se è stato inserito un riferimento, il cliente riceve un'email che indica che il rimborso è stato trasferito con quel riferimento. Per un rimborso consegnato a mano, il cliente riceve l'email di MHM Rentiva "il rimborso ti verrà trasferito manualmente" e non l'email "ordine rimborsato" di WooCommerce; quando l'email di MHM Rentiva è disattivata o non c'è un indirizzo, resta quella di WooCommerce. Un rimborso restituito tramite il gateway di pagamento mantiene l'email di WooCommerce.

**Da verificare.** Quando un annullamento automatico trova un ordine pagato e nessun movimento di denaro, lo stato indica **Da verificare**. **Annulla e avvia il rimborso** annulla e avvia il rimborso. **Nessun rimborso dovuto** chiude la verifica; devi scrivere il motivo in **Perché non è dovuto alcun rimborso?**, e viene registrato nella cronologia. Se la prenotazione è già annullata, rimborsa prima l'ordine pagato dalla schermata dell'ordine WooCommerce. In un [ordine condiviso](#shared-orders), rimborsa solo la riga di questa prenotazione.

Dalla 6.6.0, una prenotazione finisce in **Da verificare** anche quando annulli il suo ordine pagato in WooCommerce (consulta [Ordini pagati annullati e verifica del rimborso](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Finché ci sono prenotazioni in attesa, l'elenco delle prenotazioni mostra un avviso persistente con il numero di quelle in attesa, ad esempio "1 prenotazione è in attesa di verifica del rimborso: contiene denaro pagato che richiede una tua decisione", e un link all'elenco filtrato su di esse.

### Un ordine con più prenotazioni o prodotti {#shared-orders}

Un cliente può pagare due noleggi, oppure un noleggio e un prodotto del negozio, in un unico ordine. Dalla 6.10.0, **annullare una di queste prenotazioni rimborsa solo la sua quota**, tramite il metodo di pagamento dell'ordine, e non tocca le altre prenotazioni. Il riquadro **Rimborso** mostra l'importo prima dell'annullamento. Un metodo di pagamento che non può restituire il denaro da solo, come il bonifico bancario, lascia la quota nello stato **In attesa di consegna a mano**.

**Quando decide una persona.** Se la quota non può essere calcolata con certezza, nulla viene rimborsato automaticamente. Con Pro, succede anche quando l'ordine contiene la prenotazione di un altro venditore. La prenotazione annullata ti attende allora in **Da verificare**:

1. Apri la prenotazione. Il riquadro **Rimborso** indica ciascun ordine e l'importo che appartiene a questa prenotazione, ad esempio "Ordine #123, solo la riga di questa prenotazione: …".
2. Segui quel link fino alla schermata dell'ordine WooCommerce e rimborsa **la riga di questa prenotazione**, con quell'importo. Non rimborsare l'intero ordine.
3. Torna alla prenotazione. Quello che indica ora il riquadro dipende da chi ha inviato il denaro:
   - Lo ha restituito il metodo di pagamento: **Da verificare — il pagamento di questa prenotazione è stato rimborsato**. Non resta nulla da pagare.
   - WooCommerce lo ha solo registrato (il pulsante di rimborso manuale, un bonifico bancario): **Da verificare — il rimborso è registrato; controlla che il denaro sia stato inviato**. Verifica che l'importo sia arrivato al cliente; in caso contrario, trasferiscilo manualmente. Non registrare di nuovo il rimborso.
4. Scrivi una breve nota e premi **Chiudi la verifica**. La cronologia della prenotazione lo registra.

**Rimborsa sempre una riga.** Un importo inserito senza scegliere una riga non viene assegnato a nessuna prenotazione, e le prenotazioni di quell'ordine vengono messe in verifica del rimborso. L'ordine riceve una nota. Se il denaro era destinato a una prenotazione, elimina quel rimborso e inseriscilo di nuovo sulla riga di quella prenotazione con il pulsante di rimborso manuale: non invia denaro una seconda volta.

Il mio account, le email e le schermate delle prenotazioni mostrano quanto è stato pagato e rimborsato per quella prenotazione, non per l'intero ordine.

**Il rimborso è stato inviato, ma nell'ordine non risulta registrato.** Lo vedi quando il metodo di pagamento ha inviato il denaro e WooCommerce non è riuscito a salvare il rimborso. Non rimborsarlo di nuovo: verifica con il metodo di pagamento, poi registralo manualmente nell'ordine. Fino ad allora MHM Rentiva non avvia altri rimborsi su quell'ordine.

**Rimborso dalla schermata dell'ordine WooCommerce.** Se lì un ordine viene rimborsato completamente:
- Una prenotazione non ancora iniziata (In attesa, In attesa di pagamento, Confermata) viene annullata e le sue date vengono liberate; lo stato del pagamento diventa Rimborsato.
- Un noleggio completato resta come **Rimborsato**.
- Un noleggio in corso mantiene le proprie date, perché il veicolo è presso il cliente; lo chiudi tu.
- Il cliente riceve un'unica email di rimborso e nessuna email separata di "prenotazione annullata".

**Un rimborso che va a buon fine solo in parte** (dalla 6.6.1). Quando un rimborso su più ordini riesce solo in parte, la schermata mostra un avviso giallo con l'importo restituito, invece di un errore rosso, e la pagina non si ricarica automaticamente. Controlla nel riquadro del rimborso cosa resta dovuto.

**Un ordine non ancora pagato.** Dalla 6.9.0, annullare una prenotazione di un ordine di questo tipo rimuove solo la sua riga; il cliente paga il resto. L'ordine riceve una nota. Se il cliente aveva già avviato un pagamento in quel momento, questo potrebbe comunque arrivare per l'importo precedente: confronta il totale dell'ordine con il tuo fornitore di pagamento. WooCommerce non rimborsa più del totale dell'ordine, quindi restituisci la differenza dal pannello del fornitore di pagamento.

---

## ✉️ Invia email al cliente {#send-email-to-customer}

Il riquadro **Invia email al cliente** mostra il nome e l'email del cliente, poi:
1.  **Tipo email:** **Conferma della prenotazione**, **Promemoria della prenotazione**, **Annullamento della prenotazione** o **Messaggio personalizzato**.
2.  **Oggetto** e **Messaggio:** scegliendo un tipo, entrambi vengono compilati dal template corrispondente in **Impostazioni → Template email**; puoi modificarli prima dell'invio (se cambi di nuovo il tipo, ti viene chiesta conferma prima di sostituire le tue modifiche). **Messaggio personalizzato** parte vuoto e richiede sia un oggetto sia un messaggio.
3.  **Invia email.**

Il tipo **Annullamento della prenotazione** compila oggetto e messaggio e invia. Se il cliente ha disattivato le notifiche automatiche, il riquadro lo indica; un'email che invii da qui viene comunque spedita. Un'email inviata viene registrata nella cronologia della prenotazione.

---

## 🆔 ID visualizzato

Gli elenchi e i widget delle prenotazioni mostrano il numero dell'ordine WooCommerce quando l'integrazione con WooCommerce è attiva; altrimenti mostrano il numero proprio della prenotazione. In questo modo il numero che vede il cliente coincide con quello nel pannello di amministrazione.

---

### Riepilogo della sezione
- Filtra l'**elenco** per stato, pagamento, metodo, ID prenotazione o targa, oppure passa al **Calendario**.
- **Nuova prenotazione** inserisce le richieste telefoniche e di persona; le prenotazioni offline che inserisci non vengono mai annullate automaticamente.
- **Aggiorna** ricalcola il prezzo solo quando cambia un dato che influisce sul prezzo e non riduce mai l'importo incassato.
- Tieni traccia di acconti e saldi in **Gestione pagamenti**; usa **Elabora importo residuo** o **Invia link di pagamento**.
- **Annulla prenotazione** e **Annullato + Aggiorna** fanno la stessa cosa e avviano il rimborso, tranne in un ordine condiviso con altre prenotazioni o prodotti.
- La **Cronologia della prenotazione** registra ogni modifica di pagamento, stato ed email.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Una prenotazione annullata rimborsa la sua quota di un ordine condiviso; un rimborso inviato ma assente nell'ordine viene segnalato e non inviato di nuovo. |
| 29.12.2026 | 6.9.0 | Richieste di noleggio: approva o rifiuta, segna il pagamento e annulla il segno. |
| 27.12.2026 | 6.8.0 | Annullare una prenotazione di un ordine condiviso non rimborsa più l'ordine: rimborsa la sua riga, poi chiudi la verifica. |
| 23.12.2026 | 6.7.0 | Limiti dei giorni di noleggio per le prenotazioni inserite o modificate dallo staff, **Salva al di fuori delle regole di noleggio** e la riga Differenza giornaliera. |
| 15.12.2026 | 6.6.2 | L'avviso per un pagamento tramite un link di pagamento del residuo sostituito indica anche che il denaro e i rimborsi registrati manualmente vengono sostituiti dall'ordine pagato. |
| 15.12.2026 | 6.6.1 | Pulsanti di pagamento nascosti sulle prenotazioni annullate, rimborsate, con mancata presentazione e nel cestino; la registrazione del residuo mantiene lo stato di una prenotazione consegnata o completata; **Segna pagamento come ricevuto** anche sulle prenotazioni in attesa di pagamento; rimborso parziale mostrato come avviso; denaro da un link di pagamento del residuo sostituito conteggiato e rimborsato; **Saldo pagato** nella cronologia di Il mio account. |
| 14.12.2026 | 6.6.0 | Avviso di verifica del rimborso ed elenco filtrato, metodo di pagamento effettivo nell'elenco, riquadri Documenti e Consegna e restituzione, prenotazioni conservate saltate dallo spostamento nel cestino e dall'eliminazione di gruppo. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Annulla senza rimborso richiede un motivo anche lato server; nessun Paga importo residuo prima dell'incasso dell'acconto; una prenotazione pagata resta presso il proprio venditore (Pro). |
| 02.12.2026 | 6.5.1 | Ordine della vista calendario in base al ritiro più vicino; colonne ID, Tipo e Acconto nascoste per impostazione predefinita; importo residuo barrato. |
| 01.12.2026 | 6.5.0 | Pagamento online del residuo nella schermata di modifica (Annulla senza rimborso, pulsanti nascosti), cambio del veicolo mentre è in corso un pagamento, ricalcolo al netto delle tasse, regola dell'ordine di pagamento del residuo e pulsante Esporta (Pro). |
| 18.11.2026 | 6.4.0 | Schede, filtri e calendario della flotta nell'elenco delle prenotazioni; layout delle schermate di nuova prenotazione e di modifica; riquadro Gestione pagamenti con cronologia; regole di ricalcolo del prezzo; annullamento e rimborso dalla schermata di modifica; conferma della consegna a mano; le prenotazioni manuali offline non vengono più annullate automaticamente. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 27.03.2026 | 4.23.0 | Documentati gli orari nel popup del calendario, l'ID visualizzato e gli hook di stato. |
| 19.03.2026 | 4.21.2 | Elenco delle prenotazioni, calendario, inserimento manuale e gestione dei pagamenti riscritti in base all'interfaccia reale. |
| 18.03.2026 | 4.21.0 | Prima versione creata. |
