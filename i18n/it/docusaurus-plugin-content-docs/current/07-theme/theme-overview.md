---
id: theme-overview
title: "Compatibilità con i temi e standard visivi"
sidebar_label: "Panoramica"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Tema](https://img.shields.io/badge/theme-v0.3.0-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🎨 Tema e standard visivi

MHM Rentiva offre una compatibilità completa con i moderni temi a blocchi di WordPress (FSE) e con i temi classici. Qui puoi consultare le linee guida di design complete per garantire la coerenza visiva.

:::tip GUIDA AL DESIGN
Usa le schede qui sotto per esplorare l'architettura del tema, la gerarchia dei template e le opzioni di personalizzazione degli stili.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏗️ Architettura del tema</h3>
      <p className="cardDescription">L'impatto del plugin sul tema, le regole di caricamento di CSS/JS e l'integrazione con l'Asset Manager.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/introduction">Panoramica dell'architettura</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📦 Template e pattern</h3>
      <p className="cardDescription">Uso dei Block Pattern, dei template per la pagina del singolo veicolo e delle viste elenco.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/templates-patterns">Guida ai template</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛠️ Supporto per theme.json</h3>
      <p className="cardDescription">Palette di colori globali, impostazioni tipografiche e parametri di stile specifici del tema per il plugin.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/theme-json">Regole di stile</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Sviluppo del tema</h3>
      <p className="cardDescription">Hook e meccanismi di override per gli sviluppatori che vogliono creare un tema personalizzato.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/development">Dettagli di sviluppo</Link>
    </div>
  </div>
</div>

---

### Dati principali del tema v0.3.0

| Metrica | Valore |
|---|---|
| **Versione del tema** | v0.3.0 |
| **Template (templates/)** | 10 in totale (front-page, page, single-vehicle, archive-vehicle, page-account, 404, archive, index, search, single) |
| **Pattern (patterns/)** | 31 in totale (nelle categorie homepage, rentiva e 404) |
| **File CSS** | 6 in totale: `header.css`, `3-layout.css`, `components.css`, `utilities.css`, `plugin-pages.css`, `elementor-compat.css` |
| **Pagine WordPress** | Oltre 10 pagine (con slug localizzati) |

### Note sull'architettura
- Il tema è basato sull'architettura **FSE (Full Site Editing)**.
- **Overlay della navigazione mobile:** tema scuro (`#101922`), `backdrop-filter` spostato nello pseudo-elemento `::before` (correzione del containing block).
- **header.html:** attributo `style` allineato al commento del blocco WP (correzione della validazione del blocco).
- **3-layout.css:** `@layer layout` RIMOSSO; aggiunto `white-space: nowrap` per `rv-trust-value` (correzione della scheda statistiche con valori 10.000+).
- **Larghezza della pagina:** usa `content-wide` invece di `content-narrow`; la larghezza massima di `3-layout.css` è sincronizzata a `theme.json` tramite `var(--wp--style--global--content-size, 1280px)`.
- Tutti i componenti visivi sono gestiti centralmente tramite `AssetManager`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.23.0 | Aggiunti i dettagli del tema v0.3.0: 31 pattern, 10 template, 6 file CSS, note sull'architettura. |
| 19.03.2026 | 4.21.2 | Creata la pagina di panoramica con design a schede premium per la categoria tema. |
