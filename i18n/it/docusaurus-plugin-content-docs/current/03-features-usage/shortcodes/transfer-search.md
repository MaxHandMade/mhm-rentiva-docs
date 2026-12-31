---
title: "Modulo di ricerca transfer"
description: "Guida all'uso e riferimento tecnico per il modulo Transfer Search Form."
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive il modulo Transfer Search Form come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Modulo di ricerca transfer

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo di ricerca transfer è la barra di ricerca che i visitatori usano per cercare un **transfer**. Scelgono dove inizia e dove finisce il transfer, quando, e quante persone e bagagli ci sono, e la pagina dei [risultati](./transfer-results.md) mostra i veicoli in grado di effettuarlo.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode qui sotto:

```shortcode
[rentiva_transfer_search]
```

Puoi anche inserirlo visivamente dall'editor a blocchi Gutenberg selezionando **"MHM Rentiva → Transfer Search Form"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `button_text` | vuoto | Testo del pulsante di ricerca. Se vuoto, mostra "Cerca transfer". |
| `show_pickup` | `1` | `0` nasconde il campo **Da**. |
| `show_dropoff` | `1` | `0` nasconde il campo **Punto di arrivo**. |

## Cosa contiene la barra

- **Da** e **Punto di arrivo:** elenchi delle località disponibili per i transfer. Un pulsante tra i due li scambia. Non è possibile scegliere lo stesso luogo per entrambi, né una coppia senza un percorso che li colleghi.
- **Data** e **Ora.**
- **Passeggeri e bagagli:** un unico pulsante che mostra un breve riepilogo, ad esempio "2 passeggeri · 1 bagaglio". Apre i contatori per **Adulti** (dai 12 anni in su, almeno 1), **Bambini** (fino a 11 anni), **Bagagli grandi** e **Bagagli piccoli**, con **Fatto** per chiuderlo.
- **Cerca transfer:** apre la pagina dei risultati.

Un link dalla sezione dei [percorsi più richiesti](./popular-routes.md) apre la barra con **Da** e **Punto di arrivo** già selezionati (i parametri di query `origin_id` e `destination_id`).

## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Note per sviluppatori

- **Struttura HTML:** la barra è racchiusa in un elemento con la classe `.rvs-transfer-search`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) vengono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La barra di ricerca accetta un percorso, una data, un orario e un unico controllo combinato per passeggeri e bagagli.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Barra di ricerca ridisegnata: pulsante di scambio e un unico controllo per passeggeri e bagagli; parametri elencati. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
