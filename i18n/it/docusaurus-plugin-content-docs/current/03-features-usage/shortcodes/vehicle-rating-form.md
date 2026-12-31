---
title: "Modulo di valutazione del veicolo"
description: "Guida all'uso e riferimento tecnico per il modulo Vehicle Rating Form."
sidebar_position: 21
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Vehicle Rating Form come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Modulo di valutazione del veicolo

## Contenuti
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Vehicle Rating Form è progettato per gestire e presentare ai visitatori i moduli di recensione di **supporto** sulla piattaforma MHM Rentiva.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_vehicle_rating_form vehicle_id=""]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Vehicle Rating Form"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controlla il comportamento del filtro **funzionalità** del modulo. |
| `show_rating_display` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_form` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_ratings_list` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `class` | `(empty)` | Controlla il comportamento del layout **generale** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-vehicle-rating-form-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Vehicle Rating Form è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
