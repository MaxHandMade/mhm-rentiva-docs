---
title: "Messaggi dell'account"
description: "Guida all'uso e riferimento tecnico per il modulo Messaggi dell'account."
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite più una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive il modulo Messaggi dell'account: la schermata in cui un cliente che ha effettuato l'accesso legge e scrive le conversazioni. È la scheda **Messaggi** di Il mio account e può essere inserita anche in qualsiasi pagina.
:::

# 🚗 Messaggi dell'account

## Indice
- Utilizzo
- Cosa vede il cliente
- Funzionalità
- Note per gli sviluppatori

Il modulo Messaggi dell'account mostra al cliente le sue conversazioni con i venditori a cui ha scritto e con la gestione del sito. Gli amministratori leggono le stesse conversazioni in **MHM Rentiva > Messaggi**; vedi [Sistema di messaggistica](../messages.md).

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato cliente) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_messages]
```

Puoi anche inserirlo visivamente dall'editor a blocchi Gutenberg selezionando **"MHM Rentiva → Messaggi dell'account"**, oppure con il widget Elementor **I miei messaggi**. A un visitatore che non ha effettuato l'accesso viene chiesto prima di accedere.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` nasconde la navigazione di Il mio account sopra i messaggi. |
| `show_thread_preview` | `0` | `1` mostra le prime parole dell'ultimo messaggio sotto ogni oggetto. |
| `class` | `(empty)` | Aggiunge una tua classe CSS al modulo. |

L'opzione **Nascondi navigazione** non è più disponibile negli editor. Con WooCommerce attivo (MHM Rentiva lo richiede) non ha mai avuto alcun effetto, quindi le pagine che la contengono ancora vengono visualizzate allo stesso modo.

## Cosa vede il cliente

- **L'elenco e la conversazione** sono affiancati; su un telefono il cliente ne vede uno alla volta. Ogni riga mostra con chi è la conversazione, l'oggetto, quanto tempo fa è stata aggiornata e un'etichetta (ad esempio **Nuova risposta**, **In attesa di risposta**, **Risposto** o **Chiuso**). I filtri **Tutto**, **Venditori** e **Gestione del sito** restringono l'elenco.
- **Nuovo messaggio:** il cliente sceglie **A** tra le sue prenotazioni (una prenotazione di un veicolo di un venditore va al venditore, una dei veicoli del sito stesso va alla gestione del sito) oppure un argomento generale. La **Categoria** viene richiesta solo per un argomento generale. Una domanda dal profilo di un venditore o dalla pagina di un veicolo apre un modulo più breve, **Domanda a** il venditore o la gestione del sito, con un elenco facoltativo **Quale veicolo?**.
- **All'interno di una conversazione** il cliente può rispondere, usare **Segnala alla gestione del sito** (una breve nota che legge solo la gestione del sito) e chiudere la conversazione. In una conversazione chiusa non è più possibile scrivere.
- **Numeri di telefono, indirizzi e-mail e link** scritti dall'altra parte restano nascosti finché il cliente non ha una prenotazione confermata con quel venditore; una piccola etichetta come "telefono nascosto" indica dove è stato rimosso qualcosa.
- **Limiti:** un messaggio può contenere al massimo 2.000 caratteri e un cliente può aprire 5 nuove conversazioni e inviare 30 messaggi all'ora. Una seconda domanda sullo stesso veicolo o sulla stessa prenotazione si aggiunge alla conversazione aperta. Ogni casella di testo mostra il proprio limite ("Fino a 2.000 caratteri.").

## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto 782px):** visualizzazione ottimizzata.
- **Desktop:** elenco e conversazione affiancati.

### 🚀 Orientato alle prestazioni
- **Non memorizzato in cache:** la schermata mostra le conversazioni di una sola persona, quindi viene generata sul server a ogni visita e non viene mai conservata come HTML in cache.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Note per gli sviluppatori

- **Struttura HTML:** l'elemento radice del modulo ha la classe `.rvs-msgs`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.
- **REST:** la schermata del cliente non usa più route REST; le vecchie route `/customer/messages*` sono state rimosse. Vedi [REST della messaggistica](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` viene attivato quando un cliente o un venditore segnala una conversazione. I suoi argomenti sono l'ID della conversazione e la parte che ha effettuato la segnalazione.

## Riepilogo della sezione
- Messaggi dell'account è la schermata dei messaggi del cliente: elenco, conversazione, nuovo messaggio e segnalazione.
- I dati di contatto restano nascosti finché una prenotazione non è confermata, e i limiti proteggono i venditori da invii massicci.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Nascondi navigazione rimosso dagli editor (nessun effetto). |
| 01.12.2026 | Pro 6.7.0 | Schermata ricostruita: elenco e conversazione affiancati, moduli per nuovo messaggio e domanda al venditore, segnalazione, limiti. Documentati i parametri `hide_nav` e `show_thread_preview`. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto segnaposto per l'immagine. |
