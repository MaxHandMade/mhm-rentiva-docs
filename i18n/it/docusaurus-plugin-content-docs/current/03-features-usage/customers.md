---
id: customers
title: "Gestione clienti"
sidebar_label: "Clienti"
sidebar_position: 10
slug: /features-usage/customers
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info React SPA (dalla v4.39.0)
Nella v4.39.0 la pagina Clienti è stata completamente migrata a una **React SPA** basata sulla REST API. I file legacy `CustomersListTable.php`, `CustomersListPage.php`, `customers.js` e i relativi file CSS sono stati eliminati. Ora la pagina si carica all'istante con ricerca in tempo reale, colonne ordinabili, un pannello dei dettagli a scorrimento ed eliminazione in blocco, il tutto senza ricaricare la pagina.
:::

La gestione clienti è la sezione centrale per costruire una clientela fedele e tenere traccia dello storico delle prenotazioni. Accedi all'intero database clienti da **MHM Rentiva > Clienti**.

---

## 📊 Analisi clienti (metriche principali)

Nella parte superiore della pagina, quattro schede mostrano la crescita e l'attività della tua base clienti:

:::info Nessun limite di clienti
La versione Lite non ha limiti sul numero di clienti, quindi in questa schermata non compare alcun avviso di limite.
:::

- **Clienti totali:** il numero di tutti i clienti presenti nel sistema.
- **Nuovi questo mese:** il numero di clienti che si sono registrati negli ultimi 30 giorni.
- **Clienti attivi:** i clienti con una prenotazione negli ultimi 90 giorni.
- **Spesa media:** l'importo medio speso per cliente.

---

![Elenco clienti con schede di riepilogo](/img/docs/screens/customers.webp)

---

## 👥 Elenco clienti e riepilogo finanziario

La tabella dei clienti ti permette di misurare il valore (LTV - Lifetime Value) che ogni utente porta alla tua attività:

Le colonne sono **Cliente** (nome ed email), **Telefono**, **Prenotazioni**, **Totale speso** e **Stato** (VIP, Nuovo o Attivo). Usa il filtro **Tutti / Attivi / Nuovi / VIP** sopra la tabella per restringere l'elenco.

Su un telefono la pagina si adatta allo schermo e la tabella scorre orizzontalmente all'interno del proprio riquadro, così ogni colonna resta raggiungibile.

- **Prenotazioni:** numero totale di transazioni di noleggio/transfer completate dal cliente.
- **Totale speso:** ricavo totale generato da tutte le transazioni del cliente (con simbolo della valuta).

---

## ➕ Aggiungere un nuovo cliente

La schermata di registrazione manuale dei clienti è ottimizzata per la rapidità operativa. Fai clic su **"Aggiungi cliente"** per aprire la schermata **Aggiungi nuovo cliente** (un link **Tutti i clienti** in alto ti riporta all'elenco) e inserisci i seguenti dati:

- **Nome del cliente:** (obbligatorio)
- **Email:** (obbligatorio) — l'identificativo univoco nel sistema.
- **Telefono:** per le comunicazioni.
- **Indirizzo:** informazioni di base sull'indirizzo per la fatturazione o l'identificazione del punto di consegna.

---

## 🖱️ Pannello a scorrimento dei dettagli cliente (v4.39.0+)

Fai clic su una riga qualsiasi della tabella clienti per aprire un **pannello dei dettagli a scorrimento** senza ricaricare la pagina:

- **Nome, email, telefono, indirizzo**
- **Data di registrazione**
- **Prenotazioni totali** e **Totale speso**
- Date della **prima / ultima prenotazione**
- Link rapidi: **Modifica cliente**, **Visualizza prenotazioni**

Le schermate complete del cliente (**Dettagli cliente**, **Modifica cliente** e **Aggiungi nuovo cliente**) iniziano con un link per tornare indietro: **Tutti i clienti** nelle schermate dei dettagli e di aggiunta, **Torna ai dettagli del cliente** nella schermata di modifica.

Premi **Esc** o fai clic all'esterno del pannello per chiuderlo.

Il nome del cliente in una riga apre lo stesso pannello anche da tastiera: selezionalo con **Tab** e premi **Invio** (dalla 6.6.1).

---

## 🔍 Ricerca in tempo reale e ordinamento delle colonne (v4.39.0+)

- **Ricerca in tempo reale:** debounce di 300 ms, senza ricaricare la pagina.
- **Colonne ordinabili:** **Cliente**, **Prenotazioni** e **Totale speso**. Usa il pulsante nell'intestazione della colonna: il primo clic ordina dal valore più grande (decrescente), un secondo clic sulla stessa colonna inverte l'ordine. La colonna ordinata viene annunciata agli screen reader.
- **Seleziona tutto:** la casella di selezione totale mostra un segno a trattino (stato misto) quando sono selezionate solo alcune righe, e le righe selezionate vengono evidenziate in azzurro chiaro. Cambiando l'ordinamento la selezione viene annullata.
- **Eliminazione in blocco:** seleziona le righe tramite le caselle di controllo e fai clic su "Elimina selezionati". Una richiesta di conferma del browser impedisce le eliminazioni accidentali.
- **Esportazione CSV:** scarica tutti i clienti (a pagine) o solo gli ID selezionati. L'azione viene elaborata lato server tramite admin-post.php. **Prenotazioni** e **Totale speso** vengono scritti come numeri, così un foglio di calcolo può sommarli. Qualsiasi testo che un foglio di calcolo potrebbe eseguire come formula (inizia con =, +, - o @, anche dopo caratteri invisibili, segni a larghezza piena, oppure dopo un ;, ,, tabulazione, | o a capo all'interno della cella) riceve un ' davanti, così viene aperto come testo semplice. Per questo un apice può comparire all'interno di una cella, ad esempio in un elenco di numeri di telefono.


---

## Componenti React (v4.39.0+)

| Componente | Scopo |
| :--- | :--- |
| `StatsCards` | Quattro schede KPI con gradiente in cima alla pagina |
| `SearchBar` | Campo di ricerca in tempo reale con debounce |
| `FilterBar` | Controlli di filtro per stato / segmento |
| `CustomerTable` | Tabella ordinabile e paginata |
| `CustomerPanel` | Pannello dei dettagli a scorrimento |
| `Pagination` | Controlli di navigazione tra le pagine |

**Endpoint REST:**
- `GET /wp-json/mhm-rentiva/v1/customers` — paginazione, ricerca, ordinamento
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — dettaglio
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — eliminazione in blocco

Tutti gli endpoint richiedono la capability `manage_options`.

---

### Riepilogo della sezione
- Monitora la crescita dei clienti con le **schede di analisi**.
- Individua i tuoi clienti VIP con la colonna **Totale speso**.
- Visualizza subito i dettagli del cliente con il **pannello a scorrimento** (senza ricaricare la pagina).
- Associa tutte le prenotazioni ai clienti tramite il **database centrale**.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Le righe dei clienti aprono il pannello dei dettagli da tastiera. |
| 01.12.2026 | 6.5.0 | Il CSV dei clienti neutralizza le formule dopo separatori e a capo, con caratteri iniziali invisibili e segni a larghezza piena; Prenotazioni e Totale speso restano numeri. Le schermate di dettaglio, modifica e aggiunta hanno un link per tornare indietro. Su un telefono la tabella Clienti scorre all'interno del proprio riquadro. |
| 18.11.2026 | 6.4.0 | Documentati l'ordinamento della tabella Clienti dall'intestazione di colonna con annuncio per screen reader, il segno misto della selezione totale e le righe selezionate evidenziate; schede, colonne e filtro corretti in base alla schermata attuale. |
| 09.11.2026 | 6.3.1 | Correzione: il riquadro "avviso di limite Lite" è stato rimosso. La versione Lite non ha limiti di clienti e non mostra alcun avviso di limite. |
| 11.05.2026 | 4.39.0 | Migrazione completa a React SPA. Ricerca in tempo reale, colonne ordinabili, pannello a scorrimento, eliminazione in blocco, esportazione CSV. Rimossi la tabella elenco PHP legacy e jQuery. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 27.03.2026 | 4.23.0 | Documentata la posizione dell'avviso Lite (sotto le schede KPI). |
| 19.03.2026 | 4.21.2 | Elenco clienti, schede di analisi e modulo di registrazione aggiornati in base all'interfaccia reale. |
| 26.02.2026 | 4.21.0 | Versione iniziale creata. |
