---
id: transfer-routes
title: "Itinéraires de transfert et gestion des itinéraires"
sidebar_label: "Itinéraires de transfert"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Les itinéraires sont les liaisons entre deux lieux, avec le prix du trajet correspondant. Vous les gérez dans l’onglet **Itinéraires** de l’écran des localisations : **MHM Rentiva > Localisations**, puis **Itinéraires**.

Il n’existe plus d’entrée de menu distincte « Itinéraires de transfert ». Un ancien favori pointant vers celle-ci ouvre l’onglet Itinéraires. Les lieux reliés par un itinéraire sont définis dans l’autre onglet, voir [Gestion des localisations](./locations.md).

---

## L’onglet Itinéraires

Trois cartes figurent au-dessus de la liste : le nombre d’itinéraires (et combien sont mis en avant), le nombre d’itinéraires auxquels des véhicules sont associés (et le nombre de véhicules), et le nombre d’itinéraires tarifés au kilomètre (et combien ont un prix fixe).

Vous pouvez effectuer une recherche dans la liste et la filtrer par localisation ou par mise en avant. Un filtre de localisation choisi depuis l’onglet Localisations s’affiche sous la forme « Localisation : … » avec un lien permettant de le retirer. Chaque ligne indique l’itinéraire, sa distance et sa durée, le prix, le plafond du vendeur et le nombre de véhicules. Sélectionnez le nombre de véhicules pour afficher la liste des véhicules qui proposent l’itinéraire.

Un itinéraire dont la localisation de départ ou d’arrivée a ensuite été fermée aux transferts reste dans la liste, marqué « Localisation fermée aux transferts », et n’apparaît pas dans les recherches.

---

## Ajouter ou modifier un itinéraire

Utilisez le formulaire situé à côté de la liste. Un itinéraire comporte les champs suivants :

- **Départ** et **Arrivée** : seules les localisations ouvertes aux transferts sont proposées.
- **Distance (km)** et **Durée (min)** : les deux valeurs doivent être supérieures à zéro.
- **Tarification** : **Prix fixe** ou **Par kilomètre**.
- **Prix** : le prix fixe, ou le prix par km.
- **Minimum du vendeur** (prix fixe) ou **Prix minimum** (par kilomètre) : le prix le plus bas qu’un vendeur peut demander. Laissez le champ vide pour ne fixer aucun minimum. Sur un itinéraire tarifé au kilomètre, il correspond également au montant minimum payé par le client.
- **Plafond du vendeur** : le prix le plus élevé qu’un vendeur peut demander sur cet itinéraire. Laissez le champ vide pour ne fixer aucun plafond. Il ne peut pas être inférieur au prix ni au minimum.
- **Vitrine** : affiche l’itinéraire en premier dans la section [itinéraires populaires](./shortcodes/popular-routes.md).
- **Ajouter aussi le retour** (nouveaux itinéraires uniquement) : crée également l’itinéraire de l’arrivée vers le départ, avec la même distance, la même durée et les mêmes prix. Cette option est indisponible lorsqu’un itinéraire retour existe déjà. Si le retour ne peut pas être ajouté, aucun des deux itinéraires n’est enregistré.

Sur un itinéraire tarifé au kilomètre, le formulaire affiche un aperçu, par exemple « 12 km × 1.50 = 18.00. Le client voit 18.00. », et vous indique lorsque le prix minimum s’applique à la place.

Un itinéraire doit avoir un prix. Un prix vide est refusé, de sorte qu’un itinéraire ne peut plus devenir gratuit par erreur. Un prix de 0 que vous saisissez vous-même est conservé.

### Règles appliquées par le formulaire

- Le départ et l’arrivée doivent être des lieux différents.
- Un second itinéraire entre les deux mêmes lieux dans le même sens est refusé. Le retour constitue un itinéraire distinct.
- Le plafond du vendeur ne peut pas être inférieur au prix ni au prix minimum.

---

![Onglet Itinéraires](/img/docs/screens/routes-tab.webp)

*Onglet Itinéraires : le formulaire d’itinéraire tarifé au kilomètre, avec son aperçu et « Ajouter aussi le retour »*

![Onglet Itinéraires avec une liste de véhicules ouverte](/img/docs/screens/routes-vehicle-list.webp)

*Onglet Itinéraires : la liste des véhicules d’un itinéraire, ouverte depuis la colonne Véhicules*

---

## Supprimer un itinéraire

Un itinéraire que des véhicules proposent encore ou pour lequel ils ont défini un prix ne peut pas être supprimé. Le bouton **Supprimer** est désactivé et le serveur refuse la requête. Retirez d’abord l’itinéraire des itinéraires de transfert du véhicule ; le nombre de véhicules affiché sur la ligne permet de les lister.

---

## Tarification des vendeurs

Dans une configuration multi-vendeurs, chaque vendeur définit son propre prix pour les itinéraires qu’il dessert, dans la fourchette que vous avez définie :

- Vous définissez le prix, le **Minimum du vendeur** et le **Plafond du vendeur** lors de la création de l’itinéraire.
- Le vendeur saisit un prix compris dans cette fourchette dans le formulaire de soumission de véhicule.
- La recherche de transfert utilise le prix du vendeur. Si le vendeur n’en a défini aucun, elle utilise le prix de l’itinéraire.

---

## Recherche de transfert

Lorsqu’un client effectue une recherche, les itinéraires correspondant au départ et à l’arrivée choisis sont identifiés, et les véhicules affectés à ces itinéraires sont filtrés selon leur capacité en passagers et en bagages. Les prix de différents vendeurs pour un même itinéraire peuvent être comparés. La recherche elle-même est décrite dans [Transfert VIP](./vip-transfer.md).

---

### Résumé de la section
- Définissez des **itinéraires** entre des lieux ouverts aux transferts.
- Choisissez un **prix fixe** ou un **prix au kilomètre**, ainsi qu’une fourchette pour les vendeurs.
- Utilisez **Ajouter aussi le retour** pour créer les deux sens en une seule fois.
- Un itinéraire proposé par un véhicule ne peut pas être supprimé.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Itinéraires déplacés dans l’onglet Itinéraires de l’écran des localisations ; ajout du retour, de l’aperçu au kilomètre et de la liste des véhicules ; un itinéraire utilisé ne peut pas être supprimé ; itinéraires entre un même lieu et itinéraires en double refusés ; un prix vide est refusé. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 26.03.2026 | 4.23.0 | Ajout du modèle de tarification des vendeurs, de max_price, du moteur de recherche basé sur les itinéraires et de la hiérarchie Ville-vers-Point. |
| 19.03.2026 | 4.21.2 | Création du guide d’utilisation des itinéraires de transfert (gestion des itinéraires). |
