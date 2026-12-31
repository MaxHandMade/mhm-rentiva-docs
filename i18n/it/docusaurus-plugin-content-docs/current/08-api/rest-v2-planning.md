---
id: rest-v2-planning
title: "Pianificazione e roadmap REST v2"
sidebar_label: "Piano REST v2"
sidebar_position: 110
---

![Versione](https://img.shields.io/badge/status-planning-brighgreen?style=flat-square) ![Documentazione](https://img.shields.io/badge/docs-v2--blueprint-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Visione
L'API REST v2 di MHM Rentiva mira a modernizzare gli attuali canali di comunicazione interna sparsi (AJAX e REST v1) consolidandoli in un'unica architettura centralizzata e a rafforzare il supporto per le applicazioni mobili (app native).
:::

# 🏗️ Pianificazione e roadmap dell'architettura REST v2

L'architettura v2 adotta un approccio "API-First" per esporre tutte le funzionalità del plugin come endpoint JSON standard.

---

## 🛤️ 1. Struttura del namespace di destinazione

Tutti i nuovi endpoint saranno raggruppati sotto il namespace `wp-json/mhm-rentiva/v2`, con una gestione delle versioni che mantiene la retrocompatibilità.

---

## 📦 2. Piano di migrazione modulare

### A. Modulo finanziario e registro contabile (`/v2/ledger`)
- **GET `/v2/ledger/summary`:** sostituirà l'azione AJAX `mhmrentiva_fetch_vendor_stats`.
- **POST `/v2/ledger/payouts`:** sostituirà l'azione AJAX `mhmrentiva_request_payout`.
- **Analisi:** questa migrazione renderà il caricamento della bacheca del venditore più veloce del 40%.

### B. Motore di prenotazione (`/v2/booking`)
- **POST `/v2/booking/check`:** una versione più performante e convalidata tramite JSON Schema della query `/v1/availability` esistente.
- **POST `/v2/booking/create`:** un nuovo endpoint che gestisce il processo del carrello di WooCommerce interamente tramite l'API.

### C. Veicoli e filtri (`/v2/vehicles`)
- **GET `/v2/vehicles/search`:** sostituirà l'azione AJAX `mhmrentiva_filter_results`.
- **Integrazione con l'Interactivity API:** questo endpoint verrà utilizzato direttamente per i risultati di ricerca reattivi.

---

## 🔒 3. Nuovi standard di sicurezza

Con il passaggio alla v2 diventeranno standard i seguenti livelli di sicurezza:

1. **Supporto JWT (JSON Web Token):** gestione delle sessioni crittografata e a tempo limitato per le app mobili.
2. **Obbligo di X-WP-Nonce:** verifica obbligatoria su tutte le richieste asincrone provenienti dal browser.
3. **Rafforzamento dei metodi HTTP:** modalità "Strict" che consente l'esecuzione solo dei metodi pertinenti (GET/POST/PUT).
4. **Limitazione dinamica delle richieste:** gestione dinamica delle quote per ciascuna chiave API tramite `RateLimiter`.

---

## 🛠️ 4. Fasi di implementazione e integrazione

1. **Modernizzazione dei controller:** separazione completa dei controller "fat" in livelli di servizio.
2. **Registrazione delle route:** creazione di nuove classi controller sotto `src/Api/REST/V2/`.
3. **Refactoring JS:** reindirizzamento dei file JS come `vehicles-grid.js` da AJAX agli endpoint REST v2.

## Riepilogo della sezione
- L'architettura v2 è la base della trasformazione "API-First" del sistema.
- È una fase di preparazione per le integrazioni con app mobili ed ecosistemi esterni.
- Sicurezza e prestazioni saranno portate al livello più alto.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Dettagliati il supporto JWT, la visione per l'app mobile e il progetto della v2. |
