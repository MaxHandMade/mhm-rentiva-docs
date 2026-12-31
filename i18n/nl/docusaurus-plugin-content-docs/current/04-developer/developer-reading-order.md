---
id: developer-reading-order
title: "Roadmap ontwikkelaarshandleiding"
sidebar_label: "Leesvolgorde"
sidebar_position: 1
slug: /developer/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 💻 Roadmap ontwikkelaarshandleiding

Om de technische architectuur van MHM Rentiva te begrijpen en verder te bouwen op de plugin, raden we je aan de onderstaande leesvolgorde te volgen.

:::tip TECHNISCHE START
Er is een hiërarchisch leerpad ontworpen dat begint bij de kernstructuur van de plugin en doorloopt tot de financiële engine en de API-lagen.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">⚙️ 1. Kern & architectuur</h3>
      <p className="cardDescription">Kerncomponenten zoals de modulestructuur, de transfer-architectuur en de Layout Pipeline.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/core/framework-architecture">Kernstructuur</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🌐 2. API & communicatie</h3>
      <p className="cardDescription">REST v1/v2-endpoints, webhookbeveiliging en de servicehiërarchie.</p>
      <Link className="button button--secondary button--block" to="/docs/api/overview">API-handleiding</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💰 3. Financiële engine</h3>
      <p className="cardDescription">Grootboekmodel, commissiebeleid, beheer van uitbetalingen en cryptografische integriteit van de audit.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/financial/governance-controls">Financiële architectuur</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🧪 4. Testen & operaties</h3>
      <p className="cardDescription">Strategieën voor unittests, webhooksimulaties en go-livechecklists.</p>
      <Link className="button button--secondary button--block" to="/docs/api/controller-audit">Testhandleiding</Link>
    </div>
  </div>
</div>

---

## 🔝 Belangrijke technische referenties
Andere documenten die ontwikkelaars vaak raadplegen:

- 📑 [Custom Post Types](/docs/developer/post-types)
- 🎨 [UI-componenten & dashboard](/docs/developer/ui-components/dashboard-widgets)
- 🔒 [Beveiligings- & privacystandaarden](/docs/vendor/security-privacy)

---

### Samenvatting van de sectie
- De technische documentatie is geordend volgens de afhankelijkheidsketen.
- In de eerste fase worden de secties **Kern + API** aanbevolen; in de tweede fase **Financiën + Testen**.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 21.03.2026 | 4.21.3 | Defecte links (Financiële architectuur, Testhandleiding) bijgewerkt naar de juiste routes. |
| 19.03.2026 | 4.21.2 | Roadmap van de ontwikkelaarshandleiding gemaakt met premium kaartontwerp. |
