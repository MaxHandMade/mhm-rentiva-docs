---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Anonimizzazione completa dell'account, nomi degli stati nel registro venditori, nota sul seggiolino per bambini e conteggi al plurale nei report"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

La 6.8.1 rende completa e affidabile l'anonimizzazione degli account eseguita dalla pulizia automatica degli account, esclude da tale pulizia i venditori sospesi o bloccati, assegna un nome a ogni stato del registro venditori, conserva le barre rovesciate nella nota sul seggiolino per bambini e usa le forme singolari e plurali nei conteggi dei report. **Pro non esegue alcuna operazione sul database con questo aggiornamento.** **Aggiorna insieme anche MHM Rentiva (Lite) alla 6.6.1:** Pro 6.8.1 richiede MHM Rentiva 6.6.0 o successiva. Sui siti con licenza compare la riga "È disponibile la versione 6.8.1" sotto MHM Rentiva Pro nella schermata Plugin; scarica il file ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Anonimizzazione dell'account

- **Risultato affidabile.** La pulizia non contrassegna più un account come anonimizzato quando WordPress ha rifiutato l'aggiornamento. Registra "User anonymization failed" e riprova alla pulizia successiva.
- **Completa.** L'anonimizzazione di un account sostituisce il nome utente (`anonymous_<id>`), l'e-mail (`anonymous_<id>@anonymized.invalid`) e il nome visualizzato ("Anonymous User"). Svuota il profilo (nome e cognome, nickname, descrizione, sito web), il telefono e l'indirizzo di MHM Rentiva, i campi di fatturazione e spedizione di WooCommerce e le carte di pagamento salvate, le password per le applicazioni, le sessioni e il carrello persistente, e cambia la password. Nessun messaggio "la tua e-mail è cambiata" viene inviato al vecchio indirizzo, e la scelta "non inviarmi e-mail" viene mantenuta.
- **Multisite.** Viene anonimizzato solo un account che appartiene esclusivamente a questo sito e che non è un super admin.
- **Gli account conservati vengono registrati nel log.** Un account conservato per obblighi di legge viene registrato al livello di log predefinito ("User retained…", una volta al giorno per utente).
- **I venditori restano.** Un account venditore sospeso o bloccato, anche se il suo ruolo è tornato a cliente, non viene né eliminato né anonimizzato dalla pulizia; i dati del venditore sono soggetti a conservazione per obblighi di legge.

Consulta [Privacy e dati personali](/docs/features-usage/privacy-personal-data).

## Venditori, servizi aggiuntivi e report

- **Registro venditori.** Ogni stato viene mostrato con il suo nome tradotto e il relativo colore; una voce trattenuta riporta **In sospeso**.
- **Nota sul seggiolino per bambini.** La nota di un servizio aggiuntivo conserva le barre rovesciate al salvataggio.
- **Conteggi nei report.** I conteggi seguiti da un sostantivo (giorni, prenotazioni, veicoli) e il messaggio sulla durata minima del report venditori usano le forme singolari e plurali in tutte le lingue incluse.
- **Spagnolo.** "Transfer" (il servizio di transfer dei veicoli) ora è "Traslado"; la dicitura relativa al bonifico bancario non cambia.

---

**Dove ottenerlo.** MHM Rentiva Pro è disponibile dal tuo account [wpalemi.com](https://wpalemi.com). L'aggiornamento precedente è descritto nelle [note di rilascio di Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).
