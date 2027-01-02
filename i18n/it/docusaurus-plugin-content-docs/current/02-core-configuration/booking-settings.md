---
id: booking-settings
title: "Gestione prenotazioni (Impostazioni)"
sidebar_label: "Gestione prenotazioni"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Gestione prenotazioni è dove configuri le regole temporali del processo di noleggio, i meccanismi di annullamento automatico e le preferenze per le notifiche e-mail. Puoi accedervi da **MHM Rentiva > Impostazioni > Gestione prenotazioni**.

---

## 📋 Impostazioni di base delle prenotazioni

- **Giorni di noleggio predefiniti:** La durata di noleggio predefinita preselezionata nel modulo di prenotazione del frontend prima che venga scelta una data (es. 1 giorno). Anche la barra di ricerca si apre su questo valore (mai al di sotto del noleggio minimo); in precedenza si apriva su 3 giorni fissi. La scheda di prenotazione della pagina del veicolo si adegua. Il valore resta compreso tra i giorni di noleggio minimi e massimi.

---

## ⏳ Impostazioni di gestione dei tempi

Qui si gestiscono il ciclo di vita e i tempi operativi di preavviso delle prenotazioni.

- **Termine di annullamento (ore):** Definisce fino a quante ore prima dell'inizio della prenotazione il cliente conserva il diritto di annullarla (es. 24 ore).
- **Termine di pagamento (minuti):** Il tempo concesso per completare il pagamento dopo la creazione di una prenotazione, calcolato dal momento in cui la prenotazione viene effettuata. Almeno 5 minuti. Per evitare che le prenotazioni vengano annullate per pagamento tardivo, disattiva **Abilita annullamento automatico** invece di inserire un numero.
- **Termine di pagamento con bonifico bancario (minuti):** Il tempo concesso a un cliente che paga con bonifico bancario perché il pagamento venga confermato (da 5 a 10080 minuti). Se lasciato vuoto, segue il termine di pagamento. Il veicolo viene tenuto bloccato durante questo tempo e la prenotazione viene annullata automaticamente se il pagamento non viene confermato (mentre l'annullamento automatico è attivo). Se confermi i bonifici durante la giornata lavorativa, allungala (ad esempio 1440 = 24 ore), altrimenti i pagamenti che arrivano di notte vengono annullati; una finestra più lunga significa anche che chi non paga può tenere bloccato il veicolo più a lungo. Dalla versione 6.6.0. Vedi [Pagamenti](./payments.md).
    - Dalla 6.10.0, una **prima installazione** parte con 1440 minuti (24 ore). Un sito che usa già MHM Rentiva mantiene il proprio valore; finché è inferiore a un giorno, la bacheca lo chiede una volta, con i pulsanti **Concedi 24 ore ai bonifici** e **Mantieni … minuti**.
    - Quando il ritiro avviene prima, il tempo termina al momento del ritiro.
- **Abilita annullamento automatico:** Sposta automaticamente nello stato "Annullato" le prenotazioni il cui periodo di pagamento è scaduto. Mentre è attiva, un cliente che paga con bonifico bancario vede l'orario entro cui inviare il bonifico (orario della prenotazione più **Termine di pagamento (minuti)**) nella pagina di ringraziamento e alla fine dell'e-mail di prenotazione. Vedi [Pagamenti](./payments.md).
- **Pagamento residuo:** Come viene riscosso il resto di una prenotazione con acconto. **Al ritiro** (predefinito) funziona come prima. **Online, entro la fine del periodo di cancellazione gratuita** fa pagare al cliente il resto tramite un link di pagamento prima che termini la cancellazione gratuita; una prenotazione ancora non pagata a quella scadenza viene annullata e l'acconto non viene rimborsato. Salvando l'impostazione su Online viene mostrato un avviso che spiega cosa cambia. Le prenotazioni già esistenti mantengono le condizioni con cui sono state effettuate. Vedi [Pagamento residuo](./payments.md#remaining-payment).
- **Tempo di intervallo (minuti):** Un intervallo di "preparazione e pulizia" inserito tra due prenotazioni. Durante questo periodo il veicolo risulta occupato nel calendario.

---

![Impostazioni > scheda Gestione prenotazioni](/img/docs/screens/settings-booking.webp)

*Impostazioni > scheda Gestione prenotazioni, con le scadenze e il campo Pagamento residuo impostato su Online*

---

## 🔔 Impostazioni delle notifiche

Controlla le notifiche e-mail automatiche inviate nei passaggi critici del processo.

- **Invia email di conferma:** Invia al cliente una notifica automatica quando una prenotazione viene confermata.
- **Invia email di promemoria:** Invia al cliente un'e-mail di promemoria prima dell'inizio della prenotazione.
- **Notifiche all'amministratore:** Invia all'amministratore del sito una notifica e-mail quando viene creata una nuova prenotazione.
- **Invia e-mail di annullamento automatico:** Avvisa il cliente quando una prenotazione viene annullata automaticamente per scadenza del termine di pagamento.

Le quattro e-mail del flusso di pagamento residuo online hanno i propri interruttori **Abilitato** nella pagina [Template delle notifiche](./notification-templates.md).

---

## 📜 Contratto di noleggio

Un contratto che il cliente legge e accetta nel modulo di prenotazione prima di prenotare.

- **Richiedi il contratto di noleggio:** Se attivo, i clienti devono accettare il contratto prima di prenotare. L'orario e la versione del testo accettato vengono salvati con la prenotazione. Disattivato per impostazione predefinita, così un sito che si aggiorna mantiene il modulo di prenotazione com'era.
- **Testo del contratto:** Lascialo vuoto per usare il modello integrato (sette sezioni, tradotto per i siti in turco). Il modello è un punto di partenza, non una consulenza legale: rivedilo e adattalo alla tua attività e alla legge locale. Formattazione: `# Heading`, `**bold**`, `- list item`, riga `---`.

Cosa succede quando è attivo:

- Il modulo di prenotazione mostra un riquadro scorrevole **Contratto di noleggio** sotto i servizi aggiuntivi, con una casella di controllo "Ho letto e accetto il contratto di noleggio.". Una prenotazione senza la spunta viene rifiutata, nel browser e sul server. Vedi [Modulo di prenotazione](../03-features-usage/shortcodes/booking-form.md).
- Se modifichi il testo, a un cliente la cui pagina era aperta o in cache prima della modifica viene chiesto di ricaricare la pagina e rivedere il nuovo testo.
- Nella schermata di modifica della prenotazione, il riquadro **Account cliente** mostra "Contratto di noleggio: Accettato" con la data e la versione. Una prenotazione inserita manualmente da te mostra "Nessuna accettazione (prenotazione dell'amministratore)".
- L'accettazione è inclusa nell'esportazione dei dati personali (come "Contratto di noleggio accettato").
- Il contratto non viene mostrato per le prenotazioni di transfer.
- Dalla versione 6.6.0, il testo accettato dal cliente viene sigillato come documento al momento della prenotazione, così in seguito puoi fornire al noleggiatore una copia esatta. Se la sigillatura non riesce, la prenotazione e il relativo pagamento vengono comunque completati, e il riquadro **Documenti** della prenotazione offre un pulsante per sigillarlo in seguito. Vedi [Documenti di noleggio](../03-features-usage/rental-documents.md).

---

## 🧾 Avviso di pagamento anticipato {#-prepayment-notice}

![Impostazioni > Gestione prenotazioni: Avviso di pagamento anticipato](/img/docs/screens/settings-prepayment-notice.webp)

Comunica al cliente, prima che effettui una prenotazione, l'importo che accetta di pagare in anticipo. Ogni conferma viene salvata con la prenotazione. Disattivato per impostazione predefinita, così un sito che si aggiorna mantiene il checkout com'era. Dalla versione 6.6.0.

- **Mostra l'avviso di pagamento anticipato:** Mostra l'avviso sopra il pulsante che conferma la prenotazione al checkout e nella pagina di pagamento quando una prenotazione viene pagata in seguito. Non viene mostrato quando si paga l'importo residuo.
- **Come viene confermato:** **Mostrato come testo** (il cliente si limita a leggerlo) oppure **Il cliente spunta una casella** (non è possibile effettuare la prenotazione finché la casella non viene spuntata).
- **Testo dell'avviso:** Lascialo vuoto per usare la frase predefinita. `{prepayment_amount}` viene sostituito con l'importo dovuto al momento della prenotazione (l'acconto, quando viene riscosso un acconto).

Ogni visualizzazione viene salvata con la prenotazione: dove è stato mostrato, il testo, l'importo, la conferma e se la pagina ha effettivamente visualizzato l'avviso. Se il tuo tema rimuove l'avviso dalla pagina di checkout o di pagamento, la registrazione riporta "non verificato". Vedi [Pagamenti](./payments.md) e il riquadro **Documenti** della prenotazione in [Documenti di noleggio](../03-features-usage/rental-documents.md).

---

## 🏢 Dati aziendali e registrazioni delle prenotazioni

![Impostazioni > Gestione prenotazioni: Dati aziendali e registrazioni delle prenotazioni](/img/docs/screens/settings-business-details.webp)

L'attività di noleggio così come viene indicata nei documenti di prenotazione, e per quanto tempo vengono conservati tali documenti. Dalla versione 6.6.0. Qui tutto parte vuoto o disattivato, quindi l'aggiornamento non cambia nulla finché non compili i campi.

- **Ragione sociale:** Il nome registrato dell'azienda che noleggia i veicoli.
- **Indirizzo dell'azienda:** Sono consentite più righe.
- **Numero fiscale**, **Numero di iscrizione al registro delle imprese**, **Telefono dell'azienda**, **E-mail dell'azienda**.
- **Contatto per guasti e incidenti:** Chi deve chiamare il noleggiatore dopo un guasto o un incidente, ad esempio un numero di telefono raggiungibile a qualsiasi ora.
- **Conserva i documenti di prenotazione (anni):** Da 0 a 10. Il valore predefinito, **0**, disattiva il blocco di conservazione. Sopra 0, una prenotazione che contiene documenti non può essere eliminata o anonimizzata per questo numero di anni. Abbassare il numero non accorcia la data già impostata per i documenti esistenti. Il funzionamento del blocco, e come un amministratore può rimuoverlo, è descritto in [Documenti di noleggio](../03-features-usage/rental-documents.md).
- **Profilo paese:** Compare solo quando un plugin registra un profilo. Aggiunge i campi documento di un paese e mostra le impostazioni che suggerisce; nulla cambia finché non le applichi. Se il plugin di un profilo selezionato viene disattivato, la scelta rimane e riporta "(plugin non attivo)".

---

## 💡 Note tecniche

:::important Dipendenza dal cron
Le funzionalità "Annullamento automatico" e "E-mail di promemoria" richiedono che il sistema WordPress Cron sia attivo. Puoi monitorare queste attività dalla scheda **Impostazioni > Monitoraggio cron job**.
:::

---

### Riepilogo della sezione
- Usa **Gestione dei tempi** per chiarire le regole di pagamento e annullamento.
- Usa **Tempo cuscinetto** per lasciare tempo alla preparazione operativa.
- Usa **Notifiche automatiche** per automatizzare la comunicazione tra clienti e amministratori.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | I bonifici bancari hanno 24 ore in una prima installazione; il tempo termina al più tardi al ritiro. |
| 14.12.2026 | 6.6.0 | Aggiunti Avviso di pagamento anticipato, Dati aziendali e registrazioni delle prenotazioni (con il periodo di conservazione) e Finestra di pagamento con bonifico bancario; il contratto accettato viene sigillato; il termine di pagamento non accetta più 0. |
| 03.12.2026 | 6.5.2 | Giorni di noleggio predefiniti resta compreso tra il minimo e il massimo; i clienti che pagano con bonifico bancario vedono l'orario entro cui pagare mentre l'annullamento automatico è attivo. |
| 02.12.2026 | 6.5.1 | Giorni di noleggio predefiniti imposta anche la barra di ricerca e la scheda di prenotazione della pagina del veicolo. |
| 01.12.2026 | 6.5.0 | Aggiunta l'impostazione Pagamento residuo. |
| 18.11.2026 | 6.4.0 | Aggiunta la sezione Contratto di noleggio. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Documentazione di Gestione prenotazioni aggiornata in base allo screenshot del pannello e all'analisi del codice. |
