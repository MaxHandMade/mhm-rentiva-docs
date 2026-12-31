---
id: security-and-privacy-operations
title: "Operazioni di sicurezza e privacy"
sidebar_label: "Sicurezza e privacy"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure acquista Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa guida tratta la protezione dei dati nell'infrastruttura di MHM Rentiva, la conformità al GDPR/KVKK e i processi di risposta agli incidenti.
:::

# 🔒 Operazioni di sicurezza e privacy

MHM Rentiva opera secondo il principio della "Security by Design", mantenendo un controllo rigoroso sui dati dal momento in cui vengono raccolti fino al momento in cui vengono distrutti.

---

## 🛡️ Livelli e strumenti di sicurezza

### 🔑 Controllo degli accessi (`AuthHelper`)
Tutti gli accessi amministrativi e alle API passano attraverso `AuthHelper::verify_request()`.
- **Controlli delle capability:** le azioni operative possono essere limitate con la capability personalizzata `rentiva_financial_manager` invece di `manage_options`.
- **Rotazione delle chiavi API:** le chiavi API devono essere ruotate ogni 90 giorni come precauzione contro una possibile compromissione.

### 🛡️ Sicurezza degli input (`SecurityHelper`)
Ogni valore che entra nel database passa attraverso i metodi `SecurityHelper::validate_*`:
- **Protezione XSS:** il contenuto HTML viene filtrato tramite una whitelist con `wp_kses`.
- **Protezione SQLi:** l'SQL grezzo è vietato; tutte le query sono parametrizzate tramite `$wpdb->prepare()`.

---

## ⚖️ Privacy dei dati (Privacy e GDPR)

### 🧹 Anonimizzazione dei dati
Quando un account utente viene eliminato o scade il periodo di conservazione previsto dalla legge:
- viene attivato `PrivacyManager::anonymize_user_data()`, che maschera nomi, indirizzi email e indirizzi IP come `deleted_u_{id}`.
- **Regola:** i record finanziari `Ledger` vengono anonimizzati ma non eliminati, per preservare l'integrità contabile.

- **Periodo di conservazione impostato da te (Pro 6.8.0):** la pulizia automatica degli account cliente inattivi non elimina né anonimizza un cliente la cui prenotazione viene conservata per il periodo di conservazione che hai impostato (incluse le prenotazioni nel cestino), o le cui prenotazioni non possono essere lette. Questo vale sia per l'eliminazione sia per l'anonimizzazione. La pulizia scrive una voce di log al giorno per cliente, al livello "info", quindi non viene mostrata con il livello di log predefinito "error".

### 📅 Criteri di conservazione dei dati
- **Log web:** eliminati automaticamente dopo 30 giorni.
- **Log di audit:** conservati in sola lettura per 2 anni, come richiesto dalla legge.

---

## 🚨 Protocollo di risposta agli incidenti

Quando viene rilevata una violazione dei dati o un'anomalia:
1. **Isolamento:** gli indirizzi IP coinvolti vengono bloccati globalmente tramite `RateLimiter`.
2. **Snapshot:** viene eseguito un backup dello stato attuale del database per l'analisi forense.
3. **Analisi:** i record `AdvancedLogger` vengono esaminati per determinare la portata della violazione.
4. **Notifica:** gli utenti coinvolti e le autorità vengono informati entro i termini di legge (72 ore per il GDPR).

---

## 🔄 Diagramma del flusso di sicurezza

```mermaid
graph TD
    A[Request] --> B{AuthHelper?}
    B -- Denied --> C[403 Forbidden]
    B -- Approved --> D{SecurityHelper?}
    D -- Clean --> E[Process]
    D -- Malicious --> F[WAF Block & Log]
```

## Riepilogo della sezione
- Le operazioni di sicurezza seguono il principio del "privilegio minimo".
- I dati `Ledger` sono la parte più sensibile del sistema; l'intervento diretto è vietato.
- Privacy e sicurezza sono garantite tramite un monitoraggio continuo.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con SecurityHelper e i protocolli di anonimizzazione. |
