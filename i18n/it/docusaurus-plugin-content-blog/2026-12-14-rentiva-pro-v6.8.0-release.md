---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Veicoli dei venditori nei documenti di noleggio e dati conservati per il periodo di conservazione"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

La 6.8.0 funziona con i documenti di noleggio e il periodo di conservazione di MHM Rentiva 6.6.0. I documenti relativi al veicolo di un venditore indicano il tuo sito come piattaforma intermediaria e riportano il venditore come proprietario del veicolo; inoltre la cancellazione dei dati personali, lo svuotamento del cestino e la pulizia automatica degli account conservano ciò che appartiene a una prenotazione ancora coperta dal periodo di conservazione che hai impostato. **Aggiorna prima MHM Rentiva (Lite) alla 6.6.0, poi Pro:** con una versione Lite precedente, Pro 6.8.0 si disattiva da solo mostrando un avviso. Pro non esegue alcuna operazione sul database con questo aggiornamento. Nei siti con licenza compare la riga "6.8.0 è disponibile" sotto MHM Rentiva Pro nella schermata Plugin; scarica il file ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Veicoli dei venditori nei documenti di noleggio

Quando un veicolo prenotato appartiene a un venditore, i suoi documenti — il contratto di noleggio e i verbali di ritiro e riconsegna — riportano comunque i dati aziendali del tuo sito, ora sotto l'intestazione **Piattaforma intermediaria**, e aggiungono una riga **Proprietario del veicolo** con i dati del venditore: il nome dell'intestatario dell'account (o il nome visualizzato), la città e l'ufficio delle imposte con un codice fiscale di 10 cifre. Un numero di 11 cifre è un numero di identità personale e non viene mai inserito nel documento del cliente. Ogni voce è una semplice riga di massimo 120 caratteri, fissata al momento della sigillatura del documento. I dati sono una dichiarazione del venditore stesso e non vengono verificati.

Il personale vede un avviso nel riquadro **Documenti** della prenotazione: "Questo veicolo appartiene a un venditore. I dati aziendali nei suoi documenti sono quelli del sito." Per i siti senza venditori non cambia nulla, e la funzione continua a funzionare anche dopo la scadenza di una licenza. Consulta [Gestione dei venditori](/docs/vendor/vendor-management) e [Documenti di noleggio](/docs/features-usage/rental-documents).

## Conservati per il periodo di conservazione che imposti

- **La cancellazione dei dati personali** conserva le conversazioni di una prenotazione ancora coperta dal periodo di conservazione e le segnala come conservate: "N conversazioni vengono conservate fino al termine del periodo di conservazione della relativa prenotazione." Una nuova richiesta dopo la scadenza del periodo le cancella. Anche una conversazione la cui prenotazione non può essere verificata non viene cancellata e viene segnalata come tale.
- **Lo svuotamento automatico del cestino di WordPress** conserva una conversazione cestinata la cui prenotazione è ancora coperta dal periodo di conservazione; viene rimossa al termine del periodo. L'eliminazione definitiva manuale continua a funzionare.
- **La pulizia automatica degli account** non elimina né anonimizza un account la cui prenotazione è ancora coperta dal periodo di conservazione o le cui prenotazioni non possono essere lette.

Consulta [Messaggi](/docs/features-usage/messages) e [Privacy e dati personali](/docs/features-usage/privacy-personal-data).

## Nome

I testi rivolti agli utenti indicano il prodotto con il nome completo, MHM Rentiva: avvisi di licenza, schermate dei venditori e ruolo del venditore. Un ruolo venditore creato come "Rentiva Vendor" viene rinominato una sola volta.

---

**Dove scaricarlo.** MHM Rentiva Pro è disponibile dal tuo account [wpalemi.com](https://wpalemi.com). L'aggiornamento precedente è descritto nelle [note di rilascio di Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).
