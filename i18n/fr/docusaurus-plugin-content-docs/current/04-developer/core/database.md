---
id: database
title: "Architecture de la base de données"
sidebar_label: "Base de données"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page présente l'architecture hybride de la base de données de MHM Rentiva (cœur WP + tables personnalisées natives), les schémas des tables et les normes d'intégrité des données.
:::

# 🗄️ Architecture de la base de données

MHM Rentiva utilise une architecture hybride qui combine le système **Post/User Meta de WordPress** avec des **tables personnalisées haute performance** afin de répondre à ses exigences de performance et d'intégrité des données.

## 📊 Tables personnalisées

Pour les enregistrements financiers et les opérations SaaS, l'extension contourne les tables standard de WordPress et utilise directement les tables suivantes, optimisées pour SQL :

| Nom de la table | Rôle | Colonnes essentielles |
| :--- | :--- | :--- |
| `wp_mhmrentiva_ledger` | Registre financier immuable. | `transaction_uuid`, `amount`, `tenant_id` |
| `wp_mhmrentiva_commission_policy` | Enregistrements versionnés des politiques de commission. | `version_hash`, `global_rate`, `effective_from` |
| `wp_mhmrentiva_tenants` | Enregistrements multi-locataires et quotas. | `tenant_id`, `status`, `subscription_plan` |
| `wp_mhmrentiva_usage_metrics` | Limites d'utilisation SaaS et suivi des métriques. | `metric_type`, `metric_value`, `cycle_start` |

### 🏗️ Principes d'intégrité des données
- **Immuabilité :** les enregistrements de la table `ledger` ne sont jamais modifiés ni supprimés. Les corrections sont effectuées en créant une nouvelle écriture de contrepassation.
- **Isolation des locataires :** la colonne `tenant_id` est présente dans toutes les tables personnalisées. Les données sont isolées logiquement au niveau de la base de données.
- **Piste d'audit :** les politiques de commission sont signées avec un `version_hash` (SHA-256) afin de constituer une piste d'audit financière.

---

## 🔑 Normes des clés méta

Les données opérationnelles (attributs des véhicules, préférences des clients, etc.) sont stockées dans les tables méta de WordPress selon la convention de préfixe suivante :
`_mhmrentiva_[category]_[field_name]`

| Catégorie | Exemple de clé |
| :--- | :--- |
| **Véhicule** | `_mhmrentiva_vehicle_license_plate` |
| **Réservation** | `_mhmrentiva_booking_payout_status` |
| **Client** | `_mhmrentiva_customer_banned` |

---

## 🧬 Relations entre les tables (ER)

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

## Tables de transfert

Le module Transfert utilise deux tables personnalisées :

| Nom de la table | Rôle | Colonnes essentielles |
| :--- | :--- | :--- |
| `wp_rentiva_transfer_locations` | Points de transfert (aéroport, hôtel, port, etc.) | `name`, `type`, `city`, `lat`, `lng` |
| `wp_rentiva_transfer_routes` | Définitions des itinéraires entre deux lieux | `origin_id`, `destination_id`, `base_price`, `min_price`, `max_price`, `distance_km` |

### Modifications de DatabaseMigrator v3.4.0
- Colonne `city` VARCHAR(100) ajoutée à la table `rentiva_transfer_locations` (pour le filtrage par ville de la place de marché des vendeurs).
- Colonne `max_price` DECIMAL(10,2) ajoutée à la table `rentiva_transfer_routes` (limite supérieure de la fourchette de prix des vendeurs).

---

## Maintenance et développement

- **Migrations :** le schéma de la base de données est défini sous `src/Core/Database/Migrations/`. Les classes `MultiTenantMigration` et `LedgerMigration` effectuent des mises à jour sûres à l'aide de `dbDelta`.
- **Outil d'audit :** la cohérence de la base de données peut être vérifiée avec les commandes CLI `wp mhm-rentiva audit`.

---

## Liste des tables du programme de désinstallation

Les tables suivantes sont supprimées lors de la désinstallation de l'extension :

| Table | Catégorie |
|---|---|
| `wp_mhmrentiva_ledger` | Finances |
| `wp_mhmrentiva_commission_policy` | Finances |
| `wp_mhmrentiva_tenants` | SaaS |
| `wp_mhmrentiva_usage_metrics` | SaaS |
| `wp_mhmrentiva_notification_queue` | Système |
| `wp_mhmrentiva_payment_log` | Système |
| `wp_mhmrentiva_sessions` | Système |
| `wp_rentiva_transfer_locations` | Transfert |
| `wp_rentiva_transfer_routes` | Transfert |

Les anciennes tables `mhm_rentiva_transfer_*` sont également supprimées si elles existent.

## Résumé de la section
- Les données financières essentielles sont gérées via SQL dans les **tables personnalisées**.
- Les tables de transfert prennent en charge la place de marché des vendeurs grâce aux colonnes `city` et `max_price`.
- Les données flexibles sont stockées dans le système **WP Meta**.
- La structure **multi-locataire** propage le paramètre `tenant_id` à travers toutes les couches.
- Le programme de désinstallation supprime 9 tables personnalisées ainsi que les éventuelles anciennes tables.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.23.0 | Ajout des tables de transfert (lieux + itinéraires), des modifications de DatabaseMigrator v3.4.0 (city, max_price) et de la liste des tables du programme de désinstallation (9 tables + anciennes tables). |
| 19.03.2026 | 4.23.0 | Documentation de la base de données réécrite pour l'architecture SaaS et financière. |
