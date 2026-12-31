---
id: messages
title: "Sistema di messaggistica"
sidebar_position: 12
slug: /features-usage/messages
---
![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

I messaggi sono le conversazioni tra i tuoi clienti, i tuoi venditori e te. Un cliente scrive da **Il mio account > Messaggi**, un venditore dalla scheda **Messaggi** del pannello del venditore, e tu leggi e rispondi a tutto in **MHM Rentiva > Messaggi**. Un numero sulla voce di menu indica quante conversazioni non sono state lette.

:::note Messaggi dal modulo di contatto
I messaggi che i visitatori inviano tramite il [modulo di contatto](./shortcodes/contact.md) del sito si trovano in un elenco diverso: **MHM Rentiva > Messaggi di contatto**. Lì la prenotazione selezionata viene mostrata sul messaggio, il filtro per tipo corrisponde ai tipi presenti nel modulo e si trovano la protezione antispam del modulo e il filtro **Spam**. Questa pagina riguarda le conversazioni dei clienti e dei venditori che hanno effettuato l'accesso.
:::

---

## Chi riceve la domanda di un cliente {#who-gets-a-customers-question}

Un cliente non sceglie mai a chi scrivere. Decide il sito:

- Una domanda su **un veicolo di un venditore** o sul **profilo di un venditore** va a quel venditore. Tu vedi comunque la conversazione e puoi scriverci.
- Una domanda su **un veicolo proprio del sito** e una **domanda generale** arrivano a te.
- Una domanda su una **prenotazione** va al venditore del veicolo prenotato, oppure a te se il veicolo è del sito.

Puoi invece far arrivare tutte le domande a te: apri **MHM Rentiva > Messaggi**, scegli **Impostazioni dei messaggi** e nella scheda **Domande dei clienti** seleziona **Alla gestione del sito**. Consulta [Impostazioni dei messaggi](../02-core-configuration/message-settings.md#customer-questions). Senza il marketplace dei venditori, tutte le domande arrivano a te.

Quando viene aggiornato un sito che usava già i messaggi, un avviso ti informa una sola volta che ora le domande dei clienti vanno al venditore; **Configura** apre l'impostazione e **Ignora** chiude l'avviso.

---

## La schermata Messaggi

In alto, tre valori mostrano **In attesa di risposta**, **Non letti** e **Conversazioni totali**. Sotto di essi l'elenco viene filtrato in due modi.

Le **caselle** (visibili quando il marketplace dei venditori è attivo) ordinano le conversazioni in base all'interlocutore:

| Casella | Cosa contiene |
| :--- | :--- |
| **Tutto** | Tutte le conversazioni. |
| **Veicoli propri** | Domande sui tuoi veicoli e sulle tue prenotazioni. |
| **Domande generali** | Domande che non riguardano un veicolo. |
| **Conversazioni dei venditori** | Conversazioni tra un cliente e un venditore. |
| **Segnalate** | Conversazioni che un cliente o un venditore ti ha segnalato. |
| **Senza risposta da 24 ore** | Conversazioni dei venditori a cui nessuno ha risposto da 24 ore. |

Una riga sopra l'elenco indica dove vanno ora le domande dei clienti, con un link **Cambia** all'impostazione.

Le **schede di stato** (**Tutto**, **In attesa**, **Risposto**, **Chiuso**) restringono ulteriormente l'elenco, e la casella di ricerca e i filtri per categoria e priorità agiscono in aggiunta a entrambi. Le colonne sono **Oggetto**, **Cliente**, una colonna che dipende dalla casella (a chi è andata, il veicolo, la prenotazione, la categoria o il venditore), **Stato**, **Priorità** e **Ultima attività**. Seleziona più righe per cambiarne lo stato insieme o spostarle nel cestino con **Azioni di gruppo**.

Su uno schermo largo 782 px o meno ogni riga diventa una scheda.

---

## Leggere e rispondere a una conversazione

Apri una conversazione per vedere l'intero thread, i dati del cliente e la prenotazione collegata. In fondo scrivi la tua risposta; **Rispondi e chiudi** risponde e chiude in un solo passaggio. Nella colonna laterale puoi cambiare **Stato**, **Priorità** e **Categoria**; le modifiche vengono salvate subito. Una conversazione chiusa può essere riaperta con **Riapri conversazione**.

Ciò che scrivi in una conversazione con un venditore è visibile a entrambe le parti.

### Informazioni su una conversazione con un venditore

Una conversazione tra un cliente e un venditore ha una casella **Informazioni su questa conversazione** che indica il cliente, il venditore, il veicolo e la prenotazione.

- **I dati di contatto sono nascosti.** Finché un cliente non ha una prenotazione confermata, in corso o completata con quel venditore, numeri di telefono, indirizzi e-mail e link vengono rimossi dai suoi messaggi per l'altra parte. Tu vedi sempre l'originale: **Mostra ciò che è nascosto** evidenzia ciò che è stato rimosso, e l'oggetto viene mostrato così come è stato scritto.
- **Segnalazioni.** Entrambe le parti possono segnalarti una conversazione. La casella mostra cosa ha segnalato ciascuna parte; **Chiudi la segnalazione** indica che l'hai esaminata. La conversazione in sé resta invariata.

### Avvisare un venditore

Se un venditore viola le regole in una conversazione, scegli **Avvisa il venditore** nella stessa casella. Una finestra di dialogo chiede una **Motivazione** (dirottare il cliente fuori dal sito, condividere dati di contatto, linguaggio scortese o irrispettoso, informazioni fuorvianti o altro) e una **Nota per il venditore** di massimo 500 caratteri, e ti indica quanti avvisi ha già il venditore e a quale numero è consigliata la sospensione del venditore. Puoi chiudere la segnalazione del cliente nello stesso passaggio. Solo il venditore vede l'avviso, nel pannello del venditore e via e-mail; il cliente no. Il pulsante è disattivato per un venditore non attivo.

Avvisi, punteggio di affidabilità e sospensione di un venditore sono trattati in [Gestione dei venditori](../05-vendor/vendor-management.md).

---

## Il promemoria delle 24 ore

Quando il messaggio di un cliente a un venditore resta senza risposta per 24 ore, il sito invia un'e-mail su quella conversazione al venditore (se è ancora possibile scrivergli) e una a te. L'attesa termina con qualsiasi risposta, inclusa la tua, o quando la conversazione viene chiusa. Le stesse conversazioni compaiono nella casella **Senza risposta da 24 ore**.

---

## Conversazioni su una prenotazione e periodo di conservazione impostato {#retention}

Da MHM Rentiva Pro 6.8.0 (richiede MHM Rentiva 6.6.0 o successivo). Se imposti un periodo di conservazione per i documenti delle prenotazioni (consulta [Impostazioni delle prenotazioni](../02-core-configuration/booking-settings.md) e [Documenti di noleggio](./rental-documents.md)), una prenotazione conservata per quel periodo conserva anche le sue conversazioni. Una conversazione è considerata legata alla prenotazione quando il suo primo messaggio o una qualsiasi risposta riguarda quella prenotazione.

- **Cancellazione dei dati personali.** La conversazione non viene eliminata. Il risultato della cancellazione riporta "N conversazioni vengono conservate fino al termine del periodo di conservazione della loro prenotazione." Non si tratta di un errore, quindi non c'è nulla da rieseguire dopo un quarto d'ora. Quando il periodo termina, o un amministratore rimuove il blocco sulla prenotazione, una nuova richiesta di cancellazione elimina la conversazione.
- **Se non è possibile verificare la prenotazione** (ad esempio perché in quel momento non è stato possibile leggerla), anche in questo caso la conversazione non viene eliminata e il risultato riporta il motivo "non è stato possibile verificare la sua prenotazione". Esegui di nuovo la cancellazione più tardi.
- **Svuotamento automatico del cestino di WordPress.** Una conversazione (o una delle sue risposte) nel cestino vi rimane finché la sua prenotazione viene conservata, invece di essere eliminata dopo 30 giorni. Viene eliminata quando il periodo termina o il blocco viene rimosso.
- **Elimina definitivamente.** Eliminare manualmente una conversazione con **Elimina definitivamente** è un'azione intenzionale e non viene bloccata.
- **Con una versione meno recente di MHM Rentiva** (precedente alla 6.6.0) non esiste il blocco di conservazione, quindi le conversazioni vengono eliminate come prima.

---

## Cosa vedono clienti e venditori

- **Clienti:** **Il mio account > Messaggi** mostra affiancati l'elenco delle conversazioni e la conversazione aperta (una alla volta su un telefono), un pulsante **Nuovo messaggio** e i filtri **Tutto**, **Venditori** e **Gestione del sito**. All'interno di una conversazione un cliente può rispondere, usare **Segnala alla gestione del sito** e chiudere la conversazione. Consulta [Messaggi dell'account](./shortcodes/messages.md).
- **Venditori:** il pannello del venditore ha una scheda **Messaggi** con i filtri **In attesa di risposta**, **Tutto** e **Gestione del sito**, e un pulsante **Scrivi alla gestione del sito**. Dopo almeno tre risposte mostra la rapidità con cui il venditore risponde di solito.
- **Fai una domanda su questo veicolo:** sotto il riquadro di prenotazione della pagina di un veicolo, una riga indica chi risponde (nome, valutazione e tempo di risposta abituale del venditore, oppure "Risponde la gestione del sito") e **Fai una domanda su questo veicolo** apre il modulo della domanda in Il mio account. A un visitatore che non ha effettuato l'accesso viene chiesto di accedere, dopodiché torna al modulo. Se il cliente ha già una conversazione aperta su quel veicolo, si apre quella invece di un nuovo modulo.

### Limiti

| Regola | Valore |
| :--- | :--- |
| Nuove conversazioni per cliente | 5 all'ora |
| Messaggi per cliente (risposte incluse) | 30 all'ora |
| Lunghezza di un messaggio | 2.000 caratteri |
| Lunghezza di una segnalazione | 500 caratteri |

Una seconda domanda sullo stesso veicolo o sulla stessa prenotazione si aggiunge alla conversazione aperta. Le risposte di un venditore non vengono conteggiate nel limite.

---

## E-mail

- Un nuovo messaggio in una conversazione viene inviato via e-mail all'altra parte, il venditore o il cliente. Viene inviata una sola e-mail finché quella parte non legge la conversazione o non trascorre un giorno. L'e-mail contiene il testo ma nessun indirizzo, e la risposta va scritta sul sito, non rispondendo all'e-mail.
- Una segnalazione ti viene inviata ogni volta.
- Il promemoria delle 24 ore viene inviato al venditore e a te.

Puoi modificare il testo di queste e-mail in **MHM Rentiva > Impostazioni > Template delle notifiche**; consulta [Template delle notifiche](../02-core-configuration/notification-templates.md).

---

### Riepilogo della sezione
- Clienti e venditori scrivono da Il mio account e dal pannello del venditore; tu leggi tutto in **MHM Rentiva > Messaggi**.
- Scegli dove vanno le domande dei clienti in **Impostazioni dei messaggi > Domande dei clienti**.
- I dati di contatto restano nascosti finché una prenotazione non è confermata; puoi avvisare un venditore dalla conversazione.
- Un cliente può aprire 5 nuove conversazioni e inviare 30 messaggi all'ora.
- Una conversazione su una prenotazione conservata per il periodo di conservazione impostato viene conservata insieme a essa, anche durante la cancellazione dei dati personali e nel cestino (Pro 6.8.0).

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Le conversazioni su una prenotazione conservata per il periodo di conservazione impostato vengono conservate durante la cancellazione dei dati personali e lo svuotamento automatico del cestino. |
| 01.12.2026 | Pro 6.7.0 | Schermate di messaggistica per clienti e venditori, sei caselle di amministrazione, instradamento delle domande, segnalazioni, avvisi, limiti e promemoria delle 24 ore. |
| 11.05.2026 | 4.48.0 | Layout mobile impilato per la tabella dei messaggi (≤782px). |
| 11.05.2026 | 4.40.0 | Migrazione completa della schermata Messaggi a SPA React. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 19.03.2026 | 4.21.2 | Documentazione dei messaggi aggiornata con il flusso di risposta e le funzioni di associazione alle prenotazioni, verificate sull'interfaccia reale. |
| 26.02.2026 | 4.21.0 | Creazione della versione iniziale. |
