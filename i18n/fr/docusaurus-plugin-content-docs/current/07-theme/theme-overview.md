---
id: theme-overview
title: "Compatibilité des thèmes et standards visuels"
sidebar_label: "Vue d’ensemble"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Thème](https://img.shields.io/badge/theme-v0.3.0-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🎨 Thème et standards visuels

MHM Rentiva offre une compatibilité parfaite avec les thèmes WordPress modernes basés sur les blocs (FSE) ainsi qu’avec les thèmes classiques. Retrouvez ici l’ensemble des règles de conception garantissant la cohérence visuelle.

:::tip GUIDE DE CONCEPTION
Utilisez les cartes ci-dessous pour découvrir l’architecture du thème, la hiérarchie des modèles et les options de personnalisation des styles.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏗️ Architecture du thème</h3>
      <p className="cardDescription">L’impact de l’extension sur le thème, les règles de chargement CSS/JS et l’intégration avec l’Asset Manager.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/introduction">Vue d’ensemble de l’architecture</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📦 Modèles et compositions</h3>
      <p className="cardDescription">Utilisation des compositions de blocs, des modèles de page de véhicule individuel et des vues en liste.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/templates-patterns">Guide des modèles</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛠️ Prise en charge de theme.json</h3>
      <p className="cardDescription">Palettes de couleurs globales, réglages typographiques et paramètres de style propres au thème pour l’extension.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/theme-json">Règles de style</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Développement de thème</h3>
      <p className="cardDescription">Hooks et mécanismes de surcharge pour les développeurs souhaitant créer un thème personnalisé.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/development">Détails de développement</Link>
    </div>
  </div>
</div>

---

### Chiffres clés du thème v0.3.0

| Indicateur | Valeur |
|---|---|
| **Version du thème** | v0.3.0 |
| **Modèles (templates/)** | 10 au total (front-page, page, single-vehicle, archive-vehicle, page-account, 404, archive, index, search, single) |
| **Compositions (patterns/)** | 31 au total (dans les catégories homepage, rentiva et 404) |
| **Fichiers CSS** | 6 au total : `header.css`, `3-layout.css`, `components.css`, `utilities.css`, `plugin-pages.css`, `elementor-compat.css` |
| **Pages WordPress** | Plus de 10 pages (avec des slugs localisés) |

### Notes d’architecture
- Le thème repose sur l’architecture **FSE (Full Site Editing)**.
- **Superposition de la navigation mobile :** thème sombre (`#101922`), `backdrop-filter` déplacé vers le pseudo-élément `::before` (correctif du bloc conteneur).
- **header.html :** attribut `style` aligné sur le commentaire de bloc WP (correctif de validation des blocs).
- **3-layout.css :** `@layer layout` SUPPRIMÉ ; `white-space: nowrap` ajouté pour `rv-trust-value` (correctif de la carte de statistiques 10 000+).
- **Largeur de page :** utilise `content-wide` au lieu de `content-narrow` ; la largeur maximale de `3-layout.css` est synchronisée sur `theme.json` via `var(--wp--style--global--content-size, 1280px)`.
- Tous les composants visuels sont gérés de manière centralisée via `AssetManager`.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 27.03.2026 | 4.23.0 | Ajout des détails du thème v0.3.0 : 31 compositions, 10 modèles, 6 fichiers CSS, notes d’architecture. |
| 19.03.2026 | 4.21.2 | Création de la page de vue d’ensemble avec un design de cartes premium pour la catégorie thème. |
