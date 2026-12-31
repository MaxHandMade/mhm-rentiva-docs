---
id: pricing-calendar
title: "Calendario dei prezzi"
sidebar_label: "Calendario dei prezzi"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Il calendario dei prezzi stabilisce quanto costa un veicolo in ogni giorno. Stagioni, date una tantum e maggiorazioni per giorno della settimana si impostano qui, in un'unica pagina, e un'anteprima mostra il risultato prima del salvataggio. Aprilo da **MHM Rentiva > Calendario dei prezzi**.

Fa parte di MHM Rentiva dalla versione 6.7.0. Due delle sue opzioni, i giorni minimi per periodo e i prezzi per periodo di ogni veicolo, richiedono [MHM Rentiva Pro](#pro).

La schermata con quattro stagioni e due periodi speciali. L'anteprima mostra quale regola determina il prezzo di ogni giorno (fai clic sull'immagine per ingrandirla):

[![Schermata del calendario dei prezzi: anteprima di dodici mesi, controllo di un giorno, stagioni, periodi speciali e moltiplicatori per giorno della settimana](/img/docs/screens/pricing-calendar-en.webp)](/img/docs/screens/pricing-calendar-en.webp)

---

## Come viene calcolato il prezzo di un giorno

Ogni giorno di un noleggio ha un prezzo a sé e i giorni vengono poi sommati:

1. Il prezzo giornaliero del veicolo × il **Moltiplicatore del prezzo base**.
2. × il moltiplicatore del **periodo speciale** in cui cade il giorno; altrimenti quello della sua **stagione**; in assenza di entrambi, 1,00.
3. × il moltiplicatore del **giorno della settimana**.

**Esempio.** Un veicolo costa 1.000 al giorno, l'Estate è 1,30 e il sabato è 1,20. Un sabato di luglio costa 1.000 × 1,30 × 1,20 = **1.560**. Se quel sabato rientra anche in un periodo speciale con 1,50, il periodo speciale sostituisce la stagione: 1.000 × 1,50 × 1,20 = 1.800.

Un noleggio che passa da una stagione all'altra paga ogni giorno secondo la propria regola. L'acconto e l'importo residuo vengono calcolati su quel totale.

---

## Stagioni

Le stagioni si ripetono ogni anno e iniziano e finiscono nel giorno che preferisci. Fai clic su **Aggiungi stagione**, assegna un nome, un inizio, una fine (il giorno finale è incluso) e un moltiplicatore, poi fai clic su **Applica modifiche**.

- Una stagione può scavalcare il Capodanno, ad esempio dal 1° dicembre al 28 febbraio.
- Le stagioni non possono sovrapporsi.
- Nei giorni senza stagione, i veicoli vengono noleggiati al loro prezzo giornaliero.

L'elenco delle stagioni:

![Tabella delle stagioni: Primavera, Estate, Autunno e Inverno con date, moltiplicatore, effetto e giorni minimi](/img/docs/screens/pricing-calendar-seasons-en.webp)

Il modulo di una stagione. **Giorni minimi** richiede Pro:

![Modulo della stagione Estate: nome, inizio, fine, moltiplicatore e giorni minimi](/img/docs/screens/pricing-calendar-season-form-en.webp)

## Periodi speciali

Un periodo speciale ha date una tantum: una festività, una fiera, il Capodanno. In quei giorni sostituisce la stagione; il moltiplicatore del giorno della settimana si applica comunque in aggiunta. I periodi speciali non possono sovrapporsi tra loro. Un periodo trascorso resta nell'elenco come **Passato** e non influisce più su alcun prezzo.

## Giorni della settimana e moltiplicatore del prezzo base

- **Giorni della settimana:** un moltiplicatore per ciascun giorno della settimana. 1,00 significa nessuna variazione. Il vecchio moltiplicatore del fine settimana ora si trova su sabato e domenica.
- **Moltiplicatore del prezzo base:** applicato per primo, a ogni veicolo. 1,00 lascia i prezzi invariati, 1,10 li aumenta tutti del 10%.

## Attivare o disattivare i prezzi stagionali

**Applica i prezzi di stagioni e periodi speciali** attiva o disattiva stagioni e periodi speciali senza eliminarli. Il moltiplicatore base e i moltiplicatori dei giorni della settimana si applicano sempre.

---

## Controlla prima di salvare

- L'**Anteprima** mostra dodici mesi e quale regola determina il prezzo di ogni giorno, comprese le modifiche non ancora salvate.
- **Controlla un giorno** mostra il calcolo per una data e un prezzo giornaliero di esempio.
- Nulla arriva ai tuoi clienti finché non fai clic su **Salva le modifiche**. Se un modulo di periodo è ancora aperto, applicalo o annullalo prima.
- Se qualcun altro ha salvato il calendario mentre lavoravi, il tuo salvataggio viene rifiutato, così nessuno dei due sovrascrive l'altro. **Scarta e ricarica** carica la sua versione.

Qui viene controllato il 17 luglio 2027, un sabato: 1.000 × Estate 1,30 × sabato 1,20 = 1.560.

![Anteprima di dodici mesi con un colore per stagione e Controlla un giorno: il 17 luglio 2027 costa 1.560](/img/docs/screens/pricing-calendar-preview-en.webp)

---

## Cosa vedono i clienti

- Le schede dei veicoli senza date mostrano il prezzo base. Una ricerca con date, il modulo di prenotazione e il carrello mostrano il prezzo reale di quei giorni.
- Un veicolo già presente in un carrello segue il calendario attuale. Se il suo totale è cambiato, la pagina di pagamento mostra il nuovo totale e chiede al cliente di confermarlo di nuovo.
- Dopo il salvataggio, le pagine possono mostrare un prezzo vecchio per un massimo di cinque minuti, a causa della cache del plugin. Una tua cache di pagina può conservarlo più a lungo; svuotala dopo una modifica dei prezzi.
- **Le prenotazioni esistenti mantengono il loro prezzo.** Una prenotazione viene ricalcolata solo quando ne modifichi il veicolo, le date o i servizi.

Esempio: un veicolo che costa 1.950 al giorno, noleggiato da giovedì 15 a lunedì 19 luglio. Quattro giorni al prezzo dell'Estate (× 1,30) fanno 10.140; sabato e domenica (× 1,20) aggiungono la **Differenza giornaliera** di 1.014:

![Riepilogo del modulo di prenotazione: noleggio di 4 giorni, differenza giornaliera, totale e acconto](/img/docs/screens/pricing-calendar-customer-price-en.webp)

---

## Pro: giorni minimi e prezzi per periodo di ogni veicolo {#pro}

Queste due opzioni richiedono MHM Rentiva Pro 6.9.0 con MHM Rentiva 6.7.0.

**Giorni minimi di un periodo.** I moduli delle stagioni e dei periodi speciali hanno un campo **Giorni minimi**. Si applica quando anche un solo giorno addebitato del noleggio cade nel periodo. Quando un noleggio tocca più periodi, si applica il minimo più alto. Lascialo vuoto per usare il minimo generale delle impostazioni. Esempio: con 3 giorni per l'Estate, un noleggio di due giorni a luglio viene rifiutato.

Ciò che vede il cliente con un minimo di 3 giorni in Estate e un noleggio di due giorni:

![Modulo di prenotazione che rifiuta un noleggio di due giorni a luglio: il periodo minimo di noleggio è di 3 giorni](/img/docs/screens/pricing-calendar-min-days-en.webp)

**Prezzi per periodo di un veicolo.** Modifica un veicolo e cerca il riquadro **Prezzi per periodo**. Per ogni periodo scegli:

| Scelta | Cosa fa |
| --- | --- |
| **Usa la regola generale** | Il moltiplicatore del calendario dei prezzi. |
| **Moltiplicatore diverso** | Un moltiplicatore solo per questo veicolo, da 0,1 a 100. |
| **Prezzo giornaliero fisso** | Questo prezzo al giorno. Il moltiplicatore del giorno della settimana non viene applicato. Il veicolo deve avere un proprio prezzo giornaliero. |

Esempio: un veicolo costa 1.950 al giorno e ha un prezzo fisso per l'Estate di 2.800. Cinque giorni a luglio costano 14.000.

Il riquadro con un prezzo fisso per l'Estate e un moltiplicatore diverso per Natale. **Un giorno** mostra il risultato mentre digiti:

![Riquadro Prezzi per periodo di un veicolo: prezzo giornaliero fisso in Estate e un proprio moltiplicatore a Natale](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Quando elimini un periodo, vengono rimosse anche le sue righe nei veicoli. Mentre i prezzi stagionali sono disattivati, nessuna delle due opzioni si applica.

---

## Dopo l'aggiornamento dalla 6.6

Le tue vecchie impostazioni di stagione e fine settimana vengono spostate automaticamente nel calendario e i prezzi restano invariati. Ci sono due casi da conoscere:

- Se il tuo server e il tuo sito usano fusi orari diversi, in passato i giorni proprio all'inizio o alla fine di un mese potevano essere prezzati secondo il mese sbagliato. Il calendario usa la data stessa della prenotazione, quindi quei giorni ora potrebbero avere un prezzo diverso e corretto. Un avviso ti informa quando questo riguarda il tuo sito.
- Se uno sviluppatore aveva memorizzato un moltiplicatore base al di fuori dell'intervallo da 0,1 a 100, viene portato al limite più vicino.

Se torni alla 6.6, modifichi lì le impostazioni delle stagioni e poi aggiorni di nuovo, viene mantenuto il calendario del tuo primo aggiornamento.

---

## Se i prezzi non possono essere calcolati {#if-prices-cannot-be-calculated}

| Messaggio | Cosa fare |
| --- | --- |
| "Impossibile leggere il calendario dei prezzi, quindi i prezzi non possono essere calcolati e le prenotazioni sono sospese." | Apri il calendario dei prezzi, controlla i valori, inserisci di nuovo le tue stagioni e salva. Il salvataggio ripara il calendario. |
| "Il calendario dei prezzi non è stato trovato, quindi si applicano i prezzi standard." | Apri il calendario dei prezzi e salvalo una volta. |
| "Al momento non è possibile calcolare i prezzi. Riprova." (mostrato ai clienti) | Di solito è un breve problema del database. Se persiste, controlla i due messaggi qui sopra nella tua area di amministrazione. |

---

## Per gli sviluppatori

- Filtro `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): modifica la regola di un giorno per un veicolo.
- Filtro `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): modifica il numero minimo di giorni.
- REST, solo per gli amministratori: `GET` e `PUT mhm-rentiva/v1/pricing-calendar`, e `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Pagina creata. |
