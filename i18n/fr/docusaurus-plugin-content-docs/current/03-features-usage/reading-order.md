---
id: features-usage-reading-order
title: "Feuille de route des fonctionnalités et de l'utilisation"
sidebar_label: "Ordre de lecture"
sidebar_position: 1
slug: /features-usage/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🚗 Feuille de route des fonctionnalités et de l'utilisation

Pour tirer le meilleur parti de tout ce que MHM Rentiva a à offrir, nous vous recommandons de suivre l'ordre opérationnel ci-dessous.

:::tip GUIDE D'UTILISATION
Utilisez les cartes classées par catégorie ci-dessous pour gérer vos opérations de location quotidiennes, ajouter des véhicules et générer des rapports.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏎️ 1. Véhicules et inventaire</h3>
      <p className="cardDescription">Ajout de véhicules, gestion des catégories, tarification et réglages globaux des véhicules.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/vehicles">Gestion des véhicules</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Suivi des réservations</h3>
      <p className="cardDescription">Gérez les demandes entrantes, surveillez le calendrier et consultez le détail des réservations.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/bookings">Réservations</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">✨ 3. Services supplémentaires et VIP</h3>
      <p className="cardDescription">Services supplémentaires comme les sièges bébé et l'assurance, ainsi que la définition des itinéraires de transfert VIP.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/additional-services-usage">Services supplémentaires</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💬 4. Clients et communication</h3>
      <p className="cardDescription">Gestion du portail client, programme de fidélité et système de messagerie interne.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/customers">Gestion des clients</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--12 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">📊 5. Rapports et analyses</h3>
      <p className="cardDescription">Graphiques de performance de l'activité, rapports de revenus et exportation des données.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reports">Rapports et exportation</Link>
    </div>
  </div>
</div>

---

## 📈 Cycle opérationnel

```mermaid
graph TD
    A[<b>1. Add Vehicle</b>] --> B[<b>2. Receive Booking</b>]
    B --> C[<b>3. Operations / Delivery</b>]
    C --> D[<b>4. Customer Relations</b>]
    D --> E[<b>5. Reporting & Analytics</b>]
    E --> A
    
    style A fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
    style B fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style C fill:#fff1f2,stroke:#e11d48,stroke-width:2px
    style D fill:#faf5ff,stroke:#9333ea,stroke-width:2px
    style E fill:#fffbeb,stroke:#d97706,stroke-width:2px
```

---

### Résumé de la section
- Cette section présente les flux de travail pour l'utilisation quotidienne de l'extension.
- Le cycle opérationnel est conçu pour une activité de location durable.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 21.03.2026 | 4.21.3 | Tous les liens des cartes (Véhicules, Réservations, Services supplémentaires, etc.) corrigés en chemins relatifs. |
| 19.03.2026 | 4.21.2 | Feuille de route des fonctionnalités et de l'utilisation créée avec un design de cartes premium. |
