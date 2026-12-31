---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Commissioni dei venditori registrate anche con la licenza scaduta, prenotazioni pagate che restano al loro venditore e correzioni a e-mail e report"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

La 6.7.2 mantiene completo l'account di un venditore. Le commissioni vengono registrate anche mentre la licenza è scaduta o in fase di rinnovo, una prenotazione pagata resta al suo venditore e un ordine in contrassegno riportato a In lavorazione trattiene la sua commissione. Le e-mail salvate di Pro mostrano i valori dei tag come testo e il report clienti conta ogni cliente. **Aggiorna prima MHM Rentiva (Lite) alla 6.5.2, poi Pro:** accanto a una Lite più vecchia, Pro 6.7.2 si disattiva da solo mostrando un avviso. Con questo aggiornamento Pro non esegue alcun passaggio sul database. I siti con licenza vedono una riga "È disponibile la 6.7.2" sotto MHM Rentiva Pro nella schermata Plugin; scarica lo ZIP dal tuo account wpalemi.com e caricalo.

<!--truncate-->

## Commissioni dei venditori

- **Registrate anche con la licenza scaduta.** Finché Pro è attivo, accrediti, rimborsi e trattenute vengono scritti anche quando la licenza è scaduta o in fase di rinnovo, così i guadagni di un venditore sono completi quando rinnovi. Effettuare i pagamenti ai venditori (richieste di liquidazione, estratti conto, azzeramento del saldo, pannello del venditore) richiede comunque la licenza. Gli ordini pagati mentre Pro è disattivato non vengono registrati.
- **L'importo residuo resta online** sul veicolo di un venditore mentre la licenza è scaduta, come con una licenza attiva.
- **Una prenotazione pagata resta al suo venditore.** Una prenotazione con denaro già impegnato può essere spostata su altri veicoli dello stesso venditore, non sul veicolo di un altro venditore: "Una prenotazione pagata non può essere spostata sul veicolo di un altro venditore. Annullala e crea una nuova prenotazione." Richiede MHM Rentiva 6.5.2.
- **Contrassegno riportato a In lavorazione.** Un ordine riportato da Completato a In lavorazione trattiene la commissione del venditore, con una nota dell'ordine che indica di sbloccarla solo dopo aver ricevuto il pagamento. Completando di nuovo l'ordine la commissione viene sbloccata.
- **Pannello del venditore:** una commissione in sospeso viene sbloccata 7 giorni dopo il pagamento; in precedenza il pannello indicava che veniva sbloccata alla fine del noleggio.

## Sicurezza

- **I corpi delle e-mail salvate di Pro** (e-mail per venditori, messaggi, liquidazioni e veicoli) mostrano come testo i valori dei tag, come il nome di un cliente o un messaggio. Richiede MHM Rentiva 6.5.2.

## Venditori, report e pagina Licenza

- **Avatar dei venditori:** l'avatar con le iniziali è un vero file sotto `uploads/mhm-rentiva-avatars/`. L'avatar nell'intestazione di un venditore che ha effettuato l'accesso non mostra più un'immagine non valida e i dati strutturati della vetrina del venditore non riportano più un indirizzo `data:` come immagine.
- **Report clienti:** su un sito con più di 100 clienti, i totali, i gruppi e i conteggi di nuovi clienti / clienti che hanno noleggiato di nuovo coprono ogni cliente del periodo. L'elenco mostra i primi 50.
- **Pagina Licenza:** aprendo **Disattiva su questo sito** il testo della scheda di trasferimento non viene più compresso; la conferma si apre sotto di essa.

## Per gli sviluppatori

- **Filtro** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: metodi di pagamento per i quali **In lavorazione** significa che il denaro non è ancora stato incassato (predefinito `cod`). Seguono le regole per il contrassegno descritte sopra.
- **Rimosso:** l'attributo inutilizzato `hide_nav` di `[rentiva_vendor_bookings]`. Le pagine che lo impostano vengono visualizzate come prima.

---

**Dove ottenerlo.** MHM Rentiva Pro è disponibile dal tuo account [wpalemi.com](https://wpalemi.com). L'aggiornamento precedente è descritto nelle [note di rilascio di Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).
