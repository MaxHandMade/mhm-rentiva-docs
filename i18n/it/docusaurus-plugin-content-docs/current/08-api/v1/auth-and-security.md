---
id: auth-and-security
title: "Autenticazione e sicurezza delle API"
sidebar_label: "Autenticazione e sicurezza"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Illustra i protocolli di sicurezza utilizzati per garantire l'integrità e la riservatezza dello scambio di dati nel livello API di MHM Rentiva.
:::

# 🔐 Architettura di sicurezza delle API

Il sistema adotta una strategia di verifica a più livelli sia per le richieste interne sia per quelle esterne.

---

## 🛡️ 1. Metodi di autenticazione

### A. Protezione Nonce (CSRF) (interna)
Utilizzata per le richieste AJAX interne e per le richieste della Interactivity API.
- **Header:** `X-WP-Nonce`
- **Verifica:** `check_ajax_referer()` o `rest_cookie_check_errors()`.

### B. Chiave API (esterna)
Gestita tramite `AuthHelper` per le integrazioni esterne.
- **Header:** `X-Rentiva-API-Key`
- **Funzione:** la chiave API determina il livello di autorizzazione (lettura/scrittura) assegnato a quella chiave.

### C. Verifica della firma HMAC (webhook)
Un passaggio di sicurezza fondamentale per i callback di pagamento.
- **Header:** `X-Rentiva-Signature`
- **Logica:** l'hash generato a partire dal body JSON in ingresso e dalla chiave segreta viene confrontato con il valore presente nell'header.

---

## 🚦 2. Autorizzazione

Dopo l'autenticazione, viene verificata l'autorizzazione dell'utente a eseguire l'operazione:
- **`current_user_can('manage_options')`:** operazioni a livello di amministratore.
- **`current_user_can('rentiva_vendor')`:** operazioni a livello di venditore.
- **`Mode::featureEnabled()`:** limitazione delle funzionalità in base al livello di licenza.

---

## 🚀 3. Sicurezza e sanificazione delle richieste

### Validazione dei parametri
Tutti gli endpoint validano i dati tramite un array `args`:
```php
'id' => [
    'validate_callback' => function($param) {
        return is_numeric($param);
    },
    'sanitize_callback' => 'absint',
]
```

### Limitazione della frequenza (rate limiting)
Le richieste eccessive provenienti dallo stesso IP o dalla stessa chiave API vengono bloccate tramite il metodo `RateLimiter::check()`. Limite predefinito: 60 richieste al minuto.

---

## 📦 4. Sicurezza del trasporto dei dati
- **HTTPS:** HTTPS è obbligatorio per tutti gli endpoint API.
- **Segreti:** le chiavi API vengono memorizzate cifrate nel database.
- **Preflight (CORS):** vengono accettate solo le richieste provenienti da origini consentite.

## Checklist
1. È presente un controllo Nonce su tutte le richieste POST?
2. La verifica della chiave API viene eseguita tramite `AuthHelper`?
3. I valori sensibili sono mascherati nelle risposte JSON?
4. `RateLimiter` è attivo?

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti i dettagli su Nonce, chiave API, HMAC e limitazione della frequenza. |
