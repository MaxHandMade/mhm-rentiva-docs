---
title: "Itinéraires populaires"
description: "Guide d’utilisation et référence technique du module de vitrine Itinéraires populaires."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objet
Cette page décrit le module Itinéraires populaires — la vitrine de la page d’accueil pour les itinéraires de transfert VIP — et couvre son utilisation au quotidien, la référence complète des attributs et les points d’extension pour les développeurs.

Introduit dans la [v4.34.0](/blog/rentiva-v4.34.0-release) ; les cartes cliquables et le préremplissage par lien profond sont arrivés dans la [v4.34.1](/blog/rentiva-v4.34.1-release).
:::

# 🌟 Itinéraires populaires

## Sommaire
- Ce qu’est ce module
- Procédure d’administration — épingler des itinéraires
- Utilisation côté public (code court / bloc Gutenberg / widget Elementor)
- Référence des attributs (16 attributs)
- Comportement au clic sur une carte — préremplissage par lien profond
- Points d’extension pour les développeurs (hooks de filtre)
- Comportement Lite ou Pro
- État vide

Le module Itinéraires populaires met en avant vos meilleurs itinéraires de transfert VIP sur la page d’accueil sous forme de cartes A → B (départ → destination, durée moyenne, distance, prix de départ). Chaque carte est un lien cliquable qui renvoie, par lien profond, vers le formulaire de recherche de transferts avec le départ et la destination choisis déjà sélectionnés : le visiteur n’a plus qu’à ajouter la date et l’heure, puis à valider.

## Ce qu’est ce module

Une **surface de conversion pour le module de transfert**, et non une interface de recherche. Le module de transfert comprend déjà le formulaire de recherche (`[rentiva_transfer_search]`) et la liste des résultats (`[rentiva_transfer_results]`). Les Itinéraires populaires constituent l’incitation en amont qui signale aux visiteurs qu’un service de transfert VIP est proposé et leur offre un chemin en un clic entre « je vois un itinéraire qui m’intéresse » et « le formulaire de recherche l’a présélectionné ».

Trois surfaces d’affichage partagent un seul moteur de rendu canonique (contrat de parité de rendu) :

| Surface | Identifiant |
| :--- | :--- |
| Code court | `[rentiva_popular_routes]` |
| Bloc Gutenberg | `mhm-rentiva/popular-routes` (intitulé « MHM Popular Transfer Routes ») |
| Widget Elementor | `mhmrentiva_popular_routes` (intitulé « MHM Popular Routes ») |

Le bloc et le widget délèguent au code court via `do_shortcode()`. Tout ce que le code court affiche, le bloc et le widget l’affichent à l’identique — sans double chemin de code.

## Procédure d’administration — épingler des itinéraires

Le module lit vos itinéraires de transfert — il n’existe aucune source de données distincte pour les « itinéraires populaires ». C’est vous qui décidez quels itinéraires sont populaires en cochant une case.

### 1. Définir vos itinéraires

Rendez-vous dans **MHM Rentiva → Localisations** et ouvrez l’onglet **Itinéraires**. Créez ou modifiez des itinéraires comme d’habitude : choisissez le départ et l’arrivée, indiquez la distance et la durée, choisissez une méthode de tarification (prix fixe ou au kilomètre) et saisissez le prix. Consultez [Itinéraires de transfert](../transfer-routes.md).

### 2. Épingler les itinéraires à afficher sur la page d’accueil

Le formulaire d’itinéraire comporte une case à cocher :

> **Vitrine**
>
> Affiché en premier dans la section des itinéraires populaires.

Cochez la case et enregistrez. L’itinéraire porte alors le libellé « Dans la vitrine » dans la liste des itinéraires, et il est épinglé en haut de la section Itinéraires populaires sur toutes les surfaces qui affichent le code court, le bloc ou le widget. Sur la carte, les visiteurs voient une étiquette « Mis en avant ».

Le cache transitoire (durée de vie d’une heure) est automatiquement invalidé à chaque enregistrement et suppression : les modifications sont donc visibles dès la requête de page suivante.

## Utilisation côté public

### Code court

Insérez le code court dans n’importe quelle page ou article :

```shortcode
[rentiva_popular_routes]
```

Cela affiche la configuration par défaut — six cartes, trois colonnes sur ordinateur, tri « mis en avant d’abord », tous les indicateurs de visibilité activés, thème clair.

Un exemple plus configuré :

```shortcode
[rentiva_popular_routes
    columns="3"
    limit="6"
    order="featured"
    heading="Popüler Transfer Rotaları"
    subheading="En çok tercih edilen güzergahlar"
    filter_origin_city="Istanbul"
    show_view_all="true"]
```

### Bloc Gutenberg

Ajoutez le bloc **MHM Popular Transfer Routes** depuis l’outil d’insertion de blocs (catégorie : Widgets). Les réglages de l’inspecteur sont regroupés en quatre panneaux :

| Panneau | Réglages |
| :--- | :--- |
| Mise en page | Colonnes (2/3/4), nombre maximal de cartes, thème (clair/sombre) |
| En-tête | Titre, sous-titre, interrupteur « Tout voir », URL personnalisée pour « Tout voir » |
| Tri et filtres | Ordre de tri (5 options), interrupteur épinglés uniquement, filtre par ville de départ, filtre par type de départ |
| Affichage des cartes | Afficher la durée, afficher la distance, afficher la note sur le trafic, afficher le prix de départ, symbole monétaire |

Le bloc utilise `ServerSideRender`, de sorte que l’aperçu dans l’éditeur correspond exactement au rendu public.

### Widget Elementor

Ajoutez le widget **MHM Popular Routes** depuis le panneau Elementor (catégorie : MHM Rentiva). Les mêmes quatre sections de réglages sont disponibles, ainsi que les réglages de style standard du conteneur Elementor (marge externe, marge interne, couleur, typographie).

## Référence des attributs

Les 16 attributs acceptent la forme canonique en snake_case (utilisée par le code court) et un alias en camelCase (utilisé par le bloc et le widget). Le CAM (Canonical Attribute Mapper) de l’extension normalise les deux vers la même forme interne.

| Attribut | Valeur par défaut | Type | Rôle |
| :--- | :--- | :--- | :--- |
| `limit` | `6` | int (1-50) | Nombre maximal de cartes affichées. |
| `columns` | `3` | enum | Colonnes de la grille sur ordinateur : `2`, `3` ou `4`. Toujours 2 sur tablette, toujours 1 sur mobile. |
| `order` | `featured` | enum | `featured` / `price_asc` / `price_desc` / `alphabetical` / `newest` |
| `heading` | « Itinéraires populaires » | string | Titre de la section (traduisible). |
| `subheading` | « Itinéraires de transfert VIP les plus demandés » | string | Sous-titre de la section (traduisible). |
| `show_view_all` | `true` | bool | Afficher le lien « Rechercher des transferts » dans l’en-tête de la section. |
| `view_all_url` | vide | url | Remplace la cible du lien. Si vide, le filtre `mhmrentiva_popular_routes_view_all_url` est utilisé ; s’il est également vide, le lien est masqué. |
| `show_duration` | `true` | bool | Afficher la ligne « Env. X min » sur chaque carte. |
| `show_distance` | `true` | bool | Afficher la ligne « X km » sur chaque carte. |
| `show_traffic_note` | `true` | bool | Afficher la mention « Peut varier selon le trafic ». |
| `show_price` | `true` | bool | Afficher la ligne du prix de départ sur chaque carte. |
| `currency_symbol` | `₺` | string | Préfixe du prix (un seul caractère ou un code court). |
| `filter_origin_city` | vide | string | N’afficher que les itinéraires dont la localisation de départ se trouve dans cette ville (insensible à la casse). |
| `filter_origin_type` | vide | enum | N’afficher que les itinéraires dont le départ est de ce type — un type de localisation enregistré : `airport` / `hotel` / `port` / `station` / `city_center` / `hospital`, ou un type personnalisé que vous avez ajouté. Depuis Pro 6.3.0, les éditeurs listent ces types ; les anciennes options fixes `train` et `marina` ne correspondaient à aucune localisation et ont été supprimées. |
| `featured_only` | `false` | bool | N’afficher que les itinéraires dont la case **Vitrine** est cochée. |
| `theme` | `light` | enum | `light` / `dark` (le thème clair est la valeur par défaut testée en production). |

### Détails de l’ordre de tri

- **`featured`** — les itinéraires épinglés d’abord (dans l’ordre `created_at DESC` au sein de l’ensemble épinglé), puis les itinéraires non épinglés (également `created_at DESC`). C’est la valeur par défaut et l’ordre prévu pour la vitrine.
- **`price_asc`** / **`price_desc`** — trie sur `min_price` (tarification calculée) ou `base_price` (prix fixe), par ordre croissant ou décroissant.
- **`alphabetical`** — trie sur le nom du départ, puis sur le nom de la destination.
- **`newest`** — `created_at DESC` pur, quel que soit le statut d’épinglage.

### Icônes du type de départ

En haut de la carte, à côté de la ville, une icône indique le type de la localisation de départ :

| Type | Icône par défaut |
| :--- | :--- |
| `airport` | ✈️ |
| `station` | 🚆 |
| `hotel` | 🏨 |
| `port` | ⛵ |
| `city_center` | 🏙️ |
| (autre) | ↗ |

Remplacez cette correspondance avec le filtre `mhmrentiva_popular_routes_type_icon` (voir Points d’extension pour les développeurs ci-dessous).

## Contenu d’une carte

Chaque carte est un seul lien. De haut en bas, elle affiche :

- l’icône du type de départ et sa ville (en majuscules), ainsi qu’une étiquette **Mis en avant** sur les itinéraires en vitrine ;
- l’itinéraire sous la forme « départ — arrivée » ;
- la durée approximative et la distance (lorsque ces options sont activées) ;
- **À partir de** et le prix (lorsque le prix est activé) ;
- **Voir les véhicules →**.

## Comportement au clic sur une carte — préremplissage par lien profond

Chaque carte est enveloppée dans un élément `<a>`. Un clic mène à la page de recherche de transferts (déterminée via des filtres, voir ci-dessous) avec les `origin_id` et `destination_id` choisis ajoutés en paramètres de requête :

```
.../transfer/?origin_id=73&destination_id=76
```

Le code court de recherche de transferts lit ces paramètres de requête et présélectionne les options correspondantes dans ses listes. Le visiteur voit :

> **De :** Istanbul Airport (IST)
> **Point d'arrivée :** Taksim Office
> **Date :** _(vide — saisie par le visiteur)_
> **Heure :** 10:00

… et n’a plus qu’à ajouter la date et valider. Le parcours entre « clic sur une carte de la page d’accueil » et « affichage des résultats » passe de quatre interactions à deux.

Le préremplissage est **rétrocompatible** : une page de recherche de transferts chargée sans paramètres de requête se comporte exactement comme avant la v4.34.1. La modification est purement additive.

## Points d’extension pour les développeurs

### Balisage des cartes

Les cartes utilisent les classes `.rvs-transfer-routes`, `.rvs-transfer-routes__grid` et `.rvs-transfer-route` (avec `.rvs-transfer-route__line`, `__meta` et `__go`). Les anciennes classes `mhm-popular-route-card*` et `mhm-popular-route-duration|distance` ont disparu : tout CSS personnalisé ou thème qui les cible doit être mis à jour.

### `mhmrentiva_popular_routes_view_all_url`

Filtre de la cible du **lien d’en-tête de section** (lien « Rechercher des transferts »). Renvoyé par `resolve_view_all_url()`.

```php
add_filter('mhmrentiva_popular_routes_view_all_url', function ($url) {
    return home_url('/transfer/');
});
```

Lorsque ce filtre renvoie une valeur vide, le lien d’en-tête de section est masqué — pratique pour les installations qui n’ont pas encore de page de recherche de transferts.

### `mhmrentiva_popular_routes_search_url`

Filtre de l’URL de base de la **cible du clic sur une carte** (introduit dans la v4.34.1). Indépendant du lien d’en-tête de section, ce qui permet aux thèmes de les diriger vers des pages différentes.

```php
add_filter('mhmrentiva_popular_routes_search_url', function ($url) {
    return home_url('/transfer-search/');
});
```

Lorsqu’il est vide, il se rabat sur le filtre `mhmrentiva_popular_routes_view_all_url`, qui lui-même se rabat sur `home_url('/transfer/')`.

### `mhmrentiva_popular_routes_type_icon`

Filtre l’icône du type de départ. Reçoit l’icône par défaut et le slug du type.

```php
add_filter('mhmrentiva_popular_routes_type_icon', function ($icon, $type) {
    if ($type === 'airport') {
        return '🛫';
    }
    return $icon;
}, 10, 2);
```

Utile lorsque l’identité de marque requiert d’autres emoji ou de courts glyphes textuels.

### `TransferRouteProvider::get_popular_routes()`

La classe de dépôt fait partie de l’API quasi publique. Elle accepte un tableau d’arguments assaini et renvoie des objets itinéraire avec les données de départ et de destination jointes. Les thèmes qui souhaitent afficher leur propre balisage de cartes peuvent l’appeler directement :

```php
$routes = \MHMRentiva\Admin\Transfer\Engine\TransferRouteProvider::get_popular_routes([
    'limit'              => 6,
    'order'              => 'featured',
    'featured_only'      => false,
    'filter_origin_city' => 'Istanbul',
    'filter_origin_type' => 'airport',
]);

foreach ($routes as $route) {
    // $route->origin_name, $route->destination_name, $route->min_price,
    // $route->is_featured, $route->origin_type, etc.
}
```

Le résultat de la requête est mis en cache transitoire pendant une heure. L’appel de `TransferRouteProvider::clear_cache()` invalide toutes les variantes en cache — l’enregistrement ou la suppression d’un itinéraire le fait automatiquement.

## Comportement Lite ou Pro

Le transfert VIP, et donc ce code court, est fourni avec MHM Rentiva Pro et est disponible avec toute licence Pro active. Il n’y a pas de quota d’itinéraires : l’administrateur peut définir autant d’itinéraires que nécessaire, et la section affiche autant de cartes que le demande l’attribut `limit` (6 par défaut, 50 au maximum). Sans licence Pro active, la balise n’affiche rien.

## État vide

Si aucun itinéraire ne passe le filtre d’éligibilité (les deux extrémités `is_active=1` ET `allow_transfer=1`, plus les éventuels filtres fournis par l’utilisateur), la section n’affiche **absolument rien** — pas d’espace réservé « Bientôt disponible… », pas de grille vide, pas de bruit dans la console. Les nouvelles installations restent propres ; les installations alimentées n’affichent que ce qu’elles ont.

C’est voulu. Une section présente mais vide donne une impression de dysfonctionnement ; une section absente passe inaperçue.

## Voir aussi

- [Notes de version v4.34.0](/blog/rentiva-v4.34.0-release) — introduction initiale de la fonctionnalité
- [Notes de version v4.34.1](/blog/rentiva-v4.34.1-release) — cartes cliquables et préremplissage par lien profond
- [Notes de version v4.34.2](/blog/rentiva-v4.34.2-release) — correctif urgent du style des icônes des cartes de transfert
- [Code court de recherche de transferts](./transfer-search) — le formulaire vers lequel pointent les liens profonds des Itinéraires populaires
- [Code court des résultats de transferts](./transfer-results) — la page de résultats affichée après l’envoi de la recherche
- [Module de transfert VIP](../vip-transfer) — guide d’utilisation de la fonctionnalité de transfert dans son ensemble
