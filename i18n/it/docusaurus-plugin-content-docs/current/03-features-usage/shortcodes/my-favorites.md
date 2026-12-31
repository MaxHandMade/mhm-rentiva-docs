---
title: "Preferiti dell'account"
description: "Guida all'uso e riferimento tecnico per il modulo Preferiti dell'account."
sidebar_position: 3
---
![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Preferiti dell'account come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Preferiti dell'account

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Preferiti dell'account è progettato per gestire e mostrare ai visitatori i preferiti dell'**account** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-my-favorites.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_my_favorites limit="12"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi Gutenberg selezionando **"MHM Rentiva → Preferiti dell'account"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `limit` | `12` | Numero massimo di elementi da mostrare. |
| `columns` | `3` | Controlla il comportamento **generale** del layout del modulo. |
| `orderby` | `date` | Controlla il comportamento **generale** dell'ordinamento del modulo. |
| `order` | `DESC` | Controlla la direzione **generale** dell'ordinamento del modulo. |
| `show_image` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_title` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_price` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_features` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_rating` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_booking_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_favorite_button` | `1` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `layout` | `grid` | Controlla il comportamento **generale** del layout del modulo. |
| `no_results_text` | `__(You have no favorite vehicles yet.` | Controlla il comportamento del **contenuto** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database vengono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Dettagli della scheda del veicolo

I preferiti usano la stessa scheda del veicolo della griglia dei veicoli. Il prezzo e il pulsante **Effettua prenotazione** si adattano alla larghezza della scheda (impilati in una scheda stretta, affiancati in una larga), mentre il chilometraggio e la cilindrata seguono la lingua della pagina ("18,500 km" in inglese, "18.500 km" in turco).

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-my-favorites-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) vengono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Preferiti dell'account è stata allineata alla struttura standard della documentazione, con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Aggiunte note sul layout della scheda e sul formato dei numeri. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_remove_button` e `show_added_date` rimossi: la versione 6.2.0 non li legge più. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
