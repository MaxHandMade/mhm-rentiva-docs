---
id: about
title: "À propos de MHM Rentiva"
sidebar_label: "À propos"
sidebar_position: 16
slug: /features-usage/about
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La page **À propos de MHM Rentiva** est le centre d'assistance et d'information où vous pouvez suivre l'infrastructure technique de l'extension, les notes de version et les statistiques, et contacter directement l'équipe de développement (MaxHandMade). Vous y accédez depuis le menu d'administration de WordPress via **MHM Rentiva > À propos**.

---

## ℹ️ 1. Informations générales

Fournit une vue d'ensemble de l'état actuel de l'extension et de l'envergure de votre plateforme :

- **Informations sur l'extension :** le nom de l'extension, la version installée (par ex. *v4.21.2*), les informations sur le développeur et la taille des fichiers.
- **Compatibilité :** compare votre version de WordPress (par ex. 6.9.4), votre version de PHP et votre version de MySQL aux versions avec lesquelles l'extension a été testée.
- **Statistiques :** affiche en temps réel le **Total des véhicules**, le **Total des réservations** et le **Total des clients** dans un tableau récapitulatif.

---

## 💎 2. Lite et Pro

La page À propos ne comporte plus d'onglet **Caractéristiques**. Ses onglets sont **Informations générales**, **Informations système**, **Support** et **Développeur**.

La version Lite n'impose **aucune limite de véhicules, de réservations, de clients ou de services supplémentaires**, aucune fonctionnalité limitée dans le temps et aucun écran verrouillé. MHM Rentiva Pro est une extension complémentaire distincte qui ajoute ses propres modules (place de marché des vendeurs et versements, transfert VIP, messages, rapports, export étendu, outils RGPD). Pour la liste complète de ce qu'inclut la version Lite et de ce qu'ajoute la version Pro, consultez [Gestion des licences](../02-core-configuration/license.md).

---

## ⚙️ 3. Informations système

Un panneau de diagnostic destiné aux développeurs pour examiner la configuration de votre serveur et de votre site. Il est vivement recommandé de partager ces données lorsque vous ouvrez une demande d'assistance auprès de l'équipe de développement :

- **Informations WordPress :** réglage de la langue (`tr_TR`), fuseau horaire (`+03:00`), URL du site, statut multisite.
- **Informations PHP :** version (`8.2.30`), limite de mémoire (`128M`), durée maximale d'exécution (`30s`), taille maximale de téléversement (`2M`), taille maximale des données POST.
- **Informations sur l'extension :** version, taille des fichiers, dates d'installation et de dernière mise à jour.
- **Informations sur la base de données :** version de MySQL (`10.6.25`), jeu de caractères (`utf8mb4`) et interclassement (`utf8mb4_unicode_520_ci`).

---

## 🆘 4. Support (assistance et journal des modifications)

Donne un accès rapide aux canaux d'assistance aux utilisateurs et à la documentation :

- **Documentation :** liens directs vers le guide de l'utilisateur, la documentation de l'API et les tutoriels vidéo.
- **Canaux d'assistance :** un **Formulaire de contact** ainsi que l'adresse e-mail et le numéro de téléphone de l'assistance développeur.
- **Communauté :** intégration du forum d'assistance WordPress pour partager des expériences ou trouver des solutions.
- **Historique des versions (journal des modifications) :** détaille toutes les mises à jour publiées depuis le début jusqu'à aujourd'hui (par ex. renforcement de la sécurité, améliorations de l'API REST et autres notes de correctifs de la v4.21.2).

---

## 👨‍💻 5. Informations sur le développeur

Un portfolio numérique de **MHM (MaxHandMade)**, l'équipe à l'origine de MHM Rentiva :

- **À propos de nous :** la déclaration de mission de notre équipe, forte de plus de 10 ans d'expérience dans WordPress, le e-commerce, la restauration et les solutions logicielles sur mesure, qui fonctionne selon le principe `100% Customer Satisfaction`.
- **Domaines d'expertise :** développement WordPress (performance et optimisation), solutions e-commerce (personnalisations WooCommerce) et infrastructures de systèmes de réservation complexes.
- **Contact et autres projets :** site web de l'entreprise (`maxhandmade.com`), adresse officielle du bureau à Kocaeli / Turquie, et liens vers d'autres projets commerciaux WordPress à succès (`MHM E-commerce Package`, etc.).

---

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 09.11.2026 | 6.3.1 | Correction : le tableau « Lite (limité) / Pro (illimité) » a été supprimé. La page À propos ne comporte plus d'onglet Caractéristiques, et la version Lite n'impose aucune limite de véhicules, de réservations, de clients ou de services supplémentaires. Le statut de la licence et la ligne « Support prioritaire » de la version Pro ont été supprimés, car la page ne les affiche pas. |
