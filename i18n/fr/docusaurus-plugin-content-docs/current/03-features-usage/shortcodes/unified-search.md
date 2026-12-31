---
title: "Recherche unifiée"
description: "Guide d’utilisation et référence technique du module Recherche unifiée."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Recherche unifiée sous forme de référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Recherche unifiée

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Recherche unifiée est conçu pour gérer et présenter aux visiteurs les processus de recherche de **véhicules** sur la plateforme MHM Rentiva.

## Utilisation

![Aperçu côté front-end de ce code court](/img/docs/screens/sc-unified-search.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_unified_search default_tab="default"]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Unified Search »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `default_tab` | `default` | Contrôle le comportement du **flux de travail** du module. |
| `default_tab_alias` | `defaultTab` | Contrôle le comportement du filtre de **fonctionnalités** du module. |
| `show_rental_tab` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_transfer_tab` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_location_select` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_time_select` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_date_picker` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_dropoff_location` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_pax` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_luggage` | `default` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `service_type` | `both` | Contrôle le comportement du filtre de **fonctionnalités** du module. |
| `redirect_page` | `default` | Contrôle le comportement du **flux de travail** du module. |
| `search_layout` | `horizontal` | `horizontal` ou `vertical` (empile les champs). Remplace `layout`, que la version 6.2.0 ne lit plus. |
| `style` | `glass` | Contrôle le comportement de **mise en page** du module. |
| `location_required` | `0` | Détermine si la sélection d’un lieu est obligatoire. `1` (obligatoire) ou `0` (facultative). |
| `class` | `(empty)` | Contrôle le comportement de mise en page **générale** du module. |

### Comportement des champs obligatoires

Le caractère obligatoire des champs du formulaire de recherche diffère selon l’onglet :

- **Onglet Location :** le caractère obligatoire des champs est conditionnel et dépend du réglage global `mhmrentiva_fields_required`. La valeur par défaut est `0` (non obligatoire).
- **Jours de location :** la barre de recherche s’ouvre sur la **Durée de location par défaut (jours)** définie dans les réglages de réservation (jamais en dessous de la durée minimale de location) au lieu d’une durée fixe de 3 jours. La carte de réservation de la page du véhicule suit ce même réglage.
- **Onglet Transfert :** les champs de transfert (`origin_id`, `destination_id`, `date`, `luggage_count`, `luggage_large`) sont toujours obligatoires (codé en dur `required`). Le transfert étant un service basé sur un trajet, ces champs ne peuvent pas être laissés vides.

:::tip Gestion des réglages
La valeur `mhmrentiva_fields_required` peut être modifiée via **MHM Rentiva > Réglages**. Ce réglage n’affecte que l’onglet location ; l’onglet transfert est toujours obligatoire.
:::

## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes en base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Lieux de prise en charge

La liste des lieux de prise en charge est regroupée par ville de chaque lieu. Les lieux sans ville sont placés sous **Autre**. S’il ne reste alors qu’un seul groupe, la liste n’est pas regroupée.

## Dates non réservables

Si un visiteur choisit une date de restitution antérieure à la prise en charge, ou une heure de prise en charge déjà passée, la page de résultats explique le problème et propose **Modifier les dates** au lieu d’indiquer qu’aucun véhicule n’est disponible.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-unified-search-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Recherche unifiée a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 15.12.2026 | 6.6.2 | Les lieux de prise en charge sont regroupés par ville. |
| 02.12.2026 | 6.5.1 | La barre de recherche s’ouvre sur la Durée de location par défaut (jours). |
| 18.11.2026 | 6.4.0 | Ajout d’une remarque sur les dates non réservables. |
| 11.10.2026 | 6.2.0 | `filter_categories` et `layout` supprimés : la version 6.2.0 ne les lit plus. Utilisez `search_layout="vertical"` au lieu de `layout`. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 27.03.2026 | 4.22.1 | Ajout du paramètre `location_required`. Documentation du caractère obligatoire des champs (fields_required) : conditionnel pour la location, toujours obligatoire pour le transfert. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et ajout d’un espace réservé pour l’image. |
