---
id: payments
title: "Configurazione dei pagamenti"
sidebar_label: "Impostazioni pagamento"
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva basa le sue operazioni finanziarie su **WooCommerce**, la piattaforma e-commerce più diffusa al mondo. Questo significa che puoi usare centinaia di gateway di pagamento (Stripe, PayPal, iyzico, ecc.) senza alcuno sviluppo aggiuntivo.

---

## 💳 Scenari del flusso di pagamento

Il sistema gestisce i pagamenti attraverso due canali principali:

### 1. Pagamenti frontend (cliente)
Tutte le transazioni di noleggio effettuate dai clienti sul tuo sito passano per il carrello di **WooCommerce**.
- **Processo:** il cliente seleziona un veicolo > imposta le date > clicca su "Noleggia ora" > il prodotto viene aggiunto al carrello > i dati della carta vengono inseriti nella pagina di pagamento.
- **Nota importante:** quando il cliente completa il pagamento, l'ordine WooCommerce passa a "In lavorazione" o "Completato"; di conseguenza, la prenotazione MHM Rentiva viene impostata automaticamente su "Confermato".
- **Ospiti:** un visitatore che non ha effettuato l'accesso può prenotare senza account. Il modulo di prenotazione non chiede nulla in più; il nome, l'email e il telefono dei dati di fatturazione della pagina di pagamento vengono salvati nella prenotazione.

### 2. Aspetto delle pagine del carrello e di pagamento

Le pagine del carrello e di pagamento mostrano i passaggi della prenotazione e un riepilogo del noleggio (veicolo, date, dettaglio del prezzo) sopra il modulo di WooCommerce. Gli importi sono etichettati in base a ciò che il cliente paga:

| Dove | Etichetta | Significato |
| :--- | :--- | :--- |
| Carrello e pagina di pagamento | **Da pagare ora** | L'importo addebitato subito (l'acconto o il prezzo intero; 0 per una [richiesta di noleggio](#pay-at-pickup)). |
| Riepilogo della prenotazione | **Da pagare al ritiro** | L'importo residuo pagato alla consegna del veicolo. Quando l'importo residuo viene pagato online, questa riga riporta invece, ad esempio, **Online entro il 24 dicembre 2026 10:00**. |
| Pagina di ringraziamento | **Acconto pagato** / **Acconto da inviare** | La riga dell'acconto segue lo stato del denaro: pagamento ricevuto oppure bonifico bancario ancora da inviare. |

Quando il carrello contiene un noleggio insieme ad altri prodotti, le opzioni di pagamento nella pagina di pagamento usano il colore di accento della scheda dell'acconto. Per gli sviluppatori di temi: in quel caso i token di accento `--rvs-*` sono dichiarati su `#payment`, quindi un tema li legge su `#payment` o su un elemento al suo interno.

### 3. Pagina del carrello classica

Quando il carrello contiene un noleggio, MHM Rentiva mostra le pagine del carrello e di pagamento **classiche** di WooCommerce anche se le tue pagine usano il blocco Carrello o Checkout, in modo che siano visibili i passaggi della prenotazione, l'acconto e l'importo residuo. Un carrello con soli prodotti del negozio mantiene il blocco Carrello e un ordine senza prenotazione continua a usare il blocco Checkout.

- **Impostazione:** MHM Rentiva > Impostazioni > scheda Pagamento > **Pagina del carrello classica** (attiva per impostazione predefinita). Disattivala solo se hai personalizzato il blocco Carrello stesso.
- Il carrello classico resta attivo finché quel carrello non viene svuotato.
- Se la tua pagina del carrello o di checkout usa un blocco, un amministratore vede un avviso nelle schermate di MHM Rentiva e nella pagina Plugin che lo spiega. Clicca su **Ho capito, non mostrarlo più** per nasconderlo; la scelta viene salvata per ciascun amministratore.
- Con l'impostazione disattivata, il blocco Checkout può comunque elencare tutti i metodi di pagamento per un noleggio, ma un metodo non consentito per i noleggi (vedi sotto) viene rifiutato quando viene scelto.

### 4. Il pagamento alla consegna non è offerto per i noleggi

Il metodo **Pagamento alla consegna** di WooCommerce non viene mai offerto per un noleggio: un acconto pagato alla porta non è un acconto, e ciò che resta viene comunque pagato al ritiro. Questo vale per qualsiasi carrello che contenga una prenotazione, compreso un carrello misto (un ordine ha un solo metodo di pagamento). L'impostazione del pagamento alla consegna del tuo negozio non viene modificata, quindi gli ordini con soli prodotti del negozio la mantengono.

- Se il pagamento alla consegna è l'unico metodo abilitato, il cliente vede: "Il pagamento alla consegna non è disponibile per i noleggi e non è ancora configurato nessun altro metodo di pagamento. Contattaci per completare la tua prenotazione." Abilita un altro metodo (carta, bonifico bancario) in WooCommerce > Impostazioni > Pagamenti.
- Se il metodo viene comunque scelto (ad esempio nel blocco Checkout con l'impostazione del carrello classico disattivata), viene rifiutato con "Il pagamento alla consegna non è disponibile per una prenotazione. Scegli un altro metodo di pagamento." e non viene creata alcuna prenotazione.

### 5. Offerta di account per gli ospiti

Finché nel carrello c'è un noleggio, un ospite vede la casella "Vuoi creare un account?" di WooCommerce nella pagina di pagamento, anche se l'impostazione del tuo negozio per la creazione dell'account al checkout è disattivata. Quell'impostazione del negozio non viene modificata e gli altri carrelli la seguono. Un ospite che crea un account vede la prenotazione in **Il mio account**; un ospite che non lo crea non ha una pagina Il mio account, quindi vede la prenotazione nella pagina di ringraziamento e nelle email.

### 6. Scegliere di nuovo lo stesso veicolo

Se lo stesso veicolo viene inviato di nuovo al carrello con date sovrapposte (ad esempio il cliente preme il pulsante Indietro del browser e clicca di nuovo su "Noleggia ora"), la nuova scelta **sostituisce** la riga precedente invece di essere aggiunta accanto. Il cliente vede: "Il tuo carrello conteneva già "Veicolo" per date sovrapposte. Ora contiene la tua ultima scelta (data - data)." L'importo non viene raddoppiato. Un veicolo diverso, o date consecutive (un noleggio riconsegnato quando il successivo viene ritirato), restano righe separate.

Se un carrello finisce comunque per contenere due volte lo stesso veicolo per date sovrapposte, la pagina di pagamento non dà la colpa a un altro cliente; dice: "Il tuo carrello contiene "Veicolo" più di una volta per date sovrapposte. Rimuovi la riga in più per continuare."

Quando due clienti si contendono le stesse date, quello che perde vede un unico messaggio che indica che il veicolo non è più disponibile per quelle date. Nella pagina del carrello la riga viene rimossa e viene mostrato questo motivo.

### 7. Pagamenti backend (amministratore) e offline
Usati per le prenotazioni create manualmente dal pannello di amministrazione.
- **Incasso in contanti:** se incassi in contanti alla consegna del veicolo, puoi segnarlo come "Pagamento offline" dai dettagli della prenotazione.
- **Bonifico bancario:** funziona integrato con il metodo "BACS" (bonifico bancario) di WooCommerce. Dopo un ordine con bonifico, la pagina di ringraziamento mostra una scheda **Il tuo bonifico** con il numero d'ordine come riferimento, l'importo da inviare (il totale dell'ordine come lo addebita WooCommerce, comprese imposte, coupon e commissioni) e l'importo da pagare al ritiro. Un cliente che ha effettuato l'accesso carica la ricevuta del bonifico dalla prenotazione in Il mio account (**Carica ricevuta**); a un ospite viene chiesto di inviare la ricevuta via email, con il numero d'ordine, all'indirizzo email del negozio. La prenotazione viene confermata quando approvi il pagamento.
  - **Termine per pagare:** finché **Abilita annullamento automatico** è attivo (Impostazioni > Prenotazione), la scheda mostra anche **Invia entro** con l'orario (l'orario della prenotazione più **Termine di pagamento (minuti)**) e la frase "Se il pagamento non viene approvato entro quell’ora, la prenotazione viene annullata automaticamente." L'e-mail di prenotazione del cliente termina con lo stesso avviso, con data e ora ("Invia il tuo bonifico entro: …"); viene aggiunto anche se hai modificato il corpo dell'e-mail, e anche quando invii di nuovo l'e-mail dalla schermata della prenotazione. Non viene mostrato per un bonifico dell'importo residuo, quando l'annullamento automatico è disattivato o per una prenotazione che non viene annullata automaticamente (ad esempio una che hai inserito a mano come offline o una in attesa di verifica del rimborso).
  - **Le tue coordinate bancarie (dalla 6.10.0):** anche l'e-mail di conferma e la prenotazione in Il mio account mostrano i tuoi conti bancari, la causale di riferimento e l'importo da inviare, per il primo pagamento e per l'importo residuo.
  - **File della ricevuta:** JPG, PNG o PDF, fino a 5 MB (o il limite di caricamento del server, se inferiore). Un file più grande viene rifiutato con "La ricevuta è troppo grande. La dimensione massima è 5 MB."
- **Ordini non pagati:** un ordine che non ha una prenotazione alle spalle (ad esempio una pagina di pagamento interrotta) non può essere pagato, quindi non può arrivare denaro senza una prenotazione.

![Scheda del bonifico bancario nella pagina di ringraziamento](/img/docs/screens/thankyou-transfer-send-by.webp)

*Pagina di ringraziamento: coordinate bancarie e scheda del bonifico con "Invia entro"*

### 8. Prenotazione su una sola pagina {#one-page-booking}

Dalla 6.10.0. Con **Prenotazione su una sola pagina** in **MHM Rentiva > Impostazioni > scheda Pagamento**, il pulsante **Prenota ora** di un'auto con le date porta direttamente alla pagina di checkout. Lì il cliente sceglie le date e gli extra, accetta il contratto di noleggio, inserisce i suoi dati e paga. Non c'è un passaggio di prenotazione separato.

- È **attiva in una prima installazione e disattivata in un sito che usa già MHM Rentiva**, finché non la attivi.
- Il carrello contiene allora un solo noleggio alla volta.
- I noleggi pagati al ritiro, i transfer e i carrelli con altri prodotti mantengono i due passaggi.

---

## 💰 Sistema di acconto

MHM Rentiva offre una logica avanzata di acconto (pagamento anticipato).
- **Configurazione:** imposta l'acconto per singolo veicolo oppure per tutto il sito in MHM Rentiva > Impostazioni > scheda Pagamento: **Tipo di pagamento del noleggio** (*Pagamento completo richiesto*, *Acconto (percentuale)* o [*Pagamento al ritiro*](#pay-at-pickup)) e **Percentuale di acconto (%)**. Un veicolo con una propria percentuale di acconto usa quella. L'acconto predefinito per tutto il sito è il 10%.
- **Come funziona:** se il costo totale del noleggio del veicolo è 1000 e l'acconto è impostato al 20%, nel carrello di WooCommerce viene riportato solo 200. I restanti 800 appaiono come **Da pagare al ritiro**, oppure come **Online entro il 24 dicembre 2026 10:00** quando l'importo residuo viene pagato online (vedi sotto).
- **Le due parti tornano sempre.** L'importo residuo è il totale meno l'acconto, quindi una prenotazione con acconto non costa mai un centesimo in più del suo totale.

:::tip Nota per sviluppatori
Per i calcoli dell'acconto viene usata la classe `DepositCalculator::calculate_deposit()`. Questa classe tiene conto anche dei servizi aggiuntivi e delle imposte.
:::

---

## ⏰ Pagamento residuo: al ritiro o online {#remaining-payment}

Per una prenotazione con acconto, **Pagamento residuo** stabilisce come viene incassato il resto. Impostalo in **MHM Rentiva > Impostazioni > Gestione prenotazioni**, in **Impostazioni di gestione dei tempi**.

| Opzione | Cosa succede |
| :--- | :--- |
| **Al ritiro** (predefinito) | Il cliente paga l'importo residuo alla consegna del veicolo. È così che MHM Rentiva ha sempre funzionato. |
| **Online, entro la fine del periodo di cancellazione gratuita** | Il cliente paga l'importo residuo tramite il tuo sito, con un link di pagamento, prima della fine della cancellazione gratuita. Se non viene pagato entro tale termine, la prenotazione viene annullata e l'acconto non viene rimborsato. |

Il periodo di cancellazione gratuita è **Termine di annullamento (ore)** nella stessa sezione. Il termine di pagamento cade quel numero di ore prima del ritiro.

Quando salvi l'impostazione come **Online**, un avviso elenca cosa cambia: non puoi più segnare un importo residuo come pagato in contanti per i tuoi veicoli (viene pagato tramite un link di pagamento), le prenotazioni manuali su questi veicoli vengono create per intero con un link di pagamento invece di un pagamento offline, e l'opzione dell'acconto non viene offerta quando al ritiro mancano meno del periodo di cancellazione più 24 ore.

:::info Le prenotazioni esistenti non cambiano
Una prenotazione registra le condizioni del pagamento residuo al momento della creazione: la regola, le ore di cancellazione gratuita e il termine. Modificare l'impostazione in seguito non tocca le prenotazioni già esistenti. Le prenotazioni effettuate prima della 6.5.0 si pagano al ritiro, come prima. All'aggiornamento non viene eseguito alcun passaggio sul database.
:::

### Cosa vede il cliente

- **Pagina del veicolo:** la riga dell'acconto dice "Pagato alla prenotazione; il resto online prima della fine del periodo di cancellazione gratuita."
- **Carrello e pagina di pagamento:** la riga che prima riportava **Da pagare al ritiro** riporta, ad esempio, **Online entro il 24 dicembre 2026 10:00**, con sotto una frase: "Se il residuo non viene pagato entro il 24 dicembre 2026 10:00, la prenotazione viene annullata e l'acconto non viene rimborsato." Il riepilogo della prenotazione, la scheda del bonifico bancario e l'e-mail di conferma usano la stessa formulazione.
- **Il mio account:** la prenotazione mostra entro quando pagare e un pulsante **Paga importo residuo**. Apre un ordine WooCommerce per l'importo in sospeso, pagabile con qualsiasi metodo di pagamento attivo sul tuo sito.
- **E-mail:** un promemoria con l'importo e il link di pagamento viene inviato 24 ore prima del termine.

Un acconto viene offerto solo quando c'è tempo per pagare il resto: quando il ritiro è più vicino delle ore di cancellazione gratuita più 24 ore, il cliente paga l'importo intero.

![Scheda di prenotazione nella pagina del veicolo con il residuo online](/img/docs/screens/booking-card-remaining-online.webp)

*Pagina del veicolo: la scheda di prenotazione con l'acconto e "Online entro …" per il residuo*

![Checkout con il residuo online](/img/docs/screens/checkout-remaining-online.webp)

*Checkout: il riepilogo della prenotazione con l'acconto, il residuo e il relativo termine*

![Dettaglio della prenotazione in Il mio account con Paga importo residuo](/img/docs/screens/account-booking-remaining.webp)

*Il mio account > dettaglio della prenotazione: avanzamento, termine del residuo e "Paga importo residuo"*

### Cosa puoi fare come amministratore

Nella schermata di modifica della prenotazione, nel riquadro **Gestione pagamenti**:

- **Invia link di pagamento** invia via e-mail al cliente il link per l'importo residuo, in qualsiasi momento.
- **Annulla senza rimborso** appare quando il tempo a disposizione del cliente è scaduto e l'importo residuo non è ancora stato pagato. Inserisci il motivo (è obbligatorio e finisce nella cronologia della prenotazione) e conferma. Il cliente non viene rimborsato e riceve la stessa e-mail dell'annullamento automatico.
- **Segna pagamento come ricevuto**, **Elabora importo residuo** e il caricamento della ricevuta da parte del cliente non sono disponibili per queste prenotazioni, perché ogni pagamento passa per un ordine WooCommerce. Non è disponibile nemmeno l'approvazione di una ricevuta di bonifico bancario.

MHM Rentiva mostra inoltre avvisi nell'elenco delle prenotazioni e nella bacheca per i casi che richiedono il tuo intervento: un debito non pagato dopo la consegna del veicolo, un blocco scaduto senza pagamento, un pagamento arrivato dopo l'annullamento, un bonifico bancario ancora in attesa dopo il termine e una prenotazione inserita a mano che nessuno ha pagato. Ognuno rimanda alle prenotazioni corrispondenti.

### Cosa succede alla scadenza

- Una prenotazione per cui è ancora dovuto l'importo residuo viene **annullata senza rimborso**, e solo prima del ritiro. Quanto pagato dal cliente viene trattenuto e il cliente riceve l'e-mail di annullamento.
- **Un bonifico bancario in sospeso rinvia l'annullamento.** Un ordine in attesa in WooCommerce come **In sospeso** (un bonifico che non hai ancora confermato) non viene annullato al posto tuo: conferma il bonifico oppure usa **Annulla senza rimborso**. Un ordine solo **In attesa** non lo rinvia.
- Una prenotazione **non viene annullata dal sistema** quando è stata modificata senza che il cliente lo chiedesse (hai spostato il ritiro, ne hai ricalcolato il prezzo o l'hai riaperta dopo un annullamento). Il cliente riceve un'e-mail e ha almeno 24 ore per pagare o annullare gratuitamente. Dopodiché la decisione spetta a te.
- Una prenotazione i cui pagamenti non possono essere distinti (un ordine che contiene anche altri articoli, pagamenti in più valute o registrazioni che non corrispondono) viene trattenuta per te invece di essere annullata, e non viene effettuato alcun rimborso automatico. Risolvila in WooCommerce.
- **Un pagamento che arriva dopo l'annullamento non viene applicato** e non riapre la prenotazione. Sulla prenotazione vedi un avviso con **Rimborsa questo pagamento** e **Riapri la prenotazione**, e il cliente riceve un'e-mail che lo informa che il pagamento è in fase di verifica.

### Si paga separatamente

Una prenotazione il cui importo residuo viene pagato online si paga separatamente:

- Non può essere aggiunta a un carrello che contiene altri articoli e non si può aggiungere nient'altro accanto. Il cliente vede "Questa prenotazione si paga da sola. Completa o rimuovi prima gli altri articoli nel carrello, poi aggiungi di nuovo questa prenotazione."
- **Per ora non è possibile usare coupon** con essa: "I coupon non possono essere usati con una prenotazione il cui importo residuo si paga online entro una scadenza."

### E-mail

A questo flusso appartengono quattro e-mail per il cliente. Ognuna ha il proprio interruttore **Abilitato** in **MHM Rentiva > Impostazioni > Template delle notifiche** (il loro testo non si modifica lì): **Promemoria del pagamento residuo (cliente)**, **Annullata: pagamento residuo non ricevuto (cliente)**, **Prenotazione modificata: pagamento residuo (cliente)** e **Pagamento ricevuto dopo l'annullamento (cliente)**. L'e-mail con il link di pagamento, **Link per il pagamento dell'importo residuo (cliente)**, viene inviata quando premi **Invia link di pagamento**. Vedi [Template delle notifiche](./notification-templates.md).

:::info MHM Rentiva Pro
Con MHM Rentiva Pro 6.7.0, il veicolo di un venditore incassa sempre l'importo residuo online, indipendentemente da questa impostazione. Consulta le pagine dei venditori per sapere cosa vedono i venditori e i loro clienti.
:::

---

## 🤝 Pagamento al ritiro: nessun pagamento sul sito {#pay-at-pickup}

Dalla 6.9.0. Se incassi l'intero importo alla consegna del veicolo, scegli **Pagamento al ritiro**. Il sito non chiede quindi né carta, né bonifico bancario, né acconto. Il visitatore invia una **richiesta di noleggio**, tu la approvi o la rifiuti, e la prenotazione diventa definitiva quando la approvi. L'impostazione è disattivata per impostazione predefinita.

:::warning Prima di attivarla
- **Utenti di MHM Rentiva Pro: aggiornate prima Pro all'ultima versione**, poi attivate questa opzione. Una versione precedente di Pro conteggia come ricavi richieste che nessuno ha pagato.
- Controlla i ricavi nei **report di MHM Rentiva**. WooCommerce Analytics conteggia anche le richieste non ancora pagate.
:::

### Attivala

1. Vai in **MHM Rentiva > Impostazioni > scheda Pagamento** e imposta **Tipo di pagamento del noleggio** su **Pagamento al ritiro**.
2. Imposta **Tempo per approvare una richiesta (ore)**: 24 per impostazione predefinita, da 1 a 720. Una richiesta che non approvi entro questo tempo viene annullata, il veicolo può essere noleggiato di nuovo e il cliente riceve un'e-mail. Se il ritiro è prima, il tempo termina al ritiro.
3. Salva. Se la schermata indica che manca la pagina di checkout, premi **Crea la pagina di checkout**. Se indica che la pagina non è pubblicata, aprila con **Modifica la pagina** e pubblicala. Senza questa pagina i visitatori non possono inviare una richiesta.

Un secondo avviso appare quando alcune delle tre e-mail per il cliente relative a una richiesta sono disattivate, perché in quel caso i clienti non riceverebbero tue notizie.

![Pagamento al ritiro nelle impostazioni di pagamento](/img/docs/screens/pickup-settings-en.webp)

*Impostazioni > scheda Pagamento con "Pagamento al ritiro"*

Finché è attiva, le percentuali di acconto dei singoli veicoli, l'impostazione **Pagamento residuo** e l'**Avviso di pagamento anticipato** non vengono usati per i tuoi veicoli. Non viene eliminato nulla: tornano a funzionare quando scegli un altro tipo di pagamento.

### Dove si applica

Si applica ai noleggi dei **tuoi veicoli**. Questi si pagano come prima, qualunque cosa tu scelga qui:

- veicoli dei venditori (Pro),
- transfer,
- altri prodotti del tuo negozio.

Non possono condividere un carrello con una richiesta di noleggio. Al cliente viene detto di inviare o rimuovere prima la richiesta.

### Cosa vede il visitatore

- **Pagina di checkout:** il veicolo, le date e il prezzo, i dati del cliente e il riquadro **Pagamento al ritiro** al posto dei metodi di pagamento. **Da pagare ora** è 0 e l'intero importo è **Da pagare al ritiro**. Il pulsante riporta **Invia richiesta di noleggio**.
- **Pagina di ringraziamento:** "Abbiamo ricevuto la tua richiesta", con il numero della richiesta, le date e l'orario entro cui rispondi.
- **Il mio account:** la prenotazione è **In attesa**, con **Da pagare al ritiro** sotto l'importo. Non c'è alcun pulsante di pagamento.
- **Più veicoli** possono essere richiesti in un'unica richiesta. Ognuno è una prenotazione a sé: approvi, rifiuti e segni il pagamento di ciascuno separatamente.

![Checkout di una richiesta di noleggio](/img/docs/screens/pickup-checkout-en.webp)

*Pagina di checkout: la richiesta viene inviata senza pagamento*

### Rispondere a una richiesta

Una richiesta attende nell'elenco delle prenotazioni come **In attesa**, con l'ultimo orario utile per rispondere sotto il suo stato. Usa **Approva** o **Rifiuta** nella riga, oppure **Approva richiesta** e **Rifiuta richiesta** nel riquadro **Gestione pagamenti** della prenotazione.

- **Approva** conferma la prenotazione. Se nel frattempo le date sono state occupate, viene rifiutata con il motivo: sposta prima la prenotazione ad altre date o su un altro veicolo.
- **Rifiuta** annulla la prenotazione. Il veicolo può essere noleggiato di nuovo.
- **Nessuna risposta in tempo:** la richiesta viene annullata automaticamente. Questo funziona anche quando **Abilita annullamento automatico** è disattivato.

Il cliente riceve un'e-mail per ciascuno di questi casi. I testi si trovano in [Template delle notifiche](./notification-templates.md).

![Riquadro Gestione pagamenti di una richiesta](/img/docs/screens/pickup-box-en.webp)

*Schermata di modifica della prenotazione: la richiesta attende la tua risposta*

### Segnare il pagamento

Incassa l'importo alla consegna del veicolo, poi premi **Segna pagamento come ricevuto** nel riquadro **Gestione pagamenti**. Da quel momento la prenotazione conta come ricavo.

- Una prenotazione approvata **non viene annullata perché non pagata**. Una volta passato l'orario di ritiro, l'elenco e il riquadro indicano **Pagamento non segnato** finché non lo segni.
- **Segnato per errore?** Premi **Annulla il segno di pagamento**. Lo stato della prenotazione non cambia ed essa esce dai ricavi. È possibile finché non è registrato alcun rimborso.
- Il prezzo di una prenotazione pagata non può essere modificato. Annulla prima il segno.
- **Un rimborso viene consegnato a mano.** Lo registri sulla prenotazione; nessun denaro si muove da solo, perché il sito non ne ha mai incassato.

### Protezione contro le richieste false

Inviare una richiesta non costa nulla e blocca il veicolo finché non rispondi, quindi esiste un limite alle richieste a cui nessuno ha risposto:

- 5 per lo stesso indirizzo e-mail o account, 10 per lo stesso indirizzo internet,
- 10 veicoli in una richiesta.

Contano anche le richieste scadute senza risposta negli ultimi 7 giorni. Se negli ultimi 7 giorni alcune richieste sono state rifiutate a causa del limite, il loro numero viene mostrato sotto l'impostazione.

Questo rallenta gli abusi; non è una protezione completa. Per una protezione maggiore, disattiva il checkout come ospite in **WooCommerce > Impostazioni > Account e privacy**.

:::note Siti dietro un proxy o una CDN
Se il tuo sito è dietro un proxy come Cloudflare, tutti i visitatori potrebbero sembrare provenire dall'indirizzo del proxy. Anche la rete di un hotel o di un ufficio condivide un unico indirizzo. Gli sviluppatori possono indicare le intestazioni del proxy affidabili con il filtro `mhmrentiva_trusted_proxy_ip_headers` e modificare i limiti con `mhmrentiva_pickup_request_limits`; 0 disattiva un limite.
:::

### Prima di tornare a una versione precedente

MHM Rentiva 6.8.x non conosce le richieste: le conteggerebbe come ricavi e potrebbe annullare quelle non pagate. Prima di tornare indietro, scegli un altro tipo di pagamento, salva, rispondi alle richieste in attesa e segna i pagamenti che hai ricevuto.

---

## 🧾 Avviso di pagamento anticipato al checkout

Dalla 6.6.0 puoi mostrare al cliente l'importo che accetta di pagare in anticipo prima che effettui la prenotazione. È disattivato per impostazione predefinita; attivalo, e scegli tra testo o casella di spunta, in **Avviso di pagamento anticipato** nelle [Impostazioni di prenotazione](./booking-settings.md#-prepayment-notice).

- L'avviso si trova sopra il pulsante che conferma la prenotazione al checkout e nella pagina di pagamento di una prenotazione pagata in seguito. L'importo è quello da pagare subito: l'acconto per una prenotazione con acconto, altrimenti il prezzo intero.
- Non viene mostrato quando il cliente paga l'importo residuo.
- Con **Il cliente spunta una casella**, una prenotazione non può essere effettuata finché la casella non viene spuntata.
- Ogni visualizzazione viene salvata con la prenotazione e appare nel suo riquadro **Documenti** (vedi [Documenti di noleggio](../03-features-usage/rental-documents.md)). Se il tuo tema rimuove l'avviso dalla pagina, la registrazione riporta "non verificato".
- Il checkout resta sulla pagina classica quando nel carrello c'è un noleggio, quindi l'avviso appare lì. Un pagamento inviato direttamente alla Store API di WooCommerce, senza la pagina, deve confermare il pagamento anticipato nella richiesta quando la modalità con casella è attiva.

---

## 🔎 Ordini pagati annullati e verifica del rimborso {#-cancelled-paid-orders-and-refund-review}

Quando annulli un ordine pagato in WooCommerce, anche la prenotazione viene annullata e, se l'ordine contiene ancora denaro rimborsabile, la prenotazione viene messa in **verifica del rimborso**. Dalla 6.6.0.

- Ricevi un'e-mail, all'ordine viene aggiunta una nota e la cronologia della prenotazione lo registra. La verifica è la stessa descritta in **Da verificare** nella pagina [Prenotazioni](../03-features-usage/bookings.md#cancellation-and-refund): rimborsa l'ordine (in un ordine condiviso, solo la riga di questa prenotazione) oppure chiudi la verifica con **Nessun rimborso dovuto** e un motivo.
- Una verifica che hai già chiuso con "Nessun rimborso dovuto" non viene riaperta; all'ordine viene invece aggiunta una nota e al log una riga.
- Se l'ordine viene riaperto mentre la verifica è aperta, la verifica resta aperta.
- **Controllo orario.** Una volta all'ora il plugin cerca gli ordini annullati che contengono ancora denaro pagato, compresi gli ordini annullati prima di questa versione. Non modifica mai lo stato di una prenotazione. Dopo l'aggiornamento alla 6.6.0, i primi controlli esaminano anche gli ordini annullati più vecchi, quindi potresti ricevere un'e-mail di verifica per ciascuno di essi.
- **Avviso.** Finché ci sono prenotazioni in attesa, l'elenco delle prenotazioni e la bacheca mostrano un avviso permanente, ad esempio "1 prenotazione è in attesa di una verifica del rimborso: contiene denaro pagato che richiede una tua decisione", con un link all'elenco filtrato.

### Un ordine con più prenotazioni o prodotti

Dalla 6.10.0, annullare una prenotazione di un ordine di questo tipo **rimborsa solo la sua quota**, tramite il metodo di pagamento dell'ordine. Le altre prenotazioni e gli altri prodotti non vengono toccati. Quando la quota non può essere calcolata con certezza, nulla viene rimborsato automaticamente: la prenotazione attende in **Da verificare** e il suo riquadro **Rimborso** indica cosa fare. I passaggi si trovano nella pagina [Prenotazioni](../03-features-usage/bookings.md#shared-orders).

### Un rimborso inviato ma assente nell'ordine {#refund-without-record}

Può succedere che il metodo di pagamento invii un rimborso, ma che WooCommerce non riesca a salvarlo nell'ordine. Dalla 6.10.0, il riquadro **Rimborso** della prenotazione indica allora **Il rimborso è stato inviato, ma nell'ordine non risulta registrato** e MHM Rentiva non avvia altri rimborsi su quell'ordine.

**Non rimborsarlo di nuovo.** Verifica il rimborso con il tuo metodo di pagamento, poi registralo manualmente nell'ordine WooCommerce.

---

## ⏱️ Termine di pagamento e metodo di pagamento

- **Il termine di pagamento si calcola dall'orario della prenotazione** e viene memorizzato con la prenotazione. L'annullamento automatico legge quell'orario memorizzato. Un cliente la cui carta non va a buon fine e che passa poi al bonifico bancario ottiene un termine più lungo, mai più breve. I bonifici bancari usano **Termine di pagamento con bonifico bancario (minuti)** quando lo imposti (vedi [Impostazioni di prenotazione](./booking-settings.md)).
- **Un bonifico bancario non attende mai oltre il ritiro** (dalla 6.10.0). Quando il ritiro avviene prima della scadenza del termine di pagamento, il tempo termina al momento del ritiro.
- **Viene mostrato il metodo di pagamento reale.** Il riquadro **Gestione pagamenti** e l'elenco delle prenotazioni mostrano il metodo di pagamento dell'ordine WooCommerce, ad esempio il titolo del tuo gateway per il bonifico bancario, invece di un generico "Online".
- **La schermata dell'ordine WooCommerce** non elenca più le chiavi interne di MHM Rentiva tra i campi personalizzati; un link **Prenotazione: #N** ti porta alla prenotazione.

:::note Aggiornamento da una versione precedente
Le prenotazioni aperte prima dell'aggiornamento potrebbero essere annullate, una sola volta, qualche minuto prima del previsto, perché ora il termine si calcola dall'orario della prenotazione.
:::

---

## 🔄 Variazioni di prezzo e nuovi tentativi di pagamento {#price-changes-and-retries}

Dalla 6.7.0:

- **Un carrello aperto segue il prezzo attuale.** Se modifichi il [calendario dei prezzi](../03-features-usage/pricing-calendar.md) mentre un noleggio è in attesa in un carrello, il carrello passa al nuovo prezzo. Se il totale è cambiato, o un acconto non è più possibile, l'ordine viene rifiutato una volta con "Il prezzo del tuo noleggio è cambiato. Controlla il nuovo totale." e il cliente vede il nuovo totale prima di pagare. Un veicolo il cui prezzo non può essere calcolato viene indicato per nome.
- **I limiti di giorni di noleggio si applicano anche nel carrello e al checkout.** Se aumenti il minimo dopo che un noleggio è stato aggiunto, la sua riga viene rimossa dal carrello con un messaggio. Un ordine pagato non viene mai rifiutato e i transfer sono esclusi.
- **Dopo un pagamento rifiutato** il cliente può riprovare con lo stesso acconto oppure passare da **Acconto** a **Pagamento completo** e viceversa. Il nuovo ordine ottiene una propria prenotazione. La prima prenotazione non pagata viene annullata, la sua cronologia annota il numero del nuovo ordine e il cliente non riceve alcuna e-mail di annullamento.
- **L'acconto non viene più accettato** quando manca meno di un'ora alla data di scadenza dell'importo residuo, anche nella pagina di pagamento dell'ordine. Il cliente paga quindi l'importo intero.
- **Il pulsante dell'ordine attende** dopo che il cliente passa dall'acconto al pagamento completo e viceversa, finché il nuovo totale non è visibile nella pagina. In un carrello con altri prodotti resta selezionato **Acconto**.
- **Un noleggio pagato per intero** viene registrato senza un acconto residuo, nella schermata della prenotazione e nel contratto di noleggio.
- **Quando un ordine non va a buon fine o va in sospeso,** un noleggio in corso mantiene il suo stato, una prenotazione annullata resta annullata e un pagamento registrato a mano viene mantenuto. All'ordine viene aggiunta una nota.

---

## 🔁 Dettagli di pagamento da conoscere

- **Una carta rifiutata non annulla la prenotazione.** La prenotazione attende il pagamento e il cliente può pagare di nuovo con il link **Paga** di WooCommerce. Viene annullata automaticamente solo se non arriva alcun pagamento entro il **Termine di pagamento (minuti)** (vedi [Impostazioni di prenotazione](./booking-settings.md)).
- **Un transfer prenotato troppo tardi per un acconto** (Pro): quando l'importo residuo del veicolo viene pagato online, un transfer il cui inizio è più vicino delle ore di cancellazione gratuita più 24 ore viene pagato per intero, come un noleggio. Ciò include il veicolo di un venditore, che incassa sempre l'importo residuo online.
- **Spostare una prenotazione su un altro veicolo** mentre il pagamento dell'acconto è ancora in corso (ad esempio un bonifico bancario in sospeso) mantiene le condizioni di pagamento della prenotazione e l'importo residuo non va perso. Uno spostamento tra i tuoi veicoli e quelli dei venditori attende finché il pagamento non viene completato o il suo ordine non viene annullato.
- **Un ordine di pagamento residuo salda il saldo solo con denaro nuovo.** Un pagamento tramite il link attuale della prenotazione, per l'intero importo dovuto, chiude il saldo. Un link non aggiornato, o un ordine pagato di nuovo dopo un pagamento precedente, lascia il saldo invariato e aggiunge un avviso alla prenotazione finché non clicchi su **L'ho controllato**.
- **Negozi che inseriscono i prezzi senza imposte:** quando il prezzo di una prenotazione viene ricalcolato dopo il pagamento dell'acconto, l'importo residuo tiene conto delle imposte dell'acconto e i rimborsi vengono conteggiati senza imposte quando MHM Rentiva calcola quanto denaro ha trattenuto.
- **Un transfer nel carrello** mostra il percorso e l'orario di ritiro, e nessuna data di riconsegna.
- **La pagina di ringraziamento di un noleggio annullato o rimborsato** non indica più che la prenotazione è stata ricevuta e non mostra più le coordinate bancarie per pagarla.

---

## 🛠️ Metodi di pagamento supportati

Tutti i plugin compatibili con WooCommerce funzionano con MHM Rentiva. I più usati:
- **Globali:** Stripe, PayPal, Square.
- **Locali (Turchia):** iyzico, PayTR, Param.

---

![Impostazioni > scheda Impostazioni pagamento](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Impostazioni > scheda Pagamento — schermata dell'acconto e delle altre impostazioni*

---

---

### Riepilogo della sezione
- **WooCommerce è necessario** per i pagamenti frontend.
- I noleggi usano le pagine classiche del carrello e di pagamento; il **pagamento alla consegna** non è offerto per i noleggi.
- La funzione **Acconto** ti consente di incassare pagamenti anticipati.
- Per le prenotazioni create manualmente è disponibile il supporto ai pagamenti **offline**.
- **Pagamento al ritiro** accetta richieste di noleggio senza un pagamento sul sito.
- L'impostazione **Pagamento residuo** ti consente di incassare online il resto di un acconto, prima della fine della cancellazione gratuita.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Prenotazione su una sola pagina; una prenotazione annullata rimborsa la sua quota di un ordine condiviso; rimborsi senza registrazione; coordinate bancarie nell'e-mail e in Il mio account; il termine del bonifico finisce al ritiro. |
| 29.12.2026 | 6.9.0 | **Pagamento al ritiro**: richieste di noleggio senza un pagamento sul sito. |
| 27.12.2026 | 6.8.0 | Più prenotazioni o prodotti in un ordine: annullarne una non rimborsa mai l'ordine; rimborsa la riga della prenotazione. |
| 23.12.2026 | 6.7.0 | Variazioni di prezzo in un carrello aperto, limiti di giorni di noleggio al checkout, nuovo tentativo di un pagamento rifiutato, acconti tardivi e ordini non riusciti o in sospeso. |
| 14.12.2026 | 6.6.0 | Avviso di pagamento anticipato, verifica del rimborso degli ordini pagati annullati, controllo orario e avviso, termine di pagamento calcolato dall'orario della prenotazione, metodo di pagamento reale e schermata dell'ordine WooCommerce più pulita. |
| 03.12.2026 | 6.5.2 | Termine per pagare sulla scheda del bonifico bancario e nell'e-mail di prenotazione; limite di dimensione della ricevuta. |
| 02.12.2026 | 6.5.1 | Le opzioni di pagamento di un carrello misto usano il colore di accento della scheda dell'acconto. |
| 01.12.2026 | 6.5.0 | Aggiunti l'impostazione del pagamento residuo (Al ritiro o Online), cosa succede alla scadenza, la regola del pagamento separato, la carta rifiutata, lo spostamento del veicolo e le note sulle imposte. |
| 18.11.2026 | 6.4.0 | Aggiunti l'impostazione della pagina del carrello classica, le etichette della pagina di pagamento, la regola del pagamento alla consegna, l'offerta di account per gli ospiti e la scheda del bonifico bancario. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 18.03.2026 | 4.21.2 | Contenuto aggiornato al modello ibrido. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |
