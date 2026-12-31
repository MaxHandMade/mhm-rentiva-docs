---
title: "Favoris du compte"
description: "Guide d'utilisation et référence technique du module Favoris du compte."
sidebar_position: 3
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Favoris du compte en tant que référence standard, en couvrant à la fois ses aspects techniques et opérationnels.
:::

# 🚗 Favoris du compte

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Favoris du compte est conçu pour gérer et présenter aux visiteurs les favoris du **compte** sur la plateforme MHM Rentiva.

## Utilisation

![Vue front-end de ce code court](/img/docs/screens/sc-my-favorites.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_my_favorites limit="12"]
```

Vous pouvez également l'insérer visuellement depuis l'éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Account Favorites »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `limit` | `12` | Nombre maximal d'éléments à afficher. |
| `columns` | `3` | Contrôle le comportement **général** de mise en page du module. |
| `orderby` | `date` | Contrôle le comportement **général** de tri du module. |
| `order` | `DESC` | Contrôle le sens de tri **général** du module. |
| `show_image` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_title` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_price` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_features` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_rating` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_booking_button` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_favorite_button` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `layout` | `grid` | Contrôle le comportement **général** de mise en page du module. |
| `no_results_text` | `__(You have no favorite vehicles yet.` | Contrôle le comportement du **contenu** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes en base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Détails de la carte véhicule

Les favoris utilisent la même carte véhicule que la grille des véhicules. Le prix et le bouton **Effectuer la réservation** s'adaptent à la largeur de la carte (empilés dans une carte étroite, côte à côte dans une carte large), et le kilométrage ainsi que la cylindrée suivent la langue de la page (« 18,500 km » en anglais, « 18.500 km » en turc).

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-my-favorites-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Favoris du compte a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 18.11.2026 | 6.4.0 | Mise en page de la carte et format des nombres documentés. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_remove_button` et `show_added_date` supprimés : la version 6.2.0 ne les lit plus. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d'image ajouté. |
