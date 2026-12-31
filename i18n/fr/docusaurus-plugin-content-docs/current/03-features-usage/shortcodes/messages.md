---
title: "Messages du compte"
description: "Guide d’utilisation et référence technique du module Messages du compte."
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition
Lite gratuite disponible sur WordPress.org et nécessite que Pro soit installé en plus de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit le module Messages du compte : l’écran où un client connecté lit et rédige ses conversations. Il s’agit de l’onglet **Messages** de Mon compte, et il peut également être placé sur n’importe quelle page.
:::

# 🚗 Messages du compte

## Sommaire
- Utilisation
- Ce que voit le client
- Fonctionnalités
- Notes pour les développeurs

Le module Messages du compte affiche au client ses conversations avec les vendeurs qu’il a contactés et avec l’administration du site. Les administrateurs lisent ces mêmes conversations sous **MHM Rentiva > Messages** ; voir [Système de messagerie](../messages.md).

## Utilisation

:::tip IMAGE À VENIR
Une capture d’écran montrant l’apparence côté client (front-end) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_messages]
```

Vous pouvez aussi l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Messages du compte »**, ou avec le widget Elementor **Mes messages**. Un visiteur non connecté est invité à se connecter d’abord.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Par défaut | Description |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` masque la navigation de Mon compte au-dessus des messages. |
| `show_thread_preview` | `0` | `1` affiche les premiers mots du dernier message sous chaque sujet. |
| `class` | `(empty)` | Ajoute votre propre classe CSS au module. |

L’option **Masquer la navigation** n’est plus proposée dans les éditeurs. Avec WooCommerce actif (requis par MHM Rentiva), elle n’a jamais eu d’effet ; les pages qui la contiennent encore s’affichent donc de la même manière.

## Ce que voit le client

- **La liste et la conversation** sont côte à côte ; sur un téléphone, le client voit l’une ou l’autre. Chaque ligne indique l’interlocuteur, le sujet, le temps écoulé depuis la dernière activité et une étiquette (par exemple **Nouvelle réponse**, **En attente de réponse**, **Répondu** ou **Fermé**). Les filtres **Tous**, **Vendeurs** et **Administration du site** affinent la liste.
- **Nouveau message :** le client choisit le **Destinataire** parmi ses réservations (une réservation d’un véhicule d’un vendeur est adressée au vendeur, une réservation d’un véhicule propre au site à l’administration du site) ou un sujet général. Une **Catégorie** n’est demandée que pour un sujet général. Une question posée depuis le profil d’un vendeur ou depuis une page de véhicule ouvre un formulaire plus court, **Question à** destination du vendeur ou de l’administration du site, avec une liste facultative **Quel véhicule ?**.
- **Dans une conversation**, le client peut répondre, utiliser **Signaler à l’administration** (une courte note que seule l’administration du site lit) et fermer la conversation. Il n’est plus possible d’écrire dans une conversation fermée.
- **Les numéros de téléphone, adresses e-mail et liens** écrits par l’interlocuteur sont masqués tant que le client n’a pas de réservation confirmée avec ce vendeur ; une petite étiquette telle que « téléphone masqué » indique l’endroit où un élément a été retiré.
- **Limites :** un message compte au maximum 2 000 caractères, et un client peut ouvrir 5 nouvelles conversations et envoyer 30 messages par heure. Une deuxième question sur le même véhicule ou la même réservation rejoint la conversation ouverte. Chaque zone de texte affiche sa limite (« Jusqu’à 2 000 caractères. »).

## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** liste et conversation côte à côte.

### 🚀 Axé sur la performance
- **Pas de mise en cache :** l’écran affiche les conversations d’une seule personne ; il est donc généré sur le serveur à chaque visite et n’est jamais conservé en HTML mis en cache.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** l’élément racine du module possède la classe `.rvs-msgs`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.
- **REST :** l’écran client n’utilise plus de routes REST ; les anciennes routes `/customer/messages*` ont été supprimées. Voir [REST de la messagerie](../../08-api/v1/messages-rest-endpoints.md).
- **Hook :** `mhmrentiva_message_reported` se déclenche lorsqu’un client ou un vendeur signale une conversation. Ses arguments sont l’ID de la conversation et la partie à l’origine du signalement.

## Résumé de la section
- Messages du compte est l’écran de messagerie personnel du client : liste, conversation, nouveau message et signalement.
- Les coordonnées restent masquées jusqu’à la confirmation d’une réservation, et des limites protègent les vendeurs contre les envois massifs.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Option Masquer la navigation retirée des éditeurs (sans effet). |
| 01.12.2026 | Pro 6.7.0 | Écran reconstruit : liste et conversation côte à côte, formulaires de nouveau message et de question au vendeur, signalement, limites. Paramètres `hide_nav` et `show_thread_preview` documentés. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
