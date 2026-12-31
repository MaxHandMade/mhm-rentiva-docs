---
title: "Comparaison de véhicules"
description: "Guide d’utilisation et référence technique du module Comparaison de véhicules."
sidebar_position: 19
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Comparaison de véhicules en tant que référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Comparaison de véhicules

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Comparaison de véhicules est conçu pour gérer et présenter aux visiteurs les processus de comparaison de **vehicle** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE À VENIR
Une capture d’écran montrant l’apparence front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_vehicle_comparison vehicle_ids=""]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Comparaison de véhicules »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `vehicle_ids` | `(empty)` | Contrôle le comportement du filtre **fonctionnalité** du module. |
| `max_vehicles` | `4` | Contrôle le comportement d’affichage **général** du module. |
| `show_add_vehicle` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_remove_buttons` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_prices` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_images` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_booking_buttons` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `layout` | `table` | Contrôle le comportement de mise en page **général** du module. |
| `title` | `(empty)` | Contrôle le comportement d’affichage **général** du module. |
| `manual_add` | `0` | Contrôle le comportement d’affichage **général** du module. |
| `class` | `(empty)` | Contrôle le comportement de mise en page **général** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-vehicle-comparison-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Comparaison de véhicules a été alignée sur la structure de documentation standard avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 11.10.2026 | 6.2.0 | `show_features` supprimé : la version 6.2.0 ne le lit plus. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
