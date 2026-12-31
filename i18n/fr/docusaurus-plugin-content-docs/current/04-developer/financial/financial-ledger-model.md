---
id: financial-ledger-model
title: "Modèle de données du registre (schéma et logique)"
sidebar_label: "Modèle du registre"
sidebar_position: 11
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page détaille le schéma de données du registre immuable, les règles de stockage et la logique financière qui constituent le socle du système financier de MHM Rentiva.
:::

# 🧾 Modèle de données du registre

La table `wp_mhmrentiva_ledger` est le support d'enregistrement définitif de tous les événements financiers. Cette table fonctionne en **ajout seul (Append-Only)** : les lignes existantes ne sont jamais modifiées ni supprimées.

---

## 🏗️ Schéma SQL (schéma technique)

La structure de la table principale utilisée par le système est présentée ci-dessous. `DECIMAL(12,2)` est utilisé pour des calculs financiers précis.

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

## 🔄 Types de transaction et impact sur le solde

La colonne `type` détermine la manière dont la transaction affecte le solde du vendeur :

| Type de transaction (`type`) | Impact sur le solde | Description |
| :--- | :--- | :--- |
| `commission_credit` | **Positif (+)** | Gains issus d'une vente finalisée. |
| `commission_refund` | **Négatif (-)** | Écriture inverse pour une commande remboursée. |
| `payout_debit` | **Négatif (-)** | Versement effectué avec succès au vendeur (sortie). |
| `payout_reversal` | **Positif (+)** | Annulation d'un versement échoué ou retourné. |

---

## 🛡️ Règles métier et sécurité

### 1. Immuabilité
Conformément aux normes d'audit financier, les opérations `UPDATE` ou `DELETE` sur cette table sont strictement interdites. Si une correction est nécessaire, une nouvelle écriture inverse (correction/remboursement) neutralisant l'erreur doit être ajoutée.

### 2. UUID de transaction (idempotence)
Chaque événement financier (paiement d'une commande, approbation d'un versement) génère un UUID à sa source. La contrainte `UNIQUE` au niveau de la base de données empêche le système de traiter deux fois le même événement, au niveau matériel.

### 3. Audit temporel
Toutes les transactions sont horodatées en UTC via la colonne `created_at`. Les champs `policy_id` et `policy_version_hash` permettent de vérifier la politique de commission en vigueur au moment de la transaction, même 2 ans plus tard.

---

## 📊 Logique de calcul du solde

Le solde disponible d'un vendeur s'obtient en additionnant les lignes « validées » (cleared) et « réservées » (reserved). Un crédit `pending` n'est pas encore payable (une tâche planifiée le valide 7 jours après son écriture), et un crédit `held` (dont la commande a cessé d'être payée sans remboursement intégral) n'est pris en compte dans aucun solde, montant en attente, total des gains ni versement tant qu'un administrateur ne l'a pas libéré :

```sql
SELECT SUM(amount) FROM wp_mhmrentiva_ledger 
WHERE vendor_id = %d AND status IN ('cleared', 'reserved');
```

## Résumé de la section
- Le type de données est toujours **DECIMAL** (Float est interdit).
- La structure de la table est en **ajout seul (Append-Only)** et **isolée par locataire (Tenant-Isolated)**.
- Chaque écriture possède un **UUID** unique.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Valeurs de statut, dont `held`, et règle de calcul du solde corrigées. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec le schéma LedgerMigration et la matrice d'impact sur le solde. |
