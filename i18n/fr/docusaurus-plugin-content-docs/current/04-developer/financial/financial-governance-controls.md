---
id: governance-controls
title: "Contrôles de gouvernance et de sécurité"
sidebar_label: "Contrôles de gouvernance"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit l’analyse des risques, la hiérarchie d’approbation et les mécanismes d’audit du processus financier de versement.
:::

# ⚖️ Contrôles de gouvernance

`GovernanceService` est une couche de gouvernance intelligente conçue pour garantir l’exactitude et la sécurité des transactions financières. Indépendamment des mécanismes financiers, elle répond uniquement à la question : « Qui peut approuver quoi, et avec quel risque ? »

## 🛡️ Couches de sécurité principales

### 1. Contrôles de gel
Avant le lancement de toute transaction, le système effectue une vérification de gel en deux étapes :
- **Gel global :** si le réglage `mhmrentiva_global_payout_freeze` est actif, tous les versements sont immédiatement interrompus.
- **Gel vendeur :** les demandes des vendeurs possédant la méta `_mhmrentiva_vendor_payout_freeze` sont rejetées.

### 2. Moteur de risque (analyse de risque déterministe)
Le système génère un score de risque pour chaque demande de versement selon les critères suivants :
- **Ancienneté du vendeur :** les vendeurs plus récents reçoivent un score de risque plus élevé.
- **Taux d’annulation :** les vendeurs présentant un taux élevé de remboursements/annulations sont signalés pour examen.
- **Limite de montant :** les versements dépassant certains seuils sont automatiquement marqués « Risque élevé ».

### 3. Maker-Checker (principe de la double approbation)
Pour prévenir la fraude interne, aucun administrateur ne peut approuver unilatéralement un versement qu’il a initié ou créé :
- **Maker :** la personne qui a créé la demande ou effectué l’examen initial.
- **Checker :** une autre personne autorisée qui donne l’approbation finale.
- *Exception :* seuls les administrateurs principaux disposant de la capacité `mhmrentiva_override_maker_checker` peuvent contourner cette règle (et l’action est enregistrée dans le journal forensique).

---

## 🔄 Flux de travail de gouvernance

```mermaid
graph TD
    A[Payout Request] --> B{Freeze Check}
    B -- Active --> Error[Transaction Rejected]
    B -- Inactive --> C[Risk Engine: Score Context]
    
    C --> D{Risk Level?}
    D -- High Risk --> E[Auto-Flag & Freeze]
    D -- Mid/Low --> F{Level 1 Approval}
    
    F --> G{Maker == Checker?}
    G -- Yes --> H{Bypass Capability?}
    H -- No --> Error
    H -- Yes --> I[Level 2 Final Approval]
    G -- No --> I
    
    I --> J[Time-Lock: Cooling Period]
    J --> K[Atomic Execute]
```

---

## 🏛️ Piste d’audit

Toutes les décisions de gouvernance sont stockées de manière **immuable** dans la table `wp_mhmrentiva_payout_audit` :
- **Hachage IP :** la trace IP de l’acteur est stockée en SHA-256 afin de préserver la confidentialité.
- **Constantes d’action :** des actions telles que `submit_payout`, `review_payout`, `finalize_payout`, `bypass_time_lock` sont enregistrées.
- **Métadonnées JSON :** le score de risque actuel, l’état du flux de travail et les détails contextuels sont horodatés sur chaque événement.

---

## ⏳ Verrous temporels
Les versements de montant élevé approuvés sont placés dans la phase `STATE_TIME_LOCKED`. Pendant cette période, les fonds sont réservés mais ne sont pas immédiatement envoyés au canal de paiement (Webhook). Cette « période de réflexion » constitue la dernière ligne de défense pour annuler les transactions erronées ou suspectes.

## Résumé de la section
- Hiérarchie de sécurité : **Gel > Moteur de risque > Maker-Checker > Verrou temporel**.
- Toutes les décisions sont traçables de façon permanente dans la table **payout_audit**.
- `GovernanceService` prévient les abus de processus, pas les erreurs financières.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter le moteur de risque et la structure Maker-Checker de GovernanceService. |
