---
title: "Réservations du compte"
description: "Guide d’utilisation et référence technique du module Réservations du compte."
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Réservations du compte comme référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Réservations du compte

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Réservations du compte est conçu pour gérer et présenter aux visiteurs les processus de réservation liés au **compte** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE À VENIR
Une capture d’écran montrant l’apparence front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_my_bookings limit="10"]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Account Bookings »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `limit` | `10` | Nombre maximal d’éléments à afficher. |
| `status` | `(empty)` | Contrôle le comportement du **flux de travail** du module. |
| `order` | `DESC` | Contrôle le sens de tri **général** du module. |
| `hide_nav` | `false` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |

Les options **Hide navigation** et **Show vehicle image** ne sont plus proposées dans les éditeurs. Lorsque WooCommerce est actif (MHM Rentiva l’exige), elles n’ont jamais eu d’effet ; les pages qui les contiennent encore s’affichent donc de la même manière.


## La page Mon compte {#my-account-page}

Les écrans des réservations, des favoris, des paiements et des messages se trouvent dans la page **Mon compte** de WooCommerce. Le menu est une **rangée unique d’onglets au-dessus du contenu**. Les onglets qui ne tiennent pas dans la largeur de la page sont placés dans un menu **Plus**, et sur un téléphone, la rangée défile horizontalement. Un onglet affiche un compteur lorsqu’il y a quelque chose à compter, par exemple « Mes réservations (2) » pour les réservations à venir.

### Détail de la réservation

Ouvrez une réservation pour voir son véhicule, ses dates, ses montants et sa chronologie.

Les commandes de paiement du solde apparaissent dans la chronologie sous la mention **Solde payé** (depuis la version 6.6.1).

- **Prise en charge** et **Restitution** affichent la date et l’heure, avec le lieu sous chacune.
- Pour une réservation de **transfert**, la deuxième ligne indique **Arrivée** : la ligne de prise en charge affiche le point de départ et la ligne d’arrivée affiche la destination, et la chronologie utilise ces deux mêmes lieux. Le récapitulatif imprimable affiche **Itinéraire** (origine → destination). Une location continue d’afficher le lieu du véhicule.
- Lorsque la réservation comporte un solde restant, un bouton **Payer le solde restant** ouvre un paiement pour celui-ci. Si le solde restant est payé en ligne, la réservation indique également la date limite de paiement et ce qui se passe en cas de non-paiement (voir [Paiement du solde](../../02-core-configuration/payments.md#remaining-payment)). L’envoi d’un justificatif n’est pas proposé pour une telle réservation.
- Lorsque le solde restant est payé à la prise en charge et que l’acompte n’a pas encore été encaissé, **Payer le solde restant** n’est pas affiché. La réservation indique « Votre acompte n’a pas encore été reçu. Nous vous contacterons au sujet du paiement. »
- Un justificatif de paiement par virement bancaire peut être un fichier JPG, PNG ou PDF de 5 Mo maximum (ou la limite d’envoi du serveur, si elle est inférieure).

![Détail de la réservation dans Mon compte](/img/docs/screens/account-booking-remaining.webp)

*Mon compte > détail d’une réservation avec acompte dont le solde est payé en ligne*

## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-my-bookings-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Réservations du compte a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 15.12.2026 | 6.6.1 | Les commandes de paiement du solde apparaissent sous la mention **Solde payé** dans la chronologie de la réservation. |
| 03.12.2026 | 6.5.2 | Pas de bouton Payer le solde restant avant l’encaissement de l’acompte ; limite de taille du justificatif. |
| 02.12.2026 | 6.5.1 | Hide navigation et Show vehicle image retirés des éditeurs (sans effet). |
| 01.12.2026 | 6.5.0 | Menu Mon compte sous forme de rangée d’onglets avec un menu Plus ; origine et destination du transfert dans le détail de la réservation ; lignes de paiement du solde. |
| 11.10.2026 | 6.2.0 | `orderby` supprimé : la version 6.2.0 ne le lit plus. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
