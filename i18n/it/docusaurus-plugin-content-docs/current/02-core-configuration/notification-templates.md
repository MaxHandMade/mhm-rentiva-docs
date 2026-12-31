---
id: notification-templates
title: "Template delle notifiche"
sidebar_label: "Template delle notifiche"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Template delle notifiche è il punto centrale da cui puoi personalizzare, testare e ripristinare tutti i contenuti email (HTML) inviati a clienti e amministratori, compreso il ritorno al design "Gold Standard". Puoi accedervi da **MHM Rentiva > Impostazioni > Template delle notifiche**. Se un campo è vuoto, il sistema usa il layout Gold Standard.

---

## 🛠️ Strumenti di gestione

In alto a destra nella pagina compaiono due pulsanti fondamentali:
- **Impostazioni email:** offre un accesso rapido alle impostazioni globali, come il nome del mittente e il colore.
- **Ripristina Gold Standard:** serve a correggere errori nei template o a tornare al design professionale originale.

---

## 📂 Categorie dei template

Le notifiche sono raggruppate in schede:

### 1. Notifiche di prenotazione
Messaggi principali relativi al processo di noleggio del cliente. Ognuno ha il proprio interruttore **Abilitato** (dove previsto), **Oggetto** e **Contenuto (HTML)**:
- **Email nuova prenotazione:** inviata al cliente quando viene creata una prenotazione. L'oggetto predefinito è "Prenotazione ricevuta: #…": la prenotazione è ricevuta, non ancora confermata; la conferma arriva al cliente tramite l'email di stato quando viene ricevuto il pagamento.
- **Email modifica stato prenotazione:** aggiornamenti di stato come Confermata o In attesa.
- **Email di notifica all'amministratore:** l'avviso che ricevi quando arriva una nuova prenotazione (scegli tu l'indirizzo del destinatario).
- **Email annullamento automatico:** inviata quando scade il periodo di pagamento.
- **Email annullamento manuale:** inviata quando lo staff annulla una prenotazione.
- **Email di annullamento a te:** la copia di un'email di annullamento destinata all'amministratore ha un testo proprio, scritto per te anziché con la formulazione rivolta al cliente.
- **Un solo avviso per annullamento** (dalla 6.6.1): quando una prenotazione viene annullata tramite il flusso di annullamento di MHM Rentiva (un annullamento da Il mio account, la schermata dell'acconto o la revisione del rimborso), ricevi solo l'avviso di annullamento e non anche **Cambio di stato (amministratore)**. Un cambio di stato dalla schermata di modifica, un annullamento automatico e un ordine WooCommerce annullato inviano comunque **Cambio di stato (amministratore)**.
- **Email promemoria ritiro:** inviata poco prima del ritiro; riporta il ritiro e la riconsegna.
- **Email di benvenuto al cliente:** inviata dopo la prima prenotazione del cliente.
- **Email per il pagamento residuo:** quattro email al cliente per il pagamento online dell'importo residuo (vedi [Pagamento residuo](./payments.md#remaining-payment)). Ognuna ha solo un interruttore **Abilitato**; il loro testo non si modifica qui.
  - **Promemoria del pagamento residuo (cliente):** inviata 24 ore prima della scadenza del pagamento.
  - **Annullata: pagamento residuo non ricevuto (cliente):** inviata quando un importo residuo non pagato annulla la prenotazione.
  - **Prenotazione modificata: pagamento residuo (cliente):** inviata quando una modifica del tuo team sposta la scadenza del pagamento; la prenotazione non viene annullata automaticamente.
  - **Pagamento ricevuto dopo l'annullamento (cliente):** inviata quando un pagamento arriva dopo che la prenotazione è stata annullata.
  Il link di pagamento vero e proprio viene inviato da **Link per il pagamento dell'importo residuo (cliente)** quando premi **Invia link di pagamento** su una prenotazione.
- **Email dei documenti di noleggio** (dalla 6.6.0): tre email al cliente che contengono un documento della prenotazione, inviate quando consegni il documento al cliente dal riquadro **Documenti** o **Consegna e restituzione** della prenotazione (vedi [Documenti di noleggio](../03-features-usage/rental-documents.md)):
  - **Copia del contratto di noleggio (Cliente):** la copia del contratto accettato dal cliente.
  - **Verbale di consegna del veicolo (Cliente):** il verbale delle condizioni del veicolo alla consegna.
  - **Verbale di restituzione del veicolo (Cliente):** il verbale delle condizioni del veicolo alla riconsegna.
- **Email delle richieste di noleggio** (dalla 6.9.0): tre email al cliente per [Pagamento al ritiro](./payments.md#pay-at-pickup). Vengono elencate mentre è scelto quel tipo di pagamento e puoi modificarne l'oggetto e il testo. Le richieste ancora in attesa quando scegli un altro tipo di pagamento le ricevono comunque.
  - **Richiesta di noleggio ricevuta (cliente):** inviata al posto dell'email di nuova prenotazione quando un cliente invia una richiesta.
  - **Richiesta di noleggio approvata (cliente):** inviata quando approvi la richiesta.
  - **Richiesta di noleggio rifiutata (cliente):** inviata quando rifiuti la richiesta o non rispondi in tempo.

L'oggetto e il contenuto che vedi in questi campi sono esattamente ciò che viene inviato. Se avevi salvato la schermata delle impostazioni con un oggetto predefinito precedente, viene mostrato e usato il nuovo oggetto predefinito; un oggetto scritto da te viene mantenuto.

### 2. Email di rimborso
Template specifici per i processi di rimborso:
- **Email di rimborso al cliente:** l'importo rimborsato, il numero di prenotazione e il modo in cui il denaro arriva al cliente.
- **Email di rimborso all'amministratore:** informazioni inviate all'amministratore per la contabilità e il monitoraggio operativo.

Quando un rimborso viene restituito a mano (bonifico bancario, contanti), il cliente riceve l'email di MHM Rentiva "il rimborso ti verrà consegnato manualmente" al posto dell'email di WooCommerce "il tuo ordine è stato rimborsato". Se l'email di MHM Rentiva è disattivata o la prenotazione non ha un indirizzo valido, viene inviata l'email di WooCommerce come prima. Per un rimborso restituito direttamente dal gateway di pagamento, l'email di WooCommerce non cambia. Quando confermi la consegna a mano di un rimborso, il cliente riceve una seconda email: "…il tuo rimborso ti è stato consegnato", con il riferimento della consegna se ne hai inserito uno.

### 3. Notifiche dei messaggi e dei venditori (Pro)
> Queste schede compaiono quando **MHM Rentiva Pro** è attivo.

- **Notifiche dei messaggi:** avviso di nuovo messaggio allo staff, email di risposta al cliente e conferma di ricezione automatica.
- **Notifiche ai venditori:** email per il marketplace dei venditori. La sua parte **Notifiche di prenotazione** (**Nuova prenotazione (venditore)** e **Stato della prenotazione modificato (venditore)**) accetta questi segnaposto: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (il tipo di servizio, **Noleggio auto** o **Transfer**), `{{booking.payment_status_label}}` e `{{status_change.new_status_label}}`. Un corpo scritto da te non contiene la tabella del percorso del transfer; il template predefinito la mostra per i transfer.
- Un cambio di stato effettuato dal venditore stesso non gli viene rinviato via email. Un cambio effettuato dal sistema (l'annullamento di una prenotazione scaduta, un completamento) raggiunge sempre il venditore.
- Template **Account venditore** (modificali con **Oggetto** e **Contenuto (HTML)**; non hanno l'interruttore **Abilitato**): **Venditore approvato**, **Venditore rifiutato**, **Venditore sospeso**, **Avviso del sito** (inviato solo al venditore, quando il sito lo avvisa), **Stato di venditore annullato** (inviato una sola volta quando il sito annulla lo stato di venditore e blocca l'account), **Dati bancari salvati dal sito** (inviato a un venditore il cui stato è stato annullato ogni volta che il sito salva i suoi dati bancari), **Candidatura ricevuta** e **Nuova candidatura (amministratore)**.
- **Email dei transfer (Pro).** Vengono inviate dal flusso dei transfer. Non hanno l'interruttore **Abilitato** e il loro testo non si modifica in questa pagina: **Sovrapposizione per ritardo del volo (venditore)** e **Sovrapposizione per ritardo del volo (amministratore)** (un ritardo del volo segnalato si sovrappone alla prenotazione successiva del veicolo), **Cambio di veicolo (cliente)** (chiede al cliente un parere sul veicolo sostitutivo), **Cambio di veicolo (venditore e amministratore)** (la risposta del cliente o la conferma del team) e **Chiama il cliente (venditore e amministratore)** (mancano meno di due ore alla consegna e il cliente non ha dato il suo consenso).

### 4. Anteprima email
Vedi sotto.

---

## 🔍 Anteprima e test delle email

Usa la scheda **Anteprima email** per controllare lo stato attuale dei template:
- **Anteprima dal vivo:** mostra come apparirà l'email nella casella di posta del cliente.
- **Invia prova:** seleziona un template specifico e invia una "Email di prova" a qualsiasi indirizzo per verificarne la consegna.

---

## 🎨 Riquadri e pulsanti nei template

Il contenuto dei template può usare riquadri (`div`), link in stile pulsante (la classe `cta-button`) e testo in piccolo. Mantengono la loro classe e il loro stile nell'email, quindi un pulsante o un riquadro informativo appare come progettato anziché come semplice link. Script, gestori di eventi e indirizzi di script vengono comunque rimossi. Gli sviluppatori possono ampliare l'HTML consentito con il filtro `mhmrentiva_email_layout_allowed_html` (vedi [Hook e filtri](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Tag dinamici disponibili (segnaposto)

Aggiungi i seguenti codici tra parentesi `{}` nel contenuto del template per far inserire i dati automaticamente. L'elenco dei tag è riportato anche sopra ogni scheda. L'elenco completo si trova nella pagina [Email e notifiche](./emails.md):
- `{booking_id}`: numero di prenotazione.
- `{vehicle_title}`: nome del veicolo.
- `{pickup_date}` / `{dropoff_date}`: date.
- `{pickup_time}` / `{return_time}`: orari.
- `{pickup_datetime}` / `{return_datetime}`: data e ora insieme (solo la data se non è memorizzato alcun orario).
- `{total_price}`: importo totale.
- `{contact_name}` / `{salutation_name}`: nome del cliente; il secondo è pensato per i saluti e stampa "gentile cliente" quando non c'è un nome.
- `{site_name}`: il nome del tuo sito.
- Solo nelle tre email delle richieste di noleggio: `{request_reference}` (il numero di prenotazione, con il nome del veicolo quando ne sono stati richiesti diversi insieme), `{request_deadline}` (il termine ultimo per rispondere), `{request_due_label}` e `{request_due}` (l'etichetta e l'importo da pagare al ritiro) e `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (una frase che segue il pagamento, per esempio "Ora non devi pagare nulla.").

**I valori vengono stampati come testo.** Ciò che un tag inserisce nel corpo dell'email (il nome di un cliente, il titolo di un veicolo, un messaggio) viene stampato come testo, non come HTML, quindi un link o un markup digitato in un nome non diventa un link nell'email. I tag il cui nome termina con `url` (per esempio `{my_account_url}`) vengono ripuliti come indirizzo di un link. La riga dell'oggetto non cambia. I corpi delle email salvati di MHM Rentiva Pro (email dei venditori, dei messaggi, dei pagamenti ai venditori e dei veicoli) funzionano allo stesso modo a partire da Pro 6.7.2.

**Scadenza del bonifico bancario.** Mentre l'annullamento automatico è attivo, l'email di prenotazione al cliente per un ordine con bonifico bancario termina con il termine entro cui inviare il bonifico. Viene aggiunto dopo il corpo, quindi un corpo modificato lo mantiene (vedi [Pagamenti](./payments.md)).

![Email di prenotazione con la scadenza del bonifico bancario](/img/docs/screens/email-transfer-deadline.webp)

*Email di prenotazione per un bonifico bancario, che termina con "Invia il bonifico entro"*

---

## ✉️ Inviare un'email a un cliente da una prenotazione

Nella schermata di modifica di una prenotazione, il riquadro **Invia email al cliente** ti permette di scegliere un tipo: Conferma della prenotazione, Promemoria della prenotazione, Annullamento della prenotazione o Messaggio personalizzato. L'oggetto e il corpo vengono compilati qui a partire dal template e puoi modificarli prima dell'invio. Un template non modificato viene inviato esattamente come l'email automatica; se modifichi l'oggetto, quello diventa il titolo dell'email. Se l'invio è disattivato o la modalità di test è attiva, il riquadro te lo segnala; se il cliente ha disattivato le notifiche, viene aggiunta una nota. L'invio viene registrato nella cronologia della prenotazione.

---

![Impostazioni > scheda Template delle notifiche](/img/docs/screens/settings-email-templates.webp)

*Impostazioni > scheda Template delle notifiche, elenco dei template e strumento di anteprima*

---

### Riepilogo della sezione
- Parti da un design email professionale usando il **Gold Standard**.
- Personalizza i messaggi con i **tag dinamici**.
- Usa lo **strumento di anteprima** per correggere gli errori prima della pubblicazione.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 29.12.2026 | 6.9.0 | Tre email di una richiesta di noleggio e i relativi tag. |
| 15.12.2026 | 6.6.1 | Un annullamento tramite il flusso di annullamento di MHM Rentiva invia all'amministratore un solo avviso anziché due. |
| 14.12.2026 | 6.6.0 | Aggiunte tre email dei documenti di noleggio: Copia del contratto di noleggio, Verbale di consegna del veicolo e Verbale di riconsegna del veicolo (cliente). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Valori dei tag stampati come testo; scadenza del bonifico bancario alla fine dell'email di prenotazione. |
| 02.12.2026 | 6.5.1 | La copia dell'email di annullamento destinata all'amministratore ha un testo proprio. |
| 01.12.2026 | 6.5.0 | Aggiunte quattro email per il pagamento residuo, riquadri e pulsanti nei template e l'elenco dei segnaposto per i venditori. |
| 18.11.2026 | 6.4.0 | Documentati i tipi di template, i tag di data e ora, `{salutation_name}`, l'oggetto "Prenotazione ricevuta" per le nuove prenotazioni, le email di rimborso per i rimborsi consegnati a mano e il riquadro "Invia email al cliente". |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione dei Template delle notifiche con 4 schede e i dettagli dello strumento di anteprima. |
