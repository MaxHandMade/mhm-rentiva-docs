---
title: "Liste des réservations du vendeur"
description: "Guide d'utilisation et référence technique du code court de boîte de réception des réservations côté vendeur — il liste toutes les réservations effectuées sur les véhicules du vendeur actuel."
sidebar_position: 28
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite l'installation de Pro en complément de Lite ainsi qu'une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page documente le code court `[rentiva_vendor_bookings]` — la boîte de réception côté vendeur qui liste toutes les réservations effectuées par les clients sur les véhicules du vendeur actuel. Il n'est pas destiné à un emplacement public ; l’espace vendeur dispose de son propre onglet de réservations.
:::

# 📥 Réservations du vendeur (boîte de réception de l’espace vendeur)

## Sommaire
- Présentation de ce code court
- Authentification et contrôle du rôle
- Utilisation en front-end
- Référence des attributs
- États vides
- Place dans l’espace vendeur

## Présentation de ce code court

`[rentiva_vendor_bookings]` est un **widget de panneau réservé aux vendeurs**. L'utilisateur actuellement connecté doit disposer du rôle `rentiva_vendor` ; sinon, le code court renvoie une chaîne vide. Le résultat est une liste de publications `mhmrentiva_booking` dont le `post_author` du véhicule associé correspond à l'utilisateur actuel — autrement dit, toutes les réservations qu'un client a effectuées sur une voiture appartenant à ce vendeur.

Il ne s'agit **pas** de la liste « mes réservations » côté client (`[rentiva_my_bookings]` sert à cela). La liste « mes réservations » du client lit les réservations **effectuées par l'utilisateur actuel** ; la liste des réservations du vendeur lit les réservations **portant sur l'inventaire dont l'utilisateur actuel est propriétaire**. Ce sont volontairement deux codes courts distincts, car les requêtes côté vendeur doivent également faire apparaître l'identité du client, alors que les requêtes côté client font apparaître le véhicule et le vendeur.

L’espace vendeur ne l'utilise plus (voir ci-dessous). Les auteurs qui créent une page vendeur personnalisée peuvent insérer ce code court dans une page réservée à Pro selon leurs besoins.

## Authentification et contrôle du rôle

Deux niveaux protègent le résultat :

1. **Authentification requise.** `requires_auth = true` dans le registre — les visiteurs non connectés voient un avis « Auth error » via le filtre `mhmrentiva_shortcode_auth_error` (par défaut : « Veuillez vous connecter pour voir ce contenu. »).
2. **Rôle requis.** Le gestionnaire s'interrompt avec `error => 'not_vendor'` lorsque l'utilisateur actuel ne dispose pas du rôle `rentiva_vendor`. Le modèle n'affiche rien dans ce cas.

Le contrôle Pro est **hérité de la page** — un emplacement typique est une page destinée aux vendeurs, qui nécessite la fonctionnalité Pro `vendor_marketplace`. Les vendeurs Lite n'ont de toute façon pas accès à la page du panneau.

## Utilisation en front-end

```shortcode
[rentiva_vendor_bookings]
```

Le code court ne lit qu'un seul attribut, `limit` :

```shortcode
[rentiva_vendor_bookings limit="10"]
```

Le déroulement de la requête :

1. Récupérer tous les ID `mhmrentiva_vehicle` appartenant au vendeur actuel (`post_author = $user_id`, `post_status` dans `[publish, pending]`).
2. Exécuter une requête `mhmrentiva_booking` effectuant une jointure sur ces ID de véhicules via la méta `_mhmrentiva_vehicle_id`.
3. Afficher la liste obtenue avec l'identité du client, le véhicule, les dates et le statut.

La pagination s'effectue côté serveur et lit `?paged=N` depuis la requête.

## Référence des attributs

| Attribut | Par défaut | Type | Rôle |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Nombre de réservations à afficher par page. |

## États vides

| État | Affichage |
| :--- | :--- |
| Vendeur ne possédant aucun véhicule | Liste vide avec l'indication « aucun inventaire pour le moment » |
| Vendeur possédant des véhicules mais aucune réservation | Liste vide avec l'indication « aucune réservation pour le moment » |
| Utilisateur non vendeur | Chaîne vide (silencieux) |
| Utilisateur déconnecté | Avis d'erreur d'authentification (filtré via `mhmrentiva_shortcode_auth_error`) |

## Place dans l’espace vendeur

L’espace vendeur ne construit plus son onglet **Réservations** à partir de ce code court : le panneau dispose de son propre onglet de réservations (Toutes, À venir, Passées, Annulées, une page **Détails** par réservation), décrit dans [Gestion des vendeurs](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` reste disponible sous forme de liste simple pour une page personnalisée destinée aux vendeurs connectés.

L'équivalent côté client est `[rentiva_my_bookings]` ([référence](./my-bookings)) — celui-ci s'appuie sur la méta `_mhmrentiva_customer_user_id`, tandis que celui-ci s'appuie sur l'auteur du véhicule.

## Voir aussi

- [Code court du registre du vendeur](./vendor-ledger) — liste des transactions financières du vendeur
- [Formulaire de candidature vendeur](./vendor-apply) — intégration
- [Profil public du vendeur](./vendor-profile) — la page de confiance visible du public
- [Code court « mes réservations » du client](./my-bookings) — l'équivalent côté client (déroulement de requête différent)
- [Intégration des vendeurs](/docs/vendor/onboarding) — guide opérationnel
