---
title: "Ricerca unificata"
description: "Guida all'uso e riferimento tecnico per il modulo Ricerca unificata."
sidebar_position: 18
---
![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Ricerca unificata come riferimento standard, coprendone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Ricerca unificata

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Ricerca unificata è progettato per gestire e presentare ai visitatori i processi di ricerca dei **veicoli** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-unified-search.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_unified_search default_tab="default"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Unified Search"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `default_tab` | `default` | Controlla il comportamento del **flusso di lavoro** del modulo. |
| `default_tab_alias` | `defaultTab` | Controlla il comportamento del filtro delle **funzionalità** del modulo. |
| `show_rental_tab` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_transfer_tab` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_location_select` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_time_select` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_date_picker` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_dropoff_location` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_pax` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_luggage` | `default` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `service_type` | `both` | Controlla il comportamento del filtro delle **funzionalità** del modulo. |
| `redirect_page` | `default` | Controlla il comportamento del **flusso di lavoro** del modulo. |
| `search_layout` | `horizontal` | `horizontal` o `vertical` (impila i campi). Sostituisce `layout`, che la 6.2.0 non legge più. |
| `style` | `glass` | Controlla il comportamento del **layout** del modulo. |
| `location_required` | `0` | Controlla se la selezione della località è obbligatoria. `1` (obbligatoria) o `0` (facoltativa). |
| `class` | `(empty)` | Controlla il comportamento del layout **generale** del modulo. |

### Comportamento dei campi obbligatori

Il comportamento dei campi obbligatori nel modulo di ricerca varia in base alla scheda:

- **Scheda Noleggio:** l'obbligatorietà dei campi è condizionale e dipende dall'impostazione globale `mhmrentiva_fields_required`. Il valore predefinito è `0` (non obbligatori).
- **Giorni di noleggio:** la barra di ricerca si apre sui **Giorni di noleggio predefiniti** definiti nelle impostazioni di prenotazione (mai al di sotto del noleggio minimo) invece che su 3 giorni fissi. La scheda di prenotazione della pagina del veicolo si adegua di conseguenza.
- **Scheda Transfer:** i campi del transfer (`origin_id`, `destination_id`, `date`, `luggage_count`, `luggage_large`) sono sempre obbligatori (`required` impostato nel codice). Poiché il transfer è un servizio basato su un percorso, questi campi non possono essere lasciati vuoti.

:::tip Gestione delle impostazioni
Il valore `mhmrentiva_fields_required` può essere modificato da **MHM Rentiva > Impostazioni**. Questa impostazione influisce solo sulla scheda noleggio; nella scheda transfer i campi sono sempre obbligatori.
:::

## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Località di ritiro

L'elenco delle località di ritiro è raggruppato in base alla città di ciascuna località. Le località senza città finiscono sotto **Altro**. Se in questo modo rimane un solo gruppo, l'elenco resta piatto.

## Date non prenotabili

Se un visitatore sceglie una data di riconsegna precedente al ritiro, oppure un orario di ritiro già passato, la pagina dei risultati spiega il problema e offre **Modifica date** invece di indicare che non ci sono veicoli disponibili.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-unified-search-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Ricerca unificata è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 15.12.2026 | 6.6.2 | Le località di ritiro sono raggruppate per città. |
| 02.12.2026 | 6.5.1 | La barra di ricerca si apre sui Giorni di noleggio predefiniti. |
| 18.11.2026 | 6.4.0 | Aggiunta una nota sulle date non prenotabili. |
| 11.10.2026 | 6.2.0 | `filter_categories` e `layout` rimossi: la 6.2.0 non li legge più. Usa `search_layout="vertical"` al posto di `layout`. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.22.1 | Aggiunto il parametro `location_required`. Documentato il comportamento dei campi obbligatori (fields_required): per il noleggio è condizionale, per il transfer i campi sono sempre obbligatori. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
