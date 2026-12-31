---
title: "Elenco veicoli"
description: "Guida all'uso e riferimento tecnico per il modulo Elenco veicoli."
sidebar_position: 23
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Elenco veicoli come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Elenco veicoli

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Elenco veicoli è progettato per gestire e presentare ai visitatori gli annunci dei **veicoli** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-vehicles-list.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_vehicles_list limit="12"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Elenco veicoli"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `limit` | `12` | Numero massimo di elementi da visualizzare. |
| `columns` | `1` | Controlla il comportamento **generale** del layout del modulo. |
| `orderby` | `title` | Ordinamento: `title`, `date`, `price`, `featured` o un ordinamento per valutazione. `price` esclude i veicoli senza prezzo; `featured` non ne nasconde nessuno (usa `order="DESC"` per mettere per primi i veicoli in evidenza). I veicoli equivalenti vengono elencati dal più recente. |
| `order` | `ASC` | Controlla la direzione di ordinamento **generale** del modulo. |
| `category` | `(empty)` | Controlla il comportamento del filtro per **caratteristiche** del modulo. |
| `featured` | `0` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_image` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_title` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_price` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_features` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_rating` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_booking_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_favorite_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_category` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_brand` | `0` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_description` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_compare_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `enable_lazy_load` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `enable_ajax_filtering` | `0` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `enable_infinite_scroll` | `0` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `image_size` | `medium` | Controlla il comportamento del **layout** del modulo. |
| `ids` | `(empty)` | Elenco di ID separati da virgole (es. `12,15,44`). |
| `max_features` | `5` | Controlla il comportamento del filtro per **caratteristiche** del modulo. |
| `class` | `(empty)` | Controlla il comportamento **generale** del layout del modulo. |
| `custom_css_class` | `(empty)` | Controlla il comportamento del **layout** del modulo. |
| `min_rating` | `(empty)` | Controlla il comportamento della **query** del modulo. |
| `min_reviews` | `(empty)` | Controlla il comportamento della **query** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** vista ottimizzata.
- **Desktop:** vista completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database vengono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono caricate solo nelle pagine in cui il modulo è utilizzato.

## Dettagli della scheda veicolo

- **Servizi obbligatori nel totale:** quando la pagina viene aperta con delle date (ad esempio da una ricerca), ogni scheda mostra il totale per il periodo. Se hai contrassegnato alcuni servizi aggiuntivi come obbligatori, una riga sotto il totale li elenca, ad esempio "Servizio obbligatorio incluso: Assicurazione completa 25" (più servizi vengono elencati separati da virgole con un unico importo complessivo; un servizio giornaliero viene moltiplicato per il numero di giorni). Una scheda senza date mostra il prezzo giornaliero e nessuna riga di questo tipo.
- **Prezzo giornaliero con date:** quando sono scelte le date, il prezzo giornaliero sulla scheda deriva dallo stesso calcolo del totale, quindi le tariffe stagionali e del fine settimana compaiono in entrambi.
- **Riga del venditore (Pro):** sotto il titolo di un veicolo a noleggio che appartiene a un venditore, la scheda mostra un'etichetta **Concessionario**, il nome del venditore (un link al profilo del venditore) e la valutazione, se presente. Gli sviluppatori possono stampare una propria riga in quel punto con il filtro `mhmrentiva_vehicle_card_dealer_line` (vedi [Hook e filtri](../../04-developer/core/hooks-and-filters.md)).
- **Layout di prezzo e pulsante:** è la larghezza della scheda stessa a determinare il layout. In una scheda stretta (ad esempio i veicoli in evidenza nella home page o una pagina dei veicoli a tre colonne) il prezzo si trova sopra il pulsante **Effettua prenotazione**; in una scheda larga (ad esempio i risultati di ricerca con date) sono affiancati. Le schede nella stessa riga hanno sempre lo stesso aspetto.
- **Formato dei numeri:** chilometraggio e cilindrata seguono la lingua della pagina: in inglese "18,500 km" e "1.6 L", in turco "18.500 km" e "1,6 L".

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-vehicles-list-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Elenco veicoli è stata allineata alla struttura standard della documentazione con titoli di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.12.2026 | 6.7.0 | `orderby="price"` e `"featured"` ordinano come documentato; i veicoli equivalenti mantengono un ordine unico. |
| 02.12.2026 | 6.5.1 | Il prezzo giornaliero con date usa lo stesso calcolo del totale; riga del venditore (Pro). |
| 18.11.2026 | 6.4.0 | Dettagli della scheda veicolo: riga dei servizi obbligatori, layout di prezzo/pulsante, formato dei numeri. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_availability` e `price_format` rimossi: la 6.2.0 non li legge più. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
