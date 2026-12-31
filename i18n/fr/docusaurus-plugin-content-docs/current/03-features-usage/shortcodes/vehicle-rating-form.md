---
title: "Formulaire d'évaluation de véhicule"
description: "Guide d'utilisation et référence technique du module Formulaire d'évaluation de véhicule."
sidebar_position: 21
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Formulaire d'évaluation de véhicule sous forme de référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Formulaire d'évaluation de véhicule

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Formulaire d'évaluation de véhicule est conçu pour gérer et présenter aux visiteurs des formulaires d'avis de **support** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE À VENIR
Une capture d'écran montrant l'apparence côté front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_vehicle_rating_form vehicle_id=""]
```

Vous pouvez également l'insérer visuellement depuis l'éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Vehicle Rating Form »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Par défaut | Description |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Contrôle le comportement de filtrage des **fonctionnalités** du module. |
| `show_rating_display` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_form` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_ratings_list` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `class` | `(empty)` | Contrôle le comportement de mise en page **générale** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur les performances
- **Mise en cache intelligente :** les requêtes à la base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-vehicle-rating-form-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Formulaire d'évaluation de véhicule a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d'image ajouté. |
