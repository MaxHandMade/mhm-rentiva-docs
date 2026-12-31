---
id: license-server-protocols
title: "Server delle licenze e protocolli di sicurezza"
sidebar_label: "Protocolli licenza"
sidebar_position: 105
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-security_hardened-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
MHM Rentiva gestisce i processi di convalida e attivazione della licenza con il server delle licenze esterno (`https://api.maxhandmade.com/v1`) tramite un protocollo asincrono ad alta sicurezza.
:::

# 🛡️ Server delle licenze e protocolli di sicurezza

Il sistema impone la firma **HMAC-SHA256** e la crittografia dei dati per impedire la manipolazione delle chiavi di licenza e gli attacchi Man-in-the-Middle.

---

## 🏗️ 1. Architettura di comunicazione

Il plugin gestisce tutte le operazioni relative alla licenza tramite il servizio `LicenseManager`.

| Criterio | Dettaglio tecnico |
| :--- | :--- |
| **Metodo di firma** | HMAC-SHA256 (Hash-based Message Authentication Code) |
| **Crittografia** | Il flusso di dati è crittografato tramite `TLS 1.2/1.3` (HTTPS). |
| **Verifica** | Controllo bidirezionale della firma tramite un segreto HMAC condiviso. |
| **Chiave API** | `MHMRENTIVA_LICENSE_API_KEY` viene utilizzata per l'identificazione del server. |

---

## ✍️ 2. Generazione della firma

Per ogni richiesta viene generata dinamicamente una firma, inviata tramite l'header `X-MHM-SIGNATURE`.

### A. Struttura canonica del messaggio
Prima della firma, i seguenti dati vengono concatenati per formare il messaggio grezzo:
1. **Metodo HTTP:** (ad es. `POST`)
2. **Percorso canonico:** (ad es. `/v1/licenses/validate`)
3. **Timestamp:** (ad es. `1709825400`)
4. **Corpo grezzo:** il set di dati inviato in formato JSON.

### B. Esempio di codice PHP per la firma
```php
$message   = "POST" . "/v1/licenses/validate" . "1709825400" . $raw_body;
$signature = hash_hmac('sha256', $message, $hmac_secret);
```

---

## 📡 3. Header di sicurezza HTTP

Header personalizzati utilizzati per garantire la sicurezza delle richieste:

- **`X-MHM-API-KEY`:** chiave API di licenza identificativa.
- **`X-MHM-TIMESTAMP`:** timestamp della richiesta (tolleranza di +/- 300 secondi).
- **`X-MHM-SIGNATURE`:** firma digitale generata con `HMAC-SHA256`.
- **`X-MHM-SITE-HASH`:** identità univoca del sito, crittografata in modo unidirezionale.
- **`X-Environment`:** modalità (`production`, `staging`, `development`).

---

## ⏳ 4. Gestione degli errori e periodo di tolleranza

Quando la connessione al server si interrompe, il plugin non si disattiva immediatamente:

1. **Periodo di tolleranza di 7 giorni:** se il sito era già attivo e sono trascorsi meno di 7 giorni dall'ultimo controllo riuscito, il plugin mantiene lo stato "Attivo" anche in caso di errore di connessione.
2. **Verifica in modalità offline:** le funzioni critiche (ad es. l'accettazione dei pagamenti) non vengono limitate durante questo periodo, ma se entro la fine del 7° giorno non è possibile eseguire una verifica valida, le funzionalità Pro vengono disattivate.
3. **Verifica SSL:** la verifica del certificato SSL è obbligatoria negli ambienti di produzione.

## Riepilogo della sezione
- Il protocollo di licenza tutela la proprietà intellettuale del plugin e l'integrità dei dati degli utenti.
- HMAC-SHA256 garantisce che le richieste non siano state manomesse (integrità).
- Il meccanismo del periodo di tolleranza assicura che le interruzioni del server non influiscano sull'esperienza utente.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Descritte in dettaglio l'architettura della firma HMAC, il periodo di tolleranza e le regole della modalità offline. |
