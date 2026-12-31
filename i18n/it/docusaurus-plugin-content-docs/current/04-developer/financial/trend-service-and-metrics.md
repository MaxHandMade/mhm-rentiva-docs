---
id: trend-service-and-metrics
title: "TrendService e infrastruttura delle metriche"
sidebar_label: "TrendService e metriche"
sidebar_position: 14
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina spiega come vengono calcolati i tassi di crescita, i dati di tendenza e le metriche periodiche mostrati nella dashboard. `TrendService` funge da "Intelligenza analitica" del sistema.
:::

# 📈 TrendService e infrastruttura delle metriche

`TrendService` è un motore centrale che analizza metriche dinamiche (prenotazioni, messaggi, ritiri, ecc.) all'interno di finestre temporali specifiche.

---

## 🏗️ Architettura

Il sistema fornisce una struttura di metriche estendibile:
1.  **MetricRegistry:** ogni metrica (ad es. `total_bookings`) viene registrata nel sistema come una classe che contiene la propria logica di calcolo.
2.  **TrendService:** utilizza le metriche registrate per confrontare "Settimana scorsa" con "Questa settimana".
3.  **TrendMath:** converte i risultati del confronto in informazioni sulla crescita percentuale (%) e sulla direzione (Su/Giù).

---

## 🔄 Flusso di calcolo delle metriche

```mermaid
graph LR
    A[Dashboard Request] --> B[TrendService::get_trend]
    B --> C{Cache Check?}
    C -- Hit --> D[Return Cached Data]
    C -- Miss --> E[MetricRegistry::get]
    
    E --> F[7-Day Window: Current]
    E --> G[14-7 Day Window: Previous]
    
    F & G --> H[TrendMath::calculate]
    H --> I[Growth % & Direction]
    I --> J[JSON Response]
```

---

## ⏱️ Finestre temporali (windowing)

`TrendService` utilizza due finestre di **7 giorni** per l'analisi comparativa:
-   **Periodo attuale:** ultimi 7 giorni (oggi incluso).
-   **Periodo precedente:** i 7 giorni prima di questi (da 14 giorni fa fino a 7 giorni fa).

In questo modo gli utenti ottengono dati come "crescita/calo del X% rispetto alla settimana scorsa".

---

## 📋 Tipi di metriche disponibili

| Chiave metrica | Contesto | Descrizione |
| :--- | :--- | :--- |
| `total_bookings` | `customer` | Numero totale di prenotazioni dell'utente e numero di prenotazioni del periodo recente. |
| `upcoming_pickups`| `customer` | Numero di ritiri di veicoli nei prossimi 7 giorni. |
| `unread_messages` | `customer` | Tendenza dei messaggi non letti ricevuti dai venditori. |
| `net_revenue` | `vendor` | Tendenza di crescita dei guadagni del venditore (basata sul registro contabile). |

---

## ⚡ Prestazioni e caching

I calcoli delle metriche possono generare un carico `WP_Query` su database di grandi dimensioni. Grazie a `MetricCacheManager`:
-   Le tendenze calcolate vengono memorizzate come transient per **1 ora**.
-   Le chiavi della cache si basano su `context`, `metric` e `subject_id` (ID utente/email).
-   Quando arriva una nuova prenotazione o un nuovo messaggio, la cache interessata viene invalidata automaticamente.

## Riepilogo della sezione
-   Le tendenze funzionano sempre sulla base di un **confronto di 7 giorni**.
-   È possibile aggiungere facilmente nuovi tipi di metriche tramite `MetricRegistry`.
-   Tutti i dati vengono serviti tramite un **livello di cache** virtualizzato.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Pagina riscritta da zero per riflettere l'architettura di TrendService e MetricRegistry. |
