---
id: developer-reading-order
title: "Roadmap della guida per sviluppatori"
sidebar_label: "Ordine di lettura"
sidebar_position: 1
slug: /developer/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 💻 Roadmap della guida per sviluppatori

Per comprendere l'architettura tecnica di MHM Rentiva e sviluppare sulla base del plugin, ti consigliamo di seguire l'ordine di lettura riportato di seguito.

:::tip AVVIO TECNICO
È stato progettato un percorso di apprendimento gerarchico che parte dalla struttura di base del plugin e si estende fino al motore finanziario e ai livelli API.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">⚙️ 1. Core e architettura</h3>
      <p className="cardDescription">Componenti principali come la struttura dei moduli, l'architettura dei transfer e la Layout Pipeline.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/core/framework-architecture">Struttura di base</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🌐 2. API e comunicazione</h3>
      <p className="cardDescription">Endpoint REST v1/v2, sicurezza dei Webhook e gerarchia dei servizi.</p>
      <Link className="button button--secondary button--block" to="/docs/api/overview">Guida alle API</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💰 3. Motore finanziario</h3>
      <p className="cardDescription">Modello Ledger, politiche di commissione, gestione dei pagamenti ai venditori e integrità crittografica dell'Audit.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/financial/governance-controls">Architettura finanziaria</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🧪 4. Test e operazioni</h3>
      <p className="cardDescription">Strategie di unit test, simulazioni di Webhook e checklist per la messa in produzione.</p>
      <Link className="button button--secondary button--block" to="/docs/api/controller-audit">Guida ai test</Link>
    </div>
  </div>
</div>

---

## 🔝 Riferimenti tecnici principali
Altri documenti consultati spesso dagli sviluppatori:

- 📑 [Custom Post Type](/docs/developer/post-types)
- 🎨 [Componenti UI e Dashboard](/docs/developer/ui-components/dashboard-widgets)
- 🔒 [Standard di sicurezza e privacy](/docs/vendor/security-privacy)

---

### Riepilogo della sezione
- La documentazione tecnica è ordinata secondo la catena delle dipendenze.
- Nella prima fase sono consigliate le sezioni **Core + API**; nella seconda fase, **Finanza + Test**.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 21.03.2026 | 4.21.3 | Link non funzionanti (Architettura finanziaria, Guida ai test) aggiornati ai percorsi corretti. |
| 19.03.2026 | 4.21.2 | Creata la roadmap della guida per sviluppatori con design a schede premium. |
