---
id: financial-troubleshooting
title: "Risoluzione dei problemi finanziari e matrice degli errori"
sidebar_label: "Problemi finanziari"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina è una guida per diagnosticare gli errori tecnici nei moduli finanziari e risolverli rapidamente.
:::

# 🔍 Risoluzione dei problemi finanziari

Gli errori finanziari hanno in genere origine da interruzioni di rete, permessi mancanti o incoerenze nei dati.

---

## 🛠️ Matrice dei codici di errore e delle soluzioni

| Codice di errore | Significato | Prima azione |
|---|---|---|
| `401 Unauthorized` | Errore HMAC / di firma | Verifica la corrispondenza della chiave API Secret e l'ora del server (NTP). |
| `403 Forbidden` | Blocco di governance | Verifica tramite `GovernanceService` se il venditore si trova in uno stato `Freeze`. |
| `409 Invalid State` | Conflitto di stato | Verifica che la callback del webhook arrivi solo per i pagamenti al venditore con stato `Processing` o `Approved`. |
| `429 Too Many Requests` | Limite di frequenza superato | Cancella i record `WebhookRateLimiter` oppure allenta i limiti. |
| `Atomic Failure` | Rollback del DB | La connessione potrebbe essersi interrotta durante la transazione. Conferma che non ci siano voci duplicate in `Ledger`. |

---

## 🚩 Scenari comuni e diagnosi

### 1. Il saldo previsto è errato (saldo non corrispondente)
Se la bacheca del venditore non corrisponde alle tabelle del Ledger:
- **Diagnosi:** cerca nella tabella `mhmrentiva_ledger` con un filtro `source_type`.
- **Soluzione:** attiva `Ledger::calculate_net_balance()` in modo asincrono per forzare un ricalcolo nel database.

### 2. Il pagamento al venditore resta "Approvato" (nessuna callback)
Se un pagamento approvato non passa allo stato "Confermato":
- **Diagnosi:** esamina i record `WebhookLog` per individuare l'errore di notifica proveniente dalla banca.
- **Soluzione:** riattiva manualmente il webhook (tramite cURL con simulazione della firma).

### 3. Doppia registrazione
Se sono stati creati due record del Ledger con lo stesso ID di transazione:
- **Diagnosi:** esegui lo script `ForensicHardeningTest` per quell'utente.
- **Soluzione:** neutralizza il secondo record con `record_reversal()`. **Non eliminarlo mai manualmente.**

---

## 📄 Procedura di analisi dei log

Monitora i seguenti canali di log per individuare l'origine di un problema:
- **WP Debug Log:** per gli errori PHP e gli avvisi `Util`.
- **Log Stitch / API:** per convalidare il contenuto del payload del webhook.
- **Log di audit:** per i rifiuti di permesso registrati da `GovernanceService`.

## Riepilogo della sezione
- La maggior parte degli errori ha origine da problemi di **HMAC** o **NTP** (sincronizzazione dell'ora).
- Per le incoerenze del Ledger, il riferimento sono sempre le righe del database (WPDB).
- I log sono prove forensi del problema e non devono essere eliminati.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti la matrice degli errori e i problemi del saldo asincrono. |
