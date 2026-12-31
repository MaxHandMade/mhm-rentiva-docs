---
id: developer-reading-order
title: "Feuille de route du guide développeur"
sidebar_label: "Ordre de lecture"
sidebar_position: 1
slug: /developer/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 💻 Feuille de route du guide développeur

Pour comprendre l'architecture technique de MHM Rentiva et développer sur la base de l'extension, nous vous recommandons de suivre l'ordre de lecture ci-dessous.

:::tip DÉMARRAGE TECHNIQUE
Un parcours d'apprentissage hiérarchique a été conçu, partant de la structure de base de l'extension pour aller jusqu'au moteur financier et aux couches API.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">⚙️ 1. Cœur et architecture</h3>
      <p className="cardDescription">Composants de base tels que la structure des modules, l'architecture des transferts et le Layout Pipeline.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/core/framework-architecture">Structure de base</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🌐 2. API et communication</h3>
      <p className="cardDescription">Points de terminaison REST v1/v2, sécurité des webhooks et hiérarchie des services.</p>
      <Link className="button button--secondary button--block" to="/docs/api/overview">Guide de l'API</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💰 3. Moteur financier</h3>
      <p className="cardDescription">Modèle de registre (Ledger), politiques de commission, gestion des versements et intégrité cryptographique de l'audit.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/financial/governance-controls">Architecture financière</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🧪 4. Tests et exploitation</h3>
      <p className="cardDescription">Stratégies de tests unitaires, simulations de webhooks et listes de contrôle de mise en production.</p>
      <Link className="button button--secondary button--block" to="/docs/api/controller-audit">Guide des tests</Link>
    </div>
  </div>
</div>

---

## 🔝 Références techniques clés
Autres documents fréquemment consultés par les développeurs :

- 📑 [Types de contenu personnalisés](/docs/developer/post-types)
- 🎨 [Composants d'interface et tableau de bord](/docs/developer/ui-components/dashboard-widgets)
- 🔒 [Normes de sécurité et de confidentialité](/docs/vendor/security-privacy)

---

### Résumé de la section
- La documentation technique est classée selon la chaîne de dépendances.
- Dans un premier temps, les sections **Cœur + API** sont recommandées ; dans un second temps, **Finances + Tests**.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 21.03.2026 | 4.21.3 | Liens brisés (Architecture financière, Guide des tests) mis à jour vers les bonnes routes. |
| 19.03.2026 | 4.21.2 | Création de la feuille de route du guide développeur avec un design de cartes premium. |
