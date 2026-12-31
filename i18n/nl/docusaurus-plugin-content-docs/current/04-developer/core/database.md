---
id: database
title: "Databasearchitectuur"
sidebar_label: "Database"
sidebar_position: 1
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt de hybride databasearchitectuur van MHM Rentiva uit (WP Core + native aangepaste tabellen), de tabelschema's en de standaarden voor data-integriteit.
:::

# 🗄️ Databasearchitectuur

MHM Rentiva gebruikt een hybride architectuur die het **WordPress Post/User Meta**-systeem combineert met **High-Performance Custom Tables** om te voldoen aan de eisen voor prestaties en data-integriteit.

## 📊 Aangepaste tabellen

Voor financiële records en SaaS-bewerkingen omzeilt de plugin de standaardtabellen van WordPress en gebruikt hij rechtstreeks de volgende SQL-geoptimaliseerde tabellen:

| Tabelnaam | Doel | Kritieke kolommen |
| :--- | :--- | :--- |
| `wp_mhmrentiva_ledger` | Onveranderlijk financieel grootboek. | `transaction_uuid`, `amount`, `tenant_id` |
| `wp_mhmrentiva_commission_policy` | Geversioneerde records van commissiebeleid. | `version_hash`, `global_rate`, `effective_from` |
| `wp_mhmrentiva_tenants` | Multi-tenant records en quota. | `tenant_id`, `status`, `subscription_plan` |
| `wp_mhmrentiva_usage_metrics` | SaaS-gebruikslimieten en het bijhouden van statistieken. | `metric_type`, `metric_value`, `cycle_start` |

### 🏗️ Principes voor data-integriteit
- **Onveranderlijkheid:** Records in de tabel `ledger` worden nooit bijgewerkt of verwijderd. Correcties worden gedaan door een nieuwe tegenboeking aan te maken.
- **Tenant-isolatie:** De kolom `tenant_id` is aanwezig in alle aangepaste tabellen. Data wordt op databaseniveau logisch gescheiden.
- **Audittrail:** Commissiebeleid wordt ondertekend met een `version_hash` (SHA-256) om een financiële audittrail te creëren.

---

## 🔑 Standaarden voor metasleutels

Operationele data (voertuigkenmerken, klantvoorkeuren, enz.) wordt opgeslagen in de metatabellen van WordPress met de volgende prefixconventie:
`_mhmrentiva_[category]_[field_name]`

| Categorie | Voorbeeldsleutel |
| :--- | :--- |
| **Voertuig** | `_mhmrentiva_vehicle_license_plate` |
| **Boeking** | `_mhmrentiva_booking_payout_status` |
| **Klant** | `_mhmrentiva_customer_banned` |

---

## 🧬 Tabelrelaties (ER)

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

## Transfertabellen

De transfermodule gebruikt twee aangepaste tabellen:

| Tabelnaam | Doel | Kritieke kolommen |
| :--- | :--- | :--- |
| `wp_rentiva_transfer_locations` | Transferpunten (luchthaven, hotel, haven, enz.) | `name`, `type`, `city`, `lat`, `lng` |
| `wp_rentiva_transfer_routes` | Routedefinities tussen twee locaties | `origin_id`, `destination_id`, `base_price`, `min_price`, `max_price`, `distance_km` |

### Wijzigingen in DatabaseMigrator v3.4.0
- Kolom `city` VARCHAR(100) toegevoegd aan tabel `rentiva_transfer_locations` (voor filteren op stad in de aanbiedersmarktplaats).
- Kolom `max_price` DECIMAL(10,2) toegevoegd aan tabel `rentiva_transfer_routes` (bovengrens voor de prijsklasse van aanbieders).

---

## Onderhoud en ontwikkeling

- **Migraties:** Het databaseschema is gedefinieerd onder `src/Core/Database/Migrations/`. De klassen `MultiTenantMigration` en `LedgerMigration` voeren veilige updates uit met `dbDelta`.
- **Audittool:** De consistentie van de database kun je controleren met de CLI-opdrachten `wp mhm-rentiva audit`.

---

## Tabellijst van de uninstaller

De volgende tabellen worden verwijderd wanneer de plugin wordt gedeïnstalleerd:

| Tabel | Categorie |
|---|---|
| `wp_mhmrentiva_ledger` | Financieel |
| `wp_mhmrentiva_commission_policy` | Financieel |
| `wp_mhmrentiva_tenants` | SaaS |
| `wp_mhmrentiva_usage_metrics` | SaaS |
| `wp_mhmrentiva_notification_queue` | Systeem |
| `wp_mhmrentiva_payment_log` | Systeem |
| `wp_mhmrentiva_sessions` | Systeem |
| `wp_rentiva_transfer_locations` | Transfer |
| `wp_rentiva_transfer_routes` | Transfer |

Verouderde `mhm_rentiva_transfer_*`-tabellen worden ook verwijderd als ze aanwezig zijn.

## Samenvatting van deze sectie
- Kritieke financiële data wordt via SQL beheerd in **Aangepaste tabellen**.
- Transfertabellen ondersteunen de aanbiedersmarktplaats met de kolommen `city` en `max_price`.
- Flexibele data wordt opgeslagen in het **WP Meta**-systeem.
- De **multi-tenancy**-structuur geeft de parameter `tenant_id` door aan alle lagen.
- De uninstaller verwijdert 9 aangepaste tabellen plus eventuele verouderde tabellen.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Transfertabellen (locaties + routes), wijzigingen in DatabaseMigrator v3.4.0 (city, max_price) en tabellijst van de uninstaller (9 tabellen + verouderde tabellen) toegevoegd. |
| 19.03.2026 | 4.23.0 | Databasedocumentatie herschreven voor de SaaS- en financiële architectuur. |
