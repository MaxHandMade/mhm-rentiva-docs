---
id: hooks-and-filters
title: "Hook e filtri"
sidebar_label: "Hook e filtri"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina elenca i punti di estensione di MHM Rentiva (Lite) che gli sviluppatori di add-on e temi usano nelle schermate rivolte ai clienti, nelle e-mail e nel flusso del pagamento residuo. Sono disponibili dalla 6.5.0; gli hook per i documenti di prenotazione, la conservazione e i pagamenti contrassegnati qui sotto con "Dalla 6.6.0" sono nuovi in MHM Rentiva 6.6.0.
:::

---

## 🧩 Azioni

### `mhmrentiva_vehicle_booking_box_after`

Viene eseguita alla fine del box di prenotazione della pagina del veicolo, sotto le garanzie.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Stampa un tuo blocco (per esempio un link "Chiedi al proprietario"). `$vehicle_id` è l'ID del post del veicolo.

### `mhmrentiva_booking_detail_notice`

Viene eseguita sopra la sezione del veicolo nel dettaglio della prenotazione in Il mio account. Un listener stampa un blocco di avviso completo (con il proprio wrapper e markup) oppure niente. L'output viene prima raccolto e l'avviso ottiene una propria riga solo se è stato stampato qualcosa, così una pagina a cui nessuno aggiunge nulla mantiene il suo layout.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Ciò che viene stampato è filtrato con `wp_kses()` in base all'elenco restituito dal filtro `mhmrentiva_booking_detail_notice_allowed_html` più sotto.

### `mhmrentiva_booking_detail_rows`

Viene eseguita dopo le righe di ritiro e riconsegna del dettaglio della prenotazione, all'interno dell'elenco delle righe. Un listener stampa righe complete.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Dalla 6.6.0. Viene eseguita dopo che un documento legale (un contratto di noleggio, un verbale di consegna o di riconsegna) è stato sigillato su una prenotazione.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` è la busta sigillata.

### `mhmrentiva_agreement_frozen`

Dalla 6.6.0. Viene eseguita dopo che il contratto accettato dal noleggiatore è stato sigillato su una prenotazione.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` è la busta `rental_agreement` sigillata.

### `mhmrentiva_handover_sealed`

Dalla 6.6.0. Viene eseguita dopo che un verbale di consegna o di riconsegna è stato sigillato, prima che venga consegnato al noleggiatore.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` è `'handover_pickup'` o `'handover_return'`; `$doc` è la busta sigillata.

### `mhmrentiva_handover_delivered`

Dalla 6.6.0. Viene eseguita dopo che è stata registrata la consegna di un verbale di consegna o di riconsegna.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` è la consegna: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` e `handed_by`.

### `mhmrentiva_setup_finished`

Viene eseguita dopo **Completa la configurazione** nella procedura guidata di configurazione, prima che il browser venga inviato alla bacheca. Dalla 6.8.0. Nessun argomento.

### `mhmrentiva_setup_skipped`

Viene eseguita dopo **Salta la procedura guidata**, prima che il browser venga inviato alla bacheca. Dalla 6.8.0. Nessun argomento.

---

## 🎚️ Filtri

### Il mio account

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Slug del menu => conteggio. Un conteggio pari a 0 non mostra nulla. | Mentre il menu Il mio account viene disegnato nel front-end. Lite conta da sé le prenotazioni imminenti e i preferiti; usalo per aggiungere un conteggio a una voce registrata dalla tua estensione, per esempio "Messaggi (3)". |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Slug degli endpoint e tag degli shortcode. | Quando MHM Rentiva decide quali fogli di stile servono a una schermata di Il mio account. Indica le schermate che la tua estensione disegna con il nuovo livello account di MHM Rentiva, così ricevono i nuovi stili invece di quelli vecchi. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, nel formato `wp_kses()`. | Quando l'output di `mhmrentiva_booking_detail_notice` viene ripulito. Restituisci i tag e gli attributi di cui ha bisogno il tuo avviso. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, predefinito `5242880` (5 MB). | Quando un cliente carica una ricevuta di bonifico bancario. Il limite non supera mai il limite di caricamento di WordPress. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Un timestamp Unix. | Quando una data di riconsegna viene mostrata al cliente: Il mio account, il riepilogo stampabile e le e-mail della prenotazione. Il calendario e la disponibilità mantengono la fine propria della prenotazione. |

`mhmrentiva_booking_shown_end` può sostituire la fine, non nasconderla: qualsiasi valore diverso da un intero positivo mantiene la fine propria della prenotazione. Il dettaglio della prenotazione e le e-mail passano il `_mhmrentiva_end_ts` della prenotazione; la timeline passa la data e l'ora di riconsegna che legge dai dati di riconsegna. Se sposti la fine, restituisci un tuo istante, non uno scostamento da `$end_ts`, così ogni schermata mostra lo stesso momento.

### Link di risposta

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, predefinito `false`. | Su una richiesta che contiene la variabile di query `mhmrentiva_answer` (un link di risposta senza accesso inviato da un add-on). Restituisci `true` quando il tuo add-on ha risposto alla richiesta. |

Quando nessuno risponde a un link di questo tipo (l'add-on è disattivato, la sua licenza è scaduta), il visitatore riceve una semplice frase, "Questo link non è più valido.", con stato HTTP 410 e `Referrer-Policy: no-referrer`, invece della home page del sito.

### E-mail

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Predefinito: i tag e gli attributi di `wp_kses_allowed_html( 'post' )`. | Quando il corpo di un modello di e-mail viene ripulito prima di essere inserito nel layout. |

I modelli di e-mail sono costruiti con riquadri (`div`), link in stile pulsante e testo in piccolo, che richiedono `class` e `style`. L'elenco predefinito li mantiene; script, gestori di eventi e indirizzi di script vengono rimossi, e i valori di stile passano attraverso il filtro CSS sicuro del core. Una callback restituisce markup per il corpo dell'e-mail: non aggiungere mai tag `script` o attributi di gestori di eventi.

### Pagamento residuo

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` o `'online'`), `int $vehicle_id`. | Quando MHM Rentiva ha bisogno della regola di pagamento residuo di un veicolo per una nuova prenotazione. Il valore predefinito è l'impostazione **Pagamento residuo**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` o `'vendor'`, predefinito `'site'`), `int $vehicle_id`. | Quando MHM Rentiva deve sapere chi noleggia un veicolo. Una prenotazione già pagata resta dalla propria parte, quindi non può essere spostata su un veicolo dell'altra parte. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (predefinito `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Quando un amministratore sposta una prenotazione con denaro impegnato (incassato, o un ordine in corso) su un altro veicolo della stessa parte. Restituisci un messaggio per rifiutare lo spostamento: il veicolo resta, il resto dell'aggiornamento viene salvato e il messaggio viene mostrato. MHM Rentiva Pro lo usa per mantenere una prenotazione pagata presso il suo venditore. |

Una prenotazione registra la regola con cui è stata creata, così una successiva modifica dell'impostazione (o di questi filtri) non reinterpreta mai una prenotazione esistente. MHM Rentiva Pro usa entrambi i filtri: il veicolo di un venditore incassa l'importo residuo online e si trova dalla parte del venditore.

### Commissione del venditore (MHM Rentiva Pro)

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (predefinito `['cod']`), `WC_Order $order`. | Quando Pro decide se un ordine **In lavorazione** è pagato. Per questi metodi di pagamento, In lavorazione significa che il denaro non è ancora stato incassato: la commissione viene registrata a **Completato**, e un ordine riportato da Completato a In lavorazione trattiene la sua commissione. |

### Blocco della prenotazione

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (predefinito 10), `int $booking_id`. | Prima che una decisione su una prenotazione attenda il blocco della prenotazione (una cancellazione, un rimborso o il saldo di un pagamento residuo). Il valore è mantenuto tra 1 e 50 secondi. |

Se il blocco non può essere ottenuto in tempo, la prenotazione viene segnalata come occupata.

### Prezzi e giorni di noleggio

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Dalla 6.7.0. | Quando la regola di un giorno viene scelta dal calendario dei prezzi. Vedi [Calendario dei prezzi](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Dalla 6.7.0. | Quando vengono verificati i giorni minimi di noleggio, in ogni percorso di prenotazione. Mai sotto 1. |

### Schede dei veicoli

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Vuoto per impostazione predefinita. | Mentre viene disegnata la scheda di un veicolo a noleggio, in entrambi i modelli di scheda. Il markup viene stampato sotto il titolo del veicolo dopo essere passato attraverso `wp_kses_post()`. |

### Dati aziendali e profili paese

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Dalla 6.6.0. Chiavi: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (array), `source`, `warnings` (string[]). | Quando vengono letti i dati aziendali riportati nei documenti di una prenotazione, prima che un documento venga sigillato. Un `source` diverso da `'site'` intesta il blocco "Piattaforma intermediaria"; `extra['vendor_note']` (testo semplice) viene stampato come dati del proprietario del veicolo. MHM Rentiva Pro lo usa per il veicolo di un venditore. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, con chiave `id()` del profilo. Dalla 6.6.0. | Quando vengono raccolti i profili paese disponibili. Una voce che non è un `CountryProfile`, o che si trova sotto una chiave diversa dal proprio `id()`, viene esclusa. Il selettore **Profilo paese** compare solo quando è registrato un profilo. |

Un `CountryProfile` implementa `id()`, `label()`, `recommended()`, `fields()` e `register()`.

### Documenti e verbali della prenotazione

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` o `'print'`). Dalla 6.6.0. | Quando viene costruito l'HTML di un documento. Il risultato passa attraverso `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, tipo di documento => nome. Dalla 6.6.0. | Quando serve il nome di un tipo di documento. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Dalla 6.6.0. | Quando un documento entra nell'esportazione dei dati personali. `$payload` è il payload del documento senza personale e conducenti aggiuntivi. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (inizialmente vuoto), `string $type`, `array $payload`, `int $booking_id`. Dalla 6.6.0. | Prima che un verbale di consegna o di riconsegna venga sigillato. Aggiungi un errore per ogni elemento mancante, con un messaggio che nomina l'elemento; il membro del personale può proseguire indicando una motivazione scritta. |
| `mhmrentiva_handover_notice` | `string $text` (testo semplice), `string $key`, `int $booking_id`. Dalla 6.6.0. | Quando viene mostrata una nota del riquadro **Consegna e restituzione**. `$key` è `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` o `'found_items'`. |

I tipi di documento sono `rental_agreement`, `agreement_addendum`, `handover_pickup` e `handover_return`.

### Blocco di conservazione

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (predefinito `false`), `int $booking_id`, `string $until` (il primo giorno in cui la prenotazione non viene più conservata). Dalla 6.6.0. | Quando una prenotazione soggetta al periodo di conservazione che hai impostato sta per essere spostata nel cestino, eliminata o anonimizzata. Restituisci `true` per lasciarla andare prima della sua data, per esempio dal tuo strumento di pulizia. |

### Avviso di pagamento anticipato e termine del bonifico bancario

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (testo semplice, con l'importo inserito), `array $context`: `surface` (`'checkout'` o `'order_pay'`), `amount`, `currency` e, nella pagina di pagamento dell'ordine, `order_id`. Dalla 6.6.0. | Quando viene costruito il testo dell'avviso di pagamento anticipato. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, ID dei gateway WooCommerce, predefinito `array( 'bacs' )`. Dalla 6.6.0. | Quando vengono stabiliti i metodi di pagamento a cui si applica il **Termine di pagamento con bonifico bancario (minuti)**. |

### Procedura guidata di configurazione

| Filtro | Valore e argomenti | Quando viene eseguito |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps`, con chiave l'id del passaggio, `int $api_version` (`SetupSteps::API_VERSION`, 1). Dalla 6.8.0. | Quando vengono letti i passaggi della procedura guidata di configurazione. Un tema può sostituire i passaggi del plugin con i propri. |

Ogni passaggio contiene `label`, `render` (callable), `is_complete` (callable), `capability` e, facoltativamente, `save` (il gestore `admin_post_*` del modulo del passaggio) e `enqueue` (risorse, solo mentre il passaggio è aperto). L'id deve essere ciò che `sanitize_key()` lascia invariato e non un numero. Un passaggio senza etichetta, capability, `render` callable o `is_complete` callable viene escluso. Se non resta nulla di valido, vengono usati i passaggi propri del plugin.

---

## 🚙 Veicoli di esempio (per i pacchetti di temi) {#sample-vehicles-api}

Dalla 6.8.0. Le classi si trovano in `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** crea un veicolo di esempio pubblicato e restituisce il suo ID o un `WP_Error`. Chiavi di `$record`: `token` (ID dell'esecuzione), `key` e `title` (entrambe obbligatorie), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. La prima immagine è la copertina, le altre formano la galleria.

- Una seconda chiamata con lo stesso `key` restituisce il veicolo esistente e **non usa le immagini che passi**. Verifica che il veicolo esista prima di caricare le immagini.
- Il veicolo è contrassegnato con la meta key in `SampleVehicles::META` (`_mhmrentiva_sample`). Non contrassegnare i veicoli in nessun altro modo.
- `SampleVehicles::is_sample( $vehicle_id )` e `SampleVehicles::count()` indicano cosa c'è sul sito.

**`SampleGate::refuses( $vehicle_id )`** è true quando l'utente corrente non può noleggiare il veicolo perché è un esempio. Possono farlo solo gli utenti con `manage_options`. **`SampleGate::message()`** restituisce la frase mostrata ai visitatori. Interrogalo ovunque il tuo codice permetta a un visitatore di noleggiare.

**REST** (amministratori, `manage_options`):

| Metodo e route | Cosa fa |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Restituisce `groups` (`deletable`, `changed`, `booked`), `count` e `own` (veicoli che hai aggiunto tu). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Elimina gli esempi non modificati, più quelli modificati elencati in `also` (array di ID). Al massimo 5 per richiesta; richiama finché `remaining` è maggiore di 0. Restituisce anche `deleted`, `kept`, `failed`, `kept_media` e il nuovo elenco. |

---

## 📐 Modifiche da conoscere

- **Override del tema.** Questi modelli sono cambiati: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` e `templates/account/booking-detail.php`. Un tema che ne sovrascrive uno mantiene la sua vecchia copia, senza le righe del pagamento residuo e i nuovi hook: aggiorna l'override.
- **Rimborsi.** `Payment\Refunds\Service::process()` e `processFullRefund()` possono restituire un `WP_Error` quando la prenotazione è occupata.
- **Rimosso.** `RemainingPaymentHandler::is_stamped()`. Le sottopagine Clienti non stampano più i wrapper `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` e `rv-cust-detail-page`.
- **Cache delle pagine.** Svuota la cache delle pagine dopo l'aggiornamento, così le pagine memorizzate dalla 6.4.x ricevono il nuovo markup della scheda di prenotazione e di Il mio account.

---

### Riepilogo della sezione
- Le azioni e i filtri qui sopra sono i punti di estensione supportati per la scheda di prenotazione, il dettaglio della prenotazione, il menu Il mio account, il layout delle e-mail, il pagamento residuo, i documenti di prenotazione, il blocco di conservazione e l'avviso di pagamento anticipato.
- L'output stampato tramite `mhmrentiva_booking_detail_notice` e i corpi delle e-mail vengono filtrati; amplia gli elenchi con i filtri `*_allowed_html` corrispondenti.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filtro e azioni della procedura guidata di configurazione; classi dei veicoli di esempio e route REST. |
| 23.12.2026 | 6.7.0 | Nuovi filtri `mhmrentiva_pricing_rule_for_date` e `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Nuove azioni `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` e `mhmrentiva_handover_delivered`; nuovi filtri `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` e `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Nuovi filtri `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` e `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Nuovo filtro `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Pagina creata con gli hook del box di prenotazione, del dettaglio della prenotazione, di Il mio account, del link di risposta, del layout delle e-mail, del pagamento residuo e del blocco della prenotazione. |
