---
id: api-nervous-system
title: "Sistema nervoso (comunicazione interna)"
sidebar_label: "Sistema nervoso"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
MHM Rentiva utilizza un'architettura di comunicazione a tre livelli ("Sistema nervoso") per gestire le interazioni degli utenti e sincronizzare i dati tra i moduli: **AJAX**, **REST API (v1)** e la **Interactivity API**.
:::

# 🧠 Sistema nervoso: canali di comunicazione

L'architettura di comunicazione interna del plugin è ottimizzata per prestazioni elevate e bassa latenza.

---

## ⚡ 1. Livello AJAX (admin-ajax.php)

Il canale principale utilizzato per la bacheca del venditore e le interazioni con i moduli front-end.

| Hook (Action) | Controller responsabile | Funzione |
| :--- | :--- | :--- |
| `mhmrentiva_fetch_vendor_stats` | `AnalyticsController` | Recupera i KPI della bacheca e i dati Sparkline. |
| `mhmrentiva_request_payout` | `PayoutAjaxController` | Avvia le richieste di pagamento al venditore in modo atomico. |
| `mhmrentiva_filter_results` | `SearchResults` | Filtra l'elenco dei veicoli senza ricaricare la pagina. |
| `mhmrentiva_approve_iban` | `VendorOnboardingController` | Approva le modifiche dell'IBAN dal pannello di amministrazione. |

---

## 🌐 2. REST API v1 (mhm-rentiva/v1)

L'architettura che comunica con i servizi esterni (fornitori di pagamento, app mobili) e gestisce le configurazioni complesse.

### Endpoint principali:
- **`/locations`:** fornisce i dati di localizzazione geografica per i moduli Transfer e Prenotazione.
- **`/health`:** verifica le tabelle del database, lo stato della licenza e l'ambiente PHP.
- **`/payouts/{id}/callback`:** utilizza la verifica HMAC per rifiutare le richieste non firmate provenienti dai sistemi di pagamento.
- **`/availability`:** esegue in tempo reale il controllo della disponibilità nel calendario e il calcolo del prezzo tramite il Pricing Engine.

---

## 🧪 3. Interactivity API (WP 6.5+)

Utilizzata per interfacce basate su blocchi e reattive, in linea con i nuovi standard di WordPress.

- **`mhmLive.endpoint`:** utilizzato per riflettere in tempo reale sul frontend una modifica di stato lato server (ad es. il contatore dei Preferiti).
- **Filtraggio:** fornisce il caricamento asincrono dei dati tramite `data-wp-context`.
- **Micro-interazioni:** le animazioni dei pulsanti e il feedback di convalida dei moduli utilizzano questo livello.

---

## 🛡️ 4. Sicurezza e verifica

I seguenti livelli di sicurezza sono obbligatori su tutti i canali di comunicazione:
- **Nonce (CSRF):** verifica del campo `_wpnonce` a ogni richiesta AJAX.
- **Capability:** controllo degli accessi basato sui ruoli tramite `current_user_can`.
- **AuthHelper:** verifica basata su chiave API per l'accesso esterno.

## Riepilogo della sezione
- AJAX è ottimizzato per le interazioni con la bacheca dell'utente.
- La REST API v1 è il punto di accesso all'integrità del sistema e al mondo esterno.
- La Interactivity API offre metodi reattivi per un'esperienza utente moderna e fluida.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti i dettagli sulla Interactivity API e sulla verifica AJAX. |
