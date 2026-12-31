---
title: "Testimonianze"
description: "Guida all'uso e riferimento tecnico per il modulo Testimonianze."
sidebar_position: 15
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Testimonianze come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Testimonianze

## Contenuti
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Testimonianze è progettato per gestire e presentare ai visitatori le recensioni di **supporto** sulla piattaforma MHM Rentiva.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_testimonials limit="apply_filters(mhmrentiva_testimonials_limit"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Testimonials"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `limit` | `apply_filters(mhmrentiva_testimonials_limit` | Numero massimo di elementi da visualizzare. |
| `rating` | `apply_filters(mhmrentiva_testimonials_rating` | Controlla il comportamento del filtro **funzionalità** del modulo. |
| `vehicle_id` | `apply_filters(mhmrentiva_testimonials_vehicle_id` | Controlla il comportamento del filtro **funzionalità** del modulo. |
| `orderby` | `apply_filters(mhmrentiva_testimonials_orderby` | Controlla il comportamento **generale** di ordinamento del modulo. |
| `order` | `apply_filters(mhmrentiva_testimonials_order` | Controlla la direzione **generale** di ordinamento del modulo. |
| `show_rating` | `apply_filters(mhmrentiva_testimonials_show_rating` | Controlla il comportamento **generale** di visualizzazione del modulo. |
| `show_date` | `apply_filters(mhmrentiva_testimonials_show_date` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_vehicle` | `apply_filters(mhmrentiva_testimonials_show_vehicle` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_customer` | `apply_filters(mhmrentiva_testimonials_show_customer` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `layout` | `apply_filters(mhmrentiva_testimonials_layout` | Controlla il comportamento **generale** del layout del modulo. |
| `columns` | `apply_filters(mhmrentiva_testimonials_columns` | Controlla il comportamento **generale** del layout del modulo. |
| `auto_rotate` | `apply_filters(mhmrentiva_testimonials_auto_rotate` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `class` | `apply_filters(mhmrentiva_testimonials_class` | Controlla il comportamento **generale** del layout del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** gli asset statici vengono accodati solo nelle pagine in cui il modulo è utilizzato.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-testimonials-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Testimonianze è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
