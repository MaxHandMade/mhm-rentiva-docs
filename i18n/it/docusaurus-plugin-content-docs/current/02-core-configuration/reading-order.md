---
id: core-configuration-reading-order
title: "Roadmap della configurazione di base"
sidebar_label: "Ordine di lettura"
sidebar_position: 1
slug: /core-configuration/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# ⚙️ Roadmap della configurazione di base

Dopo aver installato il plugin, le impostazioni devono essere configurate secondo uno schema logico affinché i processi operativi funzionino senza intoppi. Questa sezione illustra i passaggi di configurazione di base che costituiscono il "cuore" del sistema.

:::tip GUIDA ALLA CONFIGURAZIONE
Segui le schede suddivise per categoria qui sotto per configurare completamente il sistema. Ogni scheda offre un accesso rapido al gruppo di impostazioni corrispondente.
:::

---

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏢 1. Impostazioni generali</h3>
      <p className="cardDescription">Definisci i dati dell'azienda, la valuta e le modalità operative di base.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Impostazioni generali</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Prenotazione</h3>
      <p className="cardDescription">Durate del noleggio, percentuali di acconto e comportamento delle prenotazioni.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/booking-settings">Prenotazione</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💳 3. Pagamenti</h3>
      <p className="cardDescription">Configura i gateway di pagamento di WooCommerce e le regole di riscossione.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/payments">Impostazioni di pagamento</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">📧 4. Notifiche</h3>
      <p className="cardDescription">Modelli email, impostazioni SMTP e notifiche automatiche.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/emails">Impostazioni email</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #6366f1' }}>
      <h3 className="cardTitle">🏎️ 5. Campi del veicolo</h3>
      <p className="cardDescription">Dati tecnici (tipo di carburante, cambio, ecc.) e definizioni delle caratteristiche del veicolo.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/vehicle-settings">Impostazioni veicolo</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #ec4899' }}>
      <h3 className="cardTitle">🔑 6. Licenza</h3>
      <p className="cardDescription">Attiva la tua chiave per sbloccare le funzionalità Pro.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/license">Gestione licenza</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">⚡ 7. Sistema e prestazioni</h3>
      <p className="cardDescription">Caching, regole di sicurezza e controlli sullo stato del sistema.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/system-performance">Sistema e velocità</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #10b981' }}>
      <h3 className="cardTitle">🛠️ 8. Manutenzione e strumenti</h3>
      <p className="cardDescription">Pulizia del database, monitoraggio dei cron e strumenti diagnostici.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/maintenance">Pagina di manutenzione</Link>
    </div>
  </div>
</div>

---

## 📈 Diagramma del flusso di configurazione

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

### Riepilogo della sezione
- Configurare le impostazioni nell'ordine corretto previene conflitti nel sistema.
- Alla fine, si consiglia di verificare il sistema con gli strumenti di **Manutenzione e diagnostica**.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la roadmap della configurazione di base con design a schede premium. |
