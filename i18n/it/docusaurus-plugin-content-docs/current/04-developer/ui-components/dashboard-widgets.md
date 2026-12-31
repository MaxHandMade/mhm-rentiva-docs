---
id: dashboard-widgets
title: "Architettura dei widget della dashboard (UI e analisi)"
sidebar_label: "Widget della dashboard"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive l'architettura delle schede KPI, dei widget e dei componenti di analisi utilizzati sia nel pannello di amministrazione di WordPress sia nelle dashboard utente del frontend.
:::

# Architettura dei widget della dashboard

Nella documentazione di MHM Rentiva, "Widget" indica blocchi di interfaccia indipendenti che visualizzano dati e offrono interazioni. Questi blocchi operano su due livelli principali: **Frontend (Elementor)** e **Amministrazione (List Table personalizzate)**.

---

## 1. Livello widget del frontend (Elementor)

Tutti i componenti visivi nei pannelli del frontend (Cliente/Venditore) sono gestiti tramite la classe `ElementorIntegration`.

### Widget KPI principali
Tutte le schede KPI recuperano i propri dati in modo asincrono tramite `TrendService`:
- **Widget Le mie prenotazioni:** mostra il numero di prenotazioni attive e le tendenze di crescita.
- **Widget Cronologia pagamenti:** presenta i guadagni e la cronologia dei pagamenti del venditore sotto forma di tabella.
- **Widget I miei messaggi:** riflette in tempo reale il numero di messaggi non letti.

---

## 2. Livello widget dell'amministrazione

I widget nel pannello di amministrazione sono gestiti dalle classi `DashboardPage.php`, `Reports.php`, `Messages.php` e `RevenueReport.php`.

### Widget delle statistiche (Stats)
- **Design:** layout a griglia 2×2 con icone e colori tramite CSS inline.
- **Cache:** prefisso della chiave di cache `mhmrentiva_dashboard_stats` (corretto nella v4.23.0; prefisso errato precedente: `mhm_dashboard_stats`).
- **File:** `Reports.php`

### Grafico dei ricavi
- **Formato data:** date localizzate tramite `date_i18n(get_option('date_format'))`.
- **Set di dati delle cancellazioni:** le prenotazioni cancellate sono mostrate separatamente con una linea rossa tratteggiata.
- **Fuso orario:** usa `wp_date('Y-m-01')` invece di `gmdate('Y-m-01')` (per le date dei ricavi mensili).
- **File:** `RevenueReport.php` + `reports-charts.js`

### Operazioni imminenti
- **Visualizzazione dell'orario:** `start_date + start_time` vengono combinati e mostrati (corretto il precedente bug delle 00:00).
- **ID visualizzato:** l'ID dell'ordine WC viene visualizzato tramite `mhmrentiva_get_display_id()` con un link cliccabile.
- **File:** `Reports.php`

### Prenotazioni recenti
- **Visualizzazione dell'ID:** compatibilità con l'ID dell'ordine WC tramite `mhmrentiva_get_display_id()`.
- **File:** `recent-bookings.php` + `transfer-widget.php`

### Widget dei messaggi
- **Design:** CSS inline autonomo, badge dei messaggi non letti, iniziali dell'avatar e formato "tempo trascorso".
- **File:** `Messages.php`

### Popup del calendario
- **Visualizzazione dell'orario:** campi `_mhmrentiva_start_time`/`_mhmrentiva_end_time` tramite `get_post_meta()` (invece di una SQL JOIN).
- **File:** `BookingColumns.php`

### Tabella elenco delle liquidazioni (`PayoutListTable.php`)
La tabella centrale per le operazioni finanziarie, che contiene:
- **Colonne di analisi:** saldo attuale, importo richiesto e stato della transazione.
- **Azioni di gruppo:** approvazione in blocco dei pagamenti in sospeso con un solo clic.
- **Compatibilità bancaria:** aggiorna in tempo reale gli stati delle transazioni (Confermata / Non riuscita) dal livello Processor.

---

## 3. Controllo di accesso ai widget Lite / Pro

Nessun widget della dashboard di amministrazione è riservato alla versione Pro:

| Widget | Accesso | Controllo |
|---|---|---|
| Widget delle statistiche | Lite + Pro | — |
| Prenotazioni recenti | Lite + Pro | — |
| Grafico dei ricavi | Lite + Pro | — |
| Operazioni imminenti | Lite + Pro | — |
| Azioni rapide Pro (Report, Venditori, Messaggi, Esportazione) | Pro | ciascuna sulla propria funzionalità di licenza, tramite il filtro `mhmrentiva_dashboard_quick_actions` |

---

## 4. Gestione del fuso orario e delle date

Dalla v4.23.0, tutti i widget della dashboard usano il fuso orario di WordPress:

| Precedente (errato) | Attuale (corretto) | Descrizione |
|---|---|---|
| `time()` | `current_time('timestamp')` | Calcoli del conto alla rovescia |
| `strtotime('today')` | `strtotime(wp_date('Y-m-d'))` | Inizio della giornata |
| `gmdate('Y-m-01')` | `wp_date('Y-m-01')` | Date dei ricavi mensili |

**File:** `DashboardPage.php`, `upcoming-operations.php`, `Reports.php`

---

## 5. Sincronizzazione dello stato

Le chiamate `update_post_meta` non attivano l'hook `save_post`. Sono stati aggiunti hook supplementari per garantire che la dashboard rifletta correttamente lo stato:
- `updated_post_meta` — quando un meta esistente cambia
- `added_post_meta` — quando viene aggiunto un nuovo meta

**File:** `DashboardPage.php`

---

## 6. Integrazione con WooCommerce

- **Immagine del veicolo nelle email:** il filtro `woocommerce_order_item_thumbnail` aggiunge un'immagine del veicolo alle email degli ordini WC.
- **File:** `WooCommerceBridge.php`

---

## 7. Flusso dei dati e prestazioni

I widget usano un livello di **cache Tier-1** per ridurre al minimo il carico sul database:

```mermaid
graph TD
    A[Widget Render] --> B{Cache Hit?}
    B -- Yes --> C[Fast Render]
    B -- No --> D[TrendService::get_trend]
    D --> E[WP_Query / Ledger Sum]
    E --> F[Save to Cache - 1 Hour]
    F --> C
```

---

## 8. Regole di sicurezza

- **Isolamento dei dati:** un venditore può vedere solo i propri dati (corrispondenza `post_author`).
- **Controllo delle capacità:** il pulsante di approvazione in blocco su `PayoutListTable` è visibile solo agli utenti con la capacità `mhmrentiva_approve_payout`.
- **Sicurezza nonce:** tutte le richieste AJAX effettuate tramite i widget di Elementor sono verificate con la chiave nonce `mhmrentiva_elementor`.

## Riepilogo della sezione
- I widget del frontend sono basati su **Elementor** e usano `TrendService`.
- I widget dell'amministrazione sono gestiti dalle classi `DashboardPage`, `Reports`, `Messages` e `RevenueReport`.
- Il grafico dei ricavi e le operazioni imminenti funzionano nella versione Lite; Pro aggiunge solo scorciatoie di azione rapida verso le proprie schermate.
- Tutti i widget usano il fuso orario di WordPress (`current_time`, `wp_date`).
- Prefisso della chiave di cache: `mhmrentiva_dashboard_stats`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correzione: il grafico dei ricavi e le operazioni imminenti non sono esclusivi di Pro; è stata rimossa la riga non verificabile del widget dei messaggi e sono state aggiunte le azioni rapide di Pro. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.23.0 | Documentate 12 correzioni dei widget della dashboard: fuso orario, sincronizzazione dello stato, orario del calendario, compatibilità degli ID, immagine nelle email WC, design dei messaggi, grafico dei ricavi, cache delle statistiche, limitazioni Lite/Pro. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere l'integrazione con Elementor e la struttura KPI di TrendService. |
