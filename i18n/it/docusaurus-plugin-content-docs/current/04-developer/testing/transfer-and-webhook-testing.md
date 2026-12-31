---
id: transfer-and-webhook-testing
title: "Strategia di test per transfer e webhook"
sidebar_label: "Test transfer/webhook"
sidebar_position: 4
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina documenta i processi di test per il modulo transfer di MHM Rentiva, che opera in modo asincrono, e per gli endpoint webhook esposti all'esterno.
:::

# 🛰️ Modello di test per transfer e webhook

I livelli transfer e webhook sono gli endpoint più critici attraverso cui il sistema comunica con il mondo esterno. Per questo motivo, gli scenari di test sono costruiti sul principio del "Rifiuto sicuro" (Safe Reject).

---

## 🛣️ Test di transfer e località

I test eseguiti tramite `HybridLocationTest.php` verificano la logica di ricerca basata sulla località e di calcolo del percorso:
- **Logica dei dati ibrida:** verifica che le località vengano recuperate in modo coerente sia dai metadati sia dalle tabelle personalizzate.
- **Integrità del percorso:** verifica se il sistema produce il "Fallback" corretto (messaggio di errore o percorso alternativo) per i percorsi non definiti.
- **Ricerca asincrona:** esegue test di prestazioni e accuratezza sulle query di ricerca basate sulla località provenienti dal frontend.

---

## 🛡️ Sicurezza dei webhook e limitazione della frequenza

Le notifiche provenienti da fonti esterne (banca, provider di pagamento, ecc.) vengono sottoposte a un controllo rigoroso con `WebhookRateLimiterTest.php`:
- **Limitazione della frequenza:** blocco immediato dei picchi di traffico anomali (DDoS o tentativi di forza bruta) dallo stesso IP o dalla stessa fonte.
- **Convalida del payload:** verifica della firma (HMAC) e convalida dello schema JSON dei dati in ingresso.
- **Idempotenza:** prevenzione della doppia elaborazione della stessa notifica webhook.

---

## ⚠️ Scenari negativi (casi limite)

Le seguenti situazioni vengono sempre testate per misurare la resilienza del sistema:
- **Conflitto tra linee:** tentativo di prenotare un veicolo su due diversi percorsi di transfer contemporaneamente.
- **Firma webhook non valida:** le richieste con firme errate o scadute devono restituire `401 Unauthorized`.
- **Parametro mancante:** gestione delle richieste effettuate con dati di coordinate o città mancanti durante il calcolo del percorso.

---

## 📊 Diagramma del flusso di test (webhook)

```mermaid
graph LR
    A[External Request] --> B{Rate Limiter?}
    B -- Valid --> C{Signature Check?}
    B -- Blocked --> H[429 Too Many Requests]
    C -- Valid --> D[Message Processing]
    C -- Invalid --> I[401 Unauthorized]
    D --> E[Ledger Update]
```

## Riepilogo della sezione
- I test dei webhook pongono la sicurezza al centro.
- I test dei transfer convalidano l'architettura "Località ibrida".
- Entrambi i moduli vengono sottoposti a test di resilienza contro gli errori asincroni (timeout, race condition).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata secondo gli standard di HybridLocationTest e WebhookRateLimiterTest. |
