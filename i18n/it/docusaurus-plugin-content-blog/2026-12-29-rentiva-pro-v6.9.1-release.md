---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Report pronti per il pagamento al ritiro e testi che mantengono le righe"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


La 6.9.1 prepara Pro per il tipo di pagamento **Pagamento al ritiro** di [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Aggiorna Pro prima di attivare questo tipo di pagamento.** Pro 6.9.1 richiede MHM Rentiva 6.7.0 o successiva, quindi puoi aggiornare i due plugin in qualsiasi ordine. Non viene eseguito alcun passaggio sul database. I siti con licenza vedono una riga "È disponibile la 6.9.1" sotto MHM Rentiva Pro nella schermata Plugin; scarica lo ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Le entrate vengono conteggiate quando il denaro c'è

I report, i dati dei clienti e l'attività di un venditore conteggiano una prenotazione pagata al ritiro **una volta che il suo pagamento è stato registrato**, non quando la richiesta viene approvata. Le altre prenotazioni vengono conteggiate come prima.

L'impostazione **Pagamento al ritiro** ora indica anche che i veicoli dei venditori e i transfer vengono pagati come di consueto. Consulta [Pagamento al ritiro](/docs/core-configuration/payments#pay-at-pickup).

## I tuoi testi mantengono le righe

L'accordo con il venditore, l'indirizzo dell'azienda negli estratti conto e il piè di pagina degli estratti conto non perdono più le interruzioni di riga quando tutte le impostazioni vengono salvate insieme, ad esempio dalla procedura guidata di configurazione. Se un testo è già diventato un'unica lunga riga, aggiungi di nuovo le interruzioni di riga e salva.

## PHP 8.2

Pro ora richiede PHP 8.2 o versioni successive, come MHM Rentiva stesso dalla 6.7.1.

---

**Dove scaricarlo.** MHM Rentiva Pro è disponibile dal tuo account [wpalemi.com](https://wpalemi.com). L'aggiornamento precedente è descritto nelle [note di rilascio di Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).
