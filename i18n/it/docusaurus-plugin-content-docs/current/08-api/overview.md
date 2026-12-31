---
id: overview
title: "REST API e sistema nervoso"
sidebar_label: "Panoramica"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🧠 REST API e sistema nervoso

Benvenuto nel sistema nervoso centrale che governa il flusso di dati tra tutti i moduli di MHM Rentiva, le integrazioni con sistemi esterni e la comunicazione con l'interfaccia moderna (Interactivity API).

:::tip GUIDA TECNICA
Usa le schede qui sotto per accedere a informazioni tecniche dettagliate sui livelli asincroni del sistema, sui protocolli sicuri e sui piani futuri.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🌐 Endpoint v1 (attuali)</h3>
      <p className="cardDescription">Endpoint REST attualmente attivi. Riferimenti per noleggi, servizi di localizzazione e verifiche dello stato di salute.</p>
      <Link className="button button--secondary button--block" to="/docs/api/v1/rest-api-v1">Riferimento v1</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🏗️ Pianificazione v2 (futuro)</h3>
      <p className="cardDescription">La transizione del sistema verso un approccio API-First. Supporto per app mobili, progettazione JWT e roadmap dell'architettura API di nuova generazione.</p>
      <Link className="button button--secondary button--block" to="/docs/api/rest-v2-planning">Piano v2</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛡️ Sicurezza e licenze</h3>
      <p className="cardDescription">Firma HMAC, gestione delle chiavi API e protocolli di comunicazione con il server di licenze esterno.</p>
      <Link className="button button--secondary button--block" to="/docs/api/license-server-protocols">Dettagli sulla sicurezza</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🔍 Audit e architettura</h3>
      <p className="cardDescription">Audit dei controller, gerarchia del sistema nervoso e report di ottimizzazione delle prestazioni.</p>
      <Link className="button button--secondary button--block" to="/docs/api/api-nervous-system">Analisi dell'architettura</Link>
    </div>
  </div>
</div>

---

## 🔝 Argomenti tecnici più consultati
Gli argomenti API di cui gli sviluppatori hanno più bisogno:

- 🛡️ [Metodi di autenticazione API](./v1/auth-and-security)
- 🔑 [Uso del gestore delle chiavi API](./v1/api-key-manager)
- 🧾 [API di callback dei pagamenti](./v1/financial-rest-callbacks)
- 🚦 [Codici di errore e limitazione delle richieste](./v1/rate-limits-and-errors)

---

### Riepilogo della sezione
- I documenti di questa sezione sono pensati per gli sviluppatori che vogliono comprendere l'infrastruttura tecnica del plugin.
- Tutti i processi di transizione `v1` e `v2` sono presentati secondo una gerarchia standardizzata.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 21.03.2026 | 4.21.3 | Link non funzionanti (Riferimento v1, Piano v2, ecc.) corretti come percorsi relativi. |
| 19.03.2026 | 4.21.2 | Creata la homepage con design a schede premium per la categoria API. |
