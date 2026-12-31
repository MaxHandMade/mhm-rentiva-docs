---
id: transfer-module-architecture
title: "Architecture des transferts de MHM Rentiva"
sidebar_label: "Architecture des transferts"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page présente les classes principales du module Transfert, le moteur de tarification par itinéraire et le flux de données.
:::

# 🚕 Architecture des transferts de MHM Rentiva

Le module Transfert est un sous-système reposant sur un moteur de recherche et de tarification basé sur « l’heure + le lieu », distinct du module de location de véhicules.

## 🛠️ Composants principaux (carte des classes)

Les opérations de transfert sont gérées par les classes principales suivantes :

| Classe | Rôle |
| :--- | :--- |
| `TransferSearchEngine` | Moteur principal qui applique le filtrage des véhicules par itinéraire, la tarification des vendeurs et les filtres de score de bagages. |
| `LocationProvider` | Service de requête des lieux ; prend en charge le filtrage par ville via la méthode `get_by_city()`. |
| `TransferShortcodes` | Gère les formulaires de recherche et les listes de résultats côté public (`[rentiva_transfer_search]`). |
| `TransferCartIntegration` | Intègre le service de transfert sélectionné au panier WooCommerce. |
| `TransferBookingHandler` | Enregistre les détails du transfert (ID d’itinéraire, km, durée) dans la réservation après la validation de la commande. |

---

## 🔄 Flux de données et processus de recherche

Lorsqu’une recherche de transfert est effectuée, le système suit les étapes suivantes :

```mermaid
sequenceDiagram
    participant U as User
    participant S as TransferSearchEngine
    participant R as DB: Transfer Routes
    participant V as DB: Vehicle Meta
    
    U->>S: Search (Origin, Dest, Pax, Luggage)
    S->>R: Fetch Route Info (KM, Duration, Price type)
    R-->>S: Route Data
    S->>V: Filter Eligible Vehicles (Pax >= N, Luggage Score)
    V-->>S: Vehicle List
    S->>S: Conflict Check (Overlap Check)
    S-->>U: Priced Results
```

---

## 🔍 Logique de tarification et de capacité

### 1. Tarification par itinéraire
Les prix des transferts sont calculés selon les règles de la table `wp_rentiva_transfer_routes` :
- **Fixe :** la valeur `base_price` définie est appliquée directement.
- **Distance :** la formule `base_price * distance_km` est utilisée. Un plancher `min_price` peut éventuellement être ajouté.
- **Multiplicateur :** un multiplicateur par véhicule (`_mhmrentiva_transfer_price_multiplier`) permet d’augmenter automatiquement les prix des véhicules VIP.

### 1a. Tarification des vendeurs (v4.23.0)
Dans l’intégration de la place de marché des vendeurs, la tarification fonctionne comme suit :
- L’administrateur définit une fourchette `min_price` et `max_price` pour chaque itinéraire.
- Le vendeur attribue un prix par itinéraire à son propre véhicule (méta JSON `_mhmrentiva_transfer_route_prices`).
- `TransferSearchEngine` vérifie d’abord le prix du vendeur ; s’il est absent, il se rabat sur la valeur `base_price` de l’itinéraire.
- Si le prix du vendeur se situe en dehors de la fourchette de l’administrateur, il est considéré comme non valide.

### 2. Calcul du score de bagages
Le système calcule la capacité de bagages d’un véhicule à l’aide du modèle mathématique suivant :
`Luggage Score = (Small Bags * 1) + (Large Bags * 2.5)`
Lors de la recherche, si la charge de bagages demandée dépasse la valeur `_mhmrentiva_transfer_max_luggage_score` du véhicule, celui-ci est exclu.

---

## 🛡️ Hooks et actions essentiels

- **Recherche AJAX :** `mhmrentiva_transfer_search_results` — Renvoie les résultats de recherche.
- **Ajout au panier :** `rentiva_transfer_add_to_cart` — Envoie les données du transfert au panier avec les champs méta.
- **Création de la commande :** `woocommerce_checkout_create_order_line_item` — Convertit les détails de l’itinéraire en un enregistrement de commande permanent.

## Filtrage par ville (v4.23.0)

La méthode `LocationProvider::get_by_city()` interroge les lieux situés dans la ville où le vendeur est enregistré. Cette structure est utilisée comme suit :

1. Dans le formulaire de soumission de véhicule du vendeur (`VehicleSubmit.php`), seuls les lieux et itinéraires de la propre ville du vendeur sont affichés.
2. Dans le panneau d’administration, `VehicleTransferMetaBox` affiche les informations de ville du vendeur.

---

## Structure des métadonnées du véhicule

Le module Transfert utilise les clés méta suivantes :

| Clé méta | Type | Description |
|---|---|---|
| `_mhmrentiva_transfer_locations` | array | ID des lieux desservis par le véhicule |
| `_mhmrentiva_transfer_routes` | array | ID des itinéraires desservis par le véhicule |
| `_mhmrentiva_transfer_route_prices` | JSON | Prix des vendeurs par itinéraire (`{route_id: price}`) |

---

## Résumé de la section
- Le module Transfert est un moteur de tarification indépendant, basé sur les itinéraires.
- **Tarification des vendeurs :** l’administrateur définit la fourchette `min_price`/`max_price` ; les vendeurs fixent leur propre prix.
- **Filtrage par ville :** grâce à `LocationProvider::get_by_city()`, les vendeurs ne voient que les itinéraires de leur propre ville.
- Le **score de bagages** et la **capacité en passagers** sont les filtres de données les plus essentiels.
- Les conflits de réservation sont vérifiés via `Util::has_overlap()`, partagé avec le système principal.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.23.0 | Ajout de la tarification des vendeurs, de `LocationProvider::get_by_city()`, du filtrage par ville et des clés méta du véhicule. |
| 19.03.2026 | 4.21.2 | Architecture des transferts mise à jour avec les détails de la tarification par itinéraire et de la gestion des bagages. |
