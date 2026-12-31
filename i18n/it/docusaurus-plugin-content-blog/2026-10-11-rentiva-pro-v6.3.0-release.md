---
slug: rentiva-pro-v6.3.0-release
title: "MHM Rentiva Pro 6.3.0 — IBAN e documenti dei venditori cifrati a riposo, messaggi ricostruiti come conversazioni e tutte le impostazioni dei venditori in un unico posto"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, messages, admin]
date: 2026-10-11T06:30
---

6.3.0 protegge ciò che i venditori consegnano: IBAN, documenti d'identità e documenti dei veicoli vengono cifrati e tenuti fuori dalla libreria media. I messaggi sono ricostruiti come conversazioni e la Gestione venditori ottiene una pagina di dettaglio del venditore e un'unica sede per tutte le impostazioni dei venditori. **Aggiorna prima MHM Rentiva (Lite) alla 6.2.0, poi Pro.** MHM Rentiva Pro 6.1.0 o precedente si interrompe con un errore nel pannello venditore insieme a MHM Rentiva 6.2.0, quindi esegui i due aggiornamenti uno dopo l'altro.

<!--truncate-->

## IBAN e documenti dei venditori sono cifrati a riposo

- **IBAN e documenti d'identità** (documento d'identità, patente di guida, prova di residenza) vengono cifrati e archiviati fuori dalla libreria media. I documenti sono accettati solo in formato JPG, PNG o PDF e ne vengono controllati tipo e dimensione. Gli amministratori visualizzano un IBAN con Mostra / Copia / Nascondi e aprono i documenti tramite percorsi che registrano chi li ha consultati; gli estratti di pagamento al venditore mostrano un IBAN mascherato.
- **Anche i documenti di immatricolazione e di assicurazione dei veicoli** lasciano la libreria media pubblica. La schermata di modifica del veicolo ha un riquadro Documenti del veicolo con registrazione di chi li visualizza, e l'amministratore riceve un'e-mail quando un venditore rinnova un documento.
- **Durante l'aggiornamento, IBAN e documenti esistenti vengono convertiti e i vecchi allegati dei documenti vengono eliminati dalla libreria media una volta copiati** nell'archivio cifrato. Le voci della galleria o di copertina che puntavano a uno di questi file vengono rimosse.

**Consigliato:** senza ulteriore configurazione, le chiavi di cifratura derivano dalle chiavi di WordPress in `wp-config.php`, quindi modificare tali chiavi rende illeggibili IBAN e documenti archiviati. Definisci `MHM_RENTIVA_SENSITIVE_KEY` in `wp-config.php` per dare ai dati una chiave propria: un avviso di amministrazione lo consiglia, spiega dove inserirla e mostra una riga `define()` pronta con una chiave nuova.

:::caution Limitazione nota
Un venditore il cui IBAN non è stato possibile leggere dopo l'aggiornamento, ad esempio perché le chiavi di WordPress in `wp-config.php` sono state modificate dopo l'approvazione del venditore, **non può richiedere un pagamento finché l'IBAN non viene inserito di nuovo, e la 6.3.0 non ha un modulo per inserirlo.** L'avviso di amministrazione indica per nome ciascuno di questi venditori con un link.
:::

## Messaggi, ricostruiti come conversazioni

Una conversazione è un primo messaggio più le relative risposte. C'è una nuova casella di posta di amministrazione e una vista della discussione (priorità, ultima attività, cliente, stato e prenotazione correlata) con schede laterali che si comprimono e ricordano il proprio stato. I clienti vedono solo le proprie conversazioni, in testo semplice. Le regole per le e-mail sono chiare: un'e-mail di stato solo per una singola modifica di un amministratore, esattamente un'e-mail per ogni risposta di un amministratore, nessuna per le azioni di gruppo o per l'aggiornamento, e una risposta automatica solo per una nuova conversazione. I messaggi hanno permessi propri. I messaggi esistenti vengono convertiti una sola volta, durante l'aggiornamento, senza inviare e-mail. Le notifiche e-mail dei messaggi ora possono essere davvero disattivate.

## Gestione venditori

- **Una pagina di dettaglio del venditore:** dati, contatti (città modificabile), pagamento e fiscalità con la visualizzazione dell'IBAN registrata, la candidatura approvata e i relativi documenti, affidabilità e badge, la commissione effettiva e la sua provenienza, prenotazioni e recensioni sui veicoli del venditore, e sospensione / riattivazione.
- **La Gestione venditori si apre su Venditori attivi**, con e-mail, città, numero di veicoli, commissione effettiva e valutazione per ciascun venditore, una barra di contatori e una scheda "Ricavi per città". Le azioni di approvazione, rifiuto, IBAN e sospensione chiedono conferma all'interno della pagina invece che in un popup del browser. Una candidatura viene rifiutata se non sono allegati i suoi tre documenti.
- **Tutte le impostazioni dei venditori si spostano in Impostazioni plugin > Marketplace dei venditori**, e la Gestione venditori perde la scheda Impostazioni. Un nuovo interruttore "Accetta nuove candidature di venditori" è attivo per impostazione predefinita. Le impostazioni della tariffa di pubblicazione ora vengono effettivamente salvate. Le otto opzioni sparse dei venditori vengono spostate lì durante l'aggiornamento.
- Nella schermata **Clienti** di MHM Rentiva, i venditori hanno un badge "Venditore" o "Venditore sospeso", e la schermata **Prenotazioni** ottiene un filtro e una colonna Venditore.

## Correzioni

- **Una nuova installazione senza alcuna percentuale di commissione salvata non blocca più pagamenti, completamenti e rimborsi di WooCommerce.** La commissione viene sospesa con una nota dell'ordine e registrata con la percentuale salvata in seguito; un avviso di amministrazione mostra quante sono in sospeso.
- Una candidatura di venditore in attesa non svuota più la bacheca di tutti gli altri clienti connessi.
- Le e-mail ai venditori (13 modelli e l'estratto di pagamento) rimandano alla sezione corrispondente del Pannello venditore invece di riportare i venditori a Il mio account.
- I report su clienti, veicoli e ricavi contano solo le prenotazioni completate e confermate, e le modifiche simultanee della percentuale globale non si sovrascrivono più a vicenda.
- Tutti e sei i widget Elementor di Pro applicano le impostazioni salvate al loro interno, e le impostazioni che venivano salvate ma ignorate ora si applicano, ad esempio il layout "Verticale" di Transfer Search e il filtro per tipo di origine di Popular Routes, che ora elenca i tipi di località che hai salvato. Le impostazioni che non hanno mai avuto alcun effetto sono state rimosse dal blocco Messaggi, da Transfer Results, Transfer Search e Popular Routes.

## Per gli sviluppatori

Rimossi: l'azione `mhmrentiva_message_read`, il filtro `mhmrentiva_account_vendor_panel`, i vecchi gestori del modulo dei messaggi e metodi come `Message::mark_as_read()`, `VendorApplicationManager::encrypt_iban()` / `decrypt_iban()`, e le route REST `GET/POST /vendors/settings`. `mhmrentiva_message_status_changed` ora passa l'id del primo messaggio della conversazione e `array( 'actor' => … )`. **Gli IBAN archiviati cambiano formato:** il codice che legge direttamente il meta dell'IBAN smette di funzionare. Cinque passaggi sul database vengono eseguiti una sola volta durante l'aggiornamento.

---

**Dove scaricarlo.** Pro 6.3.0 è pubblicato su GitHub come `v6.3.0` e distribuito tramite il download di MHM Rentiva Pro su wpalemi.com. Aggiorna prima [MHM Rentiva alla 6.2.0](/blog/rentiva-v6.2.0-release). Il changelog completo è incluso nel plugin in entrambe le lingue.
