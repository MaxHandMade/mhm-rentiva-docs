---
title: "Résultats de transfert"
description: "Guide d'utilisation et référence technique du module Résultats de transfert."
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit le module Résultats de transfert comme référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Résultats de transfert

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Résultats de transfert liste les véhicules capables d'effectuer le transfert qu'un visiteur a recherché avec le [formulaire de recherche](./transfer-search.md).

## Utilisation

:::tip IMAGE À VENIR
Une capture d'écran montrant l'apparence front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à n'importe quelle page ou article, utilisez le code court ci-dessous :

```shortcode
[rentiva_transfer_results]
```

Vous pouvez également l'insérer visuellement depuis l'éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Résultats de transfert »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Par défaut | Description |
| :--- | :--- | :--- |
| `layout` | `list` | `list` affiche une large carte par ligne, `grid` en affiche plusieurs. Les visiteurs peuvent basculer avec les boutons **Liste** et **Grille**. |
| `columns` | `2` | Nombre de cartes par ligne dans la vue grille (1 à 4). |
| `order` | `asc` | `asc` liste les moins chers en premier, `desc` les plus chers en premier. La page s'ouvre dans cet ordre et n'est pas triée à nouveau au chargement. |
| `show_price` | `1` | Le prix sur chaque carte. |
| `show_booking_button` | `1` | Le bouton **Sélectionner**. |
| `show_passenger_count` | `1` | « Jusqu'à N passagers » sur chaque carte. |
| `show_luggage_info` | `1` | La capacité en bagages sur chaque carte. |
| `show_route_info` | `1` | La distance sur chaque carte. |
| `show_vehicle_details` | `1` | La durée sur chaque carte. |
| `show_favorite_button`, `show_compare_button` | `1` | Les boutons favoris et comparaison. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | L'itinéraire, la date et l'heure, ainsi que les personnes et les bagages dans le récapitulatif de recherche. |

## Ce qu'affiche la page

- **Votre recherche :** L'itinéraire, la date et l'heure, ainsi que le nombre de personnes et de bagages, avec un lien **Modifier la recherche** renvoyant au formulaire de recherche.
- **Type de véhicule :** Une rangée de filtres (**Tous** et chaque type de véhicule), avec le nombre de véhicules sur l'itinéraire.
- **Tri :** **Prix : croissant**, **Prix : décroissant** ou **Capacité : la plus grande d'abord**.
- **Liste ou grille :** Chaque véhicule dispose de sa propre carte avec sa photo, son type, sa capacité, ses bagages et sa durée, ainsi que le prix **Total**. Lorsque plusieurs personnes voyagent, le prix par personne est également affiché. Sur un téléphone, la carte affiche le prix, le bouton favori et **Sélectionner** sur une seule ligne.
- **Ligne vendeur :** Un véhicule appartenant à un vendeur porte une étiquette **Concessionnaire**, le nom du vendeur (un lien vers son profil) et la note du vendeur lorsqu'il en a une.
- **Sélectionner :** Ouvre la boîte de dialogue **Complétez votre trajet** (numéro de vol pour une prise en charge à l'aéroport, services supplémentaires et total), puis ajoute le transfert au panier. Voir [Transfert VIP](../vip-transfer.md).
- **Aucun résultat :** « Aucun transfert trouvé » avec un bouton **Modifier la recherche**.

## Fonctionnalités

### 📱 Design responsive
- **Mobile :** Mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** Affichage optimisé.
- **Ordinateur :** Affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** Les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** Les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** La page est encapsulée dans un élément portant la classe `.rvs-transfer-results` ; chaque carte de véhicule utilise `.rvs-transfer-card`.
- **Personnalisation :** Les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page de résultats affiche une carte par véhicule, avec un filtre par type, un tri, une vue en liste ou en grille et la ligne vendeur.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Page de résultats redessinée : récapitulatif de l'itinéraire, filtre par type, tri, liste et grille, ligne vendeur ; paramètres listés. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d'image ajouté. |
