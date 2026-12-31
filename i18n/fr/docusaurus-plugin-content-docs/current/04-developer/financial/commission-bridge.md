---
id: commission-bridge
title: "Passerelle de commission WooCommerce"
sidebar_label: "Passerelle de commission"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit comment le composant `CommissionBridge` gère le flux de données entre les commandes WooCommerce et le cœur financier de MHM Rentiva (Ledger).
:::

# 🌉 Passerelle de commission WooCommerce

`CommissionBridge` sert d’intermédiaire entre la couche e-commerce (WooCommerce) et la couche d’enregistrement financier (Ledger). Elle écoute les événements des commandes et les convertit en écritures financières dans le Ledger.

## 🚀 Événements déclencheurs (hooks)

La passerelle fonctionne en surveillant les événements WooCommerce critiques suivants :

- **`woocommerce_payment_complete`** : déclenché lorsque le paiement est effectué avec succès.
- **`woocommerce_order_status_processing`** : déclenché lorsqu’une commande passe à l’état En cours. La commission est écrite à ce moment-là, dès que l’argent est disponible.
- **`woocommerce_order_status_completed`** : déclenché lorsqu’une commande est marquée comme terminée, manuellement ou automatiquement.
- **`woocommerce_order_status_changed`** : utilisé pour suspendre un crédit lorsqu’une commande payée cesse de l’être.
- **`woocommerce_order_refunded`** : utilisé pour créer une écriture d’annulation lors des opérations de remboursement.

### Quand la commission est écrite

Un crédit est écrit pour **chaque commande payée** d’une réservation portant sur le véhicule d’un vendeur (acompte, solde, modification de prix), chacun avec son propre UUID, lorsque la commande est En cours, Terminée ou Remboursée. Les moyens de paiement listés dans le filtre `mhmrentiva_pro_unpaid_processing_methods` (par défaut `array( 'cod' )`, paiement à la livraison) passent à l’état En cours avant que l’argent ne soit encaissé ; leur commission n’est donc écrite que lorsque la commande est **Terminée**.

### Crédits suspendus

Si une commande payée passe à l’état `cancelled`, `on-hold`, `pending` ou `failed` sans remboursement intégral, aucune ligne d’annulation n’est écrite. Le statut du crédit dans le registre devient `held`, statut qui n’est pris en compte par aucun solde, montant en attente, total des gains ou versement, et que la tâche de compensation ignore. Une notification administrateur (**Libérer la commission**, **Rembourser la commande**, **Ouvrir la commande**) permet de trancher ; un remboursement intégral via WooCommerce lève la suspension une fois que ses lignes de remboursement ont annulé le crédit. Une commande qui contient une réservation payée en ligne avec d’autres articles ne peut pas être attribuée : aucun crédit n’est écrit et la notification propose **Clôturer sans commission**.

---

## 🔄 Flux de traitement financier

Lorsqu’une commande est payée, le système suit les étapes suivantes :

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Fonctionnalités et logique clés

### 1. Idempotence (prévention des écritures en double)
Un **UUID** unique au format `pay_cmp_{order_id}_{booking_id}` est généré pour chaque écriture. Même si WooCommerce déclenche plusieurs fois le même événement, la classe `Ledger` empêche les écritures en double grâce à cet UUID.

### 2. Gestion des remboursements et des écritures d’annulation
Lorsqu’une commande est remboursée (`on_order_refunded`), au lieu de supprimer l’écriture existante, le système crée une nouvelle **écriture de remboursement** avec des valeurs opposées (solde `-`). Cela est indispensable à l’intégrité de la piste d’audit financière.

### 3. Synchronisation des métriques
Dès qu’une écriture financière est enregistrée dans le Ledger, `MetricCacheManager` est déclenché afin que les graphiques de performance par vendeur et par véhicule soient mis à jour immédiatement.

---

## 📋 Correspondance des données

| Champ WooCommerce | Champ Ledger | Description |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Indique que la source est une commande WC. |
| `order_total` | `gross_amount` | Montant total TTC. |
| `currency` | `currency` | Devise de la commande. |
| `_mhmrentiva_booking_id` | `reference_id` | Référence de réservation MHM Rentiva. |

## Résumé de la section
- `CommissionBridge` convertit les événements WooCommerce en structures de transaction financières.
- La **logique d’écriture d’annulation** empêche la suppression de données.
- L’utilisation d’**UUID** garantit la cohérence des données (idempotence).

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Commission écrite à l’état En cours pour chaque commande payée ; crédits suspendus. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec la logique de remboursement et les détails sur l’idempotence. |
