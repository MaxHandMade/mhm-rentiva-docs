---
title: "Témoignages"
description: "Guide d’utilisation et référence technique du module Témoignages."
sidebar_position: 15
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Témoignages en tant que référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Témoignages

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Témoignages est conçu pour gérer et présenter aux visiteurs les avis de **support** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE BIENTÔT DISPONIBLE
Une capture d’écran montrant l’apparence côté front-end (visible par les visiteurs) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_testimonials limit="apply_filters(mhmrentiva_testimonials_limit"]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Testimonials »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `limit` | `apply_filters(mhmrentiva_testimonials_limit` | Nombre maximal d’éléments à afficher. |
| `rating` | `apply_filters(mhmrentiva_testimonials_rating` | Contrôle le comportement du filtre de **fonctionnalité** du module. |
| `vehicle_id` | `apply_filters(mhmrentiva_testimonials_vehicle_id` | Contrôle le comportement du filtre de **fonctionnalité** du module. |
| `orderby` | `apply_filters(mhmrentiva_testimonials_orderby` | Contrôle le comportement **général** de tri du module. |
| `order` | `apply_filters(mhmrentiva_testimonials_order` | Contrôle le sens **général** de tri du module. |
| `show_rating` | `apply_filters(mhmrentiva_testimonials_show_rating` | Contrôle le comportement **général** d’affichage du module. |
| `show_date` | `apply_filters(mhmrentiva_testimonials_show_date` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_vehicle` | `apply_filters(mhmrentiva_testimonials_show_vehicle` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_customer` | `apply_filters(mhmrentiva_testimonials_show_customer` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `layout` | `apply_filters(mhmrentiva_testimonials_layout` | Contrôle le comportement **général** de mise en page du module. |
| `columns` | `apply_filters(mhmrentiva_testimonials_columns` | Contrôle le comportement **général** de mise en page du module. |
| `auto_rotate` | `apply_filters(mhmrentiva_testimonials_auto_rotate` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `class` | `apply_filters(mhmrentiva_testimonials_class` | Contrôle le comportement **général** de mise en page du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes à la base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-testimonials-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Témoignages a été alignée sur la structure standard de la documentation, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
