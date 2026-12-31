---
title: "Liste des véhicules"
description: "Guide d’utilisation et référence technique du module Liste des véhicules."
sidebar_position: 23
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Liste des véhicules sous forme de référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Liste des véhicules

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Liste des véhicules est conçu pour gérer et présenter aux visiteurs les annonces de **véhicules** sur la plateforme MHM Rentiva.

## Utilisation

![Vue front-end de ce code court](/img/docs/screens/sc-vehicles-list.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_vehicles_list limit="12"]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Liste des véhicules »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `limit` | `12` | Nombre maximal d’éléments à afficher. |
| `columns` | `1` | Contrôle le comportement **général** de mise en page du module. |
| `orderby` | `title` | Ordre de tri : `title`, `date`, `price`, `featured` ou un tri par note. `price` exclut les véhicules sans prix ; `featured` n’en masque aucun (utilisez `order="DESC"` pour placer les véhicules mis en avant en premier). Les véhicules à égalité sont listés du plus récent au plus ancien. |
| `order` | `ASC` | Contrôle le sens de tri **général** du module. |
| `category` | `(empty)` | Contrôle le comportement du filtre de **fonctionnalité** du module. |
| `featured` | `0` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_image` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_title` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_price` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_features` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_rating` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_booking_button` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_favorite_button` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_category` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_brand` | `0` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_description` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_compare_button` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `enable_lazy_load` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `enable_ajax_filtering` | `0` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `enable_infinite_scroll` | `0` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `image_size` | `medium` | Contrôle le comportement de **mise en page** du module. |
| `ids` | `(empty)` | Liste d’ID séparés par des virgules (par ex. `12,15,44`). |
| `max_features` | `5` | Contrôle le comportement du filtre de **fonctionnalité** du module. |
| `class` | `(empty)` | Contrôle le comportement **général** de mise en page du module. |
| `custom_css_class` | `(empty)` | Contrôle le comportement de **mise en page** du module. |
| `min_rating` | `(empty)` | Contrôle le comportement de **requête** du module. |
| `min_reviews` | `(empty)` | Contrôle le comportement de **requête** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes en base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Détails de la fiche véhicule

- **Services obligatoires inclus dans le total :** lorsque la page est ouverte avec des dates (par exemple depuis une recherche), chaque fiche affiche le total pour la période. Si vous avez marqué certains services supplémentaires comme obligatoires, une ligne sous le total les nomme, par exemple « Required service included: Full insurance 25 » (plusieurs services sont listés séparés par des virgules avec un montant cumulé ; un service facturé à la journée est multiplié par le nombre de jours). Une fiche sans dates affiche le prix journalier, sans cette ligne.
- **Prix journalier avec dates :** lorsque des dates sont choisies, le prix journalier affiché sur une fiche provient du même calcul que le total, de sorte que les tarifs saisonniers et de week-end apparaissent dans les deux.
- **Ligne vendeur (Pro) :** sous le titre d’un véhicule de location appartenant à un vendeur, la fiche affiche une étiquette **Concessionnaire**, le nom du vendeur (un lien vers son profil) et sa note lorsqu’il en a une. Les développeurs peuvent y afficher leur propre ligne avec le filtre `mhmrentiva_vehicle_card_dealer_line` (voir [Hooks et filtres](../../04-developer/core/hooks-and-filters.md)).
- **Disposition du prix et du bouton :** c’est la largeur de la fiche elle-même qui détermine la disposition. Dans une fiche étroite (par exemple les véhicules mis en avant sur la page d’accueil, ou une page de véhicules sur trois colonnes), le prix se trouve au-dessus du bouton **Effectuer la réservation** ; dans une fiche large (par exemple les résultats de recherche avec dates), ils sont côte à côte. Les fiches d’une même rangée ont toujours le même aspect.
- **Format des nombres :** le kilométrage et la cylindrée suivent la langue de la page : en anglais « 18,500 km » et « 1.6 L », en turc « 18.500 km » et « 1,6 L ».

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-vehicles-list-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Liste des véhicules a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.12.2026 | 6.7.0 | `orderby="price"` et `"featured"` trient comme documenté ; les véhicules à égalité conservent un ordre unique. |
| 02.12.2026 | 6.5.1 | Le prix journalier avec dates utilise le même calcul que le total ; ligne vendeur (Pro). |
| 18.11.2026 | 6.4.0 | Détails de la fiche véhicule : ligne des services obligatoires, disposition prix/bouton, format des nombres. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_availability` et `price_format` supprimés : la version 6.2.0 ne les lit plus. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
