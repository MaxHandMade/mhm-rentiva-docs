---
id: rental-documents
title: "Documenti di noleggio"
sidebar_label: "Documenti di noleggio"
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Dalla versione 6.6.0
I documenti di noleggio sono una novità della versione 6.6.0. Tutto ciò che è descritto qui è disattivato o vuoto per impostazione predefinita; l'aggiornamento non cambia nulla finché non lo attivi.
:::

:::caution Esclusione di responsabilità
MHM Rentiva è un software. Registra ed emette documenti, ma i tuoi obblighi legali restano a tuo carico. Fai verificare dal tuo avvocato il testo del contratto e gli avvisi che utilizzi.
:::

MHM Rentiva può conservare una registrazione sigillata di ciò che è stato comunicato al cliente e che il cliente ha accettato, e delle condizioni in cui il veicolo è stato consegnato e riconsegnato. Lavori con queste registrazioni nella schermata della prenotazione, in due riquadri: **Documenti** e **Consegna e restituzione**.

Per prima cosa configura i dati della tua azienda e il periodo di conservazione: consulta [Impostazioni di prenotazione](../02-core-configuration/booking-settings.md), sezione **Dati dell'azienda e registri delle prenotazioni**. I documenti identificano la tua azienda con questi dati. Per il regolamento turco sul noleggio del 2027, consulta [Regolamento turco sul noleggio 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Cosa viene memorizzato

Un documento viene **sigillato** al momento della sua creazione: il suo contenuto viene fissato e gli viene assegnata un'impronta digitale, quindi non può essere modificato in seguito. Una correzione non sovrascrive mai un documento; apre una nuova versione e la versione precedente resta registrata.

| Documento | Quando viene creato |
| :--- | :--- |
| **Avviso di pagamento anticipato** | Ogni volta che l'avviso viene mostrato al checkout (quando l'avviso di pagamento anticipato è attivo). La registrazione conserva la versione del testo, l'importo, la modalità, se il cliente ha spuntato la casella e se la pagina lo ha effettivamente mostrato. |
| **Contratto di noleggio** | Quando il cliente accetta il testo del contratto al checkout (**Richiedi il contratto di noleggio** attivo). Il testo accettato dal cliente viene sigillato insieme ad azienda, locatario, veicolo, date, luoghi di ritiro e riconsegna, servizi aggiuntivi, totali e condizioni di cancellazione. |
| **Verbale di consegna del veicolo** | Quando lo emetti da **Consegna e restituzione**. |
| **Verbale di riconsegna del veicolo** | Quando lo emetti da **Consegna e restituzione**. |

:::note Prenotazioni non salvate
Una prenotazione non ancora salvata non ha documenti. Il riquadro **Documenti** indica "Salva prima la prenotazione: i documenti vengono emessi per una prenotazione salvata." Salva la prenotazione, poi emetti i documenti.
:::

## Il riquadro Documenti

![Il riquadro Documenti in una prenotazione: avviso di pagamento anticipato, contratto di noleggio, verbale di consegna del veicolo e riga Conservazione](/img/docs/screens/booking-documents-box.webp)

Il riquadro **Documenti** si trova nella colonna laterale della schermata della prenotazione. Mostra:

- **Avviso di pagamento anticipato:** ogni visualizzazione, con la versione del testo e l'indicazione se è stato mostrato nella pagina di pagamento ("Mostrato nella pagina di pagamento") o confermato senza che la pagina fosse verificata ("Confermato; la visualizzazione nella pagina non è stata verificata"). La pagina non viene verificata quando il tuo tema rimuove l'hook dell'avviso al checkout.
- **Contratto di noleggio:** la versione, quando il cliente lo ha accettato, se è stato accettato online ("Accettato online") o firmato su carta, lo stato di consegna, l'impronta digitale e la riga **Conservazione**.
- **Verbali di consegna e riconsegna,** con le relative versioni e lo stato di consegna.

### Sigillare il contratto

Il testo del contratto accettato viene sigillato automaticamente quando viene effettuata la prenotazione. Se la sigillatura non riesce, il pagamento viene comunque completato e il riquadro mostra un pulsante **Sigilla**; premilo per sigillare il testo accettato dal cliente. Una prenotazione senza registrazione di accettazione (il contratto era disattivato oppure la prenotazione è stata inserita dal personale) non ha alcuna copia da consegnare, e il riquadro ne indica il motivo.

### Consegnare la copia al locatario

- **Consegna copia** invia il contratto sigillato al locatario via e-mail (modello e-mail **Copia del contratto di noleggio (Cliente)**).
- **Stampa** apre una vista di stampa. Dopo averla consegnata, premi **Segna come consegnata** per registrarlo.
- Una prenotazione senza indirizzo e-mail può essere consegnata solo su carta.
- Se il veicolo, le date o il totale sono cambiati dopo l'accettazione da parte del locatario, la copia contiene un'appendice, **Modifiche successive all'accettazione**, che mostra entrambi i valori. La stessa modifica viene aggiunta una sola volta.

Ogni consegna viene registrata: "Inviato via e-mail", "Consegnato su carta" oppure l'e-mail non è stata inviata.

- Se il veicolo, le date o il totale sono cambiati dopo l'accettazione da parte del locatario e l'elenco delle modifiche non è ancora stato salvato, l'apertura di **Stampa** non lo salva più automaticamente. La pagina avvisa "Non consegnare questa copia" e offre **Salva e stampa**, che salva l'elenco e riapre il contratto con l'elenco incluso.
- Una copia cartacea viene confermata (**Segna il contratto e il verbale stampati come consegnati** nel riquadro **Consegna e restituzione**, **Segna come consegnata** nel riquadro **Documenti**) solo se l'elenco delle modifiche è salvato e la copia è stata stampata dopo l'ultima modifica. In caso contrario ti viene chiesto di aprire Stampa, scegliere **Salva e stampa**, consegnare quella copia e poi confermare; se la copia è stata stampata prima della modifica, stampala di nuovo. Una copia inviata via e-mail salva l'elenco da sola, come prima.
- Una prenotazione nel cestino non riceve verbali di ritiro o riconsegna, copie del contratto né registrazioni di consegna. Ripristinala prima; dopodiché potrà essere di nuovo modificata.

### Modalità test

Quando la modalità test delle e-mail è attiva (consulta [Configurazione e-mail](../02-core-configuration/email-configuration.md)), una copia inviata dal riquadro arriva solo al tuo indirizzo di test. Il riquadro mostra "Inviato in modalità test: non è arrivato al locatario". Una copia inviata in modalità test non conta come consegnata: quando disattivi la modalità test, il locatario riceve comunque una copia reale. Una consegna effettuata in modalità test lascia una nota nella cronologia della prenotazione.

## Il riquadro Consegna e restituzione

![La scheda Consegna del riquadro Consegna e restituzione, prima dell'emissione del verbale](/img/docs/screens/booking-handover-form.webp)

![La scheda Riconsegna, con i valori alla consegna accanto ai valori alla riconsegna](/img/docs/screens/booking-return-tab.webp)

Il riquadro **Consegna e restituzione** contiene le schede **Consegna** e **Riconsegna**. Funziona senza dover salvare di nuovo la prenotazione e ogni scheda mostra come il locatario riceverà il verbale.

**Verbale di consegna.** Inserisci l'ora e il luogo, il chilometraggio, il livello di carburante o di carica, i danni e i guasti già presenti sul veicolo, il controllo delle dotazioni (un elemento non spuntato viene registrato come mancante), i conducenti (nome e se la patente è stata visionata ed è valida per il veicolo; i numeri di patente non vengono registrati), il membro del personale e una nota. Un'unica azione consegna al locatario prima la copia del contratto, poi il verbale. Se la prenotazione non ha una registrazione di accettazione, indichi un motivo per proseguire e questo viene riportato nel verbale. Al momento dell'emissione puoi anche impostare lo stato della prenotazione su in corso. Le note su danni e guasti sono su più righe: le interruzioni di riga vengono mantenute nel verbale e nella copia stampata ("Dove sul veicolo" resta su una sola riga).

**Verbale di riconsegna.** Mostra i valori della consegna accanto ai valori alla riconsegna. I danni registrati alla consegna compaiono come "alla consegna" e i nuovi danni vengono aggiunti. Una **Restituzione senza contatto (il locatario ha lasciato il veicolo)** registra quando il locatario ha lasciato il veicolo; se il verbale non viene inviato via e-mail, il riquadro ti avvisa. Puoi registrare gli oggetti trovati nel veicolo e impostare la prenotazione come completata. Un verbale di riconsegna richiede un verbale di consegna ricevuto dal locatario; in sua assenza, indichi un motivo e questo viene riportato nel verbale.

**Consegna.** Scegli e-mail, copia stampata o entrambe. Con la modalità cartacea, il contratto, l'appendice e il verbale vengono stampati su un'unica pagina e **Segna il contratto e il verbale stampati come consegnati** li registra insieme. Finché la consegna non è confermata, il riquadro mostra "Sigillato, non ancora consegnato al locatario", con **Invia via e-mail** e **Stampa**.

**Correzioni.** Un verbale già consegnato non può essere modificato. **Apporta una correzione (apre la versione N)** apre una nuova versione; le motivazioni della versione precedente vengono riportate, e la versione precedente resta valida finché non viene emessa quella nuova. Una prenotazione cancellata o rimborsata non può ricevere un nuovo verbale.

I modelli e-mail sono **Verbale di consegna del veicolo (Cliente)** e **Verbale di restituzione del veicolo (Cliente)**; riportano il canale per le contestazioni che hai impostato come contatto per guasti e incidenti.

Sugli schermi stretti, le scorciatoie del livello di carburante (un quarto, metà, tre quarti e pieno) vanno a capo insieme sulla riga successiva (dalla versione 6.6.1).

## Veicoli dei venditori (Pro)

Quando un veicolo appartiene a un venditore di **MHM Rentiva Pro**, i dati aziendali nei suoi documenti restano quelli del sito. I documenti intestano il blocco del sito come **Piattaforma intermediaria** e aggiungono una riga **Proprietario del veicolo** con i dati del venditore: il nome del titolare del conto (o il nome visualizzato), la città, l'ufficio delle imposte e il codice fiscale di 10 cifre. Un numero di 11 cifre è un numero di identità personale e non viene mai inserito nel documento del locatario. I dati sono una dichiarazione del venditore e non vengono verificati; il titolare del conto è il campo di pagamento, quindi il nome mostrato è quello inserito dal venditore. La riga viene fissata quando il documento viene sigillato.

Nel riquadro **Documenti** il personale vede un avviso: "Questo veicolo appartiene a un venditore. I dati aziendali nei suoi documenti sono quelli del sito." Per i siti senza venditori non cambia nulla. Questa funzione continua a operare anche dopo la scadenza della licenza.

## Blocco di conservazione

Con **Conserva i documenti di prenotazione (anni)** impostato su un valore superiore a 0, una prenotazione andata a buon fine viene conservata integralmente fino alla fine del periodo di conservazione che hai impostato. Una prenotazione va a buon fine quando al locatario è stato consegnato un documento, oppure quando è stata pagata e poi confermata, messa in corso o completata.

**Cosa fa il blocco:**

- La prenotazione non può essere spostata nel cestino né eliminata; i link per il cestino e l'eliminazione non vengono mostrati.
- Una richiesta di cancellazione dei dati personali non la rende anonima. La richiesta viene chiusa indicando che la prenotazione è conservata fino a una certa data; ripeti la richiesta dopo quella data.
- Le azioni di gruppo **Sposta nel cestino**, **Elimina definitivamente** e **Svuota il cestino** saltano le prenotazioni bloccate e un avviso indica quante ne sono state conservate: "N prenotazioni conservate fino alla fine del periodo di conservazione che hai impostato (la prima: data)".
- Vengono conservate anche le voci del registro e-mail della prenotazione (consulta [Privacy e dati personali](./privacy-personal-data.md)).

**Quando inizia e quando finisce.** Il periodo decorre dall'ultimo documento o dal momento in cui la prenotazione ha soddisfatto per la prima volta i requisiti (per una prenotazione esistente prima dell'aggiornamento, dalla fine del noleggio). Ridurre il numero di anni non accorcia una data già esistente; aumentarlo la estende a partire dall'ultimo documento. Una volta iniziato, il blocco resta anche se lo stato o il pagamento vengono annullati in seguito.

**La riga Conservazione.** Il riquadro **Documenti** mostra la data: "conservata fino al" seguito dalla data. La mostra solo finché la prenotazione è bloccata; una prenotazione non bloccata non mostra alcuna data di conservazione.

### Sbloccare indicando una motivazione

Un amministratore può premere **Rimuovi il blocco di conservazione**, scrivere la **Motivo** e confermare con **Rimuovi il blocco**. Usalo solo quando i documenti non devono più essere conservati, ad esempio per decisione di un tribunale o di un'autorità, oppure quando una prenotazione è stata segnata come pagata per errore. La rimozione viene registrata con il tuo nome, l'ora e la motivazione, e viene aggiunta una nota alla cronologia della prenotazione. Non è possibile farlo mentre il noleggio è in corso; fallo dopo la riconsegna del veicolo. Se in seguito viene sigillato un nuovo documento, il blocco si riattiva.

:::caution Rimozione del plugin
Se rimuovi MHM Rentiva con **CANCELLA TUTTI I DATI ALLA DISINSTALLAZIONE** attivo, le prenotazioni ancora soggette al periodo di conservazione che hai impostato vengono conservate insieme ai relativi verbali. Il report di disinstallazione ti indica quante sono. Gli altri dati vengono eliminati come di consueto. Consulta [Manutenzione](../02-core-configuration/maintenance.md).
:::

Aprire la pagina di stampa di un contratto non riattiva un blocco rimosso; solo il salvataggio lo fa. Quando il salvataggio dell'elenco delle modifiche riattiverebbe il blocco, il testo sopra il pulsante **Salva e stampa** lo segnala (dalla versione 6.6.1).

## Prenotazioni i cui dati personali sono stati cancellati

Quando i dati personali di una prenotazione sono stati cancellati, i suoi riquadri non hanno pulsanti e indicano: "I dati personali di questa prenotazione sono stati cancellati; non è possibile emettere nuovi documenti." Se in quel momento era in corso l'invio di una copia e la cancellazione è avvenuta prima, l'e-mail viene inviata ma nessuna consegna viene registrata, e un avviso lo segnala. Una richiesta di cancellazione che arriva mentre è in corso l'invio di un documento trattiene la prenotazione per circa due minuti ("Questa richiesta è ancora in elaborazione. Riprova tra qualche secondo.") e poi viene eseguita di nuovo.

### Riepilogo della sezione
- I documenti vengono creati dalla schermata della prenotazione (**Documenti**, **Consegna e restituzione**); un documento sigillato non viene mai modificato, ma solo corretto con una nuova versione.
- Consegna ogni verbale via e-mail o su carta; la modalità test non conta mai come consegna.
- Con **Conserva i documenti di prenotazione (anni)** impostato su un valore superiore a 0, le prenotazioni andate a buon fine non possono essere eliminate né rese anonime fino alla fine del periodo di conservazione che hai impostato. Se necessario, rimuovi il blocco indicando una motivazione.
- Le prenotazioni non salvate e quelle i cui dati personali sono stati cancellati non ricevono nuovi documenti.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Le note su danni e guasti nei verbali di consegna e riconsegna sono su più righe. |
| 15.12.2026 | 6.6.1 | La pagina di stampa di un contratto non salva nulla e non riattiva un blocco di conservazione rimosso; **Salva e stampa** salva l'elenco delle modifiche; una copia cartacea viene confermata solo con le modifiche attuali; una prenotazione nel cestino non riceve documenti né registrazioni di consegna; le scorciatoie del carburante vanno a capo insieme sugli schermi stretti. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Pagina creata: riquadro dei documenti, verbali di consegna e riconsegna, veicoli dei venditori, blocco di conservazione. |
