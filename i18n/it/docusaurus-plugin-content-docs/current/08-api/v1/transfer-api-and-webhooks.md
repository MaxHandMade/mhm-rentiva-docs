---
id: transfer-api-and-webhooks
title: "Servizi di transfer e flussi webhook"
sidebar_label: "API transfer e webhook"
sidebar_position: 100
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina illustra la struttura delle operazioni asincrone del modulo Transfer, il processo di aggiunta al carrello e il traffico di comunicazione via webhook con i servizi esterni.
:::

# 🛣️ Servizi di transfer e flussi webhook

A differenza del modulo di noleggio, il modulo Transfer include una tariffazione punto a punto e calcoli di tragitti personalizzati. Questi processi sono gestiti in modo ibrido tramite AJAX e la REST API.

---

## 🛒 1. Flusso di prenotazione del transfer (frontend)

Le interazioni lato cliente vengono eseguite tramite AJAX per garantire prestazioni elevate:

- **Azione:** `rentiva_transfer_add_to_cart`
- **Sicurezza:** è richiesta la verifica `rentiva_transfer_nonce`.
- **Modello dati:** viene aggiunto al carrello di WooCommerce con un tag `booking_type=transfer`.
- **Flusso di lavoro:** il tipo di veicolo selezionato, il numero di passeggeri e le informazioni sul tragitto vengono convalidati da `TransferPricingEngine` prima di essere riportati nel carrello.
- **Servizi aggiuntivi:** `selected_addons` elenca gli ID dei servizi aggiuntivi scelti e `addon_qty` associa l'ID di un servizio aggiuntivo alla sua quantità. Una quantità viene limitata alla **Quantità massima** del servizio aggiuntivo; un servizio aggiuntivo facoltativo richiesto 0 volte viene scartato e una richiesta senza quantità ne riceve uno di ciascuno. Il carrello e la riga dell'ordine riportano "Nome × 2" quando ne viene preso più di uno.
- **Numero di volo:** `flight_number` viene letto solo quando il luogo di ritiro è un aeroporto e l'opzione **Chiedi il numero di volo** è attiva. Viene salvato nella prenotazione in maiuscolo, con spazi singoli, per un massimo di 16 caratteri.

---

## 📡 2. Meccanismo di webhook e callback

La comunicazione con i fornitori di pagamento esterni e i partner di transfer è gestita tramite endpoint REST.

### Callback di pagamento al venditore e di prenotazione
- **Percorso:** `/mhm-rentiva/v1/payouts/{id}/callback`
- **Verifica:** controllo della firma basato su `HMAC-SHA256`.
- **Flusso:** dopo aver ricevuto un segnale "Success" dal servizio di pagamento, `TransferService` conferma la prenotazione e invia le notifiche alle parti interessate (cliente/venditore).

---

## 🏥 3. Controllo dello stato del sistema (endpoint Health)

Fornisce l'osservabilità (monitoraggio) esterna del sistema.

- **URL:** `/wp-json/mhm-rentiva/v1/health`
- **Casi d'uso:** monitoraggio dell'uptime, smoke test e controlli di operatività dopo CI/CD.
- **Dati restituiti:** stato delle tabelle del database, permessi di scrittura della directory `/tmp` e compatibilità della versione di PHP.

---

## 🛡️ 4. Sicurezza e limitazione delle richieste

- **Limite generale:** 30 richieste al minuto per gli endpoint di ricerca dei transfer.
- **Limite dei callback:** vengono applicati limiti personalizzati per identità del PSP, non per IP.
- **Idempotenza:** le richieste ripetute con lo stesso ID di notifica non vengono elaborate, ma viene restituito `200 OK`.

## Riepilogo della sezione
- Il modulo Transfer utilizza insieme sia il livello AJAX (frontend) sia il livello REST (backend/esterno).
- Tutte le interazioni finanziarie sono soggette a verifica basata sulla firma (`HMAC`).
- L'endpoint `Health` consente il monitoraggio in tempo reale dello stato operativo del sistema.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Aggiunti alla richiesta di aggiunta al carrello le quantità dei servizi aggiuntivi (`addon_qty`) e il numero di volo. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti l'integrazione di TransferPricingEngine, i dettagli dell'endpoint Health e il flusso di verifica HMAC. |
