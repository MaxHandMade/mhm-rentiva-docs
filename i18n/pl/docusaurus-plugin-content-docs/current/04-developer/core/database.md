---
id: database
title: "Architektura bazy danych"
sidebar_label: "Baza danych"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje hybrydową architekturę bazy danych MHM Rentiva (rdzeń WP + natywne tabele własne), schematy tabel oraz standardy integralności danych.
:::

# 🗄️ Architektura bazy danych

MHM Rentiva korzysta z architektury hybrydowej, która łączy system **WordPress Post/User Meta** z **wysokowydajnymi tabelami własnymi**, aby spełnić swoje wymagania dotyczące wydajności i integralności danych.

## 📊 Własne tabele

Dla zapisów finansowych i operacji SaaS wtyczka pomija standardowe tabele WordPressa i bezpośrednio korzysta z następujących tabel zoptymalizowanych pod kątem SQL:

| Nazwa tabeli | Przeznaczenie | Kluczowe kolumny |
| :--- | :--- | :--- |
| `wp_mhmrentiva_ledger` | Niezmienna księga finansowa. | `transaction_uuid`, `amount`, `tenant_id` |
| `wp_mhmrentiva_commission_policy` | Wersjonowane zapisy zasad prowizji. | `version_hash`, `global_rate`, `effective_from` |
| `wp_mhmrentiva_tenants` | Zapisy wielu najemców (multi-tenant) i limity. | `tenant_id`, `status`, `subscription_plan` |
| `wp_mhmrentiva_usage_metrics` | Limity użycia SaaS i śledzenie metryk. | `metric_type`, `metric_value`, `cycle_start` |

### 🏗️ Zasady integralności danych
- **Niezmienność:** Zapisy w tabeli `ledger` nigdy nie są aktualizowane ani usuwane. Korekty wprowadza się, tworząc nowy wpis kompensujący.
- **Izolacja najemców:** Kolumna `tenant_id` występuje we wszystkich tabelach własnych. Dane są logicznie odizolowane na poziomie bazy danych.
- **Ścieżka audytu:** Zasady prowizji są podpisywane za pomocą `version_hash` (SHA-256), co tworzy finansową ścieżkę audytu.

---

## 🔑 Standardy kluczy meta

Dane operacyjne (atrybuty pojazdów, preferencje klientów itp.) są przechowywane w tabelach meta WordPressa z zastosowaniem następującej konwencji prefiksów:
`_mhmrentiva_[category]_[field_name]`

| Kategoria | Przykładowy klucz |
| :--- | :--- |
| **Pojazd** | `_mhmrentiva_vehicle_license_plate` |
| **Rezerwacja** | `_mhmrentiva_booking_payout_status` |
| **Klient** | `_mhmrentiva_customer_banned` |

---

## 🧬 Relacje między tabelami (ER)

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

## Tabele transferów

Moduł transferów korzysta z dwóch tabel własnych:

| Nazwa tabeli | Przeznaczenie | Kluczowe kolumny |
| :--- | :--- | :--- |
| `wp_rentiva_transfer_locations` | Punkty transferu (lotnisko, hotel, port itp.) | `name`, `type`, `city`, `lat`, `lng` |
| `wp_rentiva_transfer_routes` | Definicje tras między dwiema lokalizacjami | `origin_id`, `destination_id`, `base_price`, `min_price`, `max_price`, `distance_km` |

### Zmiany w DatabaseMigrator v3.4.0
- Do tabeli `rentiva_transfer_locations` dodano kolumnę `city` VARCHAR(100) (do filtrowania według miasta w marketplace sprzedawców).
- Do tabeli `rentiva_transfer_routes` dodano kolumnę `max_price` DECIMAL(10,2) (górna granica przedziału cenowego sprzedawcy).

---

## Utrzymanie i rozwój

- **Migracje:** Schemat bazy danych jest zdefiniowany w `src/Core/Database/Migrations/`. Klasy `MultiTenantMigration` i `LedgerMigration` wykonują bezpieczne aktualizacje za pomocą `dbDelta`.
- **Narzędzie audytu:** Spójność bazy danych możesz zweryfikować za pomocą poleceń CLI `wp mhm-rentiva audit`.

---

## Lista tabel usuwanych przez deinstalator

Podczas odinstalowywania wtyczki usuwane są następujące tabele:

| Tabela | Kategoria |
|---|---|
| `wp_mhmrentiva_ledger` | Finanse |
| `wp_mhmrentiva_commission_policy` | Finanse |
| `wp_mhmrentiva_tenants` | SaaS |
| `wp_mhmrentiva_usage_metrics` | SaaS |
| `wp_mhmrentiva_notification_queue` | System |
| `wp_mhmrentiva_payment_log` | System |
| `wp_mhmrentiva_sessions` | System |
| `wp_rentiva_transfer_locations` | Transfer |
| `wp_rentiva_transfer_routes` | Transfer |

Usuwane są również starsze tabele `mhm_rentiva_transfer_*`, jeśli istnieją.

## Podsumowanie sekcji
- Kluczowe dane finansowe są zarządzane za pomocą SQL w **tabelach własnych**.
- Tabele transferów obsługują marketplace sprzedawców dzięki kolumnom `city` i `max_price`.
- Dane elastyczne są przechowywane w systemie **WP Meta**.
- Struktura **multi-tenancy** przekazuje parametr `tenant_id` przez wszystkie warstwy.
- Deinstalator usuwa 9 tabel własnych oraz wszelkie starsze tabele.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.23.0 | Dodano tabele transferów (lokalizacje + trasy), zmiany w DatabaseMigrator v3.4.0 (city, max_price) oraz listę tabel usuwanych przez deinstalator (9 tabel + starsze). |
| 19.03.2026 | 4.23.0 | Dokumentacja bazy danych napisana od nowa pod kątem architektury SaaS i finansowej. |
