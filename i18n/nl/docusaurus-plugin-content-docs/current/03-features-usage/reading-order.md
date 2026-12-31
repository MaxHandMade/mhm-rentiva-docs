---
id: features-usage-reading-order
title: "Functies & gebruiksroutekaart"
sidebar_label: "Leesvolgorde"
sidebar_position: 1
slug: /features-usage/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🚗 Functies & gebruiksroutekaart

Om optimaal gebruik te maken van alles wat MHM Rentiva te bieden heeft, raden we je aan de onderstaande operationele volgorde te volgen.

:::tip GEBRUIKSHANDLEIDING
Gebruik de onderstaande gecategoriseerde kaarten om je dagelijkse verhuuractiviteiten te beheren, voertuigen toe te voegen en rapporten te genereren.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏎️ 1. Voertuigen & voorraad</h3>
      <p className="cardDescription">Voertuigen toevoegen, categoriebeheer, prijzen en algemene voertuiginstellingen.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/vehicles">Voertuigbeheer</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Boekingen volgen</h3>
      <p className="cardDescription">Beheer binnenkomende aanvragen, houd de kalender in de gaten en bekijk boekingsgegevens.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/bookings">Boekingen</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">✨ 3. Extra diensten & VIP</h3>
      <p className="cardDescription">Extra diensten zoals babyzitjes en verzekeringen, plus definities van VIP-transferroutes.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/additional-services-usage">Extra diensten</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💬 4. Klanten & communicatie</h3>
      <p className="cardDescription">Beheer van het klantenportaal, loyaliteitsprogramma en intern berichtensysteem.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/customers">Klantbeheer</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--12 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">📊 5. Rapportage & analyse</h3>
      <p className="cardDescription">Grafieken over bedrijfsprestaties, omzetrapporten en gegevensexport.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reports">Rapporten & export</Link>
    </div>
  </div>
</div>

---

## 📈 Operationele cyclus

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

### Samenvatting van deze sectie
- Deze sectie behandelt de werkprocessen voor het dagelijkse gebruik van de plugin.
- De operationele cyclus is ontworpen voor een duurzaam verhuurbedrijf.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 21.03.2026 | 4.21.3 | Alle kaartlinks (Voertuigen, Boekingen, Extra diensten, enz.) gecorrigeerd naar relatieve paden. |
| 19.03.2026 | 4.21.2 | Routekaart voor functies & gebruik aangemaakt met premium kaartontwerp. |
