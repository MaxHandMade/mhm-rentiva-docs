---
id: vendor-management
title: "Ecosistema venditori (Gestione venditori)"
sidebar_label: "Gestione venditori"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, più una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
MHM Rentiva può trasformare un singolo sito di noleggio in un marketplace multi-venditore. Questa pagina spiega il marketplace da entrambi i lati: cosa vede un venditore nel **pannello venditore** e cosa fai tu come amministratore nella schermata **Gestione venditori**.
:::

# 🤝 Gestione venditori

La gestione dei venditori si trova in **MHM Rentiva > Gestione venditori**. La pagina è un'applicazione a pagina singola (React): le schede qui sotto si caricano senza ricaricare l'intera pagina.

---

## 🏗️ 1. Ruolo e autorizzazioni del venditore

### Ruolo `rentiva_vendor`
A ogni venditore approvato viene assegnato questo ruolo, che include le seguenti capacità:
- `edit_posts`: può aggiungere i propri veicoli.
- `upload_files`: può caricare le immagini dei veicoli.
- `read`: può aprire il pannello venditore.

### Stati del venditore
Un account venditore si trova in uno di questi stati:

| Stato | Cosa significa |
| :--- | :--- |
| **Attivo** | Normale. Il pannello è aperto e gli annunci sono online. |
| **Sospeso** | Impostato da te. Gli annunci sono nascosti, i clienti non possono scrivere al venditore e il pannello mostra un breve avviso al posto delle sue sezioni. |
| **Annullato e bloccato** | Impostato da te con **Annulla e blocca**. Il ruolo di venditore viene rimosso e l'account non può candidarsi di nuovo. L'account resta un account cliente. |
| **Annullato, blocco revocato** | Un account bloccato di cui hai revocato il blocco. Può candidarsi di nuovo; il ruolo non torna da solo. |

### 🛡️ Controllo della proprietà (`VendorOwnershipEnforcer`)
I venditori non possono accedere ai veicoli o alle prenotazioni degli altri:
- Un venditore può modificare solo i veicoli di sua proprietà.
- L'elenco dei veicoli in wp-admin è filtrato sui record del venditore stesso.
- Nella libreria media un venditore vede solo i file che ha caricato.

---

## 📋 2. Candidature

I dati dei candidati sono salvati come record `mhmrentiva_vendor_app`: `Pending` → `Approved` / `Rejected`. Il modulo, i documenti e il contratto sono descritti in [Onboarding dei venditori](/docs/vendor/onboarding).

Scheda **Candidature in attesa**: apri una candidatura per leggerla, visualizza i documenti (ogni apertura viene registrata) e approvala o rifiutala. Con l'approvazione l'utente riceve il ruolo `rentiva_vendor`, i dati della candidatura vengono copiati nel profilo dell'utente e viene inviata un'e-mail di benvenuto. L'approvazione assegna inoltre al venditore l'indirizzo del suo profilo pubblico, così la scheda nella directory rimanda alla sua pagina. Un venditore che hai approvato o riattivato mantiene il ruolo di venditore quando un amministratore salva il suo profilo utente.

---

## 🖥️ Il pannello venditore (cosa vede il venditore) {#vendor-panel}

Il pannello venditore è la pagina chiamata **Pannello venditore**. MHM Rentiva la crea da sé; il suo indirizzo predefinito è `/satici-panel/`. Un venditore la raggiunge dalla scheda **Pannello venditore** in Il mio account. I visitatori non connessi vengono inviati alla pagina di accesso e un cliente connesso che non è un venditore viene inviato al modulo di candidatura (o a Il mio account mentre le candidature sono chiuse). Un venditore la cui candidatura è ancora in attesa, o il cui account è sospeso, vede un breve avviso al posto delle sezioni. Anche tu, come amministratore, puoi aprire il pannello; non mostra dati di venditori e lo indica.

### Struttura
- **Riga superiore:** il nome del venditore e un riepilogo come `★ 4.8 · 214 reviews · 38 listings · 31 active` (oppure *Ancora nessuna recensione*).
- **Pulsanti:** **+ Nuovo annuncio** ed **Esci**.
- **Menu:** una riga di schede sopra il contenuto, come in Il mio account. Le schede che non ci stanno finiscono sotto **Altro**; su un telefono la riga scorre lateralmente.
- **Titolo della pagina:** il nome della sezione visualizzata.

### Sezioni

| Scheda | Cosa mostra |
| :--- | :--- |
| **Pannello** (titolo **Panoramica**) | L'**avviso del sito** non letto più recente, poi le schede: **Annunci attivi**, **Prenotazioni, ultimi 30 giorni**, **Guadagni, ultimi 30 giorni**, **Saldo disponibile** (con **Richiedi liquidazione**) e il **Punteggio di fiducia** (con **Cosa influisce sul punteggio?**). Sotto: un elenco **Da fare** (nascosto quando è vuoto) e le **Prenotazioni recenti** con **Tutte le prenotazioni**. |
| **I miei annunci** | Una riga per annuncio, 50 per pagina. |
| **Prenotazioni** | Tutte le prenotazioni sui veicoli del venditore. |
| **Guadagni e liquidazioni** | Schede del saldo, richiesta di liquidazione, cronologia delle liquidazioni e movimenti del conto. |
| **Recensioni** | La valutazione media e tutte le recensioni ricevute dai veicoli del venditore. |
| **Punteggio di fiducia** | Come viene calcolato il punteggio, il badge venditore verificato, gli avvisi del sito, le regole e la cronologia. |
| **Messaggi** | Conversazioni con i clienti e con il sito (mostrata solo quando i messaggi sono inclusi nella licenza). |
| **Il mio profilo** | Dati del profilo pubblico e conto per le liquidazioni. |

I numeri accanto al nome di una scheda indicano il numero di annunci (**I miei annunci**), il punteggio di fiducia (**Punteggio di fiducia**) e le conversazioni in attesa del venditore (**Messaggi**).

#### Panoramica: da fare
L'elenco **Da fare** contiene fino a cinque elementi, dal più urgente: un annuncio scaduto che può ancora essere rinnovato (**Rinnova**), un annuncio **In scadenza**, una **Tariffa dell'annuncio da pagare** (**Completa il pagamento**), una motivazione di penale **In revisione**, un cliente che **Attende la tua risposta** (**Rispondi**) e una nuova risposta dalla gestione del sito.

![Vendor panel, Overview](/img/docs/screens/vendor-panel-overview.webp)

*Pannello venditore > Panoramica: schede, elenco delle cose da fare e prenotazioni recenti*

#### I miei annunci
Colonne: **Veicolo** (nome, targa e anno), **Categoria**, **Prezzo giornaliero**, **Durata**, **Stato**, **Azioni**. La colonna **Durata** mostra per quanto tempo l'annuncio resta ancora attivo, con il colore corrispondente all'urgenza.

| Stato dell'annuncio | Pulsanti |
| :--- | :--- |
| Attivo | **Pausa**, **Ritira**, **Segnala un problema** |
| In pausa | **Riprendi**, **Ritira** |
| Scaduto | **Rinnova** (entro il periodo di rinnovo, dopodiché l'annuncio viene ritirato automaticamente) |
| Ritirato | **Ripubblica** (dopo il periodo di attesa; un annuncio ripubblicato viene revisionato di nuovo) |
| In attesa di pagamento | **Completa il pagamento** (il costo di pubblicazione non è ancora stato pagato) |
| Rifiutato | La motivazione che hai indicato |

Categoria, prezzo e foto di un annuncio non possono essere modificati dal pannello; il venditore usa **Segnala un problema** per chiederti una modifica.

**Ritira** e **Pausa** aprono una finestra che mostra prima il costo: il numero di ritiri negli ultimi 12 mesi, la penale, il punteggio di fiducia prima e dopo e il periodo di attesa prima della ripubblicazione. La motivazione è facoltativa. Lasciala vuota per procedere accettando la penale, oppure scrivi almeno 20 caratteri per contestarla: la penale resta quindi in attesa della tua decisione. Mettere in pausa costa punti di fiducia ma non denaro; la finestra e la riga dell'annuncio mostrano quante pause restano questo mese.

![Vendor panel, My listings](/img/docs/screens/vendor-panel-listings.webp)

*Pannello venditore > I miei annunci: la tabella degli annunci con Pausa, Ritira e Segnala un problema*

![Withdraw vehicle window](/img/docs/screens/vendor-panel-withdraw.webp)

*La finestra di ritiro del veicolo: ritiri negli ultimi 12 mesi, penale, punteggio di fiducia e ripubblicazione*

#### Nuovo annuncio
**+ Nuovo annuncio** apre il modulo dell'annuncio all'interno del pannello (la scheda **I miei annunci** resta evidenziata). Lo stesso modulo è disponibile anche su una pagina a sé con lo shortcode `[rentiva_vehicle_submit]`: vedi [Invio dei veicoli da parte dei venditori](../03-features-usage/shortcodes/vehicle-submit.md). Su un telefono il modulo si apre senza la riga superiore e il menu, con un link **I miei annunci** per tornare indietro.

#### Prenotazioni
Schede **Tutto**, **In arrivo**, **Passato** e **Annullato**, ognuna con un conteggio, 20 prenotazioni per pagina. Colonne: **N.**, **Veicolo**, **Cliente**, **Date**, **Totale**, **Stato**, **Azioni** (**Dettagli** e **Segnala un problema**). Un ordine pagato conferma da solo la prenotazione, quindi il venditore non ha nulla da approvare. Un venditore non può annullare la prenotazione di un cliente; se una prenotazione non può essere onorata, il venditore ti scrive con **Segnala un problema**.

La pagina **Dettagli** mostra il numero di prenotazione, il tipo di servizio, il veicolo, ritiro e riconsegna, il totale, lo **Stato del pagamento** e il cliente. Il blocco del cliente mostra sempre il nome. Il telefono, la città e il paese compaiono una volta confermata la prenotazione (fino ad allora riporta *Visibile una volta confermata la prenotazione*); l'indirizzo e-mail non viene mai mostrato. Le prenotazioni di transfer aggiungono il percorso, i passeggeri e i bagagli.

Quando il saldo della prenotazione viene pagato online (sempre il caso sul veicolo di un venditore, vedi [Commissione e saldo](#commission-and-the-remainder)), una riga **Saldo** mostra a che punto è:

| Riga | Significato |
| :--- | :--- |
| *Saldo da pagare entro (data e ora)* | Il cliente ha ancora tempo fino ad allora. |
| *Bonifico bancario per il saldo in attesa — scadenza superata (decide il sito)* | Si attende un bonifico bancario e la scadenza è passata; decidi tu. |
| *In sospeso — decide il sito* | Hai messo la prenotazione in sospeso, oppure i suoi record non possono essere letti automaticamente. |
| *Debito non pagato* | Il noleggio è iniziato o terminato e il saldo non è ancora stato pagato. |
| *Pagato* | Non resta nulla da pagare. |

Su una prenotazione il cui saldo viene pagato al ritiro, la pagina mostra invece **Da pagare al ritiro**.

#### Guadagni e liquidazioni
- **Schede del saldo:** **Saldo disponibile**, **In attesa (in maturazione)** e **Totale liquidato**. Una commissione in attesa viene rilasciata 7 giorni dopo il pagamento ("Rilasciata 7 giorni dopo il pagamento."), non al termine del noleggio. Un saldo negativo viene spiegato sulla scheda: rimborsi o penali hanno superato i guadagni maturati, e i guadagni successivi colmano la differenza prima che si possa richiedere una liquidazione. Gli importi detenuti in un'altra valuta sono elencati separatamente e non rientrano nelle richieste di liquidazione.
- **Richiedi un pagamento:** il venditore inserisce un importo. Il modulo mostra l'importo minimo del pagamento, l'IBAN mascherato su cui arriva il pagamento e un link **Cambia l'IBAN**. Se non c'è un IBAN utilizzabile, o il saldo è inferiore al minimo, il modulo viene sostituito dalla motivazione. Mentre una richiesta è aperta, la scheda **Richiesta di liquidazione in attesa** sostituisce il modulo: un venditore può avere una sola richiesta aperta alla volta.
- **Le tue richieste di pagamento:** richiesta, ultima modifica, importo, stato e **Ricevuta**, con la tua motivazione di rifiuto quando una richiesta è stata rifiutata. Una ricevuta non è una fattura.
- **Movimenti del conto:** 20 per pagina, con data, descrizione (ordine, veicolo, tipo), **Lordo**, **Commissione**, **Netto** e stato. Un accredito il cui ordine non risulta più pagato viene mostrato come **In sospeso** (vedi [Commissione e saldo](#commission-and-the-remainder)). La colonna **Stato** viene mostrata nella lingua del sito.

#### Punteggio di fiducia
Il punteggio va da 0 a 100 e viene ricalcolato ogni giorno. La pagina mostra il **Badge venditore verificato** (con ogni condizione indicata come *soddisfatta* o *non ancora soddisfatta*), una tabella che spiega il punteggio riga per riga, gli **Avvisi del sito** conteggiati a suo carico, le regole per mettere in pausa, ritirare e annullare e la **Cronologia di punteggio e penali**. Nella cronologia una penale addebitata ha un pulsante **Contesta la penale**; una contestazione aperta mostra il suo stato. **Scrivi all'amministratore** apre un messaggio libero indirizzato a te.

#### Il mio profilo
- **Mostrato nell'elenco e sul tuo profilo:** foto del profilo (JPG o PNG, fino a 2 MB), indirizzo del profilo pubblico (un vecchio indirizzo reindirizza al nuovo; un indirizzo lasciato da un altro venditore non può essere preso), telefono (non mostrato sul profilo pubblico), città (i nuovi annunci prendono la città da qui) e **Info**. **Visualizza il mio profilo** apre la pagina pubblica.
- **Conto per i pagamenti:** l'IBAN mascherato. Per cambiarlo il venditore inserisce il nuovo IBAN, riceve via e-mail un codice di 6 cifre (valido 15 minuti, monouso) e invia la richiesta; tu la approvi in **Richieste IBAN**. Fino ad allora le liquidazioni continuano ad andare all'IBAN registrato. Un venditore senza IBAN registrato inserisce il primo allo stesso modo. Se l'indirizzo e-mail dell'account è stato modificato nelle ultime 72 ore, non viene accettata alcuna richiesta di modifica.

#### Avvisi del sito nel pannello
Quando avvisi un venditore (vedi sotto), la **Panoramica** mostra un riquadro in cima: la motivazione, la data, un link alla conversazione, la tua nota, i punti di fiducia sottratti e quanto l'account è vicino alla sospensione. **Ho letto** chiude il riquadro e **Scrivi alla gestione del sito** apre un messaggio indirizzato a te; gli altri avvisi non letti vengono conteggiati. La pagina **Punteggio di fiducia** elenca ogni avviso conteggiato sotto **Avvisi del sito**. Il tuo nome non viene mai mostrato. Un avviso ritirato o scaduto non viene mostrato al venditore.

#### Messaggi
La scheda **Messaggi** elenca le conversazioni del venditore in due colonne su uno schermo ampio (l'elenco e la conversazione), una alla volta su un telefono. Filtri: **In attesa di risposta**, **Tutto** e **Gestione del sito**. Il numero accanto alla scheda e gli elementi **Da fare** contano le conversazioni in attesa del venditore. Dopo almeno 3 risposte la pagina indica *Di solito rispondi entro (tempo)* e ricorda al venditore che una domanda rimasta senza risposta per 24 ore viene segnalata alla gestione del sito. **Scrivi alla gestione del sito** avvia una conversazione con te. Prima che una prenotazione sia confermata, numeri di telefono, indirizzi e-mail e link nel messaggio di un cliente vengono nascosti. Il lato cliente e la tua schermata Messaggi sono descritti in [Messaggi](../03-features-usage/messages.md).

![Vendor panel, Messages](/img/docs/screens/vendor-panel-messages.webp)

*Pannello venditore > Messaggi: una domanda di un cliente in attesa di risposta, con il riquadro di risposta*

#### E-mail al venditore sulle prenotazioni
Un venditore riceve un'e-mail quando viene effettuata una prenotazione su uno dei suoi veicoli e quando il suo stato cambia (modelli **Nuova prenotazione (venditore)** e **Stato della prenotazione modificato (venditore)**). L'e-mail riporta il nome del cliente, il numero di prenotazione, le date, il totale nella valuta del negozio e lo **Stato del pagamento** come lo indica l'elenco delle prenotazioni. Non riporta mai l'indirizzo e-mail del cliente, il numero di telefono o un motivo di annullamento. Non viene inviato nulla per i veicoli del sito stesso, né a un venditore sospeso o bloccato. Il pulsante apre la scheda **Prenotazioni**.

---

## 🛠️ La schermata Gestione venditori (cosa fai tu) {#vendor-management-screen}

Schede: **Venditori attivi**, **Candidature in attesa**, **Richieste IBAN**, **Commissione** e **Bloccati**, con contatori su quelle che attendono un tuo intervento. I link **Richieste di pagamento** e **Impostazioni venditori** si trovano nell'intestazione della pagina.

### Venditori attivi
Una tabella con ricerca (filtro per stato: **Attivo**, **Sospeso**, **Annullato, blocco revocato** o tutti) con città, numero di veicoli, percentuale di commissione e valutazione. **Dettagli** apre la pagina del venditore.

La pagina del venditore mostra:
- **Dati principali:** saldo disponibile, prenotazioni pagate, rimborsi e punteggio di affidabilità.
- **Commissione:** la percentuale in vigore e la sua origine, e il campo **Commissione del venditore** (vedi [Percentuali di commissione](/docs/vendor/commission-rates)).
- **Stato:** lo stato, **Sospendi venditore** / **Riattiva venditore** e **Avvisa il venditore**.
- **Contatto** e **Città del servizio** (puoi cambiare la città), **Dati di pagamento e fiscali** (l'IBAN è mascherato; **Visualizza** lo rivela e la visualizzazione viene registrata; **Reimposta l'IBAN** lo rimuove affinché il venditore ne inserisca uno nuovo).
- **Candidatura:** date, chi ha approvato, l'accettazione del contratto e i **Documenti** (ogni apertura viene registrata). **Contratto accettato** mostra l'ora nel fuso orario del sito.
- **Avvisi**, **Cronologia di affidabilità e penalità**, **Cronologia delle liquidazioni** e l'elenco dei **Veicoli**.

### Sospendere e riattivare
**Sospendi venditore** funziona solo su un venditore attivo e **Riattiva venditore** solo su uno sospeso; qualsiasi altra richiesta viene rifiutata. La sospensione toglie il ruolo di venditore, sposta in bozza i veicoli pubblicati e in attesa del venditore (che quindi escono dal sito), impedisce ai clienti di scrivere al venditore e invia un'e-mail al venditore. **Riattiva venditore** restituisce il ruolo e mette i veicoli in revisione: tornano online una volta che li approvi.

### Avvisare un venditore
**Avvisa il venditore** si trova nella pagina del venditore e, per una conversazione con un venditore, nella schermata **Messaggi**. La finestra offre una motivazione (*Portare il cliente fuori dal sito*, *Condivisione dei dati di contatto*, *Linguaggio scortese o irrispettoso*, *Informazioni ingannevoli* o *Altro*), una nota per il venditore (fino a 500 caratteri) e, da una conversazione, **Chiudi anche la segnalazione del cliente**. Solo il venditore vede un avviso: nel pannello e via e-mail (modello **Avviso del sito (venditore)**).

Un avviso conta ai fini del punteggio di affidabilità e della sospensione per un certo numero di mesi, poi resta registrato come riga sbiadita. Puoi usare **Ritira** su un avviso dato per errore; i suoi punti vengono restituiti. Quando il numero di avvisi conteggiati raggiunge la soglia, la pagina suggerisce di sospendere il venditore; non succede nulla in automatico. I tre valori si trovano in **Impostazioni > Marketplace dei venditori > Pesi del punteggio di affidabilità**:

| Impostazione | Predefinito |
| :--- | :--- |
| Punti sottratti per avviso del sito | 10 |
| Mesi in cui un avviso viene conteggiato | 12 |
| Avvisi prima di suggerire la sospensione | 3 |

### Per sviluppatori: avvisi
- REST (namespace `mhm-rentiva/v1`, solo amministratori): `GET` e `POST /vendors/vendors/{id}/warnings` elencano e assegnano un avviso; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` ne ritira uno.
- L'azione `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` viene eseguita dopo il salvataggio di un avviso (l'e-mail al venditore è in ascolto su di essa).

### Annulla e blocca
In fondo alla pagina del venditore, **Annulla e blocca…** termina il rapporto con il venditore. Indichi una motivazione (conservata nei registri e inviata via e-mail al venditore) e spunti *Capisco che questa operazione non può essere annullata*. Quindi:
- il ruolo di venditore viene rimosso e il pannello si chiude;
- gli annunci vengono rimossi dal sito;
- le conversazioni aperte vengono chiuse e restano registrate;
- l'intero saldo residuo confluisce in un'unica richiesta di liquidazione (senza importo minimo);
- il venditore riceve un'unica e-mail (**Stato di venditore annullato (venditore)**);
- l'account e il suo indirizzo e-mail non potranno mai più candidarsi, finché non revochi il blocco.

Le prenotazioni già effettuate proseguono; le gestisci tu con i clienti. L'account resta un account cliente e può ancora noleggiare. La pagina di un account bloccato mostra una scheda **Saldo residuo** (**Crea una richiesta di pagamento per il saldo residuo** se non è stata aperta) e una scheda **Dati bancari**: un account annullato non può inserire il proprio IBAN, quindi sei tu a inserire lì l'IBAN e l'intestatario del conto (salvati in forma cifrata; il venditore riceve un'e-mail con le ultime quattro cifre).

### Bloccati
La scheda **Bloccati** elenca gli account bloccati: account, e-mail, data, motivazione, numero di avvisi e saldo. **Revoca il blocco** consente all'account di candidarsi di nuovo; non restituisce il ruolo di venditore, gli annunci né le conversazioni, e la revoca resta registrata.

### Richieste IBAN e Commissione
**Richieste IBAN** elenca le modifiche dell'IBAN richieste dai venditori (IBAN attuale mascherato, IBAN richiesto); approva o rifiuta ciascuna. Una riga mostra la data dell'ultima modifica dell'indirizzo e-mail del venditore; se la richiesta è cambiata mentre stavi decidendo, la decisione viene rifiutata e devi decidere di nuovo. La scheda **Commissione** contiene la percentuale globale e le fasce di volume: vedi [Percentuali di commissione](/docs/vendor/commission-rates).

### Veicoli dei venditori nei documenti di prenotazione {#vendor-documents}

Da MHM Rentiva Pro 6.8.0 (richiede MHM Rentiva 6.6.0 o successivo). I dati aziendali nei documenti di una prenotazione sono quelli del sito (**Impostazioni > Gestione prenotazioni**). Per un veicolo di proprietà di un venditore, questa è solo metà della verità: il sito ha fatto da intermediario per il noleggio e il venditore noleggia il veicolo. Quindi, per una prenotazione di un veicolo di un venditore:

- **Avviso per lo staff.** Nel riquadro **Documenti** della prenotazione vedi "Questo veicolo appartiene a un venditore. I dati aziendali nei suoi documenti sono quelli del sito."
- **Intestazione.** Il contratto di noleggio e i verbali di consegna e riconsegna intitolano il tuo blocco "Piattaforma intermediaria".
- **Proprietario del veicolo.** I documenti aggiungono una riga **Proprietario del veicolo** con i dati del venditore, acquisiti al momento in cui il documento viene sigillato, così ogni copia (e-mail, stampa, esportazione dei dati personali) li riporta: il nome dell'intestatario del conto (il nome visualizzato se non c'è), la città e l'ufficio delle imposte con un codice fiscale di 10 cifre. Un numero di 11 cifre è un numero di identificazione personale e non viene mai stampato. Ogni elemento è una riga di testo semplice, al massimo 120 caratteri.

I dati provengono dal profilo del venditore e sono una dichiarazione del venditore stesso; il sito non li verifica. Il nome dell'intestatario del conto è un campo delle liquidazioni, quindi se un venditore vi ha inserito il nome di un'altra persona, viene stampato quel nome. Controlla i dati nel profilo del venditore prima di consegnare i documenti di un nuovo venditore. Funziona anche quando la licenza Pro è scaduta, così il veicolo di un venditore non risulta mai come noleggiato direttamente dal sito. Un sito senza venditori non nota alcuna differenza. Vedi [Documenti di noleggio](../03-features-usage/rental-documents.md).

### Schermate correlate
- **MHM Rentiva > Richieste di pagamento al venditore**: approvazione e rifiuto delle liquidazioni, vedi [Richieste di pagamento al venditore](/docs/vendor/payout-requests).
- **MHM Rentiva > Segnalazioni dei venditori**: ciò che i venditori segnalano o contestano, vedi [Segnalazioni dei venditori](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Impostazioni > Marketplace dei venditori**: liquidazioni (**Blocca tutti i pagamenti ai venditori**, **Importo minimo del pagamento**), regole per annunci e ritiri, pesi del punteggio di affidabilità, **Costo di pubblicazione**, **Contratto venditore** e **Rendiconto di liquidazione**.

:::note Chiave di cifratura per IBAN e documenti d'identità
IBAN e documenti d'identità vengono salvati in forma cifrata. Per la protezione più forte, aggiungi una tua chiave a `wp-config.php`. Finché non ne è impostata nessuna, la pagina Gestione venditori mostra un avviso con una riga già pronta; copia la riga in `wp-config.php` sopra "That's all, stop editing!" una sola volta. Non rimuoverla in seguito: i dati salvati con essa non possono essere letti senza di essa, e una chiave diversa o mancante li rende illeggibili. Sposta la riga insieme alle chiavi di WordPress quando trasferisci il sito. **Ho capito, non mostrarlo più** nasconde l'avviso per te; il consiglio resta in **Strumenti > Salute del sito**. Vedi [Sicurezza e privacy](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Gestione di località e percorsi transfer dei venditori (v4.23.0)

I venditori possono selezionare località e percorsi per i servizi di transfer.

### Filtro per città
Nel modulo del veicolo del venditore (`[rentiva_vehicle_submit]`) vengono elencati solo le **località** e i **percorsi** nella città del profilo del venditore. La città del venditore proviene da **Il mio profilo** e anche il server limita a essa la città, la località e il percorso di un annuncio.

### Prezzi per percorso
- Il venditore seleziona i percorsi che vuole servire.
- Per ogni percorso inserisce il proprio prezzo entro il minimo e il massimo stabiliti da te.
- I dati di capacità (passeggeri, bagagli) sono definiti a livello di veicolo.

### Vista amministratore
Nella schermata di modifica del veicolo vengono visualizzati la città del venditore e le località e i percorsi selezionati.

---

## 🔄 Gestione del ciclo di vita dei veicoli (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Funzionalità | Dettaglio |
|---------|-------|
| **Stati** | Attivo / In pausa / Ritirato / Scaduto / In attesa di revisione |
| **Periodo dell'annuncio** | Impostato in **Impostazioni > Marketplace dei venditori > Impostazioni annunci e durata**, rinnovabile dal venditore |
| **Penale di recesso** | Progressiva: 1°, 2° e dal 3° ritiro in poi in una finestra mobile, come percentuale del fatturato mensile medio del venditore (predefiniti 10%, 25%, 50%), in **Impostazioni penali per il ritiro** |
| **Punteggio di affidabilità** | Valutazione delle prestazioni da 0 a 100 |
| **Pausa** | Limitata per mese e per singola pausa; costa punti di fiducia, non denaro |
| **Periodo di attesa** | Dopo un ritiro il venditore attende prima di ripubblicare; un annuncio ripubblicato viene revisionato di nuovo |

Il venditore vede tutto questo in **I miei annunci** e **Punteggio di fiducia**, come descritto sopra.

---

## 💰 Sistema di annunci a pagamento (v4.24.1) {#-paid-listing-system-v4241}

Ai venditori può essere richiesto di pagare tramite WooCommerce per pubblicare un annuncio di un veicolo. Puoi attivare o disattivare questa funzione.

### Impostazioni amministratore (Impostazioni → Marketplace dei venditori → Costo di pubblicazione)

| Impostazione | Tipo | Predefinito | Descrizione |
|------|-----|-----------|----------|
| Abilita costo di pubblicazione | Casella di spunta | Disattivato | Abilita/disabilita il sistema di annunci a pagamento |
| Modello di tariffa | Selezione | Una tantum | `one_time` o `per_period` (a ogni periodo dell'annuncio) |
| Importo del costo di pubblicazione | Numero | 0 | Importo della tariffa nella valuta del negozio |

### Flusso di pagamento

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

Nel pannello un annuncio non pagato mostra **In attesa di pagamento** con un pulsante **Completa il pagamento**, e l'elenco **Da fare** della Panoramica lo ricorda al venditore.

### Punti di attivazione

| Azione | Flusso gratuito | Flusso a pagamento |
|-------|---------------|-------------|
| **Nuovo veicolo** | Modulo → In attesa di revisione | Modulo → Bozza → Pagamento WC → In attesa di revisione |
| **Rinnovo** (scaduto) | AJAX → Rinnovo del ciclo di vita | AJAX → Pagamento WC → Rinnovo del ciclo di vita |
| **Ripubblica** (ritirato) | AJAX → Ripubblicazione del ciclo di vita | AJAX → Pagamento WC → Ripubblicazione del ciclo di vita |

### Prodotto WooCommerce

- **Tipo:** `WC_Product_Simple` (virtuale, nascosto)
- **SKU:** `mhm-rentiva-listing-fee`
- **Visibilità:** nascosto nel negozio (non mostrato nel negozio/nei risultati di ricerca)
- **Prezzo:** letto dinamicamente dalle impostazioni dell'amministratore
- **Meta del carrello:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Creazione automatica:** creato automaticamente quando la funzionalità viene abilitata per la prima volta

### Regola dei diritti acquisiti

- I veicoli attivi esistenti non sono interessati quando la funzionalità viene abilitata
- Il pagamento del rinnovo è richiesto alla scadenza del periodo dell'annuncio
- Non vengono applicate tariffe retroattive

### Rapporto con la commissione

Il costo di pubblicazione e la commissione sono **indipendenti l'uno dall'altra:**
- Il venditore paga il costo di pubblicazione (in anticipo, per annuncio)
- Il venditore paga la commissione (percentuale, per prenotazione)
- Non c'è alcuno sconto o compensazione tra le due

### Classe tecnica

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Verifica se la funzionalità è attiva
- `requires_payment(string $action)` — Determina se è richiesto un pagamento per l'azione indicata
- `get_or_create_product()` — Crea o restituisce il prodotto WC esistente
- `add_to_cart(int $vehicle_id, string $action)` — Aggiunge al carrello e restituisce l'URL di pagamento
- `on_order_completed()` — Pubblica il veicolo quando l'ordine è completato

---

## 💵 Commissione e saldo {#commission-and-the-remainder}

Queste regole si applicano ai veicoli che appartengono a un venditore. I veicoli del sito seguono l'impostazione **Pagamento residuo** di Lite e non registrano alcuna commissione.

- **Il saldo viene sempre pagato online.** Sul veicolo di un venditore il cliente paga il resto di una prenotazione con acconto tramite un link di pagamento prima che termini la cancellazione gratuita. **Impostazioni > Prenotazione > Pagamento residuo** di Lite si applica solo ai veicoli del sito. Un transfer di un venditore prenotato troppo tardi per richiedere un acconto viene pagato per intero. Un saldo non pagato alla scadenza annulla la prenotazione senza rimborso, come descritto in Lite.
- **La commissione viene registrata per ogni ordine pagato di una prenotazione:** l'acconto, il saldo e qualsiasi variazione di prezzo, ciascuno come accredito separato, nel momento in cui l'ordine è **In lavorazione**. Il pagamento alla consegna viene registrato quando l'ordine è **Completato**; se riporti un ordine di questo tipo da Completato a **In lavorazione**, la sua commissione viene trattenuta (il pagamento conta come non ancora incassato) e una nota dell'ordine indica di rilasciarla solo una volta ricevuto il pagamento. Completare di nuovo l'ordine la rilascia.
- **Se un ordine smette di risultare pagato** (annullato, in sospeso, in attesa o non riuscito) senza un rimborso completo, la sua commissione viene **trattenuta**: esce dal saldo del venditore, dagli importi in attesa e dalle liquidazioni, e compare come **In sospeso** nei movimenti del conto del venditore. Un avviso per l'amministratore indica l'ordine e offre **Rilascia la commissione**, **Rimborsa l'ordine** (in WooCommerce) o **Apri l'ordine**. Un rimborso completo scioglie da solo la trattenuta. Una prenotazione pagata online insieme ad altri articoli in un unico ordine non può essere accreditata; l'avviso offre allora **Chiudi senza commissione**.
- **Una prenotazione con denaro già impegnato non può essere spostata tra i veicoli del sito e quelli di un venditore, né sul veicolo di un altro venditore.** Può essere spostata su altri veicoli dello stesso venditore e mantiene le sue condizioni.
- **La commissione viene registrata anche con la licenza scaduta.** Finché Pro è attivo, accrediti, rimborsi e trattenute vengono registrati anche quando la licenza è scaduta o in fase di rinnovo, così i guadagni di un venditore sono completi quando la licenza torna valida. Le liquidazioni (richieste di liquidazione, rendiconti, maturazione del saldo, il pannello venditore) richiedono comunque la licenza. Il veicolo di un venditore continua a incassare il saldo online. Gli ordini pagati mentre Pro è disattivato non vengono registrati.

Vedi [Liquidazioni e registro contabile](/docs/vendor/payouts-ledger) e [Percentuali di commissione](/docs/vendor/commission-rates) per gli importi.

---

## 🔗 Il mio account di WooCommerce — Scheda Pannello venditore {#my-account-vendor-panel-tab}

Un venditore vede una scheda **Pannello venditore** in Il mio account; apre la pagina del pannello venditore. Tutti gli altri vedono **Diventa venditore** (la candidatura) e un candidato vede **La mia candidatura come venditore**. Il vecchio indirizzo del pannello venditore in Il mio account reindirizza alla pagina del pannello.

---

## Riepilogo della sezione
- Gestisci candidature, venditori, modifiche IBAN, commissioni e blocchi in un'unica schermata, **MHM Rentiva > Gestione venditori**.
- I venditori lavorano nel pannello venditore: panoramica, annunci, prenotazioni, guadagni e liquidazioni, recensioni, punteggio di fiducia, messaggi e profilo.
- Avvisi, sospensione e **Annulla e blocca** sono i tuoi strumenti contro le violazioni delle regole; il venditore vede gli avvisi nel pannello.
- La commissione viene registrata per ogni ordine pagato e trattenuta quando un ordine smette di risultare pagato.
- I documenti del veicolo di un venditore indicano il sito come piattaforma intermediaria e riportano il venditore come proprietario del veicolo.

## Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | I documenti di prenotazione del veicolo di un venditore indicano il sito come piattaforma intermediaria e riportano i dati del venditore come proprietario del veicolo. |
| 03.12.2026 | Pro 6.7.2 | Commissione registrata con la licenza scaduta; il pagamento alla consegna riportato a In lavorazione viene trattenuto; una prenotazione pagata resta al suo venditore; commissione in attesa rilasciata 7 giorni dopo il pagamento. |
| 02.12.2026 | Pro 6.7.1 | L'approvazione assegna l'indirizzo del profilo; il ruolo di venditore resta dopo il salvataggio del profilo; colonna Stato e ora del contratto localizzate. |
| 01.12.2026 | Pro 6.7.0 | Pannello venditore ricostruito (panoramica, annunci, prenotazioni, guadagni e liquidazioni, punteggio di fiducia, messaggi, profilo), avvisi del sito, Annulla e blocca e scheda Bloccati, regole di sospensione/riattivazione, saldo sempre online sui veicoli dei venditori, commissione trattenuta. |
| 07.05.2026 | 4.43.0 | Azione di revoca della sospensione. |
| 06.05.2026 | 4.40.0 | Schermata Gestione venditori a pagina singola in React. |
| 01.04.2026 | 4.24.1 | Sistema di annunci a pagamento, visualizzazione del tempo residuo, link nel menu Il mio account. |
| 29.03.2026 | 4.24.0 | Sistema del ciclo di vita dei veicoli. |
| 26.03.2026 | 4.23.0 | Gestione di località/percorsi transfer dei venditori e prezzi per percorso. |
| 19.03.2026 | 4.21.2 | Ruoli, controllo della proprietà e dettagli sull'onboarding. |
