---
id: transfer-admin-panels
title: "Panneaux d’administration des transferts (interface et tableaux de bord)"
sidebar_label: "Administration des transferts"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit l’architecture technique et les règles de saisie des données des interfaces d’administration qui gèrent les opérations de transfert de véhicules de MHM Rentiva (VIP aéroport, interurbain, etc.).
:::

# 🛣️ Panneaux d’administration des transferts

Le module Transfert repose sur une structure de réseau fondée sur les localisations, distincte de la location de véhicules classique. La classe `TransferAdmin` contrôle l’unique écran où ce réseau est géré : **MHM Rentiva > Localisations**, avec un onglet **Localisations** et un onglet **Itinéraires**. Pour le point de vue du propriétaire du site, consultez [Gestion des localisations](../../03-features-usage/locations.md) et [Itinéraires de transfert](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Composants de l’architecture

- **Page :** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). La page PHP n’affiche que le titre, le marqueur des notifications et une racine React. L’écran correspond au point d’entrée React `transfer-places` (`src-react/admin/transfer-places`).
- **Onglets :** l’onglet (`tab=routes`) et le filtre de localisation des itinéraires (`location=<id>`) sont stockés dans l’URL, de sorte qu’un rechargement, un favori ou les boutons Précédent/Suivant ramènent à l’endroit où vous étiez. `TransferAdmin::screen_url( $tab )` construit l’adresse.
- **Données :** l’écran lit et écrit via le contrôleur REST `Places\PlacesRestController`, voir [REST des localisations](../../08-api/v1/locations-rest.md). Les mêmes règles et le même stockage servent aux routes REST et aux anciens gestionnaires de formulaires : `Places\PlaceRules` (règles de saisie), `Places\PlaceStore` (enregistrement et suppression), `Places\PlaceUsage` (ce qui utilise un enregistrement), `Places\PlaceView` (ce que lit l’écran).
- **Ancienne adresse :** la page `mhm-rentiva-transfer-routes` ne figure plus dans le menu. Elle reste enregistrée, et `TransferAdmin::redirect_old_routes_page()` la redirige vers l’onglet Itinéraires. Seul l’onglet est conservé ; un ancien lien `action=edit&id=` ouvre l’onglet sans filtre.

---

## 📊 Cartes

Chaque onglet affiche trois cartes au-dessus de sa liste.

- **Onglet Localisations :** le nombre de localisations (avec le nombre ouvertes à la location et aux transferts), le nombre d’itinéraires et la dernière réservation de transfert.
- **Onglet Itinéraires :** le nombre d’itinéraires (avec le nombre mis en vitrine), les itinéraires disposant de véhicules (avec le nombre de véhicules) et les itinéraires tarifés au kilomètre (avec le nombre à prix fixe).

---

## Types de localisation

`TransferAdmin::get_location_types()` renvoie les types intégrés ainsi que les types personnalisés définis dans **Réglages des transferts**, et les fait passer par le filtre `mhmrentiva_location_types` :
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Champs du formulaire de localisation

| Champ | Type | Description |
|---|---|---|
| `name` | VARCHAR(255) | Nom de la localisation |
| `city` | VARCHAR(100) | Ville, choisie dans la liste des villes ; les vendeurs ne voient que les localisations de leur ville |
| `type` | VARCHAR(50) | L’une des clés de type ci-dessus |
| `priority` | INT | Ordre dans les listes, la plus petite valeur en premier |
| `allow_rental` | TINYINT | Ouverte aux recherches de location de voitures |
| `allow_transfer` | TINYINT | Ouverte aux recherches de transferts |

---

## Champs du formulaire d’itinéraire et de tarification

| Champ | Type | Description |
|---|---|---|
| `origin_id` | BIGINT | Localisation de départ (doit autoriser les transferts) |
| `destination_id` | BIGINT | Localisation d’arrivée (doit autoriser les transferts) |
| `distance_km` | FLOAT | Distance (km), supérieure à zéro |
| `duration_min` | INT | Durée estimée (min), supérieure à zéro |
| `pricing_method` | ENUM | `fixed` ou `calculated` (au kilomètre) |
| `base_price` | DECIMAL(10,2) | Le prix, ou le prix au km. Obligatoire : une valeur vide est refusée |
| `min_price` | DECIMAL(10,2) | Prix vendeur le plus bas (le prix global le plus bas sur un itinéraire au km) |
| `max_price` | DECIMAL(10,2) | Prix vendeur le plus élevé, 0 pour aucun |
| `is_featured` | TINYINT | Affiché en premier dans la section des itinéraires populaires |

Dans la marketplace des vendeurs, les vendeurs fixent leurs propres prix dans la fourchette `min_price`/`max_price`.

### Règles dans `PlaceRules`

- Le départ et l’arrivée doivent être différents ; un second itinéraire avec le même départ et la même arrivée est refusé (le trajet retour est un itinéraire distinct).
- `max_price` ne peut pas être inférieur à `min_price`, ni, sur un itinéraire à prix fixe, inférieur à `base_price`.
- Un nouvel itinéraire peut porter `with_reverse` : le sens inverse est créé avec la même distance, la même durée et les mêmes prix. Les deux sont d’abord validés ; si l’un des deux devait être refusé, aucun n’est enregistré.

### Protection contre la suppression

`PlaceStore::delete_location()` et `delete_route()` refusent avec une erreur 409 `in_use` tant que quelque chose utilise l’enregistrement. Une localisation est utilisée par une extrémité d’itinéraire, la localisation de location d’un véhicule (`_mhmrentiva_location_id`), les localisations de transfert d’un véhicule (`_mhmrentiva_transfer_locations`), une localisation de vendeur (`_mhmrentiva_vendor_location_id`), une réservation de transfert, quelle que soit son ancienneté (`_mhmrentiva_transfer_origin_id` / `_destination_id`), ou le réglage `mhmrentiva_default_rental_location`. Un itinéraire est utilisé par chaque véhicule qui le liste (`_mhmrentiva_transfer_routes`) ou le tarifie (`_mhmrentiva_transfer_route_prices`). L’écran désactive **Supprimer** à partir des mêmes décomptes.

---

## Meta box du véhicule vendeur (`VehicleTransferMetaBox.php`)

Lors de la modification du véhicule d’un vendeur dans le panneau d’administration, `VehicleTransferMetaBox` affiche les informations sur la ville du vendeur. Cela permet à l’administrateur de voir à quels itinéraires de quelle ville le vendeur peut accéder.

---

## Enregistrement des données et sécurité

Les routes REST de l’écran nécessitent `manage_options` et un nonce REST. Les anciens gestionnaires `admin_post` restent enregistrés pendant une version supplémentaire, pour les formulaires mis en favori et externes ; ils conservent leurs vérifications de capacité et de nonce et appellent le même `PlaceStore` :

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

L’enregistrement ou la suppression d’une localisation vide le cache `LocationProvider`, et une modification d’itinéraire vide le cache `TransferRouteProvider`.

---

## 📦 Rétrocompatibilité de la base de données (DB Fallback)

Les tables de transfert fonctionnent avec le préfixe moderne `rentiva_`. `PlaceTables` détecte également les anciennes tables `mhm_rentiva_transfer_*` des sites plus anciens et utilise le nom actuel lorsque les deux existent.

## Résumé de la section
- L’administration des transferts est un unique écran React avec un onglet **Localisations** et un onglet **Itinéraires**.
- L’écran communique avec `Places\PlacesRestController` ; les règles se trouvent dans `PlaceRules` et `PlaceStore`.
- Un enregistrement en cours d’utilisation ne peut pas être supprimé, ni à l’écran ni sur le serveur.
- Les champs **min_price/max_price** définissent la fourchette de prix des vendeurs.
- `VehicleTransferMetaBox` affiche les informations sur la ville lors de la modification d’un véhicule vendeur.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Les localisations et les itinéraires de transfert sont devenus un unique écran React à deux onglets reposant sur des routes REST ; ajout de la protection contre la suppression et des règles d’itinéraire ; l’ancienne page Itinéraires de transfert redirige vers l’onglet Itinéraires. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 27.03.2026 | 4.23.0 | Ajout du champ Ville au formulaire de localisation, du champ max_price au formulaire d’itinéraire et des informations sur la ville du vendeur dans VehicleTransferMetaBox. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter les cartes de statistiques de TransferAdmin et la structure moderne des localisations. |
