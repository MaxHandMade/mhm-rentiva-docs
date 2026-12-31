---
title: "Formulaire de recherche de transfert"
description: "Guide d'utilisation et référence technique du module Formulaire de recherche de transfert."
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé à côté de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit le module Formulaire de recherche de transfert en tant que référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Formulaire de recherche de transfert

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le formulaire de recherche de transfert est la barre de recherche que les visiteurs utilisent pour rechercher un **transfert**. Ils choisissent le point de départ et d'arrivée du transfert, la date et l'heure, ainsi que le nombre de personnes et de bagages, et la page des [résultats](./transfer-results.md) affiche les véhicules qui peuvent l'effectuer.

## Utilisation

:::tip IMAGE BIENTÔT DISPONIBLE
Une capture d'écran montrant l'apparence côté public (visible par les visiteurs) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à n'importe quelle page ou article, utilisez le code court ci-dessous :

```shortcode
[rentiva_transfer_search]
```

Vous pouvez également l'insérer visuellement depuis l'éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Formulaire de recherche de transfert »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `button_text` | vide | Texte du bouton de recherche. Si vide, « Rechercher un transfert » s'affiche. |
| `show_pickup` | `1` | `0` masque le champ **De**. |
| `show_dropoff` | `1` | `0` masque le champ **Point d'arrivée**. |

## Contenu de la barre

- **De** et **Point d'arrivée :** listes des lieux ouverts aux transferts. Un bouton placé entre les deux permet de les intervertir. Choisir le même lieu pour les deux est refusé, de même qu'une paire de lieux sans itinéraire entre eux.
- **Date** et **Heure.**
- **Passagers et bagages :** un seul bouton qui affiche un court résumé, par exemple « 2 passagers · 1 bagage ». Il ouvre des compteurs pour **Adultes** (12 ans et plus, au moins 1), **Enfants** (jusqu'à 11 ans), **Grands bagages** et **Petits bagages**, avec **Terminé** pour le fermer.
- **Rechercher un transfert :** ouvre la page des résultats.

Un lien depuis la section des [itinéraires populaires](./popular-routes.md) ouvre la barre avec **De** et **Point d'arrivée** déjà sélectionnés (les paramètres de requête `origin_id` et `destination_id`).

## Fonctionnalités

### 📱 Design adaptatif
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes à la base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** la barre est enveloppée dans un élément portant la classe `.rvs-transfer-search`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La barre de recherche comprend un itinéraire, une date, une heure et un contrôle unique combinant passagers et bagages.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Barre de recherche redessinée : bouton d'inversion et contrôle unique passagers et bagages ; paramètres listés. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d'image ajouté. |
