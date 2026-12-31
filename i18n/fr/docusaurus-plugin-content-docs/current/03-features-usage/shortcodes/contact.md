---
title: "Formulaire de contact"
description: "Guide d’utilisation et référence technique du module Formulaire de contact."
sidebar_position: 10
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Formulaire de contact en tant que référence standard, en couvrant à la fois ses aspects techniques et opérationnels.
:::

# 🚗 Formulaire de contact

## Sommaire
- Utilisation
- Paramètres
- Protection contre les indésirables
- Lecture des messages
- Notes pour les développeurs

Le formulaire de contact permet aux visiteurs de vous écrire depuis votre site. Chaque message est enregistré sous **MHM Rentiva > Messages de contact** et vous est envoyé par e-mail.

## Utilisation

![Vue front-end de ce code court](/img/docs/screens/sc-contact.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_contact]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Contact Form »**. L’assistant de configuration crée une page Formulaire de contact pour vous.

### Paramètres

| Paramètre | Par défaut | Description |
| :--- | :--- | :--- |
| `type` | `general` | Type de formulaire : `general`, `booking`, `support` ou `feedback`. |
| `show_topic_selector` | `1` | Permet au visiteur de choisir le sujet. Réglez sur `0` pour conserver `type` fixe. |
| `title` | vide | Titre personnalisé. |
| `description` | vide | Description personnalisée. |
| `show_phone` | `1` | Afficher le champ téléphone. |
| `show_company` | `0` | Afficher le champ société. |
| `show_vehicle_selector` | `0` | Afficher un sélecteur de véhicule (pour les demandes de réservation). |
| `show_priority` | `0` | Afficher le sélecteur de priorité (pour les demandes d’assistance). |
| `show_attachment` | `1` | Afficher le champ de pièce jointe. |
| `show_booking_id_field` | `0` | Afficher le champ du numéro de réservation. |
| `show_company_info` | `1` | Afficher l’encadré des coordonnées (renseignées sous **Réglages > Général > Marque et coordonnées**). |
| `redirect_url` | vide | Page à ouvrir après un envoi réussi (même site uniquement). |
| `success_message` | vide | Remplace le texte de confirmation par défaut. |
| `email_to` | vide | Envoie les messages de ce formulaire à une autre adresse au lieu du destinataire par défaut. |
| `auto_reply` | `1` | Envoyer une réponse automatique au visiteur. |
| `theme` | `default` | `default`, `compact` ou `detailed`. |
| `class` | vide | Classe CSS supplémentaire. |

## Protection contre les indésirables

Le formulaire ne nécessite aucune configuration et ne demande au visiteur de résoudre aucun test. Un message qui semble indésirable est enregistré avec l’état **Indésirable**, et aucun e-mail ni aucune réponse automatique n’est envoyé ; le visiteur voit la réponse habituelle « reçu », de sorte qu’un robot n’apprend rien. Un message est considéré comme indésirable lorsque :

- un champ piège masqué est rempli ;
- il est envoyé trop tôt après l’ouverture de la page ;
- il correspond à votre liste WordPress **Réglages > Commentaires > Clés de commentaires non autorisés** ;
- il contient plus de liens que la limite autorisée ;
- le même message a été envoyé depuis la même adresse au cours des 10 dernières minutes ;
- Akismet, s’il est installé et dispose d’une clé, le marque comme indésirable.

Deux limites se règlent sous **MHM Rentiva > Réglages > Général > Marque et coordonnées** :

- **Nombre minimum de secondes avant l’envoi** (3 par défaut, 0 le désactive) : un formulaire ou un nouvel avis envoyé avant ce délai après l’ouverture de la page est considéré comme provenant d’un robot.
- **Nombre maximum de liens dans un message** (3 par défaut) : un message contenant plus de liens que cette limite est classé comme indésirable. Avec 0, n’importe quel lien suffit.

La même section contient **Consentement à l’avis de confidentialité** : lorsqu’il est activé, les expéditeurs doivent cocher une case d’avis de confidentialité avant l’envoi.

## Lecture des messages

Ouvrez **MHM Rentiva > Messages de contact**. Les messages sont listés comme Nouveau, Lu ou Répondu ; les messages interceptés se trouvent sous le filtre **Indésirable**, avec le motif indiqué pour chacun. Si un message n’est pas indésirable, utilisez **Non indésirable** et il devient un nouveau message normal (aucun e-mail n’est envoyé à ce moment-là). Le filtre par type propose les mêmes types que le formulaire ; Assistance technique n’apparaît qu’une fois qu’un message de ce type existe. Un message envoyé par un client connecté au sujet de l’une de ses propres réservations affiche la réservation sélectionnée.

## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Chargement conditionnel :** les ressources statiques ne sont mises en file d’attente que sur les pages où le module est utilisé.
- Le formulaire comporte un jeton de sécurité ; il n’est donc pas stocké dans le cache de pages HTML.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-contact-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.
- **Filtres :** `mhmrentiva_contact_min_seconds`, `mhmrentiva_contact_max_links`, `mhmrentiva_contact_spam_reason` et `mhmrentiva_contact_attachment_max_bytes`.

## Résumé de la section
- Le formulaire est protégé contre les indésirables dès l’installation ; consultez le filtre **Indésirable** si un message semble manquer.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 18.11.2026 | 6.4.0 | Protection contre les indésirables, option de consentement à la confidentialité, filtre des indésirables et lien vers la réservation dans Messages de contact ; tableau des paramètres complété. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |
