---
slug: rentiva-pro-v6.2.0-release
title: "MHM Rentiva Pro 6.2.0 — Un pannello tutto per i venditori, un'unica valuta nel registro contabile e rimborsi che stornano la commissione con esattezza"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, money, security]
date: 2026-09-17T06:30
---

I venditori hanno un pannello tutto loro, e il denaro che ci sta dietro viene gestito su un'unica base: una sola valuta nel registro contabile e rimborsi che stornano esattamente la commissione accreditata. **Aggiorna prima MHM Rentiva alla 6.1.5, poi Pro.** Se Pro rileva una versione precedente di MHM Rentiva, si disattiva mostrando un avviso e non crea nulla.

<!--truncate-->

## Un pannello da cui i venditori possono lavorare

Pro crea automaticamente una pagina **Pannello venditore**, all'indirizzo `satici-panel`, con cinque sezioni: Pannello, I miei annunci, Prenotazioni, Guadagni e liquidazioni e Recensioni. La vecchia area venditore in Il mio account ora reindirizza lì in modo permanente.

- Da **I miei annunci** un venditore mette in pausa, riprende, ritira, rinnova e ripubblica un annuncio. Vengono mostrate solo le azioni consentite dallo stato attuale dell'annuncio; un annuncio mai approvato non ne mostra nessuna, mentre uno in attesa della tariffa di pubblicazione mostra *Completa il pagamento*. Un annuncio rifiutato mostra la nota di rifiuto e un annuncio ritirato conserva lo storico delle prenotazioni.
- Da **Guadagni e liquidazioni** un venditore richiede una liquidazione. Finché una richiesta è in sospeso, il pannello mostra quella richiesta al posto del modulo.
- Un amministratore può aprire il pannello per vedere ciò che vedono i venditori. Un venditore sospeso vede il motivo per cui il suo accesso è stato interrotto, e un candidato la cui candidatura è ancora in sospeso ne vede lo stato invece di essere rimandato al modulo di candidatura.

## Un'unica valuta nel registro contabile

Il registro contabile dei venditori ora registra ogni importo nella **valuta di base del negozio**, con la precisione decimale del negozio stesso, anche quando un visitatore ha pagato in un'altra valuta tramite Currency Switcher. La commissione di un ordine di questo tipo viene convertita con **il tasso di cambio registrato su quell'ordine**, ed è per questo che questa versione richiede MHM Rentiva 6.1.5: la 6.1.5 impedisce alla pulizia del database di MHM Rentiva di eliminare proprio quel tasso registrato.

Saldi e totali conteggiano solo gli importi nella valuta di base. Un saldo che un venditore detiene ancora in un'altra valuta viene indicato separatamente nella scheda del saldo disponibile, invece di essere sommato silenziosamente. Le colonne monetarie del registro contabile vengono estese a quattro decimali da un aggiornamento del database una tantum; l'hash di controllo di ogni riga esistente del registro rimane invariato.

## I rimborsi stornano esattamente quanto accreditato

Un rimborso ora storna la commissione in modo **cumulativo**, collegato alla commissione a cui si riferisce. Qualsiasi serie di rimborsi parziali, compreso uno registrato prima della commissione stessa, storna esattamente quanto accreditato, nella valuta di quella commissione. I rimborsi per lo stesso ordine vengono gestiti uno alla volta, quindi due rimborsi che arrivano contemporaneamente non possono più stornare entrambi l'intera commissione.

## "Totale liquidato" mostrava 0 dopo una liquidazione effettiva

Le liquidazioni approvate dalla schermata Liquidazioni venivano registrate con un tipo che i totali non riconoscevano, e come *riservate* anziché pagate, uno stato da cui nulla le faceva mai uscire. Il "Totale liquidato" del venditore indicava 0 e i guadagni conteggiavano la liquidazione come negativa. Ora le liquidazioni vengono registrate come pagate, e quelle approvate in quel modo prima di questa versione vengono corrette al successivo caricamento di una pagina di amministrazione.

## Leggi qui prima di aggiornare

- **Sicurezza.** Con le tariffe di pubblicazione attive, una richiesta di rinnovo o ripubblicazione inseriva l'annuncio nel carrello del venditore richiedente **prima di verificare che l'annuncio fosse suo**: un venditore attivo poteva rinnovare o ripubblicare l'annuncio di un altro venditore. Ora la proprietà viene verificata per prima.
- Con le tariffe di pubblicazione attive, un rinnovo o una ripubblicazione a pagamento addebitava inoltre la tariffa **prima** di verificare se l'annuncio potesse essere rinnovato o ripubblicato: un rinnovo oltre il periodo di tolleranza veniva pagato e l'annuncio restava scaduto, e una ripubblicazione saltava il periodo di attesa. Ora le regole vengono verificate prima del checkout e di nuovo al completamento del pagamento.
- Sui siti in cui MHM Rentiva era stato attivato prima di Pro, l'unico ordine consentito da Pro, le tabelle proprie di Pro (registro contabile dei venditori, audit delle liquidazioni, registro delle chiavi, politica delle commissioni, report dei venditori e tabelle dei transfer) non venivano mai create, quindi **la commissione non veniva registrata e nulla ne indicava il motivo**. Ora Pro crea le eventuali tabelle mancanti al successivo caricamento di una pagina di amministrazione e continua a riprovare finché non esistono tutte.
- Il controllo di integrità del registro contabile scriveva il proprio esito all'interno della sua stessa transazione in sola lettura, quindi un'incongruenza rilevata non veniva mai salvata. Ora viene salvata.

## Inoltre in questa versione

Le date del registro contabile vengono mostrate nel fuso orario del tuo sito anziché in UTC. Il pannello venditore non genera più errori quando WooCommerce viene disattivato al di fuori della schermata dei plugin, e due visite che arrivano contemporaneamente al primo caricamento non possono più creare due pagine Pannello venditore. In Gestione venditori e Report venditori, gli avvisi di amministrazione sono già presenti quando la schermata viene visualizzata per la prima volta. Il pannello venditore e i messaggi relativi alle tariffe di pubblicazione sono tradotti in turco.

---

**Dove scaricarlo.** Pro 6.2.0 è pubblicato su GitHub come `v6.2.0` ed è distribuito tramite il download di MHM Rentiva Pro su wpalemi.com. Aggiorna prima [MHM Rentiva alla 6.1.5](/blog/rentiva-v6.1.5-release). Il changelog completo è incluso nel plugin in entrambe le lingue.
