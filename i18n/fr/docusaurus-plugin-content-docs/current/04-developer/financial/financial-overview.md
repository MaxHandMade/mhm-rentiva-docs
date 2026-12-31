---
id: financial-overview
title: "Vue d’ensemble du système financier"
sidebar_label: "Vue financière"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition
Lite gratuite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page résume le cœur financier (Financial Core) de MHM Rentiva, la logique de calcul des commissions et les normes de sécurité des données.
:::

# 💰 Vue d’ensemble du système financier

Le système financier au cœur de MHM Rentiva repose sur des calculs de haute précision et sur une structure de données auditable. Le système enregistre chaque transaction selon une approche de **registre immuable** (Immutable Ledger).

## 🏗️ Composants principaux

Les opérations financières sont gérées par les moteurs suivants :

| Composant | Responsabilité |
| :--- | :--- |
| `CommissionResolver` | Moteur de décision qui détermine la politique de commission la plus appropriée pour une réservation. |
| `Ledger` | Service qui écrit de manière atomique tous les mouvements monétaires dans la table `wp_mhmrentiva_ledger`. |
| `PayoutService` | Couche qui calcule les gains des vendeurs et gère les demandes de versement. |
| `GovernanceService` | Contrôle les limites financières, les contrôles de risque et les autorisations. |
| `PolicyRepository` | Stocke les politiques de commission versionnées et les accords entreprise. |

---

## 🔄 Flux des données financières

Lorsqu’une réservation est finalisée, le système financier est déclenché dans l’ordre suivant :

```mermaid
graph TD
    A[Booking Completed] --> B[CommissionResolver]
    B --> C{Policy Found?}
    C -- Yes --> D[Calculate Commission]
    D --> E[Ledger::record]
    E --> F[Financial Ledger Entry]
    F --> G[Update Vendor Balance]
    G --> H[Payout Request Can Be Created]
```

---

## 📉 Hiérarchie de résolution des commissions (ordre de décision)

Le système détermine le taux à appliquer à une réservation selon l’ordre de priorité suivant :

1.  **Par véhicule (Vehicle Override) :** si un taux de commission personnalisé est défini dans les réglages du véhicule, c’est celui-ci qui est utilisé.
2.  **Par vendeur (Vendor Override) :** si un accord personnalisé existe pour le vendeur, il est appliqué.
3.  **Système de paliers (Tier Discount) :** une remise ou une majoration peut être appliquée en fonction des performances du vendeur.
4.  **Politique globale (Global Policy) :** si aucune règle ne correspond, le taux par défaut défini dans les réglages globaux du système est appliqué.

---

## 🛡️ Principes de sécurité financière (invariants)

- **Immuabilité :** un enregistrement de la table `ledger` n’est jamais supprimé ni soumis à un `UPDATE`. Les transactions erronées sont corrigées au moyen d’une « écriture de contrepassation » (Offsetting Entry).
- **Opérations atomiques :** le calcul de la commission et l’écriture dans le registre (Ledger) s’effectuent comme une seule unité (transaction atomique).
- **Piste d’audit :** chaque mouvement financier est signé avec l’utilisateur qui l’effectue et un horodatage.
- **Idempotence :** la création d’écritures de commission en double pour une même réservation est empêchée au niveau de l’application.

## Résumé de la section
- Le système financier fonctionne selon le principe du **registre d’abord** (Ledger-first).
- Les décisions sont prises de manière hiérarchique par le `CommissionResolver` modulaire.
- Toutes les données sont stockées conformément aux exigences d’audit financier.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Vue d’ensemble financière mise à jour pour refléter la hiérarchie v1.9 et l’architecture du registre (Ledger). |
