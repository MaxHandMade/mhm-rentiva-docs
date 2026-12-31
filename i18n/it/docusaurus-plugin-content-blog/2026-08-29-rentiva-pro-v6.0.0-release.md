---
slug: rentiva-pro-v6.0.0-release
title: "MHM Rentiva Pro 6.0.0 — Nomi finalmente coerenti, e la sospensione ora significa davvero sospensione"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendors, security, breaking]
date: 2026-08-29T05:00
---

Questa è una release importante, la prima build Pro pubblicata dalla 5.2.3 di fine luglio. Due frasi bastano per la maggior parte dei proprietari di siti: **aggiorna prima MHM Rentiva alla 6.1.3, poi Pro**, e i tuoi dati si trasferiscono da soli la prossima volta che apri l'amministrazione. Tutti gli altri — chiunque abbia codice personalizzato agganciato a Pro — devono prima leggere un breve elenco, perché 70 nomi di hook sono cambiati e nulla ti avvisa quando uno smette di attivarsi.

<!--truncate-->

## Leggi prima questo se hai codice personalizzato

Gli identificatori di Pro sono passati a un unico prefisso coerente, come è successo a quelli del plugin gratuito nella sua 6.0.0. È una cosa che conviene fare una volta sola e che è spiacevole scoprire per caso, quindi eccola per intero.

**La regola per gli hook è un solo passaggio.** Sostituisci `mhm_rentiva_` con `mhmrentiva_`. Quindi `mhm_rentiva_payout_approved` diventa `mhmrentiva_payout_approved`. Tre hook dei messaggi usavano un semplice prefisso `mhm_` e seguono la stessa regola: `mhm_message_created`, `mhm_message_read` e `mhm_message_status_changed`.

**Un hook che la regola non descrive.** `mhm_rentiva/currency_symbol` usava una barra dove tutti gli altri nomi usavano un trattino basso. Ora è `mhmrentiva_currency_symbol`.

**Un filtro è stato eliminato anziché rinominato.** `mhm_rentiva_vendor_apply_endpoint_slug` era stato portato al nuovo prefisso come tutto il resto, e ora è stato rimosso del tutto — perché non ha mai funzionato. Veniva applicato solo dove viene costruito il reindirizzamento dopo l'invio, mentre il codice che *registra* l'endpoint della candidatura dei venditori non lo leggeva mai, né in questa versione né nella 5.2.3. Chi lo impostava veniva reindirizzato a un indirizzo di cui WordPress non sapeva nulla e finiva su una pagina 404. Lo abbiamo rimosso invece di collegarlo, perché qui l'indirizzo di un endpoint è un identificatore legato alla lingua del tuo sito, non un'etichetta che altro codice può riscrivere.

**La parte che coglie di sorpresa non sono i nomi dei nostri hook.** I tre tipi di contenuto di Pro sono stati rinominati, e questo cambia gli hook di WordPress che ne derivano:

| Prima | Ora |
| --- | --- |
| `mhm_message` | `mhmrentiva_message` |
| `mhm_payout` | `mhmrentiva_payout` |
| `mhm_vendor_app` | `mhmrentiva_vendor` |

Quindi `save_post_mhm_payout` ora è `save_post_mhmrentiva_payout`, e lo stesso vale per le famiglie `add_meta_boxes_*` e `manage_*_posts_columns`. Qualsiasi controllo `WP_Query`, `get_posts` o `pre_get_posts` che nomina un vecchio tipo ora non corrisponde più a nulla, in silenzio.

Nota la terza riga. `mhm_vendor_app` **non** è diventato `mhmrentiva_vendor_app` — quel nome è lungo 21 caratteri e WordPress memorizza un tipo di contenuto in una colonna da 20 caratteri, quindi la registrazione fallirebbe del tutto e il tipo di contenuto semplicemente cesserebbe di esistere. È `mhmrentiva_vendor`.

**Prima di aggiornare, cerca nel tuo codice personalizzato** `mhm_rentiva`, `mhm_message_`, `save_post_mhm_payout` e i valori tra virgolette `'mhm_message'`, `'mhm_payout'` e `'mhm_vendor_app'`.

**I tuoi shortcode sono stati lasciati intatti di proposito.** `rentiva_vendor_profile`, `rentiva_vendor_directory`, `rentiva_vendor_ledger`, `rentiva_transfer_search`, `rentiva_transfer_results`, `rentiva_popular_routes` e `rentiva_messages` mantengono i nomi che hanno sempre avuto, perché quei nomi sono salvati nel contenuto delle tue pagine. Rinominarli avrebbe svuotato pagine pubblicate. Le pagine costruite con essi non richiedono alcun intervento.

## I tuoi dati si trasferiscono da soli

Venti impostazioni, quattro tabelle del database — il registro delle commissioni, la politica delle commissioni, i report dei venditori e la coda dei processi in background — dieci attività pianificate e i campi personalizzati dei tipi di contenuto di Pro vengono tutti spostati sui nuovi nomi da una migrazione che viene eseguita una sola volta, la prima volta che un amministratore, WP-CLI o un'attività pianificata raggiunge il sito dopo l'aggiornamento. Nulla viene eliminato e nulla deve essere reinserito.

## Aggiorna prima il plugin gratuito

Pro ha sempre dichiarato quale versione di MHM Rentiva gli serve. Finora però non lo verificava mai: l'unico controllo chiedeva se il plugin gratuito fosse installato, mai se fosse abbastanza recente.

Ora lo verifica, e richiede la **6.1.1 o successiva**. Al di sotto, Pro non registra nulla, non tocca alcun dato e mostra un avviso che indica entrambe le versioni — ed è anche per questo che aggiornare nell'ordine sbagliato è sicuro anziché distruttivo. Semplicemente attende. Nella 5.2.3 la stessa incompatibilità produceva un errore fatale nel pannello del venditore invece di un messaggio.

## La sospensione ora significa sospensione

Qui c'erano tre problemi contemporaneamente, e insieme rendevano un venditore sospeso meno sospeso di quanto dichiarasse lo schermo.

Un venditore sospeso **conservava la possibilità di modificare ed eliminare i propri annunci di veicoli**. La sospensione rimuove il ruolo di venditore e porta quegli annunci in bozza, ma un filtro dei permessi restituiva i diritti di modifica ed eliminazione su qualsiasi veicolo di cui il chiamante fosse autore. Storico delle prenotazioni incluso. La metà di quel filtro che concede i diritti ora verifica se il venditore è attivo; la metà che li limita resta esattamente ampia com'era.

La sospensione era anche **una porta a senso unico**. Funzionava, e ogni tentativo successivo di revocarla falliva con "venditore non trovato" — per sempre — mentre lo schermo continuava a elencare il venditore come sospeso e continuava a offrire il pulsante. Cinque endpoint richiedevano un ruolo che la sospensione rimuove. Un operatore non poteva nemmeno correggere la città o la percentuale di commissione di un venditore sospeso.

Inoltre, la **richiesta di modifica del conto bancario in sospeso** di un venditore sospeso spariva dalla scheda dell'operatore e dal relativo contatore, perché anche questi elencavano per ruolo. Una richiesta arrivata poco prima di una sospensione ora può ancora essere gestita.

A parte questo, due gestori di moduli più vecchi prendevano un ID utente direttamente dalla richiesta e vi scrivevano lo stato di venditore — puntandoli a qualsiasi account, si poteva contrassegnare un estraneo come venditore sospeso e mettere in bozza tutto ciò di cui era autore. Nulla nel plugin genera i token richiesti da quei gestori, quindi in pratica erano irraggiungibili, ma eseguivano la stessa operazione dietro un controllo più debole rispetto alle route effettivamente in uso. Entrambi ora verificano il destinatario e rifiutano in modo visibile.

## Cinque schermate di amministrazione che non funzionavano

Cinque schermate di amministrazione di Pro leggevano l'elenco degli endpoint REST del plugin gratuito, che non descrive quelli di Pro — quindi ogni schermata si caricava e poi falliva. Pro ora include la propria mappa, e un controllo confronta quella mappa con le route effettivamente registrate. Altre due schermate, che diventavano vuote invece di mostrare un errore quando mancavano dei dati, ora sono isolate, così il resto della pagina sopravvive.

Anche la dashboard del venditore è stata corretta: un venditore con una licenza valida veniva riconosciuto come cliente, perdendo così la navigazione e il proprio pannello, e i dati finanziari in alto mostravano zero invece di leggere il registro delle commissioni.

## Ora sarai avvisato quando esce una nuova versione di Pro

Pro è distribuito da wpalemi.com anziché dalla directory di WordPress.org, quindi il controllo degli aggiornamenti di WordPress non ha mai avuto nulla da dire al riguardo — e finora nemmeno noi. La schermata Plugin ora mostra una nostra riga quando è disponibile una versione più recente. Non si inserisce nel processo di aggiornamento di WordPress; ti avvisa e basta.

## Altre correzioni

Un gruppo di funzionalità a pagamento aveva smesso di funzionare quando il plugin gratuito ha rimosso codice che Pro prendeva in prestito: il gruppo del contesto dei servizi aggiuntivi, il gruppo dell'affidabilità e delle penali dei veicoli, i corpi delle email di notifica dei messaggi, i modelli email spostati insieme a eventuali personalizzazioni che avevi salvato, le definizioni degli attributi degli shortcode a pagamento, il foglio di stile premium dei risultati dei transfer e il ruolo di venditore stesso.

Inoltre Pro non caricava il proprio catalogo di traduzioni, quindi la sua traduzione turca non compariva mai. I servizi aggiuntivi riservati ai transfer venivano proposti anche sul lato noleggio. La schermata dei report scriveva un'etichetta tradotta nel campo di stato di una prenotazione. E le migrazioni del database ora funzionano su MySQL 8 oltre che su MariaDB.

---

Il changelog completo è incluso nel plugin in entrambe le lingue. Se aggiorni dalla 5.2.3, tutto quanto descritto sopra è avvenuto nel frattempo.
