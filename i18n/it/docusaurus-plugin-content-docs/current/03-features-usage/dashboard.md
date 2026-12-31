---
id: dashboard
title: "Bacheca"
sidebar_label: "Bacheca"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La Bacheca mostra la tua attività a colpo d'occhio: i dati delle prenotazioni, quanto è ancora dovuto, i prossimi sette giorni e alcune scorciatoie rapide. Puoi accedervi da **MHM Rentiva > Bacheca**. Il titolo della pagina è "Bacheca" con il sottotitolo "MHM Rentiva · Panoramica".

![MHM Rentiva Dashboard](/img/docs/screens/dashboard.webp)

Gli avvisi di amministrazione compaiono sotto il titolo della pagina, come in ogni schermata di MHM Rentiva. Anche gli avvisi di WordPress relativi ad aggiornamenti, manutenzione e versione di PHP vengono mostrati qui (prima della 6.6.0 erano nascosti). Quando un pagamento online dell'importo residuo richiede una decisione (un debito non saldato dopo il ritiro, una sospensione scaduta, un pagamento arrivato dopo un annullamento e così via), un avviso qui indica il numero di prenotazioni interessate e rimanda ad esse; consulta [Pagamento residuo](../02-core-configuration/payments.md#remaining-payment). Su smartphone, le tabelle larghe come **Prenotazioni recenti** scorrono all'interno del proprio riquadro invece di allargare la pagina.

---

## 📊 Schede di riepilogo

In alto ci sono quattro schede. Mostrano i dati complessivi insieme al dato del mese corrente e alla variazione rispetto al mese precedente:

- **Prenotazioni totali:** tutte le prenotazioni tranne quelle annullate e rimborsate, con il conteggio del mese corrente.
- **Valore prenotazioni:** il prezzo delle prenotazioni confermate, in corso e completate. È l'importo prenotato, non il denaro incassato; quanto è ancora dovuto si trova nel riquadro **Pagamenti**.
- **Veicoli attivi:** i veicoli attualmente attivi rispetto al totale.
- **In noleggio questo mese:** il numero di clienti diversi che hanno effettuato una prenotazione questo mese (le prenotazioni annullate e rimborsate non vengono conteggiate).

:::info Modificato nella 6.4.0
Le prenotazioni annullate e rimborsate non vengono più conteggiate in **Prenotazioni totali**, nel conteggio del mese corrente né in **In noleggio questo mese**; compaiono nel riquadro **Stati delle prenotazioni**. La scheda "Ricavi totali" ora è **Valore prenotazioni** ed è stato rimosso il selettore "Ultimi 30 giorni" in alto a destra, che non funzionava.
:::

---

## 📈 Grafici ed elenchi

- **Valore nuove prenotazioni (ultimi 7 giorni):** un grafico a barre dell'importo prenotato per ciascuno degli ultimi sette giorni, con il totale sotto **Questa settimana**. I giorni sono calcolati in base alla data di creazione della prenotazione, non alla data del noleggio. I numeri sull'asse del grafico seguono la lingua dell'amministrazione.
- **Prenotazioni recenti:** le ultime prenotazioni, a partire dalla più recente creata, con le colonne Veicolo, Cliente, Data, Importo e Stato e la paginazione **← Prec / Succ →**.
- **Operazioni in programma:** i noleggi (veicolo, targa, date di ritiro → riconsegna, cliente e stato) e i transfer (Pro) che iniziano nei prossimi 7 giorni ("Nessuna operazione in programma nei prossimi 7 giorni." se non ce ne sono).
- **Stati delle prenotazioni:** il numero di prenotazioni per ciascuno stato, comprese quelle annullate e rimborsate.
- **Pagamenti:** due valori.
  - **Pagamento in attesa:** quanto le prenotazioni devono ancora, calcolato come lo mostra la colonna **Pagamento** dell'elenco delle prenotazioni: il saldo residuo dopo un acconto, le prenotazioni non pagate affatto (comprese le prenotazioni offline) e le prenotazioni in attesa di pagamento. Le prenotazioni annullate, rimborsate e interamente pagate non devono nulla.
  - **Acconto (trattenuto):** gli acconti delle prenotazioni confermate e in corso pagate con acconto.

---

## ⚡ Azioni rapide

Scorciatoie per **Aggiungi nuova prenotazione**, **Tutte le prenotazioni**, **Aggiungi nuovo veicolo**, **Tutti i veicoli**, **Impostazioni**, **Clienti** e **Servizi aggiuntivi** (dalla 6.6.0 quest'ultima apre la schermata dei servizi aggiuntivi). MHM Rentiva Pro aggiunge scorciatoie alle proprie schermate (Report, Venditori, Messaggi, Esportazione); ciascuna compare solo se la tua licenza include quella funzionalità.

---

## Lite e Pro

Tutti i riquadri della bacheca funzionano nella versione Lite. Nessun riquadro è riservato a Pro.

---

### Riepilogo della sezione
- Le schede e i riquadri conteggiano ciò che è stato **prenotato**; **Pagamento in attesa** mostra quanto è ancora dovuto.
- Le prenotazioni annullate e rimborsate sono escluse dai totali e mostrate in **Stati delle prenotazioni**.
- La bacheca è la prima schermata che vedi dopo aver installato il plugin.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Gli avvisi di WordPress su aggiornamenti, manutenzione e PHP vengono mostrati nelle schermate del plugin; la scorciatoia Servizi aggiuntivi apre la schermata dei servizi aggiuntivi. |
| 02.12.2026 | 6.5.1 | L'asse numerico del grafico segue la lingua dell'amministrazione. |
| 01.12.2026 | 6.5.0 | Avvisi sotto il titolo, avvisi sul pagamento residuo, layout per smartphone. |
| 18.11.2026 | 6.4.0 | Bacheca riscritta in base alla schermata attuale: scheda Valore prenotazioni, prenotazioni annullate non più conteggiate, Pagamento in attesa include i saldi dopo l'acconto e le prenotazioni offline non pagate, prenotazioni create più di recente per prime, selettore "Ultimi 30 giorni" rimosso. |
| 09.11.2026 | 6.3.1 | Correzione: il grafico dei ricavi e le Operazioni in programma non sono esclusivi di Pro; tutti i widget della bacheca funzionano in Lite. Sono indicate le scorciatoie delle azioni rapide di Pro. |
| 10.05.2026 | 4.36.0 | Migrazione completa a SPA React. Rimossi i widget PHP legacy. |
| 19.03.2026 | 4.6.3 | Guida alla bacheca aggiornata con i dati reali dell'interfaccia. |
