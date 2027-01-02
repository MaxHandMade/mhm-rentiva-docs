---
id: locations
title: "Gestione delle località"
sidebar_label: "Gestione località"
sidebar_position: 7
slug: /features-usage/locations
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La schermata Località è il punto in cui definisci i luoghi (aeroporto, hotel, centro città e così via) da cui opera il tuo servizio di noleggio veicoli e di transfer, e i percorsi transfer tra di essi. Aprila da **MHM Rentiva > Località**.

La schermata ha due schede: **Località** e **Percorsi**. Questa pagina tratta la scheda Località. La scheda Percorsi è descritta in [Percorsi transfer](./transfer-routes.md).

:::note Aggiornamento
La voce di menu separata **Percorsi transfer** non esiste più. Un vecchio segnalibro o link a essa apre la scheda **Percorsi** di questa schermata.
:::

---

## 📍 La scheda Località

Sopra l'elenco si trovano tre riquadri: il numero di località (con quante sono aperte al noleggio e quante ai transfer), il numero di percorsi e la data dell'ultima prenotazione di transfer.

Nell'elenco puoi cercare per nome e filtrare per tipo, città e servizio (Noleggio o Transfer). Ogni riga mostra la città della località, il tipo, i servizi per cui è aperta, il numero di percorsi che iniziano o terminano lì e il suo ordine. Seleziona il numero di percorsi per aprire la scheda Percorsi filtrata su quella località.

---

## ➕ Aggiungere o modificare una località

Usa il modulo accanto all'elenco (su un telefono viene spostato sopra l'elenco). Contiene questi campi:

- **Nome:** Ciò che vede il cliente, ad esempio "Aeroporto di Dalaman".
- **Città:** Scegli la città dall'elenco. I venditori vedono solo le località e i percorsi della propria città.
- **Tipo:** Aeroporto, Hotel, Porto / Crociera, Stazione ferroviaria / degli autobus, Centro città, Ospedale / Clinica, oppure uno dei tuoi tipi personalizzati (vedi [Impostazioni transfer](../02-core-configuration/transfer-settings.md)). Un transfer che parte da una località di tipo **Aeroporto** ottiene le funzionalità di [ritiro in aeroporto](./vip-transfer.md#airport-pickup).
- **Ordine:** I numeri più bassi vengono mostrati per primi negli elenchi.
- **Dove viene mostrata:** Spunta **Ricerche di noleggio auto** se il luogo può essere un punto di ritiro e riconsegna per i noleggi, e **Ricerche di trasferimento** se può essere la partenza o l'arrivo di un percorso transfer. Una località con il transfer disattivato non può essere usata in un nuovo percorso. Un percorso che la usa già resta, viene contrassegnato con "Località chiusa ai trasferimenti" e non compare più nelle ricerche.
- **Informazioni per i visitatori (facoltativo)** (da Pro 6.10.0): **Indirizzo**, **Telefono**, **Orari di apertura** e **Posizione sulla mappa**. Per la posizione, fai clic con il tasto destro sul luogo in una mappa, copia i due numeri e incollali. Un tema che lo supporta mostra queste informazioni ai visitatori.

Una nuova località non compare nelle ricerche di transfer finché non la colleghi a un percorso.

---

![Scheda Località](/img/docs/screens/locations-tab.webp)

*Località > scheda Località: riquadri, filtri, elenco delle località e modulo*

---

## 🗑️ Eliminare una località

Una località ancora in uso non può essere eliminata: il suo pulsante **Elimina** è disattivato e anche il server rifiuta la richiesta. Una località è in uso quando uno qualsiasi di questi elementi fa riferimento a essa:

- un percorso (come partenza o arrivo),
- la località di noleggio di un veicolo,
- le località di transfer di un veicolo,
- la località di un venditore,
- una prenotazione di transfer, comprese quelle passate,
- l'impostazione della località di noleggio predefinita.

Se un'eliminazione viene rifiutata, il messaggio indica cosa usa la località. Se il luogo non ti serve più, disattiva invece **Ricerche di noleggio auto** e **Ricerche di trasferimento** per quella località.

---

## 🚘 Assegnazione dei veicoli

Un veicolo è legato a una località tramite la sua località di noleggio. Quando un cliente sceglie una località, vengono elencati solo i veicoli che la servono.

---

## 🗺️ Collegamento con i transfer

Le località sono i punti di partenza e di arrivo dei percorsi VIP Transfer. Un percorso non può essere creato finché i suoi luoghi non esistono qui e non sono aperti ai transfer.

### Gerarchia città → punto

Ogni località ha una **città**. Questo mantiene i venditori nella propria zona:
- **Amministratore:** Vede e modifica tutte le località e tutti i percorsi.
- **Venditore:** Vede solo le località della propria città. Il modulo di inserimento dei veicoli elenca solo le località e i percorsi di quella città.
- **Ricerca:** La ricerca basata sui percorsi mostra al cliente solo i veicoli attivi della città pertinente.

---

### Riepilogo della sezione
- **Definisci i tuoi punti** nella scheda Località, poi collegali con i percorsi nella scheda Percorsi.
- **Dove viene mostrata** stabilisce se un luogo è usato per i noleggi, per i transfer o per entrambi.
- **Una località in uso non può essere eliminata;** disattivala invece.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Indirizzo, telefono, orari di apertura e posizione sulla mappa per i visitatori. |
| 01.12.2026 | Pro 6.7.0 | Località e Percorsi sono un'unica schermata con due schede; una località in uso non può essere eliminata; rimossi da questa pagina i campi che il modulo non ha. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 26.03.2026 | 4.23.0 | Aggiunta la documentazione del campo Città e della gerarchia Città→Punto. |
| 19.03.2026 | 4.21.2 | Creata la guida all'uso della gestione delle località. |
