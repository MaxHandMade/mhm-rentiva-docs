---
id: onboarding
title: "Onboarding dei venditori"
sidebar_label: "Onboarding"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina fornisce una spiegazione tecnica del processo di onboarding dei venditori: dal modulo di candidatura all'approvazione da parte dell'amministratore, all'assegnazione del ruolo e alla sincronizzazione dei dati.
:::

# 🚀 Processo di onboarding dei venditori

Il modulo di onboarding di MHM Rentiva utilizza un **meccanismo di approvazione in due fasi** per garantire una struttura del Marketplace controllata.

---

## 📝 1. Modulo di candidatura e shortcode

Le candidature dei venditori vengono inviate tramite un modulo generato dallo shortcode `[rentiva_vendor_apply]`.

### Implementazione tecnica
- **Classe:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **Gestore AJAX:** viene eseguito tramite il metodo `handle_ajax()` sull'azione `mhmrentiva_vendor_apply`.
- **Sicurezza:** la protezione CSRF è fornita tramite `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` per ogni candidatura.

### Campi obbligatori
| Campo | Chiave meta | Tipo | Crittografato |
|---|---|---|---|
| Nome completo | `_vendor_full_name` | Testo | No |
| Telefono | `_vendor_phone` | Testo | No |
| Città / Regione | `_vendor_city` | SelectWoo | No |
| **IBAN** | `_vendor_iban` | Testo | **Sì (crittografato)** |
| **Intestatario del conto** | `_vendor_account_holder` | Testo | No |
| Documento d'identità | `_vendor_doc_id` | File | No |
| Patente di guida | `_vendor_doc_license` | File | No |
| Prova di residenza | `_vendor_doc_address` | File | No |

### Campi facoltativi
| Campo | Chiave meta | Tipo | Nota |
|---|---|---|---|
| Ufficio delle imposte | `_vendor_tax_office` | Testo | Aggiunto nella v4.23.1 |

:::info Modifiche al modulo nella v4.23.1
- **Aree di servizio:** la sezione con le caselle di controllo è stata rimossa e sostituita da una nota informativa.
- **Assicurazione del veicolo:** rimossa dal modulo di candidatura e spostata nel modulo di invio del veicolo (`[rentiva_vehicle_submit]`).
- **Selezione della città:** convertita da un campo di testo (`<datalist>`) a un componente `<select>` + WooCommerce SelectWoo (`CityHelper::render_select()`).
- **Intestatario del conto:** nuovo campo obbligatorio, con le informazioni sull'intestatario del conto bancario.
- **Ufficio delle imposte:** nuovo campo facoltativo.
:::

### Contratto del venditore (v4.61.0)

Puoi richiedere ai candidati di leggere e accettare un **contratto del venditore** prima di poter inviare la candidatura.

- Attiva **Richiedi il contratto del venditore** in **Impostazioni → Marketplace dei venditori → Contratto venditore**. Il campo **Testo del contratto** sottostante contiene il testo mostrato ai candidati.
- Quando l'opzione è attiva, il modulo di candidatura mostra il contratto e una **casella di consenso obbligatoria**: il modulo non può essere inviato finché non viene spuntata. Lo stesso requisito viene applicato anche **lato server**, quindi il controllo non può essere aggirato manomettendo il modulo.
- L'accettazione viene memorizzata come prova (con un **timestamp**) nella candidatura e mostrata nel dettaglio della candidatura, così hai una registrazione di chi ha accettato e quando.
- **Testo vuoto:** se attivi il contratto e lasci il testo vuoto, i candidati vedono un modello integrato con otto sezioni: i tuoi veicoli e annunci, prenotazioni, commissione e pagamenti al venditore, cancellazioni, danni, assicurazione e responsabilità, dati personali, sospensione e cessazione del contratto, e modifiche. Il modello è un punto di partenza, non una consulenza legale: rivedilo e adattalo alla tua attività e alla legislazione locale.
- **Formattazione:** il testo accetta una formattazione leggera: `# Heading`, `**bold**`, `- list item` e `---` per una linea. Nessun altro HTML viene stampato.

---

## 🛡️ 2. Controlli di idoneità (`Eligibility`)

Prima che un utente possa candidarsi, vengono verificate le seguenti regole tramite `VendorApplicationManager::can_apply()`:
1. L'utente non deve già avere il ruolo `rentiva_vendor`.
2. Non deve esistere una candidatura in sospeso.
3. Il controllo `Mode::canUseVendorMarketplace()` deve confermare che la licenza supporta questa funzionalità.

---

## 🔒 3. Archiviazione e sicurezza dei dati

Le candidature vengono archiviate come voci del CPT `mhmrentiva_vendor_app`.

### Crittografia di IBAN e documenti
Gli IBAN e i documenti d'identità non vengono mai scritti nel database in chiaro: sono crittografati e legati al rispettivo record, e i documenti sono conservati in un archivio privato. Puoi proteggerli con una chiave personale. Consulta [Sicurezza e privacy](/docs/vendor/security-privacy).

---

## ⚙️ 4. Approvazione dell'amministratore e assegnazione del ruolo

### Flusso di approvazione (`Approve`)
Quando si fa clic su "Approva" nel pannello di amministrazione, `VendorOnboardingController::approve()` esegue in sequenza le seguenti operazioni:
1. **Aggiornamento del ruolo:** all'utente viene assegnato il ruolo `rentiva_vendor`.
2. **Sincronizzazione dei meta:** i dati del post della candidatura (`_vendor_*`) vengono copiati nelle tabelle dei meta utente (`_mhmrentiva_vendor_*`). Dalla v4.23.1 vengono sincronizzati anche i campi `_vendor_account_holder` e `_vendor_tax_office`.
3. **Registrazione:** vengono registrati la data di approvazione e l'ID dell'amministratore che ha approvato.
4. **Notifica:** viene attivato l'hook `mhmrentiva_vendor_approved`.

### Flusso di rifiuto (`Reject`)
Quando l'amministratore rifiuta una candidatura:
1. Lo stato della candidatura passa a `trash`.
2. Il motivo del rifiuto viene scritto in `_vendor_rejection_note`.
3. Viene attivato l'hook `mhmrentiva_vendor_rejected`.

---

## 📧 5. Notifiche email

Tutti i cambi di stato nel ciclo di vita del venditore sono gestiti dalla classe `VendorNotifications`:
- **Candidatura ricevuta:** il candidato viene informato che la candidatura è in fase di revisione.
- **Approvata:** vengono inviati un messaggio di benvenuto e i dettagli di accesso alla dashboard.
- **Rifiutata:** viene inviata un'email informativa con il motivo del rifiuto.

---

## 🚗 6. Processo di invio dei veicoli (v4.23.0)

Dopo l'approvazione, il venditore può aggiungere veicoli tramite il modulo `[rentiva_vehicle_submit]`. Funzionalità aggiunte nella v4.23.0:

### Selezione di località/percorsi filtrata per città
Le località e i percorsi dei transfer vengono filtrati in base al valore meta `_vendor_city` del venditore. Per la query per città viene utilizzato `LocationProvider::get_by_city()`.

### Prezzi per percorso
I venditori possono impostare il proprio prezzo per ciascun percorso. Viene applicato l'intervallo `min_price` / `max_price` definito dall'amministratore. Chiave meta: `_mhmrentiva_transfer_route_prices` (JSON).

### Campi di capacità
- **Capacità passeggeri:** numero massimo di passeggeri.
- **Limiti bagagli:** capacità per bagagli grandi e piccoli.

### Caricamento del libretto di circolazione
I venditori possono caricare il libretto di circolazione del veicolo tramite il modulo. Questo documento viene esaminato dall'amministratore per la verifica.

### Caricamento del documento di assicurazione del veicolo (v4.23.1)
Oltre al libretto di circolazione è possibile caricare un documento di assicurazione. Chiave meta: `_mhmrentiva_vehicle_insurance_doc`. Questo campo è stato spostato dal modulo di candidatura al modulo di invio del veicolo, consentendo un documento di assicurazione separato per ogni veicolo.

### Blocco per annunci a pagamento (v4.24.1)

Se l'amministratore ha attivato il sistema di annunci a pagamento, quando il venditore invia il modulo il veicolo viene salvato come **bozza** e il venditore viene reindirizzato alla pagina di pagamento di WooCommerce. Una volta completato il pagamento, il veicolo passa automaticamente allo stato "In attesa di revisione". Consulta [Sistema di annunci a pagamento](/docs/vendor/vendor-management#-paid-listing-system-v4241) per i dettagli.

### Modifica e nuova revisione
Quando un venditore modifica un campo critico (marca, modello, targa, ecc.), il veicolo viene automaticamente rimesso in coda per la revisione (`VendorVehicleReviewManager`). Le modifiche minori (prezzo, descrizione) vengono pubblicate immediatamente.

### Badge del venditore
I veicoli dei venditori sono contrassegnati da un badge del venditore nelle schede dei veicoli.

---

### Cosa vede il candidato (6.7.0)
Il modulo (**Informazioni personali**, **Dati finanziari**, **Su di te**, **Documenti richiesti** e, quando attivo, **Contratto venditore**) si trova anche nella scheda **Diventa venditore** di Il mio account. **Codice fiscale** (10 o 11 cifre) e **Ufficio delle imposte** sono facoltativi; **Breve biografia** viene mostrata nel profilo pubblico. L'IBAN viene verificato al momento dell'invio del modulo. Dopo l'invio, il candidato vede *La tua candidatura è in fase di revisione.* e riceve l'esito via email. Un venditore sospeso vede *Il tuo account venditore è sospeso.* Un venditore approvato vede *Sei già un venditore su questo sito.* con il pulsante **Vai al pannello venditore**. Un account di cui hai annullato e bloccato lo stato di venditore vede *Questo account non può candidarsi come venditore.* con **Sfoglia i veicoli** e **Scrivi alla gestione del sito**.

### Il modulo dell'annuncio nel pannello venditore (6.7.0)
**+ Nuovo annuncio** nel pannello venditore apre il modulo del veicolo all'interno del pannello. La città è quella indicata in **Il mio profilo** ed è di sola lettura; il luogo di ritiro non viene richiesto per i veicoli solo transfer; colore e chilometraggio sono facoltativi; la cilindrata non viene richiesta per un veicolo elettrico. Le foto si accumulano man mano che il venditore le aggiunge (la prima è la foto principale, ognuna può essere rimossa, un contatore mostra quante ne sono state usate rispetto al minimo e al massimo). Il libretto di circolazione e il documento di assicurazione sono visibili solo a te. Con una tariffa per l'annuncio, il venditore viene portato alla pagina di pagamento dopo l'invio; altrimenti l'annuncio passa alla revisione e, una volta approvato, resta online per tutta la durata dell'annuncio.

## Riepilogo della sezione
- Il processo di onboarding è interamente basato su AJAX e non richiede il ricaricamento della pagina.
- I dati finanziari sensibili (IBAN) e i documenti d'identità vengono archiviati crittografati.
- La sincronizzazione di ruolo e meta viene eseguita come operazione atomica.
- Il modulo di candidatura supporta il caricamento di 3 documenti (documento d'identità, patente, prova di residenza). Il documento di assicurazione è stato spostato nel modulo di invio del veicolo nella v4.23.1.
- Il modulo di invio del veicolo include la selezione di località/percorsi filtrata per città, i prezzi per percorso e il caricamento del documento di assicurazione.
- La selezione della città utilizza il componente SelectWoo in tutti i moduli (v4.23.1).
- Se la funzionalità degli annunci a pagamento è attiva, l'invio del modulo del veicolo reindirizza alla pagina di pagamento di WC (v4.24.1).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Aggiornati gli stati della candidatura, il modulo dell'annuncio all'interno del pannello venditore e la crittografia di IBAN e documenti. |
| 18.11.2026 | Pro 6.5.0 | Documentati il modello di contratto integrato per un testo vuoto e la formattazione leggera. |
| 29.06.2026 | 4.61.0 | Documentato il blocco del contratto del venditore: casella di consenso obbligatoria nel modulo di candidatura, applicazione lato server e prova di accettazione con timestamp nella candidatura. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 01.04.2026 | 4.24.1 | Blocco per annunci a pagamento: aggiunto il flusso invio del veicolo → bozza → pagamento WC → in attesa di revisione. |
| 28.03.2026 | 4.23.1 | Modulo di candidatura: rimossi Aree di servizio e Assicurazione del veicolo. Aggiunti Intestatario del conto (obbligatorio) e Ufficio delle imposte (facoltativo). Selezione della città convertita in SelectWoo. Documento di assicurazione del veicolo spostato nel modulo di invio del veicolo. Sincronizzazione dei meta aggiornata. |
| 27.03.2026 | 4.23.0 | Aggiunti caricamento dei documenti (4 tipi), processo di invio dei veicoli, selezione dei percorsi filtrata per città, prezzi per percorso, campi di capacità e meccanismo di nuova revisione. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con i dettagli sulla crittografia HMAC e sulla sincronizzazione dei meta. |
