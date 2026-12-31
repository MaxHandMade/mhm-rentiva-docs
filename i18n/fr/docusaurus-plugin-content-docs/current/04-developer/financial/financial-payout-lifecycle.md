---
id: financial-payout-lifecycle
title: "Cycle de vie d’un versement (machine à états)"
sidebar_label: "Cycle de vie du versement"
sidebar_position: 12
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit les états du flux de travail, les règles de transition et les barrières de sécurité par lesquels passe une demande de versement, de sa création à sa finalisation.
:::

# 🔄 Cycle de vie d’un versement

MHM Rentiva utilise une **machine à états d’approbation** stricte pour gérer les processus de versement. Chaque transition est soumise à la fois au score de risque du système et à une intervention humaine (Maker-Checker).

---

## 🏗️ États

Chaque demande de versement dans le système se trouve dans l’un des états suivants :

| État | Code | Description |
| :--- | :--- | :--- |
| **En attente** | `pending` | Demande tout juste créée, en attente de l’analyse de risque. |
| **En cours d’examen** | `under_review` | Étape d’examen manuel pour les demandes à risque moyen. |
| **Approuvé – étape 1** | `approved_stage_1` | Approbation de premier niveau obtenue (examen terminé). |
| **Approuvé – étape 2** | `approved_stage_2` | Étape d’approbation finale (finalisation). |
| **Verrouillé dans le temps** | `time_locked` | Approuvé, mais en attente pendant la « période de réflexion ». |
| **Exécuté** | `executed` | Versement effectué avec succès (registre clôturé). |
| **Rejeté** | `rejected` | Demande rejetée, solde restitué au vendeur. |

---

## 🌳 Diagramme de transition des états

```mermaid
stateDiagram-v2
    [*] --> Pending
    
    Pending --> UnderReview: Medium Risk
    Pending --> ApprovedStage2: Low Risk (Fast Track)
    Pending --> Rejected: Failed Check
    
    UnderReview --> ApprovedStage1: Reviewer Approved
    UnderReview --> Rejected: Reviewer Denied
    
    ApprovedStage1 --> ApprovedStage2: Finalizer Approved
    
    ApprovedStage2 --> TimeLocked: Locked for Cooling
    
    TimeLocked --> Executed: Lock Expired / Bypassed
    TimeLocked --> Rejected: Fraud Detected During Lock
    
    Executed --> [*]
    Rejected --> [*]
```

---

## 🛡️ Règles de transition

### 1. Séparation Maker-Checker
La personne qui approuve un versement (`Checker`) ne peut pas être celle qui l’a initié ou préparé (`Maker`). Cette règle est appliquée au niveau du code (`ApprovalStateMachine::validate_transition`) afin de prévenir les fraudes internes.

### 2. Procédure accélérée
Les demandes dont le score de risque est **FAIBLE** peuvent passer directement de `Pending` à `Approved Stage 2`, sans passer par `Under Review`. Il s’agit d’une facilité accordée aux vendeurs de confiance afin de réduire la charge opérationnelle.

### 3. Mises à jour atomiques
Les transitions d’état sont exécutées de manière **atomique** dans la base de données. La requête `UPDATE ... WHERE current_state = old_state` empêche deux administrateurs d’agir simultanément sur la même demande de versement (situation de concurrence).

---

## ⏳ Verrouillage temporel et finalisation
Lorsque `Approved Stage 2` est accordé, le solde est déduit de manière atomique du registre en tant que `payout_debit`, mais le paiement physique n’est pas encore envoyé. Les fonds restent en attente avec le statut `Time Locked`. À l’expiration de la période de verrouillage, le système fait automatiquement passer le versement à `Executed`.

## Résumé de la section
- Les transitions d’état sont encadrées par **une matrice stricte** ; aucune transition arbitraire n’est possible.
- Le principe **Maker-Checker** est le pilier fondamental de la sécurité du système.
- Le **verrouillage temporel** offre une possibilité de « Retour en arrière » pour les transactions erronées.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec la matrice d’états ApprovalStateMachine et la logique de verrouillage temporel. |
