---
id: theme-overview
title: "Themacompatibiliteit & visuele standaarden"
sidebar_label: "Overzicht"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Thema](https://img.shields.io/badge/theme-v0.3.0-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🎨 Thema & visuele standaarden

MHM Rentiva biedt naadloze compatibiliteit met moderne WordPress-blokthema's (FSE) en klassieke thema's. Bekijk hier de volledige ontwerprichtlijnen voor visuele consistentie.

:::tip ONTWERPGIDS
Gebruik de kaarten hieronder om de thema-architectuur, de templatehiërarchie en de opties voor stijlaanpassing te verkennen.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏗️ Thema-architectuur</h3>
      <p className="cardDescription">De invloed van de plugin op het thema, het laadbeleid voor CSS/JS en de integratie met Asset Manager.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/introduction">Architectuuroverzicht</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📦 Templates & patronen</h3>
      <p className="cardDescription">Blokpatronen, templates voor de pagina van een enkel voertuig en lijstweergaven gebruiken.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/templates-patterns">Templategids</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛠️ Ondersteuning voor theme.json</h3>
      <p className="cardDescription">Globale kleurenpaletten, typografie-instellingen en themaspecifieke stijlparameters voor de plugin.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/theme-json">Stijlregels</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Thema-ontwikkeling</h3>
      <p className="cardDescription">Hooks en override-mechanismen voor ontwikkelaars die een eigen thema willen bouwen.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/development">Ontwikkelingsdetails</Link>
    </div>
  </div>
</div>

---

### Belangrijkste feiten over thema v0.3.0

| Kenmerk | Waarde |
|---|---|
| **Themaversie** | v0.3.0 |
| **Templates (templates/)** | 10 in totaal (front-page, page, single-vehicle, archive-vehicle, page-account, 404, archive, index, search, single) |
| **Patronen (patterns/)** | 31 in totaal (in de categorieën homepage, rentiva en 404) |
| **CSS-bestanden** | 6 in totaal: `header.css`, `3-layout.css`, `components.css`, `utilities.css`, `plugin-pages.css`, `elementor-compat.css` |
| **WordPress-pagina's** | 10+ pagina's (met gelokaliseerde slugs) |

### Architectuurnotities
- Het thema is gebouwd op de **FSE (Full Site Editing)**-architectuur.
- **Overlay voor mobiele navigatie:** donker thema (`#101922`), `backdrop-filter` verplaatst naar het `::before`-pseudo-element (containing-block-fix).
- **header.html:** `style`-attribuut afgestemd op het WP-blokcommentaar (fix voor blokvalidatie).
- **3-layout.css:** `@layer layout` VERWIJDERD; `white-space: nowrap` toegevoegd voor `rv-trust-value` (fix voor statistiekkaarten met 10.000+).
- **Paginabreedte:** gebruikt `content-wide` in plaats van `content-narrow`; max-width van `3-layout.css` gesynchroniseerd met `theme.json` via `var(--wp--style--global--content-size, 1280px)`.
- Alle visuele componenten worden centraal beheerd via `AssetManager`.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Details over thema v0.3.0 toegevoegd: 31 patronen, 10 templates, 6 CSS-bestanden, architectuurnotities. |
| 19.03.2026 | 4.21.2 | Overzichtspagina met premium kaartontwerp aangemaakt voor de themacategorie. |
