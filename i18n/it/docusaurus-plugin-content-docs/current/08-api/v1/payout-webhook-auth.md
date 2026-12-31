---
id: payout-webhook-auth
title: "Autenticazione dei webhook di pagamento"
sidebar_label: "Auth webhook liquidazioni"
sidebar_position: 80
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
`PayoutWebhookAuth` è un livello di sicurezza specializzato utilizzato per verificare l'autenticità delle notifiche (webhook) provenienti da servizi di pagamento esterni.
:::

# 🔒 Autenticazione dei webhook di pagamento

MHM Rentiva sottopone ogni notifica di pagamento ricevuta dall'esterno a un rigoroso processo di verifica per preservare l'integrità dei dati finanziari.

---

## 🛡️ 1. Modello di autenticazione

Questo componente opera come estensione della classe `AuthHelper` e utilizza esclusivamente le chiavi dedicate definite per i fornitori di servizi di pagamento (PSP).

- **Verifica della fonte:** controlla che le richieste provengano solo da indirizzi IP noti o con un'identità applicativa valida.
- **Chiave segreta:** per ogni integrazione PSP viene definita una `Webhook Secret` univoca.

---

## ✍️ 2. Verifica della firma

Il metodo di sicurezza più comunemente utilizzato è `HMAC-SHA256`. Il processo si compone dei seguenti passaggi:

1. **Estrazione dell'header:** viene recuperato il valore `X-Rentiva-Signature` dall'header della richiesta.
2. **Generazione dell'hash:** viene calcolato lato server un nuovo hash utilizzando il corpo grezzo della richiesta in arrivo e la `Webhook Secret` del sistema.
3. **Confronto:** l'hash calcolato viene confrontato con la firma presente nell'header utilizzando `hash_equals()` (sicuro contro i timing attack).

---

## ⏳ 3. Protezione da replay e limitazione della frequenza

### Controllo del timestamp
Il timestamp contenuto nella richiesta viene confrontato con l'ora del server. Se la differenza supera i 5 minuti (300 s), la richiesta viene considerata un "Replay Attack" e rifiutata.

### Limitatore di frequenza dei webhook
- Se arriva più di una notifica al secondo per lo stesso ID transazione, il sistema elabora solo la prima.
- La classe `WebhookRateLimiter` gestisce le chiamate duplicate (tentativi ripetuti) provenienti dal fornitore di pagamento.

---

## ⚙️ 4. Strategia di operazioni idempotenti

Se il fornitore di servizi di pagamento invia di nuovo la stessa notifica di esito positivo (`confirmed`):
- Il sistema verifica nel database lo stato di quell'operazione.
- Se l'operazione è già nello stato "Completato", non viene eseguita alcuna operazione sul Ledger, ma viene restituito `200 OK` al fornitore del servizio per segnalare che il processo è concluso.

## Riepilogo della sezione
- `PayoutWebhookAuth` è il livello di sicurezza più critico per prevenire manipolazioni finanziarie.
- L'uso di `hash_equals` protegge dai timing attack.
- La protezione dai replay impedisce che richieste vecchie o intercettate vengano rieseguite.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti i dettagli su HMAC-SHA256, hash_equals e protezione dai Replay Attack. |
