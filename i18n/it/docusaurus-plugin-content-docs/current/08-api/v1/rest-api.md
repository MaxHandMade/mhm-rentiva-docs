---
id: rest-api-v1
title: "Panoramica della REST API v1"
sidebar_label: "REST API"
sidebar_position: 10
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
La REST API v1 di MHM Rentiva fornisce gli endpoint principali per l'integrazione con sistemi esterni, il supporto alle app mobili e le operazioni asincrone. Tutti gli endpoint sono serviti sotto il namespace `wp-json/mhm-rentiva/v1`.
:::

# 🌐 Struttura della REST API v1

Il livello API v1 offre un accesso ai dati sicuro e veloce, mantenendo la retrocompatibilità.

---

## 🔑 1. Autenticazione e sicurezza

L'accesso agli endpoint dell'API avviene tramite tre metodi diversi a seconda del tipo di operazione:

| Metodo | Caso d'uso | Dettagli |
|---|---|---|
| **Pubblico** | Località, disponibilità | Nessuna autenticazione richiesta per i dati accessibili pubblicamente. |
| **Nonce** | Interazioni AJAX/web | È richiesta la verifica dell'header/parametro `_wpnonce`. |
| **Chiave API** | Integrazioni con servizi esterni | Autenticazione tramite `X-Rentiva-API-Key` o Bearer Token. |

---

## 🚀 2. Endpoint principali

### A. Stato del sistema (`/health`)
- **Metodo:** `GET`
- **Funzione:** verifica l'esistenza delle tabelle del database, la versione del plugin e lo stato della licenza.
- **Risposta:** `{"status": "ok", "version": "4.21.2"}`

### B. Servizi di località (`/locations`)
- **Metodo:** `GET`
- **Funzione:** restituisce le località attive definite per i moduli di prenotazione e transfer.
- **Parametri:** `?type=airport`, `?city=istanbul`

### C. Disponibilità e prezzi (`/availability`)
- **Metodo:** `POST`
- **Funzione:** verifica la disponibilità per date specifiche e per un ID veicolo e calcola il prezzo netto tramite il Pricing Engine.
- **Input:** `vehicle_id`, `pickup_date`, `return_date`

---

## 🛡️ 3. Livello di sicurezza (AuthHelper)

`AuthHelper` interviene per tutte le operazioni di "scrittura" (POST/PUT/DELETE):
- **Limitazione delle richieste:** limite di richieste al minuto per ogni chiave API.
- **Verifica HMAC:** garantisce l'integrità dei dati nelle callback dei webhook.

---

## 📊 4. Formato di risposta e di errore

Il sistema restituisce risposte JSON standard:

```json
{
  "success": true,
  "data": { ... },
  "message": "İşlem başarılı."
}
```

In caso di errore:
```json
{
  "success": false,
  "error_code": "INVALID_PARAMS",
  "message": "Eksik parametre gönderildi."
}
```

---

## ⚛️ 5. Endpoint delle SPA React di amministrazione (v4.36.0+)

A partire dalla v4.36.0, tutte le principali pagine di amministrazione sono state migrate a SPA React. Ogni pagina si appoggia a un controller REST dedicato. Tutti gli endpoint richiedono la capability `manage_options`.

### Bacheca (v4.36.0)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | Schede KPI: prenotazioni totali, ricavi, veicoli attivi, clienti |
| `GET` | `/dashboard/recent-bookings` | Widget paginato delle prenotazioni recenti |
| `GET` | `/dashboard/recent-transfers` | Panoramica dei transfer in arrivo |

### Report (v4.37.x)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/reports/overview` | Statistiche di riepilogo trasversali alle schede |
| `GET` | `/reports/revenue` | Dati del grafico a barre dei ricavi + elenco dettagliato giornaliero |
| `GET` | `/reports/bookings` | Distribuzione degli stati delle prenotazioni |
| `GET` | `/reports/vehicles` | KPI sulle prestazioni dei veicoli + veicoli migliori |
| `GET` | `/reports/customers` | Grafico del ciclo di vita dei clienti + metriche di riepilogo |

Tutti gli endpoint dei report accettano `?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD` per filtrare per intervallo di date.

### Clienti (v4.39.0)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/customers` | Elenco paginato — supporta `?search=`, `?sort_by=`, `?sort_order=`, `?page=` |
| `GET` | `/customers/{id}` | Dettaglio del singolo cliente (numero di prenotazioni, spesa totale, prima/ultima prenotazione) |
| `DELETE` | `/customers/bulk` | Eliminazione in blocco — accetta un array `ids[]` nel corpo della richiesta |

### Messaggi (v4.40.0)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/messages` | Posta in arrivo paginata — filtrabile per stato, priorità, categoria |
| `GET` | `/messages/{id}` | Vista della conversazione per un singolo messaggio |
| `POST` | `/messages/{id}/reply` | Invia una risposta in una conversazione |
| `POST` | `/messages/{id}/status` | Aggiorna lo stato del messaggio (in attesa/risposto/chiuso) |

### Segnalazioni sui venditori (v4.40.0)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/vendor-reports` | Elenco paginato — filtrabile per stato e tipo di contesto |
| `GET` | `/vendor-reports/{id}` | Dettaglio della singola segnalazione con descrizione completa e registro di controllo |
| `POST` | `/vendor-reports/{id}/resolve` | Segna come risolta (attiva il rilascio o l'applicazione della penale a seconda del contesto) |
| `POST` | `/vendor-reports/{id}/reject` | Rifiuta la segnalazione (attiva la penale differita per il contesto vehicle_action) |

### Gestione venditori (v4.40.0)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/vendor-management/applications` | Candidature dei venditori in attesa |
| `GET` | `/vendor-management/vendors` | Elenco dei venditori attivi con ricerca/filtro |
| `GET` | `/vendor-management/{id}` | Dettaglio del venditore (IBAN mascherato, documenti, statistiche) |
| `POST` | `/vendor-management/{id}/approve` | Approva una candidatura in attesa |
| `POST` | `/vendor-management/{id}/reject` | Rifiuta una candidatura in attesa |
| `POST` | `/vendor-management/{id}/suspend` | Sospendi un venditore attivo |
| `POST` | `/vendor-management/{id}/unsuspend` | Revoca la sospensione di un venditore (v4.43.0) |
| `GET` | `/vendor-management/{id}/audit-log` | Registro di controllo di commissioni + penali (v4.43.0) |

### Esportazione (v4.52.0)

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `GET` | `/admin/export/history` | Registro paginato delle esportazioni — basato su transient, max 50 voci, TTL di 1 settimana |
| `DELETE` | `/admin/export/{id}` | Rimuove una specifica voce della cronologia delle esportazioni |
| `POST` | `/admin/export/preview` | Numero totale di record + anteprima di 5 righe per il tipo di post e i filtri di data selezionati |

---

## Riepilogo della sezione
- L'API v1 è servita sotto `mhm-rentiva/v1`.
- Il metodo di autenticazione varia in base alla criticità dell'operazione.
- Tutte le operazioni vengono registrate tramite i componenti centrali `AuthHelper` e `ErrorHandler`.
- Tutti gli endpoint delle SPA React di amministrazione (v4.36.0+) richiedono la capability `manage_options`.

## Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 12.05.2026 | 4.52.0 | Controller REST di esportazione: `/admin/export/history`, `/admin/export/{id}`, `/admin/export/preview`. |
| 07.05.2026 | 4.43.0 | Aggiunti gli endpoint `/vendor-management/{id}/unsuspend` + `/vendor-management/{id}/audit-log`. |
| 06.05.2026 | 4.40.0 | Aggiunti i controller REST Messaggi, Segnalazioni sui venditori e Gestione venditori (12 nuovi endpoint). |
| 10.04.2026 | 4.39.0 | Controller REST Clienti: `GET /customers`, `/customers/{id}`, `DELETE /customers/bulk`. |
| 05.04.2026 | 4.37.x | Controller REST Report: 5 endpoint per le schede con filtro per intervallo di date. |
| 10.05.2026 | 4.36.0 | Controller REST Bacheca: /dashboard/stats, /dashboard/recent-bookings, /dashboard/recent-transfers. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiornati l'architettura dell'API v1 e i livelli di sicurezza. |
