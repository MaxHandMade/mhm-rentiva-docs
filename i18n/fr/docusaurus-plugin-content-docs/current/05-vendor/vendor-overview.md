---
id: vendor-overview
title: "Économie et gestion des vendeurs"
sidebar_label: "Vue d'ensemble"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Économie et gestion des vendeurs

Le point d'entrée de la documentation consacrée au cycle de vie, aux opérations financières et aux règles de la place de marché pour les vendeurs qui louent des véhicules via le portail MHM Rentiva.

:::tip GESTION DES VENDEURS
Utilisez les cartes ci-dessous pour trouver des informations détaillées sur l'intégration des vendeurs, les processus de versement et les normes de sécurité.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Intégration des vendeurs</h3>
      <p className="cardDescription">Inscription des nouveaux vendeurs, validation des profils et guide d'ajout des véhicules dans le système.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Guide d'intégration</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Versements et grand livre</h3>
      <p className="cardDescription">Écritures du registre financier, demandes de versement et gestion des périodes de paiement.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Détails financiers</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Analyses et performances</h3>
      <p className="cardDescription">Statistiques de chiffre d'affaires par vendeur, taux d'occupation des véhicules et données de performance.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Statistiques des vendeurs</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Sécurité et confidentialité</h3>
      <p className="cardDescription">Protection des données personnelles, contrats vendeurs et protocoles de transaction sécurisés.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Guide de sécurité</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 Système d'annonces payantes</h3>
      <p className="cardDescription">Frais d'annonce basés sur WooCommerce : étape de paiement pour les nouveaux véhicules, les renouvellements et les remises en ligne.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-paid-listing-system-v4241">Détails des frais d'annonce</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Cycle de vie des véhicules</h3>
      <p className="cardDescription">Période d'annonce de 90 jours, mise en pause, renouvellement, retrait et score de fiabilité.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-vehicle-lifecycle-management-v4240">Détails du cycle de vie</Link>
    </div>
  </div>
</div>

## 🔝 Références rapides
- 💰 [Comment créer une demande de versement ?](/docs/vendor/payout-requests)
- 🏢 [L’espace vendeur : ce que voient les vendeurs](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Écran Gestion des vendeurs : avertissements, suspensions, bannissements](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [Commission et solde](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [Système d'annonces payantes](/docs/vendor/vendor-management#-paid-listing-system-v4241)

---

### Résumé de la section
- Cette section définit le lien commercial et technique entre l'administrateur et le vendeur.
- Toutes les transactions financières sont enregistrées dans le **MHM Ledger**, en ajout seul.
- Les vendeurs travaillent dans l’espace vendeur ; vous gérez les candidatures, les avertissements, les versements et les bannissements depuis **MHM Rentiva > Gestion des vendeurs** et **MHM Rentiva > Demandes de versement**.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Les références rapides mènent désormais à l’espace vendeur reconstruit et à l'écran Gestion des vendeurs. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 01.04.2026 | 4.24.1 | Ajout des cartes Système d'annonces payantes et Cycle de vie des véhicules. Références rapides mises à jour. |
| 28.03.2026 | 4.23.1 | Badge de version mis à jour ; références à la refonte du formulaire vendeur et à la migration vers SelectWoo de la v4.23.1. |
| 26.03.2026 | 4.23.0 | Badge de version mis à jour ; références à l'architecture des lieux de transfert de la v4.23.0. |
| 19.03.2026 | 4.21.2 | Création de la page de vue d'ensemble avec un design de cartes premium pour la catégorie vendeurs. |
