---
id: setup-wizard
title: "Assistant de configuration"
sidebar_label: "Assistant de configuration"
sidebar_position: 3
slug: /getting-started/setup-wizard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Lorsque vous activez MHM Rentiva pour la première fois, un **Assistant de configuration** interactif vous guide à travers les étapes de configuration essentielles. L’assistant vous permet de compléter les réglages indispensables au bon fonctionnement de l’extension avec votre site, le tout en quelques minutes. Chaque étape est une carte numérotée ; les étapes sont listées en haut de l’écran. Sur un écran étroit, la liste des étapes est remplacée par une seule ligne, par exemple « Étape 2 sur 5 : Pages requises ».

---
![Assistant de configuration, étape Vérification du système](/img/docs/screens/setup-wizard.webp)

*Une capture d’écran large montrant les étapes numérotées et la carte Vérification du système*

---

## Étapes de l’assistant

L’Assistant de configuration comporte 5 étapes :

### 1. Vérification du système
La première étape vérifie que votre serveur est prêt à faire fonctionner MHM Rentiva.
- L’état de WooCommerce, la **version de PHP**, la **version de WordPress**, la version de la base de données, la limite de mémoire PHP, `max_execution_time`, HTTPS, WP-Cron et l’envoi des e-mails sont tous vérifiés.
- Les versions minimales de PHP et de WordPress affichées sont celles requises par l’extension elle-même. Tant qu’une vérification marquée **Obligatoire** échoue, le bouton Continuer est verrouillé et l’écran en indique la raison.
- Vous pouvez quitter l’assistant à tout moment avec **Passer l’assistant**.

### 2. Pages requises
L’extension nécessite des pages dédiées pour des fonctionnalités telles que la recherche, la liste, le détail et la réservation des véhicules.
- En **un seul clic** (**Créer les pages manquantes**), vous pouvez créer automatiquement toutes les pages requises avec leurs codes courts. Au total, **6 pages requises** sont vérifiées : Formulaire de réservation, Recherche unifiée, Résultats de recherche, Détails du véhicule, Liste des véhicules et Formulaire de contact.
- Le tableau des pages affiche l’adresse réelle d’une page déjà existante ; pour une page manquante, il affiche l’adresse que **Créer les pages manquantes** créera, c’est-à-dire le nom de la page dans la langue du site (un numéro est ajouté si l’adresse est déjà prise). Sur un site utilisant les permaliens simples, le tableau affiche des liens `?page_id=` à la place. Les pages créées utilisent la mise en page large.
- Si ces pages existent déjà, l’assistant les détecte et les marque comme « Présente ».
- **Note :** les pages Grille des véhicules (`rentiva_vehicles_grid`) et Comparaison de véhicules (`rentiva_vehicle_comparison`) sont facultatives et ne sont pas imposées par l’assistant.

### 3. Réglages des e-mails
Définissez les informations d’expéditeur pour les confirmations de réservation et les communications avec les clients.
- Le **Nom de l’expéditeur**, l’**E-mail de l’expéditeur** et l’**Adresse de réponse** se configurent ici.
- Le **Mode test** envoie chaque e-mail uniquement à l’**Adresse e-mail de test** jusqu’à ce que vous soyez prêt à passer en production.
- **Automatisation :** activez ou désactivez l’envoi des e-mails, l’envoi automatique et le journal des e-mails.
- **Note SMTP :** l’utilisation d’une extension SMTP externe (WP Mail SMTP ou Fluent SMTP) est vivement recommandée pour éviter les problèmes d’envoi d’e-mails sur votre site.

### 4. Interface publique et affichage
Définissez les valeurs par défaut des formulaires de réservation et des cartes de véhicules sur votre site.
- **Devise et position de la devise :** si WooCommerce est installé, elles sont gérées par WooCommerce et affichées à titre informatif ; modifiez-les dans les réglages de WooCommerce. L’assistant ne modifie pas la devise.
- **Nombre de jours de location par défaut, minimum et maximum :** les durées de location utilisées dans les formulaires et les limites.
- **Couleur d’accentuation :** le même réglage que **Réglages > Interface publique et affichage > Couleurs** (Auto ou Personnalisée).

### 5. Récapitulatif et tests
Une liste de contrôle finale présente l’état de chaque étape.
- Si vos permaliens WordPress sont réglés sur « Simple », un avertissement vous demande de passer à une structure telle que « Titre de la publication », car les pages publiques en ont besoin.
- Utilisez **Ouvrir les réglages**, **Vérifier les pages de codes courts** ou **Envoyer un e-mail de test** pour une dernière vérification, puis **Terminer la configuration** (ou **Aller sur le tableau de bord**).

:::info Licence
L’assistant ne comporte pas d’étape de licence. Si vous utilisez MHM Rentiva Pro, activez votre clé depuis la page **Licence**.
:::

:::tip Véhicules d’exemple
Si votre thème a ajouté des véhicules d’exemple, les visiteurs les voient mais ne peuvent pas les louer. Consultez [Véhicules d’exemple](../03-features-usage/setup-wizard.md#sample-vehicles) pour savoir comment les supprimer.
:::

---

## Relancer l’assistant

Si vous pensez avoir commis une erreur dans les réglages après avoir terminé l’assistant, ou si vous souhaitez recréer des pages manquantes :

1. Allez dans **MHM Rentiva > Assistant de configuration** dans l’administration WordPress.
2. Suivez à nouveau les étapes depuis le début pour mettre à jour la configuration.

:::important Avertissement sur la perte de données
Relancer l’assistant ne supprime **pas** vos données existantes (véhicules, réservations) : il met uniquement à jour les réglages généraux et les attributions de pages.
:::

---

## Note technique : redirection automatique (pour les développeurs)

Lors de la première installation de l’extension, celle-ci définit l’option `mhmrentiva_setup_redirect` sur `1`. Le hook `admin_init` vérifie cette option, redirige l’utilisateur vers l’assistant, puis supprime l’option. La redirection est ignorée lorsque plusieurs extensions sont activées en même temps.

Pour vérifier l’état de l’assistant par programmation :
```php
$is_completed = get_option('mhmrentiva_setup_completed'); // '1' means completed
```

---

### Résumé de la section
- L’Assistant de configuration comporte **5 étapes**.
- La fonctionnalité de **création automatique des pages** accélère la mise en place.
- L’assistant peut être fermé une fois la configuration terminée.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Continuer est verrouillé tant qu’une vérification obligatoire échoue ; ligne d’étape sur les écrans étroits ; renvoi vers les véhicules d’exemple. |
| 02.12.2026 | 6.5.1 | Les adresses de pages recommandées sont les adresses réelles ; les pages créées utilisent la mise en page large. |
| 18.11.2026 | 6.4.0 | Nouvelle présentation avec étapes numérotées ; couleur d’accentuation ajoutée à l’étape Interface publique et affichage ; interrupteurs des cartes de véhicules supprimés ; étapes listées comme dans l’extension (pas d’étape de licence). |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.22.1 | Liste des pages requises mise à jour : `rentiva_vehicle_details` ajoutée, `rentiva_vehicles_grid` et `rentiva_vehicle_comparison` retirées (désormais facultatives). 7 → 6 pages. |
| 18.03.2026 | 4.21.2 | Contenu mis à jour selon un modèle hybride (utilisateur + technique). |
| 26.02.2026 | 4.21.0 | Version initiale créée. |
