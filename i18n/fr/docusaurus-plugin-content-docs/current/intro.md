---
slug: /
sidebar_position: 0
title: "Bienvenue"
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Documentation de MHM Rentiva

Bienvenue sur le portail de documentation officiel de **MHM Rentiva** — l’extension WordPress qui fait passer vos activités de location de véhicules à un niveau professionnel. Ce portail propose un guide complet destiné aussi bien aux propriétaires de sites qu’aux développeurs.

:::tip Accès rapide
Vous recherchez une fonctionnalité précise ? Utilisez les catégories principales ci-dessous pour accéder directement aux informations dont vous avez besoin.
:::

## Éditions — Lite ou Pro

**MHM Rentiva (Lite)** est l’édition gratuite publiée sur WordPress.org. Elle couvre l’intégralité du cœur de la location — gestion de la flotte, disponibilités, réservations, clients, paiement WooCommerce, notifications par e-mail, pages du compte client ainsi que l’ensemble des codes courts, blocs et widgets Elementor — **sans limite de véhicules, de réservations ou d’annonces, sans fonctionnalités limitées dans le temps et sans écrans verrouillés**. Elle est entièrement traduite en neuf langues (turc, allemand, espagnol, français, italien, portugais du Brésil, néerlandais, polonais et russe) : l’interface, les notifications et les e-mails.

**MHM Rentiva Pro** est un *module complémentaire payant distinct* installé en complément de Lite. Il ne remplace pas Lite ; il y ajoute une couche marketplace, transfert et conformité :

| Fonctionnalité réservée à Pro | Ce qu’elle couvre |
| --- | --- |
| **Marketplace multi-vendeurs** | Inscription et approbation des vendeurs, espace vendeur, annonces des vendeurs |
| **Versements, commissions et registre des vendeurs** | Cumul des commissions, compensation, approbation des versements, registre |
| **Signalements et litiges des vendeurs** | Signalements des vendeurs à l’administrateur et processus de recours |
| **Transferts VIP + itinéraires basés sur les emplacements** | Recherche/résultats de transferts, gestion des itinéraires, itinéraires populaires |
| **Messagerie client** | Fils de discussion administrateur ↔ client |
| **Rapports avancés** | Rapports étendus au-delà du tableau de bord Lite |
| **Écran d’export dédié** | La page d’administration Export autonome |
| **Outils RGPD / conservation des données** | Export/effacement des données, consentement, tâche cron de conservation |

:::info Comment les distinguer
Chaque page de documentation décrivant une fonctionnalité Pro porte un badge **![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square)** en haut de page. Les pages qui n’en ont pas documentent des fonctionnalités Lite disponibles dans l’édition gratuite.

Les fonctionnalités Pro sont conditionnées à une **licence valide**, et pas simplement masquées — si Pro est installé sans licence, ces écrans restent désactivés. Pro est disponible sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Prise en main</h3>
      <p className="cardDescription">Faites fonctionner le système en quelques minutes. Une feuille de route pas à pas pour les prérequis, l’activation et la configuration initiale.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/reading-order">Commencer</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">⚙️ Configuration de base</h3>
      <p className="cardDescription">Réglages généraux, passerelles de paiement WooCommerce, configuration des taxes et systèmes de notification par e-mail.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Configurer les réglages</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🚗 Fonctionnalités et utilisation</h3>
      <p className="cardDescription">Tirez le meilleur parti de la gestion des véhicules, du suivi des réservations, du portail client et des modules de rapports.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reading-order">Guide de l’utilisateur</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Guide du développeur</h3>
      <p className="cardDescription">Références de l’API REST, listes des hooks/filtres et schéma de base de données pour ceux qui souhaitent personnaliser l’extension.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/reading-order">Détails techniques</Link>
    </div>
  </div>
</div>

---

## 🔝 Sujets populaires
Vous cherchez une réponse rapide ? Parcourez les sujets les plus consultés :

- 💳 [Intégration des paiements WooCommerce](./core-configuration/payments)
- 📧 [Personnaliser les modèles d’e-mails](./core-configuration/emails)
- 🏎️ [Ajouter des véhicules et calendrier des disponibilités](./features-usage/vehicles)
- 🧩 [Référence des codes courts](./features-usage/shortcodes/overview)
- ✅ [Liste de contrôle après l’installation](./getting-started/post-install-checklist)
- ➕ [Gestion des services supplémentaires](./features-usage/additional-services-usage)
- 🛠️ [Guide de dépannage](./faq/common-issues)

---

## 🏗️ Ressources techniques
Documentation technique approfondie pour les développeurs :

- 🧱 [Architecture des modules](./developer/core/technical-architecture)
- 💰 [Gouvernance financière](./developer/financial/governance-controls)
- 🧾 [Modèle de données du registre](./developer/financial/financial-ledger-model)
- 🧪 [Audit des contrôleurs](./developer/testing/test-suite)
- 🧠 [Architecture de l’API REST](./api/overview)
- 🌐 [Référence de l’API REST v1](./api/v1/rest-api-v1)

---

## 🤝 Écosystème des vendeurs
- 🚀 [Intégration des vendeurs](./vendor/onboarding)
- 💳 [Système de versements et de registre](./vendor/payouts-ledger)
- 📊 [Analyses et performances](./vendor/analytics)
- 🛡️ [Sécurité et confidentialité](./vendor/security-privacy)

---

## 🌐 Support et communauté
- **Signaler un problème :** [GitHub Issues](https://github.com/MaxHandMade/mhm-rentiva/issues)
- **Forum de la communauté :** [Support WordPress](https://wordpress.org/support/plugin/mhm-rentiva)
- **Blog des développeurs :** [Blog](/blog)

---

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Correctif de la pollution des tests des réglages + suppression de la notification de service supplémentaire envoyée en double. |
| 23.04.2026 | 4.27.1 | Correctif de fuite de locale i18n. |
| 23.04.2026 | 4.27.0 | Préparation à la soumission sur WordPress.org. |
| 21.03.2026 | 4.21.5 | Tous les identifiants de routes et correspondances de catégories vérifiés à 100 %. |
