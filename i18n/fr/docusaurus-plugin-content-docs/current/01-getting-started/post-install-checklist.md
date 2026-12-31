---
id: post-install-checklist
title: "Liste de contrôle après installation"
sidebar_label: "Liste de contrôle"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Après avoir terminé les étapes d’installation et l’assistant de configuration, suivez la liste de contrôle ci-dessous pour vous assurer que votre site est pleinement fonctionnel. Cette liste de contrôle constitue l’ultime vérification de sécurité avant de commencer à accepter des réservations réelles.

---

### 🛠️ Vérification de la configuration
- [ ] **Réglages enregistrés :** tous les onglets de la page `MHM Rentiva > Réglages` ont été passés en revue et enregistrés.
- [ ] **Devise :** la devise et son symbole s’affichent correctement dans l’onglet `Réglages généraux`.
- [ ] **Date et heure :** le fuseau horaire de votre site (`Réglages > Général`) correspond à la localisation de votre entreprise.
- [ ] **Licence :** vous avez vérifié que votre clé affiche « Actif » sur la page `Licence`.

### 📄 Pages et codes courts
- [ ] **Attribution des pages :** chaque fonction (Recherche, Liste, Détail, Paiement, Mon compte) est attribuée à la bonne page sous `Réglages > Pages de codes courts`.
- [ ] **Test d’affichage :** ces pages générées s’ouvrent correctement et sans erreur sur le front-end.
- [ ] **Intégration au menu :** le tableau de bord client (Mon compte) et les pages de recherche ont été ajoutés au menu principal.

### 💰 Paiement et finances
- [ ] **Passerelles de paiement :** les moyens de paiement WooCommerce (Stripe, PayPal, virement bancaire, etc.) ont été activés.
- [ ] **Paiement de test :** au moins un paiement de réservation a été effectué avec succès en mode Sandbox/Test.
- [ ] **Calcul des prix :** les prix journaliers des véhicules et les services supplémentaires sont correctement repris dans le panier.

### 📧 Système de notifications
- [ ] **E-mail de test :** un e-mail de test a été envoyé via `Réglages > Modèles d’e-mail`.
- [ ] **Vérification SMTP :** les e-mails parviennent aux destinataires sans atterrir dans le dossier Spam (l’utilisation de SMTP est recommandée).
- [ ] **Notifications administrateur :** une notification par e-mail est envoyée à l’administrateur lorsqu’une nouvelle réservation est reçue.

### 🚗 Gestion des véhicules et de l’inventaire
- [ ] **Véhicule d’exemple :** au moins un véhicule avec des caractéristiques réelles a été ajouté au système.
- [ ] **Catégories :** les véhicules ont été regroupés par catégorie (Économique, SUV, VIP, etc.).
- [ ] **Vérification du calendrier :** le calendrier de disponibilité du véhicule se met correctement à jour après une réservation.

---

## Vérification technique (pour les développeurs)

Si vous rencontrez un problème technique, vérifiez les points suivants :

1. **Permaliens :** rendez-vous sur `Réglages > Permaliens` et cliquez sur « Enregistrer les modifications » pour régénérer les règles de réécriture (`flush_rewrite_rules`).
2. **Synchronisation WooCommerce :** utilisez les journaux `WooCommerceBridge` pour vérifier que MHM Rentiva envoie bien les données au panier WooCommerce.
3. **Vérification de la base de données :** vous pouvez vérifier les données de session actives dans la table `wp_mhmrentiva_sessions` via phpMyAdmin.

---

### Résumé de la section
- La liste de contrôle comprend **5 catégories principales**.
- Il est essentiel d’effectuer un paiement de test **avant la mise en production**.
- **Régénérer les permaliens** résout de nombreuses erreurs liées aux pages.

### Historique des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 18.03.2026 | 4.21.2 | Structure de la liste de contrôle actualisée avec des icônes et des catégories modernes. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |
