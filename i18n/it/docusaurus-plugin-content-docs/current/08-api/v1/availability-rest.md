---
id: availability-rest
title: "Verifica della disponibilità (REST disponibilità)"
sidebar_label: "REST disponibilità"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questo endpoint verifica se un determinato veicolo è disponibile per il noleggio in un intervallo di date e orari selezionato e calcola il prezzo corrente.
:::

# 🚗 Endpoint di verifica della disponibilità

La verifica della disponibilità è il primo e più importante passaggio del processo di prenotazione. Restituisce risultati in tempo reale utilizzando le classi `Util::has_overlap()` e `PricingEngine`.

---

## 📍 Dettagli dell'endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/availability`
- **Metodo:** `POST`
- **Permesso:** Pubblico (se non si tratta di un'interfaccia amministratore/venditore)

---

## 📥 Parametri della richiesta (corpo JSON)

| Parametro | Tipo | Obbligatorio | Descrizione |
|---|---|---|---|
| `vehicle_id` | `int` | Sì | L'ID del veicolo da verificare. |
| `pickup_date` | `string` | Sì | Data di ritiro (`YYYY-MM-DD`). |
| `pickup_time` | `string` | Sì | Ora di ritiro (`HH:MM`). |
| `return_date` | `string` | Sì | Data di riconsegna (`YYYY-MM-DD`). |
| `return_time` | `string` | Sì | Ora di riconsegna (`HH:MM`). |
| `location_id` | `int` | No | Luogo di consegna (può influire sul prezzo). |

---

## 📤 Esempio di risposta riuscita

```json
{
  "success": true,
  "data": {
    "available": true,
    "pricing": {
      "base_price": 1200.00,
      "service_fee": 150.00,
      "total_price": 1350.00,
      "currency": "TRY"
    },
    "duration": {
      "days": 3,
      "hours": 0
    }
  }
}
```

---

## 🛡️ Sicurezza e convalida
1. **Ordine delle date:** la data di riconsegna non può precedere la data di ritiro.
2. **Controllo dell'orario:** l'ora di ritiro deve rispettare le regole sulla durata minima della prenotazione.
3. **`RateLimiter`:** più richieste dallo stesso IP nell'arco di un secondo vengono limitate automaticamente.
4. **Sanificazione:** tutti i dati in ingresso vengono sanificati tramite `Sanitizer::absint()` e `sanitize_text_field()`.

---

## ❌ Stati di errore

| Codice | Messaggio | Motivo |
|---|---|---|
| **400** | `INVALID_DATE_RANGE` | Le date di ritiro/riconsegna non sono coerenti. |
| **404** | `VEHICLE_NOT_FOUND` | Nessun veicolo trovato con l'ID specificato. |
| **409** | `VEHICLE_NOT_AVAILABLE` | Il veicolo è già prenotato per le date specificate. |
| **429** | `TOO_MANY_REQUESTS` | Limite di richieste superato. |

## 📅 Regole sulle date (dalla 6.8.0)

`/availability` e `/availability/with-alternatives` applicano le impostazioni di prenotazione in giornata e di prenotazione anticipata. Una richiesta rifiutata risponde con HTTP **400**, `"ok": false`, un `message` per il cliente e uno di questi valori in `code`:

| `code` | Motivo |
|---|---|
| `past_pickup` | L'ora di ritiro è già passata. Anche `/availability` lo rifiuta dalla 6.8.0. |
| `pickup_date_refused` | La data di ritiro non è disponibile: stesso giorno quando questa opzione è disattivata, oppure oltre i giorni di prenotazione anticipata. |

## Riepilogo della sezione
- L'endpoint `availability` fornisce sia informazioni sulla disponibilità sia sui prezzi.
- `Util::has_overlap()` rileva i conflitti in pochi secondi.
- Viene utilizzato per gli aggiornamenti reattivi nei calendari e nei moduli di prenotazione del front-end.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Nuovo rifiuto `pickup_date_refused`; anche `/availability` rifiuta un ritiro nel passato (`past_pickup`). |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Dettagliati lo schema JSON di richiesta/risposta e i codici di errore. |
