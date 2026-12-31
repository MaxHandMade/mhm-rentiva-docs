---
id: overview
title: "API REST et système nerveux"
sidebar_label: "Vue d'ensemble"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🧠 API REST et système nerveux

Bienvenue dans le système nerveux central qui régit le flux de données entre tous les modules de MHM Rentiva, les intégrations avec des systèmes externes et la communication avec l'interface moderne (Interactivity API).

:::tip GUIDE TECHNIQUE
Utilisez les cartes ci-dessous pour accéder aux informations techniques détaillées sur les couches asynchrones du système, les protocoles sécurisés et les projets à venir.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🌐 Points de terminaison v1 (actuels)</h3>
      <p className="cardDescription">Points de terminaison REST actuellement actifs. Références pour les locations, les services de localisation et les audits de santé.</p>
      <Link className="button button--secondary button--block" to="/docs/api/v1/rest-api-v1">Référence v1</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🏗️ Planification v2 (à venir)</h3>
      <p className="cardDescription">La transition du système vers une approche API-First. Prise en charge des applications mobiles, conception JWT et feuille de route de l'architecture API de nouvelle génération.</p>
      <Link className="button button--secondary button--block" to="/docs/api/rest-v2-planning">Plan v2</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛡️ Sécurité et licences</h3>
      <p className="cardDescription">Signature HMAC, gestion des clés API et protocoles de communication avec le serveur de licences externe.</p>
      <Link className="button button--secondary button--block" to="/docs/api/license-server-protocols">Détails de sécurité</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🔍 Audit et architecture</h3>
      <p className="cardDescription">Audit des contrôleurs, hiérarchie du système nerveux et rapports d'optimisation des performances.</p>
      <Link className="button button--secondary button--block" to="/docs/api/api-nervous-system">Analyse de l'architecture</Link>
    </div>
  </div>
</div>

---

## 🔝 Sujets techniques populaires
Les sujets API dont les développeurs ont le plus besoin :

- 🛡️ [Méthodes d'authentification de l'API](./v1/auth-and-security)
- 🔑 [Utilisation du gestionnaire de clés API](./v1/api-key-manager)
- 🧾 [API de rappel de paiement](./v1/financial-rest-callbacks)
- 🚦 [Codes d'erreur et limitation du débit](./v1/rate-limits-and-errors)

---

### Résumé de la section
- Les documents de cette section sont destinés aux développeurs qui souhaitent comprendre l'infrastructure technique de l'extension.
- Tous les processus de transition `v1` et `v2` sont présentés selon une hiérarchie standardisée.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 21.03.2026 | 4.21.3 | Liens cassés (Référence v1, Plan v2, etc.) corrigés en chemins relatifs. |
| 19.03.2026 | 4.21.2 | Création de la page d'accueil à cartes premium pour la catégorie API. |
