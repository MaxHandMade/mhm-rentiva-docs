---
id: financial-commission-policy
title: "Système de commissions et de politiques"
sidebar_label: "Commissions et politiques"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page explique comment les taux de commission sont déterminés, comment fonctionnent les politiques versionnées (`PolicyService`) et comment opèrent les incitations à la performance (`TierService`).
:::

# 🏷️ Système de commissions et de politiques

MHM Rentiva utilise une **hiérarchie de résolution des commissions** multicouche et déterministe pour calculer les taux de commission. Le système prend en charge à la fois des règles globales et des accords commerciaux personnalisés (dérogations).

## 📉 Hiérarchie de résolution

`CommissionResolver` détermine le taux applicable à une réservation au moyen d’une vérification à 4 niveaux, du plus spécifique au plus général :

| Priorité | Niveau | Méta / Source | Description |
| :--- | :--- | :--- | :--- |
| **1** | **Dérogation véhicule** | `_mhmrentiva_vendor_commission_rate` | Si un taux spécifique est attribué au véhicule lui-même, il a la priorité la plus élevée. |
| **2** | **Dérogation vendeur** | `_mhmrentiva_vendor_commission_rate` | Si un taux spécifique est attribué à l’utilisateur vendeur (et qu’aucune dérogation véhicule n’existe), il s’applique. |
| **3** | **Incitation par palier** | `TierService` | Une remise supplémentaire est appliquée en plus du taux global, en fonction des performances du vendeur au cours des 30 derniers jours. |
| **4** | **Politique globale** | `CommissionPolicy` | Si aucune autre règle ne correspond, le taux de la politique par défaut du système est appliqué. |

---

## 🌳 Arbre de décision de résolution des commissions

```mermaid
graph TD
    Start[Commission Calculation Started] --> V{Vehicle Override exists?}
    V -- Yes --> VR[Rate = Vehicle Rate]
    V -- No --> Vend{Vendor Override exists?}
    
    Vend -- Yes --> VendR[Rate = Vendor Rate]
    Vend -- No --> Tier{Eligible for Tier System?}
    
    Tier -- Yes --> TierR[Rate = Policy - Tier Discount]
    Tier -- No --> GP[Rate = Global Policy Rate]
    
    VR --> Result[CommissionResult]
    VendR --> Result
    TierR --> Result
    GP --> Result
```

---

## 📜 Versionnage et audit des politiques

Chaque taux de commission du système est lié à un objet **Politique** (`MHMRentiva\Core\Financial\CommissionPolicy`).

- **Hachage immuable :** un `version_hash` unique est généré à chaque modification de politique.
- **Cohérence de l’audit :** lorsqu’une écriture du registre est créée, les valeurs actuelles de `policy_id` et `version_hash` sont apposées sur l’enregistrement. Cela permet de prouver pourquoi un taux donné a été utilisé, même 2 ans plus tard.
- **Résolution temporelle :** la méthode `PolicyService::resolve_policy_at()` retrouve la politique qui était active au moment de la création de la réservation. Les mises à jour rétroactives n’altèrent pas les anciens enregistrements.

---

## 💎 Système de paliers et d’incitations

`TierService` est conçu pour récompenser les vendeurs réalisant un volume de ventes élevé :
- **Vérification du revenu net :** calculé à partir du solde « Validé » des 30 derniers jours.
- **Remise cumulative :** la remise de palier s’applique uniquement en plus de la **politique globale**. Les vendeurs bénéficiant d’un accord personnalisé (dérogation) ne peuvent pas profiter en plus de la remise de palier.

## Résumé de la section
- Ordre de résolution : **Véhicule > Vendeur > Palier > Global**.
- Toutes les décisions reposent sur des politiques **déterministes** et **versionnées**.
- Un instantané de la politique est enregistré à chaque calcul pour l’audit financier.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec la hiérarchie à 4 niveaux et la logique de remise par palier. |
