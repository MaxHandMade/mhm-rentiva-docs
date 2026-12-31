---
title: "Modulo di candidatura venditore"
description: "Guida all'uso e riferimento tecnico per il modulo Modulo di candidatura venditore."
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive il modulo Modulo di candidatura venditore come riferimento standard, coprendone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Modulo di candidatura venditore

## Contenuti
- Utilizzo
- Funzionalità
- Note per gli sviluppatori

Il modulo Modulo di candidatura venditore è pensato per gestire e presentare ai visitatori i processi di onboarding dei **venditori** sulla piattaforma MHM Rentiva.

## Utilizzo

:::tip IMMAGINE IN ARRIVO
Qui verrà aggiunto uno screenshot che mostra l'aspetto frontend (lato visitatore) di questo modulo.
:::

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_vendor_apply]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Vendor Application Form"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| - | - | Questo shortcode non accetta parametri. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caching intelligente:** le query al database vengono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

### 📜 Contratto del venditore

Quando **Richiedi il contratto del venditore** è attivo (**Impostazioni → Marketplace dei venditori → Contratto venditore**), il modulo mostra il testo del contratto e una casella di consenso obbligatoria; senza di essa la candidatura non può essere inviata. Se il testo è vuoto, viene invece mostrato un modello integrato. Si tratta di un punto di partenza, non di una consulenza legale: rivedilo e adattalo alla tua attività e alla legge locale. Il testo accetta `# Heading`, `**bold**`, `- list item` e `---`. Consulta [Onboarding dei venditori](/docs/vendor/onboarding).

### 📝 Sezioni e stati del modulo

Il modulo contiene le sezioni **Informazioni personali** (nome ed e-mail provengono dall'account; vengono richiesti telefono e città), **Dati finanziari** (**Intestatario del conto**, **IBAN**, **Ufficio delle imposte** e **Codice fiscale** facoltativi), **Su di te** (**Breve biografia**), **Documenti richiesti** e, quando il contratto è attivo, **Contratto venditore**. L'IBAN viene verificato all'invio del modulo. Lo stesso modulo si apre nella scheda **Diventa venditore** di Il mio account.

Cosa vede un visitatore al posto del modulo: un invito ad accedere (se non ha effettuato l'accesso); *La tua candidatura è in fase di revisione.* dopo l'invio; *Sei già un venditore su questo sito.* con **Vai al pannello venditore**; *Il tuo account venditore è sospeso.*; un avviso che le nuove candidature sono chiuse; e, per un account che hai annullato e bloccato, *Questo account non può candidarsi come venditore.* con **Sfoglia i veicoli** e **Scrivi alla gestione del sito**. Consulta [Onboarding dei venditori](/docs/vendor/onboarding).

## Note per gli sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-vendor-apply-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) vengono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Modulo di candidatura venditore è stata allineata alla struttura standard della documentazione, con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentati le sezioni del modulo e gli stati visualizzati da un visitatore. |
| 18.11.2026 | Pro 6.5.0 | Documentato il contratto del venditore mostrato nel modulo, con il modello integrato per un testo vuoto. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto il segnaposto per l'immagine. |
