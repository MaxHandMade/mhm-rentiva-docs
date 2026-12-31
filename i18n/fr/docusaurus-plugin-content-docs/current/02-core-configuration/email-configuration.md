---
id: email-configuration
title: "Configuration des e-mails"
sidebar_label: "Configuration des e-mails"
sidebar_position: 8
slug: /core-configuration/email-configuration
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Configuration des e-mails vous permet de définir l’identité de l’expéditeur, les détails de mise en forme et les modes d’envoi des notifications automatiques envoyées par le système. Vous y accédez via **MHM Rentiva > Réglages > Configuration des e-mails**.

:::info Intégration WooCommerce
Lorsque WooCommerce est installé, les principaux e-mails transactionnels (confirmations de commande, etc.) sont gérés par WooCommerce. Les réglages de cette page s’appliquent aux notifications internes propres à l’extension (alertes administrateur, messages personnalisés aux clients, etc.).
:::

---

## 📧 Réglages de l’expéditeur et de la mise en forme

Définissez l’apparence des e-mails pour vos clients :

- **Nom de l’expéditeur :** le nom affiché dans le champ « De » des e-mails (par exemple, City Car Rental).
- **E-mail de l’expéditeur :** l’adresse depuis laquelle les e-mails sont envoyés (par exemple, info@site.com).
- **Adresse de réponse :** l’adresse à laquelle parviennent les réponses lorsqu’un client répond à un e-mail.
- **Couleur de base :** définit la couleur des boutons, des titres et des éléments d’accentuation dans les modèles d’e-mail.
- **Image d’entête (URL du logo) :** le logo affiché en haut des e-mails.
- **Texte du pied de page :** la mention de copyright et de contact qui apparaît en bas de tous les e-mails.

---

## 🛠️ Outils d’envoi et de test

- **Envoyer un e-mail de test de connexion :** vous envoie immédiatement un message de test pour vérifier que votre configuration fonctionne correctement.
- **Activer les e-mails sortants :** active ou désactive l’autorisation du système à envoyer des e-mails automatiques.
- **Bac à sable de production (mode test) :** lorsqu’il est actif, aucun e-mail n’est remis aux clients — tous les messages sont redirigés vers l’« Adresse e-mail de test » indiquée.

---

## ⚙️ Réglages techniques avancés

- **Chemin de surcharge des modèles :** le chemin du dossier utilisé lorsque vous souhaitez personnaliser la mise en forme des e-mails via votre thème (par défaut : `mhm-rentiva/emails/`).
- **Envoi automatique en arrière-plan :** envoie les e-mails automatiques en arrière-plan afin de ne pas ralentir le chargement des pages.
- **Activer les journaux de communication :** enregistre une copie de tous les e-mails envoyés dans la base de données.
- **Conservation des journaux (jours) :** définit au bout de combien de jours les enregistrements sont supprimés automatiquement (par exemple, 30 jours).
  - Le nettoyage quotidien ne supprime pas les entrées d’e-mail d’une réservation conservée jusqu’à la fin de la durée de conservation que vous avez définie (voir [Réglages des réservations](./booking-settings.md)). Il les réexamine tous les 30 jours et les supprime dès que la réservation n’est plus conservée. Depuis la version 6.6.0.

---

![Réglages > onglet Configuration des e-mails](/img/docs/screens/settings-email.webp)

*Réglages > onglet Configuration des e-mails, zone des réglages de l’expéditeur et des journaux*

---

### Résumé de la section
- Définissez le nom de l’expéditeur et les couleurs en accord avec votre **identité de marque**.
- Utilisez le **Mode test** pour vérifier les notifications en toute sécurité avant la mise en production.
- Utilisez l’**envoi en arrière-plan** pour préserver les performances de votre site.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Le nettoyage des journaux conserve les entrées d’une réservation conservée pendant la durée de conservation que vous avez définie. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation de la configuration des e-mails créée à partir d’une capture d’écran du panneau et de l’analyse du code. |
