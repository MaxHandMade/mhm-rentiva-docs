---
title: "Confronto veicoli"
description: "Guida all'uso e riferimento tecnico per il modulo Confronto veicoli."
sidebar_position: 19
---
![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Confronto veicoli come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Confronto veicoli

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Confronto veicoli è progettato per gestire e presentare ai visitatori i processi di confronto dei **veicoli** sulla piattaforma MHM Rentiva.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a una pagina o a un articolo, usa lo shortcode seguente:

```shortcode
[rentiva_vehicle_comparison vehicle_ids=""]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Confronto veicoli"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `vehicle_ids` | `(empty)` | Controlla il comportamento del filtro delle **caratteristiche** del modulo. |
| `max_vehicles` | `4` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_add_vehicle` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_remove_buttons` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_prices` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_images` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_booking_buttons` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `layout` | `table` | Controlla il comportamento del layout **generale** del modulo. |
| `title` | `(empty)` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `manual_add` | `0` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `class` | `(empty)` | Controlla il comportamento del layout **generale** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui è usato il modulo.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-vehicle-comparison-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Confronto veicoli è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 11.10.2026 | 6.2.0 | `show_features` rimosso: la 6.2.0 non lo legge più. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto il segnaposto per l'immagine. |
