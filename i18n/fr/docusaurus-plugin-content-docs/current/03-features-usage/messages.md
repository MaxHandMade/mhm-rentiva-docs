---
id: messages
title: "Système de messagerie"
sidebar_position: 12
slug: /features-usage/messages
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Les messages sont les conversations entre vos clients, vos vendeurs et vous. Un client écrit depuis **Mon compte > Messages**, un vendeur depuis l’onglet **Messages** de l’espace vendeur, et vous lisez et répondez à tout depuis **MHM Rentiva > Messages**. Un nombre sur l’élément de menu indique combien de conversations sont non lues.

:::note Messages du formulaire de contact
Les messages que les visiteurs envoient via le [formulaire de contact](./shortcodes/contact.md) du site forment une liste distincte : **MHM Rentiva > Messages de contact**. C’est là que la réservation sélectionnée est affichée sur le message, que le filtre de type correspond aux types du formulaire, et que se trouvent la protection anti-spam du formulaire et le filtre **Indésirable**. Cette page porte sur les conversations des clients et des vendeurs connectés.
:::

---

## Qui reçoit la question d’un client {#who-gets-a-customers-question}

Un client ne choisit jamais la personne à qui il écrit. C’est le site qui décide :

- Une question sur **le véhicule d’un vendeur** ou **le profil d’un vendeur** est adressée à ce vendeur. Vous voyez tout de même la conversation et pouvez y écrire.
- Une question sur **un véhicule propre au site** et une **question générale** vous sont adressées.
- Une question sur une **réservation** est adressée au vendeur du véhicule réservé, ou à vous lorsque le véhicule appartient au site.

Vous pouvez aussi recevoir toutes les questions vous-même : ouvrez **MHM Rentiva > Messages**, choisissez **Réglages des messages**, puis dans l’onglet **Questions des clients**, sélectionnez **À l’administration du site**. Consultez [Réglages des messages](../02-core-configuration/message-settings.md#customer-questions). Sans la place de marché des vendeurs, toutes les questions vous sont adressées.

Lorsqu’un site qui utilisait déjà les messages est mis à jour, une notice vous indique une seule fois que les questions des clients sont désormais adressées au vendeur ; **Configurer** ouvre le réglage et **Ignorer** ferme la notice.

---

## L’écran Messages

En haut, trois chiffres indiquent **En attente de réponse**, **Non lus** et **Total des conversations**. En dessous, la liste peut être affinée de deux façons.

Les **boîtes** (affichées lorsque la place de marché des vendeurs est activée) classent les conversations selon l’interlocuteur :

| Boîte | Contenu |
| :--- | :--- |
| **Tous** | Toutes les conversations. |
| **Véhicules propres** | Les questions sur vos propres véhicules et réservations. |
| **Questions générales** | Les questions qui ne portent pas sur un véhicule. |
| **Conversations des vendeurs** | Les conversations entre un client et un vendeur. |
| **Signalées** | Les conversations qu’un client ou un vendeur vous a signalées. |
| **Sans réponse depuis 24 heures** | Les conversations de vendeurs restées sans réponse depuis 24 heures. |

Une ligne au-dessus de la liste vous indique à qui sont actuellement adressées les questions des clients, avec un lien **Modifier** vers le réglage.

Les **onglets d’état** (**Tous**, **En attente**, **Répondu**, **Fermé**) affinent encore la liste, et le champ de recherche ainsi que les filtres de catégorie et de priorité s’appliquent en plus des deux. Les colonnes sont **Objet**, **Client**, une colonne qui dépend de la boîte (destinataire, véhicule, réservation, catégorie ou vendeur), **État**, **Priorité** et **Dernière activité**. Cochez plusieurs lignes pour modifier leur état en une fois ou les mettre à la corbeille avec **Actions groupées**.

Sur un écran d’une largeur de 782 px ou moins, chaque ligne devient une carte.

---

## Lire une conversation et y répondre

Ouvrez une conversation pour voir l’intégralité du fil, les coordonnées du client et la réservation associée. En bas, vous rédigez votre réponse ; **Répondre et fermer** répond et ferme en une seule étape. Dans la colonne latérale, vous pouvez modifier l’**État**, la **Priorité** et la **Catégorie** ; les modifications sont enregistrées immédiatement. Une conversation fermée peut être rouverte avec **Rouvrir la conversation**.

Ce que vous écrivez dans une conversation de vendeur est visible par les deux parties.

### À propos d’une conversation de vendeur

Une conversation entre un client et un vendeur comporte un encadré **À propos de cette conversation** qui indique le client, le vendeur, le véhicule et la réservation.

- **Les coordonnées sont masquées.** Tant qu’un client n’a pas de réservation confirmée, en cours ou terminée auprès de ce vendeur, les numéros de téléphone, adresses e-mail et liens sont retirés de ses messages pour l’autre partie. Vous voyez toujours l’original : **Afficher ce qui est masqué** met en évidence ce qui a été retiré, et l’objet est affiché tel qu’il a été écrit.
- **Signalements.** Chaque partie peut vous signaler une conversation. L’encadré indique ce que chaque partie a signalé ; **Clore le signalement** indique que vous l’avez examiné. La conversation elle-même reste inchangée.

### Avertir un vendeur

Si un vendeur enfreint les règles dans une conversation, choisissez **Avertir le vendeur** dans le même encadré. Une boîte de dialogue demande une **Justification** (détourner le client hors du site, partager des coordonnées, langage grossier ou irrespectueux, informations trompeuses, ou autre) et une **Note au vendeur** de 500 caractères maximum, et vous indique combien d’avertissements le vendeur a déjà reçus et à partir de quel nombre sa suspension est suggérée. Vous pouvez clore le signalement du client dans la même étape. Seul le vendeur voit l’avertissement, dans l’espace vendeur et par e-mail ; le client ne le voit pas. Le bouton est désactivé pour un vendeur qui n’est pas actif.

Les avertissements, le score de confiance et la suspension d’un vendeur sont traités dans [Gestion des vendeurs](../05-vendor/vendor-management.md).

---

## Le rappel après 24 heures

Lorsque le message d’un client à un vendeur est resté sans réponse pendant 24 heures, le site envoie un e-mail concernant cette conversation au vendeur (s’il est encore possible de lui écrire) et un autre à vous. L’attente prend fin dès qu’une réponse est apportée, y compris la vôtre, ou lorsque la conversation est fermée. Ces mêmes conversations alimentent la boîte **Sans réponse depuis 24 heures**.

---

## Conversations liées à une réservation et durée de conservation définie {#retention}

Depuis MHM Rentiva Pro 6.8.0 (nécessite MHM Rentiva 6.6.0 ou ultérieur). Si vous définissez une durée de conservation pour les documents de réservation (consultez [Réglages des réservations](../02-core-configuration/booking-settings.md) et [Documents de location](./rental-documents.md)), une réservation conservée pendant cette durée conserve également ses conversations. Une conversation est considérée comme liée à la réservation lorsque son premier message ou l’une de ses réponses porte sur cette réservation.

- **Effacement des données personnelles.** La conversation n’est pas supprimée. Le résultat de l’effacement indique « N fils de messages sont conservés jusqu’à la fin de la durée de conservation de leur réservation. » Il ne s’agit pas d’un échec : il n’y a donc rien à relancer dans un quart d’heure. Lorsque la durée prend fin, ou qu’un administrateur lève le verrou sur la réservation, une nouvelle demande d’effacement supprime la conversation.
- **Si la réservation ne peut pas être vérifiée** (par exemple si la réservation n’a pas pu être lue à ce moment-là), la conversation n’est pas supprimée non plus, et le résultat indique le motif « sa réservation n’a pas pu être vérifiée ». Relancez l’effacement plus tard.
- **Vidage automatique de la corbeille par WordPress.** Une conversation (ou l’une de ses réponses) placée dans la corbeille y reste tant que sa réservation est conservée, au lieu d’être supprimée au bout de 30 jours. Elle est supprimée lorsque la durée prend fin ou que le verrou est levé.
- **Supprimer définitivement.** La suppression manuelle d’une conversation avec **Supprimer définitivement** est une action délibérée et n’est pas bloquée.
- **Avec une version antérieure de MHM Rentiva** (avant 6.6.0), il n’existe pas de verrou de conservation : les conversations sont donc supprimées comme auparavant.

---

## Ce que voient les clients et les vendeurs

- **Clients :** **Mon compte > Messages** affiche côte à côte la liste des conversations et la conversation ouverte (l’une après l’autre sur un téléphone), un bouton **Nouveau message** et les filtres **Tous**, **Vendeurs** et **Administration du site**. Dans une conversation, un client peut répondre, utiliser **Signaler à l’administration** et fermer la conversation. Consultez [Messages du compte](./shortcodes/messages.md).
- **Vendeurs :** l’espace vendeur comporte un onglet **Messages** avec les filtres **En attente de réponse**, **Tous** et **Administration du site**, ainsi qu’un bouton **Écrire à l’administration**. À partir de trois réponses, il indique le délai de réponse habituel du vendeur.
- **Poser une question sur ce véhicule :** sous l’encadré de réservation d’une page de véhicule, une ligne indique qui répond (le nom du vendeur, sa note et son délai de réponse habituel, ou « L’administration du site répond ») et **Poser une question sur ce véhicule** ouvre le formulaire de question dans Mon compte. Un visiteur non connecté est invité à se connecter, puis revient au formulaire. Si le client a déjà une conversation ouverte sur ce véhicule, celle-ci s’ouvre au lieu d’un nouveau formulaire.

### Limites

| Règle | Valeur |
| :--- | :--- |
| Nouvelles conversations par client | 5 par heure |
| Messages par client (réponses comprises) | 30 par heure |
| Longueur d’un message | 2 000 caractères |
| Longueur d’un signalement | 500 caractères |

Une deuxième question sur le même véhicule ou la même réservation rejoint la conversation ouverte. Les réponses d’un vendeur ne sont pas comptabilisées dans la limite.

---

## E-mails

- Un nouveau message dans une conversation est envoyé par e-mail à l’autre partie, le vendeur ou le client. Un seul e-mail est envoyé jusqu’à ce que cette partie lise la conversation ou qu’une journée s’écoule. L’e-mail contient le texte mais aucune adresse, et la réponse se rédige sur le site, et non en répondant à l’e-mail.
- Chaque signalement vous est envoyé.
- Le rappel après 24 heures est envoyé au vendeur et à vous.

Vous pouvez modifier le texte de ces e-mails dans **MHM Rentiva > Réglages > Modèles de notification** ; consultez [Modèles de notification](../02-core-configuration/notification-templates.md).

---

### Résumé de la section
- Les clients et les vendeurs écrivent depuis Mon compte et l’espace vendeur ; vous lisez tout dans **MHM Rentiva > Messages**.
- Choisissez à qui sont adressées les questions des clients dans **Réglages des messages > Questions des clients**.
- Les coordonnées restent masquées jusqu’à la confirmation d’une réservation ; vous pouvez avertir un vendeur depuis la conversation.
- Un client peut ouvrir 5 nouvelles conversations et envoyer 30 messages par heure.
- Une conversation liée à une réservation conservée pendant la durée de conservation définie est conservée avec elle, y compris lors de l’effacement des données personnelles et dans la corbeille (Pro 6.8.0).

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Les conversations liées à une réservation conservée pendant la durée de conservation définie sont conservées lors de l’effacement des données personnelles et du vidage automatique de la corbeille. |
| 01.12.2026 | Pro 6.7.0 | Écrans de messagerie client et vendeur, six boîtes d’administration, routage des questions, signalements, avertissements, limites et rappel après 24 heures. |
| 11.05.2026 | 4.48.0 | Affichage empilé sur mobile pour le tableau des messages (≤782px). |
| 11.05.2026 | 4.40.0 | Migration complète de l’écran Messages vers une SPA React. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 19.03.2026 | 4.21.2 | Documentation des messages mise à jour avec le flux de réponse et l’association aux réservations, vérifiés sur l’interface réelle. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |
