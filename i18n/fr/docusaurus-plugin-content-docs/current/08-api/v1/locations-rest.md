---
id: locations-rest
title: "Services de lieux (Locations REST)"
sidebar_label: "Lieux REST"
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit les points de terminaison qui listent les lieux de location et de transfert définis dans le système (aéroports, hôtels, centres-villes, etc.), ainsi que les points de terminaison d’administration utilisés par l’écran Lieux pour gérer les lieux et les itinéraires.
:::

:::note Pro
Les deux groupes de points de terminaison font partie de MHM Rentiva Pro. Le point de terminaison de liste nécessite une licence Pro active.
:::

# 📍 Point de terminaison des services de lieux

Les données de lieux proviennent d’une source centrale pour les modules « Location de voitures » (Location) et « Transfert ». La classe `LocationProvider` traite les données renvoyées par ce point de terminaison pour alimenter les composants de l’interface.

---

## 📍 Détails du point de terminaison
- **URL :** `/wp-json/mhm-rentiva/v1/locations`
- **Méthode :** `GET`
- **Autorisation :** un nonce REST valide (en-tête `X-WP-Nonce`, tel que l’envoient les pages de l’extension elle-même) ou un administrateur connecté (`manage_options`). Les requêtes sont soumises à une limite de débit par adresse IP.

---

## 🔍 1. Paramètres de requête

| Paramètre | Type | Valeurs | Description |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Les lieux à renvoyer : ceux ouverts aux locations, ceux ouverts aux transferts, ou tous les lieux actifs (par défaut : `both`). |

Seuls les lieux actifs sont renvoyés, triés par numéro d’ordre puis par nom.

---

## 📤 2. Exemple de structure de réponse

La réponse est un simple tableau JSON :

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Les valeurs proviennent directement de la base de données ; les nombres arrivent donc sous forme de chaînes. `type` est la clé de type (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` ou une clé personnalisée).

---

## ⚡ 3. Performances et mise en cache

Comme les données de la liste des lieux changent rarement, `LocationProvider` met la liste en cache pendant une heure, par `service_type`. L’enregistrement ou la suppression d’un lieu dans l’écran Lieux vide le cache.

---

## 🛠️ 4. Points de terminaison d’administration (écran Lieux)

L’écran Lieux lit et écrit au moyen de ces routes. Toutes nécessitent la capacité `manage_options` et un nonce REST. Elles remplacent les anciens gestionnaires de formulaires, qui sont conservés pour une version supplémentaire.

| Méthode et chemin | Objectif |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Tous les lieux avec ce qui les utilise, les compteurs des cartes, la liste des types et la liste des villes. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Ajouter un lieu (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Mettre à jour un lieu. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Supprimer un lieu (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Tous les itinéraires avec leurs véhicules et les compteurs des cartes. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Ajouter un itinéraire (201). Lorsque `with_reverse` est défini, le trajet retour est également ajouté et la réponse contient `item` et `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Mettre à jour un itinéraire. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Supprimer un itinéraire (204). |

**Corps d’un lieu :** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Corps d’un itinéraire :** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` ou `calculated`), `base_price`, `min_price`, `max_price`, `is_featured`, et `with_reverse` pour un nouvel itinéraire.

### Erreurs

- **422 :** une règle n’a pas été respectée. Les données d’erreur contiennent le `field` concerné, par exemple un itinéraire dont le départ et l’arrivée sont identiques, un second itinéraire pour la même paire, un `base_price` vide ou un `max_price` inférieur au prix. Si le trajet retour d’un nouvel itinéraire devait être refusé, aucun des deux itinéraires n’est enregistré.
- **409 `in_use` :** le lieu ou l’itinéraire est encore utilisé (itinéraires, véhicules, vendeurs, réservations de transfert ou réglage du lieu de location par défaut pour un lieu ; véhicules pour un itinéraire). Le message indique ce qui l’utilise, et les données d’erreur contiennent les compteurs.
- **404 :** le lieu ou l’itinéraire n’existe pas.

---

## 🚀 5. Remarques opérationnelles
- **Intégration des transferts :** les calculs de distance et de prix des transferts s’appuient sur les identifiants renvoyés par ce point de terminaison.
- **Formulaires de recherche :** les champs `name` et `city` alimentent les listes de lieux des formulaires de recherche.

## Résumé de la section
- Le point de terminaison Locations est la base de tous les modules fondés sur les lieux.
- Il filtre par type de service (`rental`, `transfer`, `both`) et est mis en cache pendant une heure.
- Les routes d’administration des lieux permettent à l’écran Lieux d’ajouter, de modifier et de supprimer des lieux et des itinéraires, et de refuser une suppression tant que l’enregistrement est encore utilisé.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Paramètres, autorisation et réponse corrigés conformément au code ; ajout des routes d’administration des lieux. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout de la prise en charge des coordonnées, des filtres par type de service et des détails sur la mise en cache. |
