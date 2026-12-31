---
id: database
title: "Architettura del database"
sidebar_label: "Database"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina illustra l'architettura ibrida del database di MHM Rentiva (WP Core + tabelle personalizzate native), gli schemi delle tabelle e gli standard di integrità dei dati.
:::

# 🗄️ Architettura del database

MHM Rentiva utilizza un'architettura ibrida che combina il sistema **Post/User Meta di WordPress** con **tabelle personalizzate ad alte prestazioni** per soddisfare i propri requisiti di prestazioni e integrità dei dati.

## 📊 Tabelle personalizzate

Per i registri finanziari e le operazioni SaaS, il plugin evita le tabelle standard di WordPress e utilizza direttamente le seguenti tabelle ottimizzate per SQL:

| Nome tabella | Scopo | Colonne critiche |
| :--- | :--- | :--- |
| `wp_mhmrentiva_ledger` | Registro contabile immutabile. | `transaction_uuid`, `amount`, `tenant_id` |
| `wp_mhmrentiva_commission_policy` | Record versionati delle policy di commissione. | `version_hash`, `global_rate`, `effective_from` |
| `wp_mhmrentiva_tenants` | Record multi-tenant e quote. | `tenant_id`, `status`, `subscription_plan` |
| `wp_mhmrentiva_usage_metrics` | Limiti di utilizzo SaaS e monitoraggio delle metriche. | `metric_type`, `metric_value`, `cycle_start` |

### 🏗️ Principi di integrità dei dati
- **Immutabilità:** i record nella tabella `ledger` non vengono mai aggiornati né eliminati. Le correzioni si effettuano creando una nuova registrazione di storno.
- **Isolamento dei tenant:** la colonna `tenant_id` è presente in tutte le tabelle personalizzate. I dati sono isolati logicamente a livello di database.
- **Audit trail:** le policy di commissione vengono firmate con un `version_hash` (SHA-256) per creare una traccia di audit finanziaria.

---

## 🔑 Standard delle meta key

I dati operativi (attributi dei veicoli, preferenze dei clienti, ecc.) sono memorizzati nelle tabelle meta di WordPress utilizzando la seguente convenzione per i prefissi:
`_mhmrentiva_[category]_[field_name]`

| Categoria | Chiave di esempio |
| :--- | :--- |
| **Veicolo** | `_mhmrentiva_vehicle_license_plate` |
| **Prenotazione** | `_mhmrentiva_booking_payout_status` |
| **Cliente** | `_mhmrentiva_customer_banned` |

---

## 🧬 Relazioni tra tabelle (ER)

```mermaid
erDiagram
    TENANTS ||--o{ LEDGER : "financial records"
    TENANTS ||--o{ USAGE_METRICS : "limit tracking"
    LEDGER ||--o{ COMMISSION_POLICY : "policy reference"
    WP_POSTS ||--o{ LEDGER : "booking source"
    
    TENANTS {
        bigint tenant_id UK
        string status
        string subscription_plan
    }
    LEDGER {
        string transaction_uuid UK
        bigint tenant_id FK
        decimal amount
        string type
    }
    COMMISSION_POLICY {
        string version_hash UK
        decimal global_rate
        datetime effective_from
    }
```

---

## Tabelle del transfer

Il modulo Transfer utilizza due tabelle personalizzate:

| Nome tabella | Scopo | Colonne critiche |
| :--- | :--- | :--- |
| `wp_rentiva_transfer_locations` | Punti di transfer (aeroporto, hotel, porto, ecc.) | `name`, `type`, `city`, `lat`, `lng` |
| `wp_rentiva_transfer_routes` | Definizioni dei percorsi tra due località | `origin_id`, `destination_id`, `base_price`, `min_price`, `max_price`, `distance_km` |

### Modifiche di DatabaseMigrator v3.4.0
- Aggiunta la colonna `city` VARCHAR(100) alla tabella `rentiva_transfer_locations` (per il filtro per città del marketplace dei venditori).
- Aggiunta la colonna `max_price` DECIMAL(10,2) alla tabella `rentiva_transfer_routes` (limite superiore per la fascia di prezzo del venditore).

---

## Manutenzione e sviluppo

- **Migrazioni:** lo schema del database è definito in `src/Core/Database/Migrations/`. Le classi `MultiTenantMigration` e `LedgerMigration` eseguono aggiornamenti sicuri utilizzando `dbDelta`.
- **Strumento di audit:** la coerenza del database può essere verificata con i comandi CLI `wp mhm-rentiva audit`.

---

## Elenco delle tabelle rimosse dall'Uninstaller

Le seguenti tabelle vengono rimosse quando il plugin viene disinstallato:

| Tabella | Categoria |
|---|---|
| `wp_mhmrentiva_ledger` | Finanziaria |
| `wp_mhmrentiva_commission_policy` | Finanziaria |
| `wp_mhmrentiva_tenants` | SaaS |
| `wp_mhmrentiva_usage_metrics` | SaaS |
| `wp_mhmrentiva_notification_queue` | Sistema |
| `wp_mhmrentiva_payment_log` | Sistema |
| `wp_mhmrentiva_sessions` | Sistema |
| `wp_rentiva_transfer_locations` | Transfer |
| `wp_rentiva_transfer_routes` | Transfer |

Vengono rimosse anche le tabelle legacy `mhm_rentiva_transfer_*`, se presenti.

## Riepilogo della sezione
- I dati finanziari critici sono gestiti tramite SQL sulle **tabelle personalizzate**.
- Le tabelle del transfer supportano il marketplace dei venditori con le colonne `city` e `max_price`.
- I dati flessibili sono memorizzati nel sistema **WP Meta**.
- La struttura **multi-tenant** propaga il parametro `tenant_id` attraverso tutti i livelli.
- L'Uninstaller rimuove 9 tabelle personalizzate più eventuali tabelle legacy.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 27.03.2026 | 4.23.0 | Aggiunte le tabelle del transfer (località + percorsi), le modifiche di DatabaseMigrator v3.4.0 (city, max_price) e l'elenco delle tabelle dell'Uninstaller (9 tabelle + legacy). |
| 19.03.2026 | 4.23.0 | Documentazione del database riscritta per l'architettura SaaS e finanziaria. |
