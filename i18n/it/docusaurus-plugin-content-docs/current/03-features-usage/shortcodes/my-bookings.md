---
title: "Prenotazioni dell'account"
description: "Guida all'uso e riferimento tecnico per il modulo Prenotazioni dell'account."
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Prenotazioni dell'account come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Prenotazioni dell'account

## Contenuti
- Utilizzo
- Funzionalità
- Note per gli sviluppatori

Il modulo Prenotazioni dell'account è progettato per gestire e presentare ai visitatori i processi di prenotazione dell'**account** sulla piattaforma MHM Rentiva.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_my_bookings limit="10"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Account Bookings"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `limit` | `10` | Numero massimo di elementi da visualizzare. |
| `status` | `(empty)` | Controlla il comportamento del **flusso di lavoro** del modulo. |
| `order` | `DESC` | Controlla la direzione di ordinamento **generale** del modulo. |
| `hide_nav` | `false` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |

Le opzioni **Nascondi navigazione** e **Mostra immagine del veicolo** non sono più disponibili negli editor. Con WooCommerce attivo (MHM Rentiva lo richiede) non hanno mai avuto effetto, quindi le pagine che le contengono ancora vengono visualizzate allo stesso modo.


## La pagina Il mio account {#my-account-page}

Le schermate di prenotazioni, preferiti, pagamenti e messaggi si trovano all'interno della pagina **Il mio account** di WooCommerce. Il menu è una **singola riga di schede sopra il contenuto**. Le schede che non entrano nella larghezza della pagina finiscono in un menu **Altro** e su smartphone la riga scorre lateralmente. Una scheda mostra un conteggio quando c'è qualcosa da contare, ad esempio "Le mie prenotazioni (2)" per le prenotazioni imminenti.

### Dettaglio della prenotazione

Apri una prenotazione per vederne il veicolo, le date, gli importi e la cronologia.

Gli ordini di pagamento residuo compaiono nella cronologia come **Saldo pagato** (dalla 6.6.1).

- **Ritiro** e **Riconsegna** mostrano la data e l'ora, con il luogo sotto ciascuna.
- Per una prenotazione di **transfer** la seconda riga riporta **Arrivo**: la riga del ritiro mostra il punto di partenza e la riga dell'arrivo mostra la destinazione, e la cronologia usa gli stessi due luoghi. Il riepilogo stampabile mostra **Percorso** (origine → destinazione). Un noleggio continua a mostrare il luogo del veicolo.
- Quando la prenotazione ha un importo residuo, un pulsante **Paga importo residuo** apre un pagamento per tale importo. Se l'importo residuo viene pagato online, la prenotazione mostra anche entro quando pagare e cosa succede se non viene pagato (vedi [Pagamento residuo](../../02-core-configuration/payments.md#remaining-payment)). Per una prenotazione di questo tipo non è disponibile il caricamento della ricevuta.
- Quando l'importo residuo viene pagato al ritiro e l'acconto non è ancora stato incassato, **Paga importo residuo** non viene mostrato. La prenotazione riporta "Il tuo acconto non è ancora stato ricevuto. Ti contatteremo per il pagamento."
- Una ricevuta di pagamento del bonifico bancario può essere un file JPG, PNG o PDF fino a 5 MB (o fino al limite di caricamento del server, se inferiore).

![Dettaglio della prenotazione in Il mio account](/img/docs/screens/account-booking-remaining.webp)

*Il mio account > dettaglio di una prenotazione con acconto il cui saldo viene pagato online*

## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono caricate solo nelle pagine in cui il modulo è utilizzato.

## Note per gli sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-my-bookings-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Prenotazioni dell'account è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 15.12.2026 | 6.6.1 | Gli ordini di pagamento residuo compaiono come **Saldo pagato** nella cronologia della prenotazione. |
| 03.12.2026 | 6.5.2 | Nessun Paga importo residuo prima che l'acconto sia stato incassato; limite di dimensione della ricevuta. |
| 02.12.2026 | 6.5.1 | Nascondi navigazione e Mostra immagine del veicolo rimossi dagli editor (nessun effetto). |
| 01.12.2026 | 6.5.0 | Menu Il mio account come riga di schede con un menu Altro; origine e destinazione del transfer nel dettaglio della prenotazione; righe del pagamento residuo. |
| 11.10.2026 | 6.2.0 | `orderby` rimosso: la 6.2.0 non lo legge più. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
