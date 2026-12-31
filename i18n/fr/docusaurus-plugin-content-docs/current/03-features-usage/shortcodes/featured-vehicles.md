---
title: "Véhicules en vedette"
description: "Guide d'utilisation et référence technique du module Véhicules en vedette."
sidebar_position: 12
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Véhicules en vedette sous la forme d'une référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Véhicules en vedette

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Véhicules en vedette est conçu pour gérer et présenter aux visiteurs des fiches de **véhicules** sur la plateforme MHM Rentiva.

## Utilisation

![Affichage front-end de ce code court](/img/docs/screens/sc-featured-vehicles.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_featured_vehicles limit="6"]
```

Vous pouvez également l'insérer visuellement depuis l'éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Véhicules en vedette »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `ids` | `(empty)` | Liste d'ID séparés par des virgules (par ex. `12,15,44`). |
| `category` | `(empty)` | Contrôle le comportement de filtrage des **fonctionnalités** du module. |
| `limit` | `6` | Nombre maximal d'éléments à afficher. |
| `layout` | `grid` | Contrôle le comportement **général** de mise en page du module. |
| `columns` | `3` | Contrôle le comportement **général** de mise en page du module. |
| `autoplay` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `interval` | `5000` | Contrôle le comportement de **mise en page** du module. |
| `orderby` | `date` | Contrôle le comportement **général** de tri du module. |
| `order` | `DESC` | Contrôle le sens de tri **général** du module. |
| `show_price` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_rating` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_category` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_booking_button` | `1` | Affiche le bouton de réservation sur chaque carte. `1` (activé) ou `0` (désactivé). Remplace `show_book_button`, que la version 6.2.0 ne lit plus. |
| `show_features` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `max_features` | `5` | Contrôle le comportement de filtrage des **fonctionnalités** du module. |
| `show_brand` | `0` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_compare_button` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `show_favorite_button` | `1` | Contrôle le comportement **général** d'affichage du module. |
| `image_size` | `medium_large` | Contrôle le comportement de **mise en page** du module. |
| `filter_brands` | `(empty)` | Contrôle le comportement de requête des **données** du module. |
| `filter_categories` | `(empty)` | Contrôle le comportement de filtrage des **fonctionnalités** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes en base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Détails de la carte de véhicule

- **Services obligatoires inclus dans le total :** lorsque la page est ouverte avec des dates (par exemple depuis une recherche), chaque carte affiche le total pour la période. Si vous avez marqué certains services supplémentaires comme obligatoires, une ligne sous le total les mentionne, par exemple « Service obligatoire inclus : Assurance tous risques 25 » (plusieurs services sont listés séparés par des virgules avec un montant combiné ; un service facturé à la journée est multiplié par le nombre de jours). Une carte sans dates affiche le prix journalier et aucune ligne de ce type.
- **Prix journalier avec dates :** lorsque des dates sont choisies, le prix journalier d'une carte provient du même calcul que le total, de sorte que les tarifs saisonniers et de week-end apparaissent dans les deux.
- **Ligne du concessionnaire (Pro) :** sous le titre d'un véhicule de location appartenant à un vendeur, la carte affiche une étiquette **Concessionnaire**, le nom du vendeur (un lien vers le profil du vendeur) et la note, le cas échéant. Les développeurs peuvent y afficher leur propre ligne avec le filtre `mhmrentiva_vehicle_card_dealer_line` (voir [Hooks et filtres](../../04-developer/core/hooks-and-filters.md)).
- **Disposition du prix et du bouton :** c'est la largeur de la carte elle-même qui détermine la disposition. Dans une carte étroite (par exemple les véhicules en vedette sur la page d'accueil, ou une page de véhicules sur trois colonnes), le prix se trouve au-dessus du bouton **Effectuer la réservation** ; dans une carte large (par exemple les résultats de recherche avec dates), ils sont côte à côte. Les cartes d'une même rangée ont toujours le même aspect.
- **Format des nombres :** le kilométrage et la cylindrée suivent la langue de la page : en anglais « 18,500 km » et « 1.6 L », en turc « 18.500 km » et « 1,6 L ».
- **Colonnes :** `columns` est le nombre maximal de cartes que le carrousel affiche simultanément. Il mesure sa propre largeur, de sorte qu'une zone de contenu étroite affiche moins de cartes (chacune d'au moins 240 px de large).

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-featured-vehicles-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Véhicules en vedette a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 27.12.2026 | 6.8.0 | Le nombre de cartes suit la largeur du carrousel ; `columns` est le maximum. |
| 02.12.2026 | 6.5.1 | Le prix journalier avec dates utilise le même calcul que le total ; ligne du concessionnaire (Pro). |
| 18.11.2026 | 6.4.0 | Détails de la carte de véhicule : ligne des services obligatoires, disposition du prix et du bouton, format des nombres. |
| 11.10.2026 | 6.2.0 | `title`, `show_book_button`, `show_availability`, `show_badges` et `price_format` supprimés : la version 6.2.0 ne les lit plus. `show_booking_button` documenté (remplace `show_book_button`). |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et espace réservé pour image ajouté. |
