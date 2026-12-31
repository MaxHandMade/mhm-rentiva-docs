---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Un indirizzo del profilo per i venditori approvati, i venditori sulle schede dei veicoli e rendiconti delle liquidazioni che riportano i rimborsi su una riga a parte"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

La 6.7.1 è un piccolo aggiornamento per il marketplace dei venditori. Un venditore che approvi ora riceve il proprio indirizzo del profilo, quindi la sua scheda nella directory rimanda alla sua pagina, e un venditore approvato mantiene il ruolo di venditore quando salvi il suo profilo utente. Le schede dei veicoli a noleggio mostrano il venditore e il rendiconto delle liquidazioni riporta i rimborsi ai clienti su una riga a parte. **Aggiorna prima MHM Rentiva (Lite) alla 6.5.1, poi Pro:** accanto a una versione Lite precedente, Pro 6.7.1 si disattiva da solo mostrando un avviso. Pro non esegue alcun passaggio sul database con questo aggiornamento. Sui siti con licenza compare la riga "È disponibile la 6.7.1" sotto MHM Rentiva Pro nella schermata Plugin; scarica lo ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Venditori

- **Approvare un venditore gli assegna il proprio indirizzo del profilo,** così la scheda del venditore nella directory rimanda alla sua pagina.
- **Un venditore approvato o riattivato dopo la sospensione mantiene il ruolo di venditore** quando un amministratore salva il suo profilo utente.
- **Le schede dei veicoli a noleggio mostrano il venditore:** un'etichetta **Concessionario**, il nome del venditore come link e la valutazione.
- **Registro del venditore:** la colonna **Stato** è tradotta.
- **Schermata della candidatura del venditore:** **Contratto accettato** mostra l'orario nel fuso orario del sito.
- **L'avviso "Le commissioni dei venditori non vengono registrate"** è nascosto su un sito senza venditori.

## Rendiconti delle liquidazioni

- **I rimborsi ai clienti sono una riga separata "Rimborsi del periodo",** e non vengono più conteggiati come penali. I rendiconti precedenti mostrano ogni rimborso una sola volta. I totali restano invariati.

## Località

- **Località > Ultimo trasferimento** mostra la data dell'ultima prenotazione di transfer.

## Licenza

- **Il controllo del sito durante l'attivazione** risponde solo con l'hash del sito. La costante `MHM_RENTIVA_LICENSE_PING_SECRET` non viene più letta, quindi puoi rimuoverla da `wp-config.php`.

## Editor

- **Messaggi:** l'opzione **Nascondi navigazione** è stata rimossa dagli editor. Non aveva alcun effetto e le pagine esistenti restano invariate.
