---
title: "Résultats de recherche"
description: "Guide d’utilisation et référence technique du module Résultats de recherche."
sidebar_position: 14
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Résultats de recherche comme référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Résultats de recherche

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Résultats de recherche est conçu pour gérer et présenter aux visiteurs les résultats de recherche de **véhicules** sur la plateforme MHM Rentiva.

## Utilisation

![Vue frontend de ce code court](/img/docs/screens/sc-search-results.webp)

Pour ajouter ce module à n’importe quelle page ou publication, utilisez le code court ci-dessous :

```shortcode
[rentiva_search_results layout="grid"]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Résultats de recherche »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `layout` | `grid` | Contrôle le comportement **général** de mise en page du module. |
| `show_filters` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `results_per_page` | `12` | Contrôle le comportement **général** d’affichage du module. |
| `show_pagination` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_sorting` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_view_toggle` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_favorite_button` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_compare_button` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_booking_button` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_price` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_title` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_features` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_rating` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `show_badges` | `1` | Contrôle le comportement **général** d’affichage du module. |
| `default_sort` | `price_asc` | Le premier ordre de tri : `relevance`, `price_asc`, `price_desc`, `name_asc`, `name_desc` ou `year_desc`. Remplace `order` et `orderby`, que la version 6.2.0 ne lit plus. |
| `class` | `(empty)` | Contrôle le comportement **général** de mise en page du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Filtres de la barre latérale

### Filtre de lieu (sélection multiple)

Depuis la v4.22.1, le filtre de lieu utilise des **cases à cocher** au lieu de boutons radio. Les utilisateurs peuvent ainsi sélectionner plusieurs lieux à la fois. Les lieux sélectionnés sont interrogés au moyen d’une clause SQL `IN()`.

- Sélection unique : sélectionner un lieu n’affiche que les véhicules situés à ce lieu.
- Sélection multiple : sélectionner plusieurs lieux affiche les véhicules disponibles dans n’importe lequel des lieux sélectionnés.
- **Regroupement par ville :** lorsque les lieux se trouvent dans plusieurs villes, le filtre n’affiche que les intitulés de ville avec un nombre, par exemple « Ankara (2) » ; cliquer sur un intitulé ouvre les lieux de cette ville. La ville d’un lieu sélectionné est ouverte au chargement de la page, et les lieux sans ville apparaissent en dernier sous **Autre**. Sur un site comportant une seule ville, la liste reste à plat.
- **Noms longs :** un nom de lieu long passe à la ligne sans comprimer sa case à cocher, les lieux numérotés d’une ville s’affichent dans l’ordre naturel (Agence 2 avant Agence 10), et un nom de ville long passe à la ligne tout en laissant visibles son nombre et sa flèche.

![Filtre de lieu regroupé par ville](/img/docs/screens/sc-search-results-city-filter.webp)

*Résultats de recherche : le filtre de lieu de prise en charge regroupé par ville, avec une ville ouverte*

## Fiches de véhicules et problèmes de dates

- **Services obligatoires dans le total :** lorsque la page est ouverte avec des dates (par exemple depuis une recherche), chaque fiche affiche le total pour la période. Si vous avez marqué certains services supplémentaires comme obligatoires, une ligne sous le total les nomme, par exemple « Service obligatoire inclus : Assurance tous risques 25 » (plusieurs services sont listés séparés par des virgules avec un montant combiné ; un service facturé par jour est multiplié par le nombre de jours). Une fiche sans dates affiche le prix journalier et aucune ligne de ce type.
- **Prix journalier avec dates :** lorsque des dates sont choisies, le prix journalier affiché sur une fiche provient du même calcul que le total, de sorte que les tarifs de saison et de week-end apparaissent dans les deux.
- **Ligne du vendeur (Pro) :** sous le titre d’un véhicule de location appartenant à un vendeur, la fiche affiche une étiquette **Concessionnaire**, le nom du vendeur (un lien vers son profil) et sa note lorsqu’il en a une. Les développeurs peuvent y afficher leur propre ligne avec le filtre `mhmrentiva_vehicle_card_dealer_line` (voir [Hooks et filtres](../../04-developer/core/hooks-and-filters.md)).
- **Aperçu dans l’éditeur de blocs :** l’aperçu des résultats de recherche dans l’éditeur de blocs n’affiche plus la barre de comparaison.
- **Disposition du prix et du bouton :** c’est la largeur propre de la fiche qui détermine la disposition. Dans une fiche étroite (par exemple les véhicules mis en avant sur la page d’accueil, ou une page de véhicules sur trois colonnes), le prix se place au-dessus du bouton **Effectuer la réservation** ; dans une fiche large (par exemple les résultats de recherche avec dates), ils sont côte à côte. Les fiches d’une même rangée ont toujours le même aspect.
- **Format des nombres :** le kilométrage et la cylindrée suivent la langue de la page : en anglais « 18,500 km » et « 1.6 L », en turc « 18.500 km » et « 1,6 L ».

- **Problèmes de dates :** si les dates ne peuvent pas être réservées (restitution avant la prise en charge, ou heure de prise en charge déjà passée), la page l’indique dans un avis au-dessus de la liste (« La date de restitution doit être postérieure à la date de prise en charge. » ou « L’heure de prise en charge est déjà passée. Veuillez choisir une date ou une heure ultérieure. ») avec un lien **Modifier les dates**. Elle n’indique pas « aucun véhicule disponible » ; pour une date passée, les véhicules sont plutôt listés sans dates.
- **Plusieurs langues :** sur un site Polylang ou WPML, la barre latérale des filtres affiche les noms de carburant, de transmission et de catégorie dans la langue de chaque visiteur. Voir [Problèmes courants](../../06-faq/common-issues.md).
- **Dates non autorisées par vos réglages (depuis la 6.8.0) :** le même avis apparaît pour une recherche le jour même lorsque la réservation le jour même est désactivée, et pour une prise en charge au-delà de **Jours de réservation à l’avance**. Les véhicules affichent leur prix journalier, sans total, et leurs liens ne transmettent aucune date.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-search-results-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.
- **Requête de disponibilité :** `QueryHelper::get_availability_subquery()` est protégée contre les paramètres de date vides. `strtotime('')` renvoie l’horodatage du jour en PHP au lieu de `false` ; ce problème a été corrigé dans la v4.22.1. Lorsqu’une date vide est transmise, le filtre de disponibilité est désactivé.
- **Requête de lieu :** `QueryHelper::get_location_subquery()` accepte des identifiants de lieu uniques (`int`) comme multiples (`array`).

## Résumé de la section
- La page Résultats de recherche a été alignée sur la structure de documentation standard, avec des intitulés de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Les recherches sur des dates non réservables indiquent pourquoi et affichent les prix journaliers. |
| 23.12.2026 | 6.7.0 | Les véhicules à égalité dans le tri choisi conservent un ordre unique (les plus récents d’abord) d’une page de résultats à l’autre. |
| 03.12.2026 | 6.5.2 | Filtre de lieu regroupé par ville ; les noms longs passent à la ligne. |
| 02.12.2026 | 6.5.1 | Le prix journalier avec dates utilise le même calcul que le total ; ligne Concessionnaire (Pro). |
| 18.11.2026 | 6.4.0 | Ligne des services obligatoires, disposition des fiches, avis de problème de dates et noms de filtres multilingues. |
| 11.10.2026 | 6.2.0 | Valeurs de `default_sort` documentées ; il remplace `order` / `orderby`, que la version 6.2.0 ne lit plus. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.22.1 | Filtre de lieu passé de boutons radio à cases à cocher (sélection multiple). Requête de disponibilité protégée contre les dates vides. Informations sur QueryHelper ajoutées aux notes pour les développeurs. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
