---
id: financial-rest-callbacks
title: "API di callback dei pagamenti (callback delle liquidazioni)"
sidebar_label: "API callback liquidazioni"
sidebar_position: 50
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questo endpoint serve a ricevere in modo sicuro gli esiti dei pagamenti ai venditori dai processori di pagamento esterni (banche, istituti di pagamento) e ad aggiornare di conseguenza i record del Ledger.
:::

# 🧾 API di callback dei pagamenti

L'API di callback delle liquidazioni è il passaggio finale del ciclo finanziario. Aggiorna lo stato finanziario del sistema in base ai segnali di "Operazione riuscita" o "Errore" ricevuti dal mondo esterno.

---

## 📍 Dettagli dell'endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/payouts/{id}/callback`
- **Metodo:** `POST`
- **Verifica:** HMAC SHA-256 (obbligatoria)

---

## 🛡️ 1. Sicurezza e verifica (HMAC)

Per impedire notifiche contraffatte, ogni richiesta deve includere i seguenti header:
- **`X-MHM-Timestamp`:** timestamp UTC del momento in cui è stata effettuata la richiesta. Se la differenza rispetto all'ora del server supera i 300 secondi, la richiesta viene rifiutata.
- **`X-MHM-Signature`:** il valore hash `HMAC SHA-256` generato a partire dal payload della richiesta e dalla Secret Key.

---

## 📥 Corpo della richiesta (payload)

```json
{
  "status": "confirmed",
  "external_reference": "TRX_998877",
  "reason": "" 
}
```

- **`status`:** `confirmed` (operazione riuscita) oppure `failed` (errore).
- **`external_reference`:** il numero di riferimento della transazione fornito dall'istituto di pagamento.
- **`reason`:** il motivo del rifiuto in caso di errore.

---

## ⚙️ 2. Regole di business e aggiornamento del Ledger

Il sistema esegue operazioni atomiche sul Ledger in base allo stato ricevuto:

| Stato | Operazione | Descrizione |
|---|---|---|
| **confirmed** | Aggiornamento dello stato | Il record della liquidazione viene contrassegnato come `completed`. Non viene aggiunta alcuna nuova riga al Ledger (il saldo era già stato detratto). |
| **failed** | `payout_reversal` | Poiché il pagamento non è andato a buon fine, il saldo detratto in precedenza viene rimborsato al venditore. Al Ledger viene aggiunta una registrazione di storno. |
| **Richiesta duplicata** | Idempotenza | Se il `payout_id` in questione è già in uno stato finale, non viene eseguita alcuna azione e viene restituito `200 OK`. |

---

## 🚦 3. Gestione degli errori
- **401 Unauthorized:** verifica della firma non riuscita.
- **404 Not Found:** ID della liquidazione non valido.
- **429 Too Many Requests:** limite di richieste (20 richieste/minuto) superato.

## Riepilogo della sezione
- L'API di callback utilizza la verifica HMAC per garantire l'integrità dei dati finanziari.
- Con lo stato `failed` si attiva un meccanismo automatico di rimborso del saldo (`reversal`).
- Tutte le operazioni vengono registrate come audit trail tramite `AdvancedLogger`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti i dettagli sulla verifica HMAC e la logica di storno (Reversal). |
