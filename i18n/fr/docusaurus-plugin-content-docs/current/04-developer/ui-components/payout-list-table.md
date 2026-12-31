---
id: payout-list-table
title: "Tableau de liste des versements (interface d'administration)"
sidebar_label: "Tableau des versements"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Ce document décrit les capacités techniques et le flux opérationnel de la classe `PayoutListTable`, qui gère l'écran « Demandes de versement » dans le panneau d'administration.
:::

# 🧾 Tableau de liste des versements

`PayoutListTable` est le principal composant d'interface côté administration de la couche de gouvernance financière de MHM Rentiva. Basé sur la classe `WP_List_Table`, il présente des données financières complexes dans un format lisible et exploitable.

---

## 🏗️ Responsabilités principales

1.  **Vue analytique :** affichage en temps réel des soldes des vendeurs et des montants de versement demandés.
2.  **Filtrage sécurisé :** liste uniquement les demandes de versement dans un état valide.
3.  **Gestion des transactions :** approbation groupée et intégration de l'export CSV.

---

## 📊 Structure des colonnes et sources de données

Chaque colonne du tableau est alimentée par différentes couches de la base de données :

| Colonne | Source de données | Description |
| :--- | :--- | :--- |
| **Vendeur** | `WP_User` | Nom d'affichage et ID du vendeur ayant soumis la demande. |
| **Montant** | `post_meta` | Montant du versement demandé (formaté avec `wc_price`). |
| **Solde** | `Ledger` | Solde actuellement disponible du vendeur dans la table Ledger. |
| **État** | `post_status` | État de la demande (En attente, Approuvée, Rejetée). |
| **Demandée le**| `post_date` | Date de création de la demande (avec normalisation GMT). |

---

## ⚡ Actions groupées

### Approbation groupée
Les administrateurs peuvent sélectionner plusieurs demandes et déclencher le mécanisme d'approbation central :
- **Méthode :** `process_bulk_approve()`
- **Fonctionnement :** appelle `GovernanceService::process_approval` pour chaque ID sélectionné.
- **Idempotence :** seules les demandes `pending` sont traitées ; celles déjà approuvées sont ignorées (protection contre le double débit).

---

## 🔄 États et codes couleur

Le tableau représente les états des transactions avec des couleurs dynamiques :
- 🟡 **En attente :** en attente d'approbation.
- 🔵 **Approuvée :** approuvée (ordre de paiement émis).
- 🟢 **Confirmée :** finalisée (terminée côté banque/processeur de paiement).
- 🔴 **Rejetée / Échouée :** rejetée ou une erreur s'est produite.

## 🛡️ Sécurité et autorisations

- **Capacité :** la capacité `mhmrentiva_approve_payout` est requise pour effectuer des actions groupées.
- **Nonce :** toutes les actions groupées passent par la sécurité WP standard.
- **Garde d'idempotence :** dans `PayoutListTable`, une vérification `post_status` est effectuée avant chaque opération afin d'empêcher un traitement en double au niveau du code.

## Résumé de la section
- `PayoutListTable` est un outil d'administration interne qui affiche le registre financier.
- Les données sont récupérées de manière hybride depuis `Ledger` et `post_meta`.
- L'approbation groupée passe par le filtre **GovernanceService**.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Classe PayoutListTable mise à jour avec l'approbation groupée et l'intégration du registre (ledger). |
