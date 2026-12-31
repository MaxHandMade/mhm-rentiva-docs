---
title: "Risultati transfer"
description: "Guida all'uso e riferimento tecnico per il modulo Risultati transfer."
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive il modulo Risultati transfer come riferimento standard, coprendo sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Risultati transfer

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Risultati transfer elenca i veicoli che possono effettuare il transfer cercato da un visitatore con il [modulo di ricerca](./transfer-search.md).

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode qui sotto:

```shortcode
[rentiva_transfer_results]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Transfer Results"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `layout` | `list` | `list` mostra una scheda larga per riga, `grid` ne mostra diverse. I visitatori possono passare da una all'altra con i pulsanti **Elenco** e **Griglia**. |
| `columns` | `2` | Schede per riga nella vista a griglia (da 1 a 4). |
| `order` | `asc` | `asc` elenca prima i più economici, `desc` prima i più costosi. La pagina si apre in questo ordine e non viene riordinata al caricamento. |
| `show_price` | `1` | Prezzo su ogni scheda. |
| `show_booking_button` | `1` | Il pulsante **Seleziona**. |
| `show_passenger_count` | `1` | "Fino a N passeggeri" su ogni scheda. |
| `show_luggage_info` | `1` | La capienza bagagli su ogni scheda. |
| `show_route_info` | `1` | La distanza su ogni scheda. |
| `show_vehicle_details` | `1` | La durata su ogni scheda. |
| `show_favorite_button`, `show_compare_button` | `1` | I pulsanti preferiti e confronta. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | Il percorso, la data e l'ora, e le persone e i bagagli nel riepilogo della ricerca. |

## Cosa mostra la pagina

- **La tua ricerca:** Il percorso, la data e l'ora, e il numero di persone e bagagli, con un link **Modifica ricerca** che riporta al modulo di ricerca.
- **Tipo di veicolo:** Una riga di filtri (**Tutto** e ciascun tipo di veicolo), con il numero di veicoli disponibili sul percorso.
- **Ordinamento:** **Prezzo: crescente**, **Prezzo: decrescente** o **Capienza: prima la più grande**.
- **Elenco o griglia:** Ogni veicolo ha la propria scheda con foto, tipo, capienza, bagagli e durata, e il prezzo **Totale**. Quando viaggiano più persone, viene mostrato anche il prezzo a persona. Su smartphone la scheda mostra il prezzo, il pulsante preferiti e **Seleziona** su un'unica riga.
- **Riga del venditore:** Un veicolo che appartiene a un venditore riporta l'etichetta **Concessionario**, il nome del venditore (un link al profilo del venditore) e la valutazione del venditore, se presente.
- **Seleziona:** Apre la finestra **Completa il tuo viaggio** (numero di volo per un ritiro in aeroporto, servizi aggiuntivi e totale), quindi aggiunge il transfer al carrello. Vedi [VIP Transfer](../vip-transfer.md).
- **Nessun risultato:** "Nessun transfer trovato" con un pulsante **Modifica ricerca**.

## Funzionalità

### 📱 Design responsive
- **Mobile:** Layout a colonna singola.
- **Tablet (sotto 782px):** Vista ottimizzata.
- **Desktop:** Vista completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** Le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** Le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Note per sviluppatori

- **Struttura HTML:** La pagina è racchiusa in un elemento con la classe `.rvs-transfer-results`; ogni scheda veicolo usa `.rvs-transfer-card`.
- **Personalizzazione:** Le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina dei risultati mostra una scheda per veicolo, con un filtro per tipo, l'ordinamento, una vista a elenco o a griglia e la riga del venditore.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Pagina dei risultati ridisegnata: riepilogo del percorso, filtro per tipo, ordinamento, elenco e griglia, riga del venditore; parametri elencati. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto segnaposto per l'immagine. |
