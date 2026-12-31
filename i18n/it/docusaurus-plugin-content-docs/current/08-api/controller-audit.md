---
id: controller-audit
title: "Architettura dei controller e logica di business"
sidebar_label: "Audit dei controller"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
MHM Rentiva punta a delegare la logica di business alle classi di servizio per evitare l'anti-pattern "Fat Controller". Questa pagina è un report di audit tecnico dei controller attuali.
:::

# 🧬 Architettura dei controller e del livello di servizio

L'architettura del plugin si basa su controller che si limitano a ricevere le richieste, eseguire i controlli di autorizzazione e delegare il lavoro alle classi di servizio pertinenti.

---

## 🏗️ 1. Design pattern dei controller

Tutte le classi `*Controller.php` devono seguire queste regole:
- **Solo presentazione:** non devono eseguire calcoli sui dati.
- **Validazione:** devono validare i dati di input della richiesta.
- **Autorizzazione:** devono eseguire i controlli delle capability tramite `current_user_can` o `SecurityHelper`.

---

## 📊 2. Report dei controller AJAX

### A. AnalyticsController (Thin Controller)
- **File:** `src/Core/Dashboard/AnalyticsController.php`
- **Ruolo:** gestisce le richieste di statistiche.
- **Logica di business:** i dati su ricavi, occupazione e grafici si trovano interamente in `AnalyticsService`.
- **Risultato:** ✅ **Conforme agli standard.**

### B. PayoutAjaxController (Thin Controller)
- **File:** `src/Core/Financial/PayoutAjaxController.php`
- **Ruolo:** avvia le richieste di pagamento al venditore.
- **Logica di business:** le classi `PayoutService` e `AtomicPayoutService` (Transaction) eseguono l'operazione.
- **Risultato:** ✅ **Conforme agli standard.**

---

## 🌐 3. Report dei controller REST

### A. HealthController (stato dell'audit)
- **File:** `src/Api/REST/HealthController.php`
- **Osservazione:** alcune query sullo stato di salute del database si trovano direttamente all'interno del controller.
- **Raccomandazione:** è prevista la migrazione di questa logica in una classe `SystemHealthService`.
- **Risultato:** ⚠️ **Miglioramento in sospeso.**

### B. PayoutCallbackController (controller delle transazioni)
- **File:** `src/Api/REST/PayoutCallbackController.php`
- **Ruolo:** elabora i callback di pagamento insieme alle relative prove.
- **Sicurezza:** la verifica della firma HMAC è gestita centralmente tramite `AuthHelper`.
- **Risultato:** ✅ **Conforme agli standard.**

---

## 🛠️ 4. Standard architetturali e raccomandazioni

Per standardizzare la gestione degli errori vengono utilizzati i seguenti metodi:
1. **`ErrorHandler::format_error()`:** tutte le risposte di errore sono standardizzate tramite questo metodo.
2. **Classi DTO:** quando si restituiscono payload JSON di grandi dimensioni, si utilizzano classi DTO invece di array per garantire un contratto sui dati.
3. **`Sanitizer::*`:** tutte le variabili in ingresso vengono elaborate tramite il livello di sanitizzazione anziché come dati grezzi.

## Riepilogo della sezione
- I controller sono mantenuti "Thin".
- La logica di business è centralizzata nelle classi "Servizio".
- La sicurezza delle API è garantita da `AuthHelper` e `SecurityHelper`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti il report di audit dei controller e i design pattern. |
