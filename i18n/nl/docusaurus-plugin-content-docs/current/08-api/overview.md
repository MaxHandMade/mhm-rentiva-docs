---
id: overview
title: "REST API en zenuwstelsel"
sidebar_label: "Overzicht"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🧠 REST API en zenuwstelsel

Welkom bij het centrale zenuwstelsel dat de gegevensstroom tussen alle MHM Rentiva-modules, de integraties met externe systemen en de communicatie van de moderne interface (Interactivity API) regelt.

:::tip TECHNISCHE GIDS
Gebruik de kaarten hieronder voor gedetailleerde technische informatie over de asynchrone lagen, beveiligde protocollen en toekomstplannen van het systeem.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🌐 v1-endpoints (huidig)</h3>
      <p className="cardDescription">De momenteel actieve REST-endpoints. Referenties voor verhuur, locatiediensten en gezondheidscontroles.</p>
      <Link className="button button--secondary button--block" to="/docs/api/v1/rest-api-v1">v1-referentie</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🏗️ v2-planning (toekomst)</h3>
      <p className="cardDescription">De API-First-transitie van het systeem. Ondersteuning voor mobiele apps, JWT-ontwerp en de roadmap voor de API-architectuur van de volgende generatie.</p>
      <Link className="button button--secondary button--block" to="/docs/api/rest-v2-planning">v2-plan</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛡️ Beveiliging en licenties</h3>
      <p className="cardDescription">HMAC-ondertekening, beheer van API-sleutels en communicatieprotocollen met de externe licentieserver.</p>
      <Link className="button button--secondary button--block" to="/docs/api/license-server-protocols">Beveiligingsdetails</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🔍 Audit en architectuur</h3>
      <p className="cardDescription">Controller-audit, hiërarchie van het zenuwstelsel en rapporten over prestatie-optimalisatie.</p>
      <Link className="button button--secondary button--block" to="/docs/api/api-nervous-system">Architectuuranalyse</Link>
    </div>
  </div>
</div>

---

## 🔝 Populaire technische onderwerpen
De API-onderwerpen die ontwikkelaars het meest nodig hebben:

- 🛡️ [API-authenticatiemethoden](./v1/auth-and-security)
- 🔑 [De API-sleutelbeheerder gebruiken](./v1/api-key-manager)
- 🧾 [Betalings-callback-API](./v1/financial-rest-callbacks)
- 🚦 [Foutcodes en rate limiting](./v1/rate-limits-and-errors)

---

### Samenvatting van de sectie
- De documenten in deze sectie zijn bedoeld voor ontwikkelaars die de technische infrastructuur van de plugin willen begrijpen.
- Alle `v1`- en `v2`-transitieprocessen worden in een gestandaardiseerde hiërarchie gepresenteerd.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 21.03.2026 | 4.21.3 | Defecte links (v1-referentie, v2-plan enz.) hersteld als relatieve paden. |
| 19.03.2026 | 4.21.2 | Startpagina met premium kaartontwerp gemaakt voor de API-categorie. |
