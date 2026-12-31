---
title: "Veicoli in evidenza"
description: "Guida all'uso e riferimento tecnico per il modulo Veicoli in evidenza."
sidebar_position: 12
---
![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Veicoli in evidenza come riferimento standard, coprendo sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Veicoli in evidenza

## Contenuti
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Veicoli in evidenza è progettato per gestire e presentare ai visitatori gli annunci dei **veicoli** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-featured-vehicles.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_featured_vehicles limit="6"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Featured Vehicles"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `ids` | `(empty)` | Elenco di ID separati da virgole (ad es. `12,15,44`). |
| `category` | `(empty)` | Controlla il comportamento del filtro **funzionalità** del modulo. |
| `limit` | `6` | Numero massimo di elementi da visualizzare. |
| `layout` | `grid` | Controlla il comportamento **generale** del layout del modulo. |
| `columns` | `3` | Controlla il comportamento **generale** del layout del modulo. |
| `autoplay` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `interval` | `5000` | Controlla il comportamento del **layout** del modulo. |
| `orderby` | `date` | Controlla il comportamento **generale** dell'ordinamento del modulo. |
| `order` | `DESC` | Controlla la direzione **generale** dell'ordinamento del modulo. |
| `show_price` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_rating` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_category` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_booking_button` | `1` | Mostra il pulsante di prenotazione su ogni scheda. `1` (attivo) o `0` (disattivo). Sostituisce `show_book_button`, che la 6.2.0 non legge più. |
| `show_features` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `max_features` | `5` | Controlla il comportamento del filtro **funzionalità** del modulo. |
| `show_brand` | `0` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_compare_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_favorite_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `image_size` | `medium_large` | Controlla il comportamento del **layout** del modulo. |
| `filter_brands` | `(empty)` | Controlla il comportamento della query dei **dati** del modulo. |
| `filter_categories` | `(empty)` | Controlla il comportamento del filtro **funzionalità** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono caricate solo nelle pagine in cui il modulo è utilizzato.

## Dettagli della scheda del veicolo

- **Servizi obbligatori nel totale:** quando la pagina viene aperta con delle date (ad esempio da una ricerca), ogni scheda mostra il totale per il periodo. Se hai contrassegnato alcuni servizi aggiuntivi come obbligatori, una riga sotto il totale li indica, ad esempio "Servizio obbligatorio incluso: Assicurazione completa 25" (più servizi sono elencati separati da virgole con un unico importo complessivo; un servizio giornaliero viene moltiplicato per il numero di giorni). Una scheda senza date mostra il prezzo giornaliero e nessuna riga di questo tipo.
- **Prezzo giornaliero con date:** quando sono scelte le date, il prezzo giornaliero su una scheda deriva dallo stesso calcolo del totale, quindi le tariffe stagionali e del fine settimana compaiono in entrambi.
- **Riga del concessionario (Pro):** sotto il titolo di un veicolo a noleggio che appartiene a un venditore, la scheda mostra un'etichetta **Concessionario**, il nome del venditore (un link al profilo del venditore) e la valutazione, se presente. Gli sviluppatori possono stampare una propria riga in quel punto con il filtro `mhmrentiva_vehicle_card_dealer_line` (vedi [Hook e filtri](../../04-developer/core/hooks-and-filters.md)).
- **Layout di prezzo e pulsante:** è la larghezza della scheda stessa a decidere il layout. In una scheda stretta (ad esempio i veicoli in evidenza nella home page o una pagina dei veicoli a tre colonne) il prezzo si trova sopra il pulsante **Effettua prenotazione**; in una scheda larga (ad esempio i risultati di ricerca con date) sono affiancati. Le schede nella stessa riga hanno sempre lo stesso aspetto.
- **Formato dei numeri:** chilometraggio e cilindrata seguono la lingua della pagina: in inglese "18,500 km" e "1.6 L", in turco "18.500 km" e "1,6 L".
- **Colonne:** `columns` è il numero massimo di schede che lo slider mostra contemporaneamente. Lo slider misura la propria larghezza, quindi un'area di contenuto stretta mostra meno schede (ognuna larga almeno 240 px).

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-featured-vehicles-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Veicoli in evidenza è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Il numero di schede segue la larghezza dello slider; `columns` è il massimo. |
| 02.12.2026 | 6.5.1 | Il prezzo giornaliero con date usa lo stesso calcolo del totale; riga del concessionario (Pro). |
| 18.11.2026 | 6.4.0 | Dettagli della scheda del veicolo: riga dei servizi obbligatori, layout di prezzo/pulsante, formato dei numeri. |
| 11.10.2026 | 6.2.0 | `title`, `show_book_button`, `show_availability`, `show_badges` e `price_format` rimossi: la 6.2.0 non li legge più. `show_booking_button` documentato (sostituisce `show_book_button`). |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
