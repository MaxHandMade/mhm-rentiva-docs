---
id: financial-ledger-model
title: "Ledger-datamodel (schema en logica)"
sidebar_label: "Ledger-model"
sidebar_position: 11
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft het dataschema van de onveranderlijke ledger (Immutable Ledger), de opslagregels en de financiële logica die de basis vormen van het financiële systeem van MHM Rentiva.
:::

# 🧾 Ledger-datamodel

De tabel `wp_mhmrentiva_ledger` is de definitieve opslag voor alle financiële gebeurtenissen. Deze tabel is **Append-Only**; bestaande rijen worden nooit bijgewerkt of verwijderd.

---

## 🏗️ SQL-schema (technisch schema)

Hieronder zie je de hoofdtabelstructuur die het systeem gebruikt. `DECIMAL(12,2)` wordt gebruikt voor nauwkeurige financiële berekeningen.

```sql
CREATE TABLE wp_mhmrentiva_ledger (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    tenant_id BIGINT UNSIGNED NOT NULL DEFAULT 1,
    transaction_uuid CHAR(36) NOT NULL, -- Idempotency Key
    vendor_id BIGINT UNSIGNED NOT NULL,
    booking_id BIGINT UNSIGNED NULL,
    order_id BIGINT UNSIGNED NULL,
    type VARCHAR(30) NOT NULL,          -- Transaction Type
    amount DECIMAL(12,2) NOT NULL,      -- Net Impact Amount
    gross_amount DECIMAL(12,2) NULL,    -- WC Order Total
    status VARCHAR(30) NOT NULL,        -- 'pending', 'cleared', 'reserved', 'revoked', 'held'
    policy_id BIGINT UNSIGNED NULL,     -- Associated Policy ID
    policy_version_hash CHAR(64) NULL,  -- Policy Hash for Auditing
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY (transaction_uuid),      -- Duplicate Entry Prevention
    INDEX (vendor_id, status, created_at)
) ENGINE=InnoDB;
```

---

## 🔄 Transactietypen en invloed op het saldo

De kolom `type` bepaalt hoe de transactie het saldo van de aanbieder beïnvloedt:

| Transactietype (`type`) | Invloed op saldo | Beschrijving |
| :--- | :--- | :--- |
| `commission_credit` | **Positief (+)** | Inkomsten uit een voltooide verkoop. |
| `commission_refund` | **Negatief (-)** | Tegenboeking voor een terugbetaalde bestelling. |
| `payout_debit` | **Negatief (-)** | Geslaagde uitbetaling aan de aanbieder (uitstroom). |
| `payout_reversal` | **Positief (+)** | Terugdraaiing van een mislukte/teruggekomen uitbetaling. |

---

## 🛡️ Domeinregels en beveiliging

### 1. Onveranderlijkheid
Volgens de normen voor financiële audits zijn `UPDATE`- of `DELETE`-bewerkingen op deze tabel strikt verboden. Als een correctie nodig is, moet een nieuwe tegenboeking (correctie/terugbetaling) worden toegevoegd die de fout neutraliseert.

### 2. Transactie-UUID (idempotentie)
Elke financiële gebeurtenis (betaling van een bestelling, goedkeuring van een uitbetaling) genereert bij de bron een UUID. De `UNIQUE`-constraint op databaseniveau voorkomt dat het systeem dezelfde gebeurtenis op hardwareniveau twee keer verwerkt.

### 3. Tijdgebonden audit
Alle transacties krijgen via de kolom `created_at` een tijdstempel in UTC. Met de velden `policy_id` en `policy_version_hash` kan het commissiebeleid dat op het moment van de transactie gold, zelfs 2 jaar later nog worden gecontroleerd.

---

## 📊 Logica voor saldoberekening

Het beschikbare saldo van een aanbieder wordt berekend door de rijen met de status "cleared" en "reserved" op te tellen. Een `pending`-tegoed is nog niet uitbetaalbaar (een taak geeft het 7 dagen na het vastleggen vrij), en een `held`-tegoed (de bestelling is niet langer betaald zonder volledige terugbetaling) telt niet mee in enig saldo, openstaand bedrag, totaal aan inkomsten of uitbetaling totdat een beheerder het vrijgeeft:

```sql
SELECT SUM(amount) FROM wp_mhmrentiva_ledger 
WHERE vendor_id = %d AND status IN ('cleared', 'reserved');
```

## Samenvatting van de sectie
- Het gegevenstype is altijd **DECIMAL** (Float is verboden).
- De tabelstructuur is **Append-Only** en **Tenant-Isolated**.
- Elke boeking heeft een unieke **UUID**.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Statuswaarden, inclusief `held`, en de saldoregel gecorrigeerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met het LedgerMigration-schema en de matrix voor saldo-invloed. |
