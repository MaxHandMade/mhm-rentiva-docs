---
title: "Invio dei veicoli da parte dei venditori"
description: "Guida all'uso e riferimento tecnico del modulo Invio veicoli dei venditori."
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Invio veicoli dei venditori come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Invio veicoli dei venditori

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Invio veicoli dei venditori è progettato per gestire e presentare ai visitatori della piattaforma MHM Rentiva i processi di invio dei veicoli da parte dei **venditori**.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_vehicle_submit]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Vendor Vehicle Submission"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| - | - | Questo shortcode non accetta parametri. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

### 🚗 Selezione di luoghi e percorsi transfer (v4.23.0)

Dalla v4.23.0 il modulo di invio del veicolo include campi specifici per il modulo transfer.

#### Selezione dei luoghi filtrata per città
I luoghi di transfer vengono filtrati automaticamente in base al meta valore `_vendor_city` del venditore. La query avviene tramite `LocationProvider::get_by_city()`. I venditori possono vedere e selezionare solo i luoghi appartenenti alla propria città.

- **Meta key:** `_mhmrentiva_transfer_locations` (array)
- **Meta key:** `_mhmrentiva_transfer_routes` (array)

#### Inserimento del prezzo per percorso
Per ogni percorso selezionato, il venditore può inserire il proprio prezzo entro l'intervallo `min_price` / `max_price` impostato dall'amministratore. I prezzi fuori dall'intervallo vengono rifiutati.

- **Meta key:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Fallback:** se il venditore non ha impostato alcun prezzo, viene usato il valore `base_price` del percorso.

#### Capacità di passeggeri e bagagli
- **Capacità passeggeri:** numero massimo di passeggeri che il veicolo può trasportare.
- **Bagagli grandi:** capacità massima di valigie grandi.
- **Bagagli piccoli:** capacità massima di borse piccole/bagagli a mano.

#### Caricamento del documento del veicolo (carta di circolazione)
Il venditore può caricare la carta di circolazione del veicolo tramite il modulo. Il documento viene esaminato dall'amministratore per la verifica.

### 🖥️ Nel pannello del venditore (6.7.0)

**+ Nuovo annuncio** nel pannello del venditore apre questo modulo all'interno del pannello ([Gestione venditori](/docs/vendor/vendor-management#vendor-panel)). Sezioni: **Dettagli del veicolo**, **Descrizione breve**, **Prezzo e dettagli tecnici**, **Tipo di servizio**, **Caratteristiche e dotazioni del veicolo** e **Documenti e foto**.

- **Città:** proviene da **Il mio profilo** del venditore ed è di sola lettura (un link porta al profilo). Anche il server limita città, luogo e percorso a quella città.
- **Luogo di ritiro:** viene richiesto quando il venditore ha luoghi di noleggio tra cui scegliere; i veicoli solo transfer non lo prevedono. Colore e chilometraggio sono facoltativi. **Cilindrata (L)** non viene richiesta per un veicolo elettrico.
- **Foto:** si accumulano man mano che il venditore le aggiunge; la prima è l'immagine principale, ognuna può essere rimossa e un contatore mostra quante ne sono state caricate (tra il minimo e il massimo impostati in **Impostazioni > Marketplace dei venditori**; 4 e 8 per impostazione predefinita).
- **Documenti:** la **Carta di circolazione** e l'**Assicurazione del veicolo** sono visibili solo all'amministratore del sito.
- **Dopo l'invio:** se è prevista una tariffa per l'annuncio, il venditore viene indirizzato alla pagina di pagamento e l'annuncio passa in revisione una volta pagato; altrimenti passa subito in revisione. Una volta approvato, resta online per la durata dell'annuncio. **Vai ai miei annunci** riporta al pannello.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-vehicle-submit-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.
- **Campi transfer:** vengono mostrati/nascosti tramite un toggle JS quando il tipo di servizio è impostato su "Transfer" o "Entrambi".

## Riepilogo della sezione
- Il modulo Invio veicoli dei venditori include, oltre alle informazioni di base del veicolo, la selezione di luoghi/percorsi transfer, i prezzi per percorso e i campi di capacità.
- Il filtro per città garantisce che i venditori possano vedere solo i luoghi della propria zona.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentato il modulo all'interno del pannello del venditore. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.23.0 | Documentati la selezione di luoghi/percorsi transfer filtrata per città, i prezzi per percorso, i campi di capacità e il caricamento della carta di circolazione. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto il segnaposto per l'immagine. |
