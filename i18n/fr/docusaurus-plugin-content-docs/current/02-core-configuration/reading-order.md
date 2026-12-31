---
id: core-configuration-reading-order
title: "Feuille de route de la configuration de base"
sidebar_label: "Ordre de lecture"
sidebar_position: 1
slug: /core-configuration/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# ⚙️ Feuille de route de la configuration de base

Après l’installation de l’extension, les réglages doivent être configurés selon un cadre logique afin que les processus opérationnels se déroulent sans accroc. Cette section présente les étapes de configuration de base qui constituent le « cœur » du système.

:::tip GUIDE DE CONFIGURATION
Suivez les cartes classées par catégorie ci-dessous pour configurer entièrement le système. Chaque carte offre un accès rapide au groupe de réglages correspondant.
:::

---

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏢 1. Réglages généraux</h3>
      <p className="cardDescription">Définissez les informations de l’entreprise, la devise et les modes de fonctionnement principaux.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Réglages généraux</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Réservation</h3>
      <p className="cardDescription">Durées de location, taux d’acompte et comportement des réservations.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/booking-settings">Réservation</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💳 3. Paiements</h3>
      <p className="cardDescription">Configurez les passerelles de paiement WooCommerce et les règles d’encaissement.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/payments">Réglages de paiement</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">📧 4. Notifications</h3>
      <p className="cardDescription">Modèles d’e-mail, réglages SMTP et notifications automatiques.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/emails">Réglages des e-mails</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #6366f1' }}>
      <h3 className="cardTitle">🏎️ 5. Champs des véhicules</h3>
      <p className="cardDescription">Données techniques (type de carburant, transmission, etc.) et définitions des caractéristiques des véhicules.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/vehicle-settings">Réglages des véhicules</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #ec4899' }}>
      <h3 className="cardTitle">🔑 6. Licence</h3>
      <p className="cardDescription">Activez votre clé pour débloquer les fonctionnalités Pro.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/license">Gestion de la licence</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">⚡ 7. Système et performances</h3>
      <p className="cardDescription">Mise en cache, règles de sécurité et vérifications de l’état du système.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/system-performance">Système et vitesse</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #10b981' }}>
      <h3 className="cardTitle">🛠️ 8. Maintenance et outils</h3>
      <p className="cardDescription">Nettoyage de la base de données, surveillance des tâches cron et outils de diagnostic.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/maintenance">Page de maintenance</Link>
    </div>
  </div>
</div>

---

## 📈 Diagramme du flux de configuration

```mermaid
graph TD
    Start((START)) --> GS[1. General Settings]
    GS --> BS[2. Booking Management]
    BS --> PS[3. Payment Settings]
    PS --> ES[4. Email Gateways]
    ES --> AS[5. Vehicle Fields]
    AS --> LZ[6. License Activation]
    LZ --> SP[7. System & Security]
    SP --> UT[8. Maintenance & Diagnostics]
    UT --> End((COMPLETE))
```

---

### Résumé de la section
- Configurer les réglages dans le bon ordre évite les conflits dans le système.
- Il est recommandé de valider le système à la fin à l’aide des outils de **Maintenance et diagnostic**.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Création de la feuille de route de la configuration de base avec un design de cartes premium. |
