---
slug: /
sidebar_position: 0
title: "Welkom"
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# MHM Rentiva-documentatie

Welkom bij het officiële documentatiecentrum van **MHM Rentiva** — de WordPress-plugin die je voertuigverhuur naar een professioneel niveau tilt. Dit centrum biedt een uitgebreide handleiding voor zowel site-eigenaren als ontwikkelaars.

:::tip Snelle toegang
Zoek je een specifieke functie? Gebruik de hoofdcategorieën hieronder om direct naar de informatie te gaan die je nodig hebt.
:::

## Edities — Lite vs Pro

**MHM Rentiva (Lite)** is de gratis editie die op WordPress.org is gepubliceerd. Deze omvat de volledige verhuurkern — vlootbeheer, beschikbaarheid, boekingen, klanten, WooCommerce-afrekenen, e-mailmeldingen, de accountpagina's voor klanten en alle shortcodes, blokken en Elementor-widgets — met **geen limieten op voertuigen, boekingen of advertenties, geen tijdslimieten op functies en geen vergrendelde schermen**. De plugin wordt volledig vertaald geleverd in negen talen (Turks, Duits, Spaans, Frans, Italiaans, Braziliaans-Portugees, Nederlands, Pools en Russisch): de interface, de meldingen en de e-mails.

**MHM Rentiva Pro** is een *aparte betaalde add-on* die naast Lite wordt geïnstalleerd. Het vervangt Lite niet; het voegt er de marktplaats-, transfer- en compliancelaag aan toe:

| Alleen in Pro | Wat het omvat |
| --- | --- |
| **Multi-aanbieder-marktplaats** | Onboarding en goedkeuring van aanbieders, aanbiederspaneel, advertenties van aanbieders |
| **Uitbetalingen, commissie en grootboek voor aanbieders** | Opbouw van commissie, verrekening, goedkeuring van uitbetalingen, grootboek |
| **Meldingen en geschillen van aanbieders** | Meldingen van aanbieders aan de beheerder en de bezwaarprocedure |
| **VIP-transfers + locatiegebaseerde routes** | Transfers zoeken/resultaten, routebeheer, populaire routes |
| **Berichten met klanten** | Gesprekken tussen beheerder ↔ klant |
| **Uitgebreide rapporten** | Uitgebreide rapportage die verder gaat dan het Lite-dashboard |
| **Apart exportscherm** | De zelfstandige beheerpagina Export |
| **AVG-/gegevensbewaringstools** | Gegevens exporteren/wissen, toestemming, cron voor gegevensbewaring |

:::info Zo zie je welke welke is
Elke documentatiepagina die een Pro-functie beschrijft, heeft bovenaan een **![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square)**-badge. Pagina's zonder deze badge beschrijven Lite-functionaliteit die in de gratis editie werkt.

Pro-functies zijn afhankelijk van een **geldige licentie** en worden niet slechts verborgen — als Pro is geïnstalleerd maar geen licentie heeft, blijven die schermen uitgeschakeld. Pro is verkrijgbaar via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Aan de slag</h3>
      <p className="cardDescription">Zet het systeem binnen enkele minuten op. Een stappenplan voor vereisten, activering en eerste configuratie.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/reading-order">Nu beginnen</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">⚙️ Basisconfiguratie</h3>
      <p className="cardDescription">Algemene instellingen, WooCommerce-betaalmethoden, belastingconfiguratie en systemen voor e-mailmeldingen.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Instellingen configureren</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🚗 Functies en gebruik</h3>
      <p className="cardDescription">Haal het meeste uit voertuigbeheer, het bijhouden van boekingen, het klantenportaal en de rapportagemodules.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reading-order">Gebruikershandleiding</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Handleiding voor ontwikkelaars</h3>
      <p className="cardDescription">REST API-referenties, lijsten met hooks/filters en het databaseschema voor wie de plugin wil aanpassen.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/reading-order">Technische details</Link>
    </div>
  </div>
</div>

---

## 🔝 Populaire onderwerpen
Zoek je snel een antwoord? Bekijk de meest bezochte onderwerpen:

- 💳 [WooCommerce-betaalintegratie](./core-configuration/payments)
- 📧 [E-mailsjablonen aanpassen](./core-configuration/emails)
- 🏎️ [Voertuigen en beschikbaarheidskalender toevoegen](./features-usage/vehicles)
- 🧩 [Shortcode-referentie](./features-usage/shortcodes/overview)
- ✅ [Checklist na installatie](./getting-started/post-install-checklist)
- ➕ [Beheer van extra diensten](./features-usage/additional-services-usage)
- 🛠️ [Handleiding probleemoplossing](./faq/common-issues)

---

## 🏗️ Technische bronnen
Diepgaande technische documentatie voor ontwikkelaars:

- 🧱 [Modulearchitectuur](./developer/core/technical-architecture)
- 💰 [Financieel beheer](./developer/financial/governance-controls)
- 🧾 [Datamodel van het grootboek](./developer/financial/financial-ledger-model)
- 🧪 [Controller-audit](./developer/testing/test-suite)
- 🧠 [REST API-architectuur](./api/overview)
- 🌐 [v1 REST API-referentie](./api/v1/rest-api-v1)

---

## 🤝 Aanbiedersecosysteem
- 🚀 [Onboarding van aanbieders](./vendor/onboarding)
- 💳 [Uitbetalings- en grootboeksysteem](./vendor/payouts-ledger)
- 📊 [Analyses en prestaties](./vendor/analytics)
- 🛡️ [Beveiliging en privacy](./vendor/security-privacy)

---

## 🌐 Ondersteuning en community
- **Een probleem melden:** [GitHub Issues](https://github.com/MaxHandMade/mhm-rentiva/issues)
- **Communityforum:** [WordPress-ondersteuning](https://wordpress.org/support/plugin/mhm-rentiva)
- **Ontwikkelaarsblog:** [Blog](/blog)

---

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Hotfix voor vervuiling door Settings Testing + ontdubbeling van dubbele Addon-melding. |
| 23.04.2026 | 4.27.1 | Hotfix voor i18n-locale-lek. |
| 23.04.2026 | 4.27.0 | Gereed voor indiening bij WordPress.org. |
| 21.03.2026 | 4.21.5 | Alle route-ID's en categoriekoppelingen 100% geverifieerd. |
