---
id: features-usage-reading-order
title: "Funzionalità e percorso di utilizzo"
sidebar_label: "Ordine di lettura"
sidebar_position: 1
slug: /features-usage/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🚗 Funzionalità e percorso di utilizzo

Per sfruttare al massimo tutto ciò che MHM Rentiva offre, ti consigliamo di seguire l'ordine operativo riportato di seguito.

:::tip GUIDA ALL'USO
Usa le schede suddivise per categoria qui sotto per gestire le operazioni quotidiane di noleggio, aggiungere veicoli e generare report.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏎️ 1. Veicoli e inventario</h3>
      <p className="cardDescription">Aggiunta dei veicoli, gestione delle categorie, prezzi e impostazioni globali dei veicoli.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/vehicles">Gestione veicoli</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Monitoraggio delle prenotazioni</h3>
      <p className="cardDescription">Gestisci le richieste in arrivo, controlla il calendario ed esamina i dettagli delle prenotazioni.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/bookings">Prenotazioni</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">✨ 3. Servizi aggiuntivi e VIP</h3>
      <p className="cardDescription">Servizi aggiuntivi come seggiolini per bambini e assicurazione, oltre alla definizione dei percorsi di transfer VIP.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/additional-services-usage">Servizi aggiuntivi</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💬 4. Clienti e comunicazione</h3>
      <p className="cardDescription">Gestione del portale clienti, programma fedeltà e sistema di messaggistica interna.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/customers">Gestione clienti</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--12 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">📊 5. Report e analisi</h3>
      <p className="cardDescription">Grafici sull'andamento dell'attività, report sui ricavi ed esportazione dei dati.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reports">Report ed esportazione</Link>
    </div>
  </div>
</div>

---

## 📈 Ciclo operativo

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

### Riepilogo della sezione
- Questa sezione illustra i flussi di lavoro per l'uso quotidiano del plugin.
- Il ciclo operativo è pensato per un'attività di noleggio sostenibile.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 21.03.2026 | 4.21.3 | Tutti i link delle schede (Veicoli, Prenotazioni, Servizi aggiuntivi, ecc.) corretti in percorsi relativi. |
| 19.03.2026 | 4.21.2 | Creato il percorso Funzionalità e utilizzo con design a schede premium. |
