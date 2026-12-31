---
title: "Risultati di ricerca"
description: "Guida all'uso e riferimento tecnico per il modulo Risultati di ricerca."
sidebar_position: 14
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Risultati di ricerca come riferimento standard, coprendo sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Risultati di ricerca

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Risultati di ricerca è progettato per gestire e presentare ai visitatori i risultati di ricerca dei **veicoli** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-search-results.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_search_results layout="grid"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi Gutenberg selezionando **"MHM Rentiva → Risultati di ricerca"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `layout` | `grid` | Controlla il comportamento **generale** del layout del modulo. |
| `show_filters` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `results_per_page` | `12` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_pagination` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_sorting` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_view_toggle` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_favorite_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_compare_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_booking_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_price` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_title` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_features` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_rating` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_badges` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `default_sort` | `price_asc` | Il primo criterio di ordinamento: `relevance`, `price_asc`, `price_desc`, `name_asc`, `name_desc` o `year_desc`. Sostituisce `order` e `orderby`, che la 6.2.0 non legge più. |
| `class` | `(empty)` | Controlla il comportamento **generale** del layout del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto 782px):** vista ottimizzata.
- **Desktop:** vista completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è usato.

## Filtri della barra laterale

### Filtro località (selezione multipla)

Dalla v4.22.1, il filtro località usa **caselle di controllo** invece dei pulsanti di opzione. Questo permette agli utenti di selezionare più località contemporaneamente. Le località selezionate vengono interrogate con una clausola SQL `IN()`.

- Selezione singola: selezionando una località vengono elencati solo i veicoli presenti in quella località.
- Selezione multipla: selezionando più località vengono mostrati i veicoli disponibili in una qualsiasi delle località selezionate.
- **Raggruppate per città:** quando le località si trovano in più di una città, il filtro elenca solo le intestazioni delle città con un conteggio, per esempio "Ankara (2)"; premendo un'intestazione si aprono le località di quella città. La città di una località selezionata è aperta al caricamento della pagina e le località senza città compaiono per ultime sotto **Altro**. Su un sito con una sola città l'elenco resta piatto.
- **Nomi lunghi:** un nome di località lungo va a capo senza schiacciare la sua casella di controllo, le località numerate di una città seguono l'ordine naturale (Filiale 2 prima di Filiale 10) e un nome di città lungo va a capo mantenendo visibili il conteggio e la freccia.

![Filtro località raggruppato per città](/img/docs/screens/sc-search-results-city-filter.webp)

*Risultati di ricerca: il filtro della località di ritiro raggruppato per città, con una città aperta*

## Schede dei veicoli e problemi con le date

- **Servizi obbligatori nel totale:** quando la pagina viene aperta con delle date (per esempio da una ricerca), ogni scheda mostra il totale per il periodo. Se hai contrassegnato alcuni servizi aggiuntivi come obbligatori, una riga sotto il totale li indica, per esempio "Servizio obbligatorio incluso: Assicurazione completa 25" (più servizi sono elencati separati da virgole con un unico importo complessivo; un servizio giornaliero viene moltiplicato per il numero di giorni). Una scheda senza date mostra il prezzo giornaliero e nessuna riga di questo tipo.
- **Prezzo giornaliero con date:** quando sono scelte le date, il prezzo giornaliero di una scheda deriva dallo stesso calcolo del totale, quindi le tariffe stagionali e del fine settimana compaiono in entrambi.
- **Riga del concessionario (Pro):** sotto il titolo di un veicolo a noleggio che appartiene a un venditore, la scheda mostra un'etichetta **Concessionario**, il nome del venditore (un link al profilo del venditore) e la valutazione, se presente. Gli sviluppatori possono stampare una propria riga in quel punto con il filtro `mhmrentiva_vehicle_card_dealer_line` (vedi [Hook e filtri](../../04-developer/core/hooks-and-filters.md)).
- **Anteprima nell'editor a blocchi:** l'anteprima dei risultati di ricerca nell'editor a blocchi non mostra più la barra di confronto.
- **Layout di prezzo e pulsante:** è la larghezza della scheda stessa a decidere il layout. In una scheda stretta (per esempio i veicoli in evidenza nella home page o una pagina dei veicoli a tre colonne) il prezzo si trova sopra il pulsante **Effettua prenotazione**; in una scheda larga (per esempio i risultati di ricerca con date) sono affiancati. Le schede della stessa riga hanno sempre lo stesso aspetto.
- **Formato numerico:** chilometraggio e cilindrata seguono la lingua della pagina: in inglese "18,500 km" e "1.6 L", in turco "18.500 km" e "1,6 L".

- **Problemi con le date:** se le date non possono essere prenotate (riconsegna prima del ritiro o un orario di ritiro già passato), la pagina lo segnala in un avviso sopra l'elenco ("La data di riconsegna deve essere successiva alla data di ritiro." o "L'orario di ritiro è già passato. Scegli una data o un orario successivi.") con un link **Modifica date**. Non indica "nessun veicolo disponibile"; per una data passata i veicoli vengono invece elencati senza date.
- **Più lingue:** su un sito Polylang o WPML la barra laterale dei filtri mostra i nomi di carburante, cambio e categoria nella lingua di ciascun visitatore. Vedi [Problemi comuni](../../06-faq/common-issues.md).
- **Date non consentite dalle tue impostazioni (dalla 6.8.0):** lo stesso avviso compare per una ricerca in giornata quando la prenotazione in giornata è disattivata e per un ritiro oltre i **Giorni di prenotazione anticipata**. I veicoli mostrano il prezzo giornaliero, senza totale, e i loro link non riportano date.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-search-results-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.
- **Query di disponibilità:** `QueryHelper::get_availability_subquery()` è protetto contro parametri di data vuoti. `strtotime('')` restituisce in PHP il timestamp di oggi invece di `false`; questo è stato corretto nella v4.22.1. Quando viene passata una data vuota, il filtro di disponibilità è disattivato.
- **Query delle località:** `QueryHelper::get_location_subquery()` accetta ID di località sia singoli (`int`) sia multipli (`array`).

## Riepilogo della sezione
- La pagina Risultati di ricerca è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Le ricerche su date che non possono essere prenotate ne indicano il motivo e mostrano i prezzi giornalieri. |
| 23.12.2026 | 6.7.0 | I veicoli equivalenti nell'ordinamento scelto mantengono un unico ordine (prima i più recenti) tra le pagine dei risultati. |
| 03.12.2026 | 6.5.2 | Filtro località raggruppato per città; i nomi lunghi vanno a capo. |
| 02.12.2026 | 6.5.1 | Il prezzo giornaliero con date usa lo stesso calcolo del totale; riga del concessionario (Pro). |
| 18.11.2026 | 6.4.0 | Riga dei servizi obbligatori, layout delle schede, avviso sui problemi con le date e nomi dei filtri multilingue. |
| 11.10.2026 | 6.2.0 | Documentati i valori di `default_sort`; sostituisce `order` / `orderby`, che la 6.2.0 non legge più. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.22.1 | Filtro località cambiato da pulsanti di opzione a caselle di controllo (selezione multipla). Query di disponibilità protetta contro date vuote. Aggiunte informazioni su QueryHelper nelle Note per sviluppatori. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
