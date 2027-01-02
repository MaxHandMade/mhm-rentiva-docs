---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Transfer pagati a bordo e pagine dei venditori in tutte le lingue"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Con la 6.10.0 un transfer può essere pagato a bordo e il modulo chiede dove viene preso il passeggero. Le pagine dei venditori rispondono in tutte le lingue di un sito multilingue. **Aggiorna prima Pro, poi [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 richiede MHM Rentiva 6.7.0 o successiva; la parte linguistica, il pagamento a bordo e i rimborsi di un ordine condiviso richiedono MHM Rentiva 6.10.0. Due passaggi sul database vengono eseguiti automaticamente e conservano i tuoi dati. I siti con licenza vedono una riga "È disponibile la 6.10.0" sotto MHM Rentiva Pro nella schermata Plugin; scarica lo ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Transfer

- **Pagamento a bordo:** un nuovo tipo di pagamento per i transfer con i tuoi veicoli. Il visitatore invia una richiesta, tu la approvi e il passeggero paga a bordo. È disattivato finché non lo scegli; i veicoli dei venditori si pagano come prima.
- **L'indirizzo del passeggero:** un transfer chiede l'indirizzo per ogni estremità che non è un aeroporto. Lo vedi nella schermata della prenotazione e nell'elenco dei transfer.
- **Suggerimenti di indirizzi:** con la tua chiave Geoapify, gli indirizzi vengono suggeriti mentre il passeggero scrive. Il browser del visitatore non riceve mai la chiave e Geoapify non riceve mai l'indirizzo IP del visitatore.
- **Una ricerca che propone ciò che si può davvero avere:** niente orari passati né veicoli in manutenzione, e solo luoghi collegati da un percorso. In un sito con molti veicoli risponde in una frazione di secondo.
- **I bagagli in parole semplici:** le schede indicano quante valigie grandi e piccole ci stanno. Passeggeri, bagagli e numero del volo sono nel carrello, nell'ordine e nelle relative e-mail.

Vedi [Impostazioni transfer](/docs/core-configuration/transfer-settings).

## Venditori e lingue

- L'elenco venditori e le pagine dei venditori hanno un indirizzo in ogni lingua e il menu delle lingue porta allo stesso venditore.
- Nel menu di un plugin di traduzione Pro sembrava disattivato, perché la licenza scambiava la lingua nell'indirizzo per un altro sito. Il problema è risolto e i siti che oggi hanno una licenza la mantengono.
- Pro ora viene fornito in nove lingue oltre all'inglese: olandese, polacco e russo sono nuove.

## Prenotazioni

- Un cambio di veicolo, un ritardo del volo o una vendita salvati nello stesso momento non possono più mettere due prenotazioni sullo stesso veicolo.
- Quando una prenotazione annullata condivide il suo ordine con la prenotazione di un altro venditore, la sua quota non viene rimborsata automaticamente; decidi tu.
- Una località può avere un indirizzo, un numero di telefono, orari di apertura e una posizione sulla mappa per i visitatori. Vedi [Località](/docs/features-usage/locations).

---

**Dove scaricarlo.** MHM Rentiva Pro è disponibile dal tuo account [wpalemi.com](https://wpalemi.com). L'aggiornamento precedente è descritto nelle [note di rilascio di Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).
