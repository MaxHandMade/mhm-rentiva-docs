---
slug: rentiva-pro-v6.4.0-release
title: "MHM Rentiva Pro 6.4.0 — I transfer applicano l'acconto che imposti, il carrello dei transfer viene prezzato sul server e anteprime sicure negli editor"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, payments, elementor, security]
date: 2026-10-24T06:30
---

 La 6.4.0 fa sì che i transfer addebitino quanto indicato nelle tue impostazioni. Il carrello dei transfer ora calcola il prezzo di ogni transfer sul server e applica l'acconto impostato in Impostazioni > Transfer; prima usava il prezzo inviato dal browser e addebitava sempre l'intero importo. I widget Pro mostrano anteprime sicure negli editor e le e-mail Pro ricevono nomi tradotti e la lingua del sito. Con l'aggiornamento non viene eseguito alcun passaggio sul database. **Aggiorna prima MHM Rentiva (Lite) alla 6.3.0, poi Pro.** Insieme a MHM Rentiva 6.2.1 o precedente, Pro 6.4.0 disattiva le proprie funzionalità finché MHM Rentiva non viene aggiornato, quindi esegui i due aggiornamenti uno dopo l'altro.

<!--truncate-->

:::caution Controlla gli acconti dei transfer
I transfer ora applicano l'acconto che imposti in **Impostazioni > Transfer** invece dell'importo completo. **La percentuale di acconto propria del veicolo ha la precedenza:** un veicolo che memorizza una propria percentuale (il vecchio valore predefinito scriveva 10) applica quell'acconto anche ai transfer, anche quando l'impostazione dei transfer è "Pagamento completo richiesto". Svuota il campo dell'acconto del veicolo per fargli seguire l'impostazione dei transfer. **La commissione del venditore viene calcolata sull'importo addebitato online**, quindi su un transfer di questo tipo viene calcolata sull'acconto; un importo residuo incassato offline non genera alcun record di commissione.
:::

## I transfer addebitano quanto indicato nelle tue impostazioni

- **Si applica l'impostazione dell'acconto per i transfer.** Qualunque cosa fosse scelta in Impostazioni > Transfer ("Tipo di pagamento" / "Percentuale di acconto (%)"), i transfer venivano addebitati per intero. Il carrello ora applica l'acconto che imposti.
- **La percentuale di acconto propria del veicolo sostituisce l'impostazione dei transfer**, come avviene per i noleggi: vedi il riquadro sopra.
- **I veicoli dei venditori** non ricevono più un acconto fisso del 20%; seguono l'impostazione valida per tutto il sito.
- In Impostazioni > Transfer, il campo della percentuale di acconto parte da 1 (scegli "Pagamento completo richiesto" per non applicare alcun acconto) e la schermata spiega che la percentuale propria del veicolo ha la precedenza.
- I tipi di località personalizzati salvati nella scheda Transfer ora hanno effetto; un valore memorizzato in precedenza non li nasconde più.

## Un carrello dei transfer prezzato sul server

- **Il prezzo di ogni transfer viene calcolato sul server.** Un prezzo inviato dal browser viene ignorato.
- **Un veicolo che la ricerca dei transfer non propone per quel percorso non può essere aggiunto**: non offerto per i transfer, occupato, percorso non assegnato o troppo piccolo.
- **Il modulo del veicolo del venditore non accetta più un valore di acconto che non mostra.** Un venditore poteva inviarne uno manualmente e ridurre sia l'acconto sia la base della commissione.
- **Le righe del carrello e dell'ordine riportano "Transfer VIP: A ➝ B"** nel carrello a blocchi, nel mini carrello e nell'ordine salvato, invece del nome generico della prenotazione. Ogni servizio aggiuntivo è elencato una sola volta con il suo prezzo, la riga aggiuntiva "Totale servizi aggiuntivi" è stata rimossa, la riga della data di riconsegna è nascosta in tutte le lingue del sito e la riga "Durata" negli ordini ora è "Durata stimata", come nel carrello.

## Elementor e gli editor

- **I widget Elementor Risultati transfer (11 impostazioni) e I miei messaggi (1 impostazione)** hanno una sezione "Impostazioni aggiuntive" con le stesse impostazioni dei rispettivi blocchi. I valori predefiniti corrispondono all'output attuale, quindi le pagine salvate restano invariate.
- **Anteprime sicure.** Negli editor di Elementor e a blocchi, Risultati transfer, Profilo venditore, I miei messaggi, Ricerca transfer, Percorsi popolari ed Elenco venditori vengono visualizzati nella stessa cornice di anteprima dei widget di MHM Rentiva. Finché non scegli le località di ricerca o un venditore, mostrano transfer di esempio, un venditore di esempio e conversazioni di esempio con una nota; le località scelte eseguono una ricerca reale e un venditore scelto mostra quel profilo. I tuoi messaggi non compaiono mai e i moduli non sono attivi. Profilo venditore spiega quando non viene trovato alcun venditore invece di mostrare un riquadro vuoto.
- **I blocchi Pro sono tradotti** e si trovano nella categoria "MHM Rentiva" insieme ai blocchi di MHM Rentiva. Il prefisso "MHM " è stato rimosso dai nomi dei widget e dei blocchi Pro e due titoli di blocco sono cambiati: "Messaggi" ora è "I miei messaggi" e "Percorsi di transfer popolari" ora è "Percorsi popolari".

## E-mail

- **L'anteprima delle e-mail elenca tutti i 31 modelli Pro con il nome tradotto** (prima mostravano "Vendor approved", "Payout approved" e così via in inglese), ciascuno compilato con dati di esempio di venditore, pagamento al venditore, commissione, report e messaggio invece di spazi vuoti.
- **Le e-mail Pro usano la lingua del sito**, insieme a quelle di MHM Rentiva, anche mentre lavora un amministratore con una lingua del profilo diversa.

## Correzioni

- L'esportazione dei dati personali include di nuovo i veicoli preferiti del cliente.
- I messaggi di errore nella schermata I miei messaggi mostrano il loro testo; quattro di essi erano vuoti.
- Risultati transfer non restituisce più un risultato memorizzato nella cache non aggiornato quando le impostazioni cambiano due volte nello stesso secondo e la sua impostazione `columns` ha un minimo di 1, quindi 0 o un valore non numerico non producono più una griglia vuota.
- L'unità di durata del transfer ("min") è tradotta.
- **Turco:** "Deposit Rate (%)" ora è "Kapora oranı", "Full Payment Required" è "Tam ödeme gerekli", le stringhe delle e-mail usano "etkin" e la terminologia di ritiro / riconsegna è passata a "Teslim alma / Dönüş".

:::caution Limitazione nota (invariata rispetto alla 6.3.0)
Un venditore il cui IBAN non è stato leggibile dopo l'aggiornamento alla 6.3.0 non può richiedere un pagamento al venditore finché l'IBAN non viene inserito di nuovo, e la 6.4.0 non ha ancora un modulo per inserirlo. L'avviso per l'amministratore elenca ciascuno di questi venditori.
:::

## Per gli sviluppatori

Richiede MHM Rentiva 6.3.0 (in precedenza 6.2.0). Rimossi: una vecchia pagina delle impostazioni dei transfer non raggiungibile da alcun menu o link, il relativo gestore di salvataggio e l'azione `admin_post_mhmrentiva_save_transfer_settings`. Il carrello dei transfer legge solo le chiavi `mhmrentiva_transfer_deposit_*` della scheda Transfer, non più `rentiva_transfer_deposit_*`. Pro si aggancia a `mhmrentiva_cart_item_name`, `mhmrentiva_email_template_labels`, `mhmrentiva_email_preview_context` e `mhmrentiva_parity_labels` di MHM Rentiva. I filtri `_html` di Elenco venditori, Profilo venditore e Percorsi popolari ora ricevono anche gli output vuoti anticipati, con attributi normalizzati.

---

**Dove trovarlo.** Pro 6.4.0 è pubblicato su GitHub come `v6.4.0` e distribuito tramite il download di MHM Rentiva Pro su wpalemi.com. Aggiorna prima [MHM Rentiva alla 6.3.0](/blog/rentiva-v6.3.0-release). Il changelog completo è incluso nel plugin in entrambe le lingue.
