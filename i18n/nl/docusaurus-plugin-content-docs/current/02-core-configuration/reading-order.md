---
id: core-configuration-reading-order
title: "Roadmap basisconfiguratie"
sidebar_label: "Leesvolgorde"
sidebar_position: 1
slug: /core-configuration/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# ⚙️ Roadmap basisconfiguratie

Na het installeren van de plugin moeten de instellingen binnen een logisch kader worden geconfigureerd, zodat de operationele processen soepel verlopen. Deze sectie behandelt de basisconfiguratiestappen die het "hart" van het systeem vormen.

:::tip CONFIGURATIEGIDS
Volg de onderstaande gecategoriseerde kaarten om het systeem volledig in te stellen. Elke kaart geeft snel toegang tot de betreffende groep instellingen.
:::

---

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏢 1. Algemene instellingen</h3>
      <p className="cardDescription">Definieer bedrijfsgegevens, valuta en de belangrijkste bedrijfsmodi.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Algemene instellingen</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Boeking</h3>
      <p className="cardDescription">Huurperiodes, aanbetalingspercentages en boekingsgedrag.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/booking-settings">Boeking</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💳 3. Betalingen</h3>
      <p className="cardDescription">Configureer WooCommerce-betaalgateways en inningsregels.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/payments">Betalingsinstellingen</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">📧 4. Meldingen</h3>
      <p className="cardDescription">E-mailsjablonen, SMTP-instellingen en geautomatiseerde meldingen.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/emails">E-mailinstellingen</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #6366f1' }}>
      <h3 className="cardTitle">🏎️ 5. Voertuigvelden</h3>
      <p className="cardDescription">Technische gegevens (brandstoftype, transmissie, enz.) en definities van voertuigkenmerken.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/vehicle-settings">Voertuiginstellingen</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #ec4899' }}>
      <h3 className="cardTitle">🔑 6. Licentie</h3>
      <p className="cardDescription">Activeer je sleutel om Pro-functies te ontgrendelen.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/license">Licentiebeheer</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">⚡ 7. Systeem & prestaties</h3>
      <p className="cardDescription">Caching, beveiligingsregels en controles van de systeemstatus.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/system-performance">Systeem & snelheid</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #10b981' }}>
      <h3 className="cardTitle">🛠️ 8. Onderhoud & tools</h3>
      <p className="cardDescription">Database opschonen, cron-monitoring en diagnosetools.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/maintenance">Onderhoudspagina</Link>
    </div>
  </div>
</div>

---

## 📈 Stroomdiagram configuratie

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

### Samenvatting van de sectie
- Door de instellingen in de juiste volgorde te configureren, voorkom je systeemconflicten.
- Het wordt aanbevolen om het systeem aan het einde te valideren met de tools onder **Onderhoud & diagnose**.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Roadmap basisconfiguratie met premium kaartontwerp aangemaakt. |
