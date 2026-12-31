---
id: financial-analytics-metrics
title: "Metriche finanziarie e di analisi"
sidebar_label: "Metriche di analisi"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive la logica e le fonti dati alla base delle metriche finanziarie e operative calcolate da `AnalyticsService`.
:::

# 📊 Analisi e metriche finanziarie

MHM Rentiva utilizza esclusivamente la tabella `mhmrentiva_ledger` come **unica fonte di verità** (Single Source of Truth) per le metriche finanziarie. Le metriche operative (tasso di occupazione, ecc.) vengono combinate con i metadati delle prenotazioni.

## 🛠️ Principi fondamentali

- **Verità solo dal Ledger:** i calcoli dei ricavi provengono sempre dalla tabella Ledger, mai dalla tabella degli ordini.
- **Normalizzazione UTC:** tutte le finestre temporali sono normalizzate in UTC e utilizzano periodi non sovrapposti.
- **Sanificazione:** le query delle metriche includono sempre i filtri `status = 'cleared'` e `type IN ('commission_credit', 'commission_refund')`.

---

## 📈 Metriche finanziarie

Principali indicatori finanziari calcolati dal sistema:

| Metrica | Metodo | Logica di calcolo |
| :--- | :--- | :--- |
| **Ricavo netto** | `get_revenue_period()` | `Sum(commission_credit) - Sum(commission_refund)` |
| **Tasso di crescita** | `get_growth_rate()` | `((Current - Previous) / Previous) * 100` |
| **Prenotazione media** | `get_avg_booking_value()` | `Total_Net / Unique_Booking_Count` |
| **Sparkline** | `get_sparkline_data()` | Punti di saldo normalizzati su base giornaliera. |

---

## ⚙️ Metriche operative

Metriche utilizzate per l'analisi delle prestazioni per veicolo e per venditore:

### 1. Tasso di occupazione
Calcolato tramite il metodo `get_vehicle_performance()`. È il rapporto tra i giorni in cui il veicolo è stato prenotato (completed, confirmed, in_progress) e il numero totale di giorni nella finestra temporale specificata.

### 2. Tasso di cancellazione
La percentuale di record `cancelled` e `refunded` sul totale delle prenotazioni.

---

## 🔄 Flusso di calcolo delle metriche

```mermaid
graph TD
    A[Ledger Filters: cleared + audited] --> B[get_revenue_period]
    B --> C[get_growth_rate]
    B --> D[get_sparkline_data]
    C --> E[Dashboard KPI: Revenue, Growth, Sparkline]
    D --> E
    
    F[Booking Meta: active_dates] --> G[get_vehicle_performance]
    G --> H[Occupancy vs Cancellation Rate]
```

---

## 🛡️ Dettagli critici

- **NULL vs 0.0:** in `get_growth_rate()`, se il periodo precedente non ha dati, il risultato restituisce `NULL`. In questo modo, nei report finanziari si distingue "nessuna variazione" (0.0) da "dati insufficienti" (NULL).
- **Riempimento della sparkline:** per i giorni senza attività, il sistema inserisce automaticamente `0.0` in modo che i grafici non presentino interruzioni.
- **Arrotondamento sicuro di tipo bancario:** `PHP_ROUND_HALF_UP` viene utilizzato per tutti i calcoli percentuali, per mantenere la precisione finanziaria.

## Riepilogo della sezione
- Le metriche finanziarie si basano esclusivamente sulla tabella **Ledger**.
- Le metriche operative sono protette da controlli sulla finestra temporale (Window Intersection).
- Tutti i dati vengono prodotti in base UTC e in modo coerente (idempotente).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere la struttura delle metriche Ledger e operative di AnalyticsService. |
