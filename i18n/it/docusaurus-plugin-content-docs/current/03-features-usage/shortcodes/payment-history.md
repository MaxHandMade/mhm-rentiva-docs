---
title: "Pagamenti dell'account"
description: "Guida all'uso e riferimento tecnico per il modulo Pagamenti dell'account."
sidebar_position: 5
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Pagamenti dell'account come riferimento standard, coprendo sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Pagamenti dell'account

## Indice
- Utilizzo
- Funzionalità
- Note per gli sviluppatori

Il modulo Pagamenti dell'account è progettato per gestire e mostrare ai visitatori lo storico dei pagamenti dell'**account** sulla piattaforma MHM Rentiva.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode qui sotto:

```shortcode
[rentiva_payment_history limit="20"]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Account Payments"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `limit` | `20` | Numero massimo di elementi da mostrare. |
| `hide_nav` | `false` | Attiva/disattiva la visibilità. `1` (attivo) o `0` (disattivo). |

L'opzione **Hide navigation** non è più disponibile negli editor. Con WooCommerce attivo (MHM Rentiva lo richiede) non ha mai avuto alcun effetto, quindi le pagine che la contengono ancora vengono visualizzate allo stesso modo.

Un pagamento effettuato al di fuori di WooCommerce mostra **Pagamento offline** come metodo; le e-mail di prenotazione usano la stessa etichetta.


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Note per gli sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-payment-history-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) vengono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Pagamenti dell'account è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 03.12.2026 | 6.5.2 | Pagamento offline al posto della chiave grezza del metodo. |
| 02.12.2026 | 6.5.1 | Hide navigation rimossa dagli editor (nessun effetto). |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto il segnaposto per l'immagine. |
