---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Prezzi per periodo per un singolo veicolo e giorni minimi per periodo"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

 La 6.9.0 si basa sul calendario dei prezzi di MHM Rentiva 6.7.0: un veicolo può avere un proprio prezzo in una stagione o in un periodo speciale, e un periodo può richiedere un numero minimo di giorni di noleggio. **Aggiorna prima MHM Rentiva (Lite) alla 6.7.0, poi Pro:** con una versione Lite precedente, Pro 6.9.0 si disattiva mostrando un avviso. Questo aggiornamento di Pro non esegue alcun passaggio sul database. Nei siti con licenza compare la riga "6.9.0 is available" sotto MHM Rentiva Pro nella schermata Plugin; scarica il file ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Prezzi per periodo per un singolo veicolo

La schermata di modifica del veicolo ha un nuovo riquadro **Prezzi per periodo**. Per ogni stagione e periodo speciale imminente, il veicolo segue la regola generale, ha un proprio moltiplicatore (da 0,1 a 100) oppure un prezzo giornaliero fisso. **Un giorno** mostra il risultato mentre digiti.

![Riquadro Prezzi per periodo di un veicolo: prezzo giornaliero fisso in Estate e moltiplicatore proprio a Natale](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Esempio: un veicolo costa 1.950 al giorno e ha un prezzo fisso per l'Estate di 2.800. Cinque giorni a luglio costano 14.000. Il moltiplicatore dei giorni della settimana non si applica a un prezzo fisso e il veicolo deve avere un proprio prezzo giornaliero.

## Giorni minimi di un periodo

I moduli delle stagioni e dei periodi speciali hanno un campo **Giorni minimi**. Un noleggio con almeno un giorno addebitato nel periodo richiede quel numero di giorni; quando interessa più di un periodo, si applica il valore più alto. Con 3 giorni per l'Estate, un noleggio di due giorni a luglio viene rifiutato.

Entrambe le funzioni si applicano solo quando i prezzi stagionali sono attivati nel calendario. Consulta [Pro: giorni minimi e prezzi per periodo per veicolo](/docs/features-usage/pricing-calendar#pro).

## Sostituzioni del veicolo

Una sostituzione viene rifiutata quando il nuovo veicolo non rispetta i giorni minimi o massimi di noleggio che il veicolo precedente rispettava. Il messaggio rimanda alla schermata di modifica della prenotazione, dove il personale può salvare al di fuori delle regole. I transfer sono esclusi.

---

**Dove scaricarlo.** MHM Rentiva Pro è disponibile nel tuo account [wpalemi.com](https://wpalemi.com). L'aggiornamento precedente è descritto nelle [note di rilascio di Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).
