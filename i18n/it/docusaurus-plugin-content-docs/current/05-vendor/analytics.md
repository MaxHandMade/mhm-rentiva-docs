---
id: analytics
title: "Analisi dei venditori"
sidebar_label: "Analisi"
sidebar_position: 20
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure acquista Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
MHM Rentiva fornisce ai venditori Business Intelligence in tempo reale. Questo documento spiega i calcoli delle schede KPI, l'analisi delle tendenze e le strategie di aggregazione dei dati a livello di database.
:::

# 📊 Sistema di analisi e reportistica

L'**unica fonte di verità** per le analisi finanziarie è la tabella Ledger. Le analisi operative vengono calcolate dinamicamente in base agli stati delle prenotazioni.

---

## 🏗️ 1. Strategia di aggregazione dei dati (`AnalyticsService`)

`AnalyticsService` opera sulla tabella Ledger usando i filtri `status = 'cleared'` e `vendor_id`.

### Metriche finanziarie
- **Ricavo netto:** la somma delle voci `commission_credit` (positive) e `commission_refund` (negative) all'interno di un determinato intervallo di date.
- **Valore medio della prenotazione (ABV):** il ricavo netto totale diviso per il numero di valori `booking_id` distinti.

### Metriche operative
- **Tasso di occupazione:** `(Rented Days / Total Available Days) * 100`.
- **Tasso di cancellazione:** `(Cancelled Bookings / Total Requests) * 100`.

---

## 📉 2. Analisi della crescita e delle tendenze

Il sistema calcola i tassi di crescita confrontando l'intervallo di date selezionato con il periodo equivalente precedente.

### Modello di calcolo
`Growth = ((Current Period - Previous Period) / Previous Period) * 100`

**Dettagli tecnici:**
- **Specchiatura della finestra:** se sono selezionati gli ultimi 7 giorni, i 7 giorni precedenti (senza sovrapposizione) vengono usati come riferimento.
- **Protezione dalla divisione per zero:** se il ricavo del periodo precedente è 0, il tasso di crescita restituisce `NULL` invece di `0%`. Nell'interfaccia questo valore viene mascherato come "—".

---

## 📈 3. Struttura dei dati delle sparkline

Il metodo `get_sparkline_data()` viene usato per i grafici delle tendenze nella bacheca.

- **Riempimento dei vuoti:** le date senza attività che il database restituisce vuote vengono riempite automaticamente con `0.0` lato PHP.
- **Normalizzazione UTC:** tutti i raggruppamenti per data usano la funzione MySQL `DATE()` su UTC per evitare sfasamenti di fuso orario.

---

## ⚡ 4. Prestazioni e caching (`MetricCacheManager`)

I dati di analisi comportano query SQL onerose, perciò viene usato un meccanismo di caching a più livelli.

| Livello | Durata | Invalidazione |
|---|---|---|
| **Transient** | 15 minuti | Nuova prenotazione, conferma del pagamento o cambio di stato. |
| **Object Cache** | Per sessione | Nessuna nuova query al cambio di scheda nella bacheca. |
| **Bypass** | — | La cache è disattivata per le ricerche con intervallo di date personalizzato. |

---

## ⚙️ 5. Riferimento API tecnico

### Calcolo dei ricavi
```php
// AnalyticsService::get_revenue_period($vendor_id, $from_ts, $to_ts)
// PostgreSQL/MySQL compatible UTC normalization.
```

### Prestazioni per veicolo
```php
// AnalyticsService::get_vehicle_performance($vehicle_id, $from_ts, $to_ts)
// Returns occupancy and revenue report for a specific vehicle.
```

## Riepilogo della sezione
- Solo le voci del ledger `cleared` vengono usate come base per i report finanziari; i crediti `pending` o `held` (l'ordine non risulta più pagato) non vengono conteggiati.
- I tassi di crescita vengono calcolati usando un algoritmo di traslazione temporale lineare.
- `MetricCacheManager` riduce al minimo il carico sul database.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Documentate le analisi basate sul ledger e le formule di crescita. |
