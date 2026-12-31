---
id: reports
title: "Rapporti"
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina descrive una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

**Rapporti** trasforma le tue prenotazioni in cifre e grafici. Aprila da **MHM Rentiva > Rapporti**. Ha cinque schede (Panoramica, Ricavi, Prenotazioni, Veicoli, Clienti) e un unico controllo **Periodo** che vale per tutte.

:::caution Differenza Lite / Pro
La schermata **Rapporti** è inclusa in MHM Rentiva Pro e si apre quando la tua licenza comprende la funzionalità dei rapporti avanzati. Lite non ha una schermata Rapporti; la bacheca di Lite ha le proprie schede statistiche, il proprio grafico dei ricavi e le operazioni in arrivo.
:::

:::info Le cifre possono differire dalla 6.6.0
Diverse cifre ora vengono calcolate in modo diverso (vedi [Come viene calcolata ogni cifra](#how-figures-are-computed)). Per lo stesso periodo, la media giornaliera, l'occupazione media, i giorni noleggiati, i ricavi dei veicoli e i nuovi clienti possono differire da quanto mostrato dalla 6.6.0. Le nuove cifre sono quelle corrette.
:::

---

## Il periodo

Il controllo **Periodo** si trova accanto alle schede. Scegli **Ultimi 7 giorni**, **Ultimi 30 giorni**, **Ultimi 90 giorni**, **Quest'anno** oppure **Intervallo personalizzato…** (scegli **Da** e **A**, poi **Applica**). La schermata si apre sugli ultimi 90 giorni.

- Un periodo è una sequenza di giorni di calendario del tuo sito, **con il primo e l'ultimo giorno entrambi inclusi**.
- La scheda e il periodo scelti vengono conservati nell'indirizzo della pagina, così puoi aggiungere una vista ai preferiti o condividerne il link.
- La prima scheda statistica della maggior parte delle schede mostra la variazione rispetto al **periodo precedente**: il periodo della stessa durata immediatamente prima. Se in quel periodo precedente nulla è stato conteggiato come ricavo, la scheda indica che non c'è nulla con cui confrontare invece di mostrare una percentuale.
- Se nel periodo non è stata effettuata alcuna prenotazione, la Panoramica lo segnala, indica quando è stata effettuata la prima prenotazione e offre **Torna agli ultimi 90 giorni**.

## Le schede

- **Panoramica:** schede statistiche Ricavi, Prenotazioni (con il numero di prenotazioni completate e annullate), Occupazione media e Clienti; ricavi mensili, stato delle prenotazioni, i cinque veicoli più redditizi e ricavi per metodo di pagamento. I link portano al rapporto completo di ciascuna parte.
- **Ricavi:** schede statistiche Fatturato totale, Media giornaliera, Per prenotazione e Annullato. Un grafico dei ricavi che puoi raggruppare per **Giorno**, **Settimana** o **Mese**, i ricavi per metodo di pagamento (con la quota di ciascun metodo) e una tabella dei ricavi annullati per giorno.
- **Prenotazioni:** schede statistiche Prenotazioni, Tasso di cancellazione, Noleggio medio e In attesa di approvazione; prenotazioni per stato (ogni conteggio apre le prenotazioni con quello stato), per giorno della settimana e per ora del giorno.
- **Veicoli:** schede statistiche Veicoli, Occupazione media, Fatturato per veicolo che ha generato ricavi e Il più redditizio; una tabella dei veicoli ordinabile e ricercabile (filtro per categoria; prenotazioni, giorni noleggiati, occupazione, ricavi) e una tabella per categoria.
- **Clienti:** schede statistiche Clienti, Hanno noleggiato di nuovo, Spesa media e Nuovi clienti; i clienti che spendono di più, due gruppi per spesa e un riepilogo Nuovi / Hanno noleggiato di nuovo. La schermata mostra solo i nomi dei clienti: gli indirizzi e-mail non vengono più inviati al browser e la route REST dei Rapporti non li restituisce.

![Rapporti, scheda Panoramica](/img/docs/screens/reports-overview.webp)

*Rapporti > Panoramica: controllo del periodo, schede riepilogative e grafici*

![Rapporti, scheda Ricavi](/img/docs/screens/reports-revenue.webp)

*Rapporti > Ricavi: media giornaliera, ricavi per prenotazione, ricavi annullati e tabella dei metodi di pagamento*

### Grafici e tabelle

Ogni grafico ha un riepilogo testuale per gli screen reader, e **Mostra come tabella** sotto il grafico apre le stesse cifre sotto forma di tabella.

![Rapporti, scheda Veicoli](/img/docs/screens/reports-vehicles-table.webp)

*Rapporti > Veicoli: la tabella dei veicoli con prenotazioni, giorni noleggiati, occupazione e ricavi*

---

## Come viene calcolata ogni cifra {#how-figures-are-computed}

Definizioni sintetiche, così come il plugin le calcola ora.

**Cosa conta come ricavo:** il prezzo totale delle prenotazioni con stato **Confermato** o **Completato**. Le prenotazioni annullate, rimborsate, in attesa e non pagate non sono ricavi. Il ricavo viene attribuito al giorno in cui **è stata effettuata la prenotazione**, non al giorno del ritiro.

| Cifra | Definizione |
| :--- | :--- |
| **Fatturato totale** | La somma delle prenotazioni che generano ricavi effettuate nel periodo. |
| **Media giornaliera** | Il fatturato totale diviso per **tutti i giorni del periodo**, compresi i giorni senza ricavi. (La 6.6.0 divideva solo per i giorni con ricavi.) |
| **Per prenotazione** | Il fatturato totale diviso per il numero di prenotazioni che generano ricavi. |
| **Annullato** | Il prezzo delle prenotazioni annullate effettuate nel periodo. Non viene conteggiato come ricavo. |
| **Metodo di pagamento** | Il metodo registrato sulla prenotazione. Una prenotazione confermata senza un percorso di pagamento registrato appare come **Non registrato**. |
| **Prenotazioni** | Le prenotazioni **effettuate** nel periodo, qualunque sia il loro stato. |
| **Tasso di cancellazione** | Le prenotazioni annullate divise per tutte le prenotazioni effettuate nel periodo. |
| **Noleggio medio** | La durata media, in giorni, dal ritiro alla riconsegna. |
| **In attesa di approvazione** | Le prenotazioni in attesa: in attesa della tua conferma. |
| **Giorni noleggiati** (per veicolo) | I giorni del periodo durante i quali una prenotazione in attesa, confermata, in corso o completata occupa il veicolo. Un soggiorno viene troncato al periodo e ogni giorno iniziato conta, quindi **l'ultimo giorno del periodo viene conteggiato**. Le prenotazioni annullate e rimborsate non occupano un veicolo. |
| **Occupazione** (per veicolo) | I giorni noleggiati divisi per i giorni del periodo. |
| **Occupazione media** | L'occupazione media di **tutti i veicoli pubblicati**, compresi quelli che non sono mai stati noleggiati nel periodo. (La 6.6.0 li escludeva.) |
| **Ricavi del veicolo** | I ricavi delle prenotazioni effettuate nel periodo per quel veicolo. Il totale comprende ogni veicolo; non si ferma più a 20. |
| **Fatturato per veicolo che ha generato ricavi** | I ricavi dei veicoli divisi per il numero di veicoli che hanno generato qualche ricavo nel periodo. |
| **Il più redditizio** | Il veicolo con più ricavi nel periodo. |
| **Clienti** | I clienti, conteggiati per indirizzo e-mail, con una prenotazione che genera ricavi effettuata nel periodo. |
| **Hanno noleggiato di nuovo** | La quota di quei clienti che hanno effettuato **più di una** prenotazione che genera ricavi nel periodo. |
| **Spesa media** | La spesa totale divisa per il numero di clienti. Le prenotazioni annullate non sono spesa. |
| **Nuovi clienti** | I clienti la cui **prima** prenotazione in assoluto che genera ricavi rientra nel periodo. (La 6.6.0 conteggiava anche i clienti abituali.) Un cliente può essere sia nuovo sia tra quelli che hanno noleggiato di nuovo. |
| **Gruppi per spesa** | **Spesa alta**: hanno speso 5.000 o più nel periodo; **Regolari**: hanno speso da 1.000 fino a 5.000. Gli importi sono nella tua valuta e per ora sono fissi. |

:::note Scheda Clienti
I totali, i gruppi e i conteggi dei nuovi clienti / di quelli che hanno noleggiato di nuovo comprendono ogni cliente del periodo (prima di Pro 6.7.2 solo i 100 che avevano speso di più). L'elenco mostra i primi 50.
:::

:::info Rimosso
La cifra "distribuzione regionale" era sempre vuota. Non viene più mostrata e viene rimossa dai dati del rapporto nella 7.0.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMMAGINE: PANNELLI DI REPORTISTICA E ANALISI</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Riepilogo della sezione
- Un unico controllo **Periodo** gestisce tutte le schede; la prima scheda statistica della maggior parte delle schede effettua il confronto con il periodo precedente.
- Per ricavi si intendono le prenotazioni Confermate e Completate, attribuite al giorno in cui sono state effettuate.
- I grafici hanno un riepilogo per screen reader e una versione in tabella.

## Per gli sviluppatori

La schermata è una pagina React. I suoi dati provengono da `GET /wp-json/mhm-rentiva/v1/reports` (parametri `tab`, `start_date`, `end_date`; `manage_options` obbligatorio). Il blocco `kpis` di ogni scheda contiene il valore di ogni scheda statistica e la stessa cifra per il periodo `previous` (`null` quando non c'è nulla con cui confrontare). La route non restituisce gli indirizzi e-mail dei clienti.

---

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | I conteggi prima di un sostantivo (giorni, prenotazioni, veicoli) e il messaggio sulla durata minima usano le forme singolare e plurale in ogni lingua inclusa. |
| 03.12.2026 | Pro 6.7.2 | Le cifre della scheda Clienti comprendono ogni cliente del periodo. |
| 01.12.2026 | Pro 6.7.0 | Rapporti ricostruiti: un unico controllo del periodo, confronto con il periodo precedente, grafici con versione in tabella. Documentata la definizione di ogni cifra; corretti la media giornaliera, l'occupazione media, l'ultimo giorno, il totale dei ricavi dei veicoli e i nuovi clienti. |
| 09.11.2026 | 6.3.1 | Correzione: la nota Lite / Pro ora riporta quanto è vero: la schermata Rapporti è un modulo Pro; il grafico dei ricavi e le operazioni in arrivo della bacheca sono in Lite. |
| 12.05.2026 | 4.49.0 | Correzione per dispositivi mobili dell'impilamento verticale del filtro per data (breakpoint 782px). |
| 11.05.2026 | 4.48.0 | Layout mobile a 2 colonne della griglia delle statistiche. |
| 06.05.2026 | 4.37.x | Migrazione completa a SPA React con Chart.js. Rimossi 9 file PHP/JS legacy. ReportsRestController + 5 componenti di scheda. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 27.03.2026 | 4.23.0 | Documentati la limitazione Lite/Pro (grafico dei ricavi + operazioni in arrivo), il design a griglia 2x2 del widget delle statistiche, le correzioni del fuso orario (`wp_date`), il dataset delle cancellazioni e la correzione del prefisso della chiave di cache. |
| 19.03.2026 | 4.21.2 | Pagina Rapporti aggiornata in base all'interfaccia reale con 5 schede e tutti i dettagli dei grafici. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |