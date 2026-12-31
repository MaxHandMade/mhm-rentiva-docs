---
id: message-settings
title: "Réglages des messages"
sidebar_label: "Réglages des messages"
sidebar_position: 10
slug: /core-configuration/message-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition
Lite gratuite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

L’onglet Réglages des messages vous permet de configurer le système de messagerie interne entre les clients et le personnel, les préférences de notification et les catégories de flux de travail. Vous y accédez via **MHM Rentiva > Réglages > Réglages des messages**. L’écran **MHM Rentiva > Messages** comporte également un lien **Réglages des messages**  ; sa page contient les onglets **E-mail**, **Catégories**, **États** et **Questions des clients**, et enregistre dans les mêmes réglages.

:::important Fonctionnalité Pro
Le système de messagerie est disponible dans le cadre de l’offre Premium. Votre licence doit prendre en charge cette fonctionnalité pour que les réglages soient actifs.
:::

---

## 🛠️ Outils de gestion

- **Réinitialiser les conversations  :** supprime définitivement tout l’historique des messages de la base de données (utilisé pour le nettoyage opérationnel).
- **Réinitialiser cet onglet  :** rétablit les réglages des messages à leurs valeurs d’usine par défaut.

---

## 📂 Onglets de réglages

Le système de messagerie se configure sous quatre rubriques principales  :

### 1. Notifications
- **E-mail de gestion  :** l’adresse cible des alertes destinées au personnel (si ce champ est vide, l’e-mail global de l’administrateur est utilisé).
- **Nom d’expéditeur  :** le nom de l’expéditeur affiché dans les e-mails de notification de message (si ce champ est vide, le nom du site est utilisé).
- **Alerter le personnel lors de nouveaux messages de clients  :** envoie une alerte par e-mail au personnel lorsqu’un nouveau message client arrive.
- **Notifier les clients des réponses du personnel  :** envoie un e-mail au client lorsque le personnel répond à un message.

### 2. Règles du système
- **Visibilité sur le tableau de bord  :** active le widget de messages dans le tableau de bord WordPress.
- **Capacité du widget  :** définit le nombre de messages récents listés dans le tableau de bord (par défaut  : 5, de 1 à 20).
- **Réponse automatique  :** envoie au client un e-mail automatique d’accusé de réception lorsqu’il envoie un message (désactivé par défaut).

### 3. Catégories
Permet de classer les messages par sujet. Les catégories par défaut sont  :
- Général, Réservation, Paiement, Support technique, Réclamation, Suggestion.
- *Vous pouvez renommer ou supprimer des catégories et en ajouter de nouvelles avec **Ajouter une catégorie**.*

### 4. États du flux de travail
Utilisés pour suivre le cycle de vie des messages  :
- En attente, Répondu, Fermé.
- *Les trois états sont fixes  ; vous pouvez renommer la façon dont chacun est affiché. L’urgence se définit avec la priorité du message (Normale, Haute, Urgente), et non avec un état.*

:::note Messages du formulaire de contact
Les messages envoyés via le formulaire de contact du site constituent une liste distincte (**MHM Rentiva > Messages de contact**) dotée de sa propre protection anti-spam  ; consultez [Formulaire de contact](../03-features-usage/shortcodes/contact.md).
:::

---

## Questions des clients {#customer-questions}

Ce réglage détermine qui reçoit la question d’un client concernant le véhicule ou le profil d’un vendeur. Il se trouve dans l’onglet **Questions des clients** de **MHM Rentiva > Messages > Réglages des messages**.

- **Au vendeur du véhicule** (par défaut)  : la question est envoyée à ce vendeur  ; vous voyez chaque conversation et pouvez y écrire. Les questions concernant les propres véhicules du site et les questions générales vous parviennent toujours.
- **À l’administration du site  :** toutes les questions vous parviennent. Les conversations déjà ouvertes avec un vendeur se poursuivent.

Sans la place de marché des vendeurs, toutes les questions sont adressées à la direction du site, et l’onglet l’indique. Lorsqu’un site qui utilisait déjà les messages est mis à jour, un avis vous informe une seule fois que les questions sont désormais envoyées au vendeur. Enregistrer cet onglet ou choisir **Ignorer** supprime l’avis. Le lien **Modifier** situé au-dessus de la liste dans l’écran Messages ouvre cet onglet.

Consultez [Système de messagerie](../03-features-usage/messages.md#who-gets-a-customers-question) pour savoir ce qui se passe ensuite.

---

### 🖼️ IMAGE  : PANNEAU DES RÉGLAGES DES MESSAGES
*(Onglet Réglages > Réglages des messages, zone de gestion des catégories et des notifications)*

---

### Résumé de la section
- Utilisez les **Notifications** pour maximiser votre capacité à répondre instantanément aux demandes des clients.
- Utilisez les **Catégories** pour acheminer les demandes entrantes vers les services concernés (Ventes, Support, etc.).
- Utilisez le **Flux de travail** pour vous assurer qu’aucune demande client ne reste sans réponse.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Nouveau réglage **Questions des clients**  : les questions concernant le véhicule d’un vendeur sont envoyées au vendeur par défaut. |
| 18.11.2026 | 6.5.0 | Noms des champs, catégories et états fixes du flux de travail corrigés pour correspondre à l’écran  ; ajout d’un renvoi vers les Messages de contact et la protection anti-spam. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Création de la documentation des Réglages des messages avec 4 sous-onglets et les détails de gestion des catégories. |
