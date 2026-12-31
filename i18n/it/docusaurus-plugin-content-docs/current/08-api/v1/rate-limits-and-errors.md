---
id: rate-limits-and-errors
title: "Gestione degli errori API e limitazione delle richieste"
sidebar_label: "Limiti e codici di errore"
sidebar_position: 90
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Un insieme di regole utilizzate per garantire la continuità dei servizi API di MHM Rentiva e per segnalare gli stati di errore con un linguaggio standardizzato.
:::

# 🚦 Gestione degli errori API e limitazione delle richieste

Il sistema utilizza le classi `RateLimiter` e `ErrorHandler` sia per bloccare gli attacchi malevoli (brute-force, DoS) sia per restituire ai client messaggi di errore coerenti.

---

## 🛑 1. Limitazione delle richieste (Rate Limiting)

I limiti di richieste vengono applicati per chiave API (v1) o per indirizzo IP (Public).

| Livello | Limite (richieste/minuto) | Risultato in caso di superamento |
|---|---|---|
| **API pubblica** | 30 | HTTP 429 |
| **Autenticato (chiave API)** | 60 | HTTP 429 |
| **Admin/interno** | 120 | HTTP 429 |

**Protezioni:**
- **`RateLimiter::check()`:** applica il limite di richieste all'interno di finestre temporali definite (Sliding Window).
- **Registrazione:** le violazioni del limite vengono registrate tramite `AdvancedLogger` al livello `SECURITY_WARNING`.

---

## ❌ 2. Codici di errore standard

Tutte le risposte API utilizzano codici di stato HTTP standard e codici di errore personalizzati dell'applicazione.

| Codice HTTP | Codice applicazione | Descrizione |
|---|---|---|
| **400** | `INVALID_PARAMS` | Parametro mancante o formattato in modo errato. |
| **401** | `AUTH_REQUIRED` | Intestazione di autenticazione mancante o non valida. |
| **403** | `PERMISSION_DENIED` | L'utente o la chiave non ha i permessi per questa operazione. |
| **404** | `RESOURCE_NOT_FOUND` | Nessun record trovato con l'ID specificato. |
| **409** | `STATE_CONFLICT` | L'operazione non è compatibile con lo stato attuale della risorsa (ad es. prenotazione di un veicolo non disponibile). |
| **429** | `RATE_LIMIT_EXCEEDED` | Limite di richieste al minuto superato. |
| **500** | `INTERNAL_ERROR` | Si è verificato un errore imprevisto del server. |

---

## 🛠️ 3. Registrazione e Correlation ID

Il sistema genera un **Correlation ID** (ad es. `req_abc123`) insieme a ogni risposta di errore:
- **Suggerimento per sviluppatori:** i dettagli tecnici dell'errore (stack trace, ecc.) non vengono mai restituiti nel corpo dell'errore. Viene invece restituito un ID che aiuta a individuare la voce corrispondente nei log.
- **`ErrorHandler::format_error()`:** intercetta, registra e fornisce centralmente tutti gli errori ai client in un formato JSON sicuro.

---

## 📤 4. Esempio di risposta di errore

```json
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Bu işlem için 'rentiva_vendor' yetkisi gereklidir.",
    "correlation_id": "err_1773849524"
  }
}
```

## Riepilogo della sezione
- `RateLimiter` protegge il sistema; `ErrorHandler` standardizza la comunicazione.
- Gli errori non vengono mai restituiti come errori PHP grezzi, ma come JSON formattato.
- Il Correlation ID semplifica il tracciamento degli errori in produzione.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti i livelli di limitazione delle richieste, i codici di errore dell'applicazione e i dettagli sul Correlation ID. |
