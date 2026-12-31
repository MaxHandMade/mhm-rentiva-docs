---
id: list-table-overview
title: "Normes des tableaux de liste (AbstractListTable)"
sidebar_label: "Notes sur les tableaux de liste"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit la classe `AbstractListTable` — le socle de tous les tableaux du panneau d’administration de MHM Rentiva — ainsi que les normes d’affichage des données qu’elle impose.
:::

# 📋 Normes des tableaux de liste

MHM Rentiva utilise une couche **abstraite** qui modernise la classe native `WP_List_Table` de WordPress et élimine la duplication de code.

---

## 🏗️ Architecture d’AbstractListTable

`AbstractListTable` gère de manière centralisée les besoins communs à tous les sous-tableaux (Paiements, Clients, Messages, etc.) :
- **Pagination automatique :** gestion de la limite et du décalage (offset) via `set_pagination_args`.
- **Tri :** application automatique d’une logique ASC/DESC par colonne.
- **Recherche :** intégration de la recherche globale via le paramètre `s`.
- **Sécurité (nonce) :** vérification automatique du nonce pour les actions groupées.

---

## 🛠️ Créer un tableau de liste

Pour ajouter un nouveau tableau au système, étendez la classe `AbstractListTable` et implémentez les méthodes suivantes :

| Méthode | Rôle |
| :--- | :--- |
| `get_singular_name()` | Nom au singulier (par ex. `payout`). |
| `get_plural_name()` | Nom au pluriel (par ex. `payouts`). |
| `get_data_query_args()` | Arguments de récupération des données (compatibles `WP_Query`). |
| `get_total_count()` | Nombre total d’enregistrements (pour la pagination). |
| `process_bulk_action()` | Logique des actions groupées (Approuver, Supprimer, etc.). |

---

## 🔄 Flux de préparation des données

```mermaid
graph TD
    A[prepare_items] --> B[handle_bulk_actions]
    B --> C[get_pagenum & per_page]
    C --> D[get_paginated_data]
    D --> E[apply_sorting & apply_custom_filters]
    E --> F[WP_Query]
    F --> G[populate items array]
```

---

## 🧩 Méthodes d’assistance intégrées

Les sous-classes peuvent utiliser des méthodes intégrées au lieu de structures HTML complexes :
- **`render_status_badge()` :** convertit les codes de statut en badges colorés.
- **`format_price()` :** formate les devises et les séparateurs de milliers.
- **`render_row_actions()` :** génère des liens d’action rapide tels que Modifier/Supprimer.
- **`create_view_link()` :** fournit un lien sécurisé vers la page de détail d’un élément.

## 🛡️ Protocole de sécurité

- **Application du nonce :** toutes les actions groupées sont vérifiées via `mhmrentiva_listtable_nonce`.
- **Redirections :** `wp_safe_redirect` est utilisé après les actions groupées afin d’éviter les erreurs de « renvoi du formulaire ».
- **Assainissement :** tous les paramètres de filtre transmis au tableau passent par `sanitize_text_field_safe`.

## Résumé de la section
- Les nouveaux tableaux doivent toujours utiliser la classe `AbstractListTable`.
- La logique de récupération des données doit être encapsulée dans `get_data_query_args`.
- `safe_output` ou les fonctions d’échappement de WordPress sont obligatoires à tous les niveaux de sortie.

## Historique des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page entièrement réécrite pour refléter l’architecture centrale d’AbstractListTable. |
