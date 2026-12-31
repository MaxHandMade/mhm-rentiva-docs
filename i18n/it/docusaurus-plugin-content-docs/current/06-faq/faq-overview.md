---
id: faq-overview
title: "FAQ e risoluzione dei problemi"
sidebar_label: "Panoramica"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🛠️ FAQ e risoluzione dei problemi

Un centro di supporto con le risposte alle domande tecniche e operative più comuni che potresti incontrare durante l'uso di MHM Rentiva.

:::tip SUPPORTO TECNICO
Sfoglia le guide suddivise per categoria qui sotto per trovare una soluzione. La maggior parte dei problemi si può risolvere con una semplice modifica alle impostazioni.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🆘 Problemi generali</h3>
      <p className="cardDescription">Soluzioni per messaggi di errore, lacune dopo l'installazione e problemi operativi di base.</p>
      <Link className="button button--secondary button--block" to="/docs/faq/common-issues">Vedi le soluzioni</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📧 Problemi con le email</h3>
      <p className="cardDescription">Email non recapitate, configurazione SMTP e problemi di visualizzazione dei modelli email.</p>
      <Link className="button button--secondary button--block" to="/docs/faq/email-delivery">Guida alle email</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💳 Errori di pagamento</h3>
      <p className="cardDescription">Conflitti con i gateway di pagamento di WooCommerce, errori di convalida di callback/webhook e domande su carrello, pagamento alla consegna e prenotazioni come ospite.</p>
      <Link className="button button--secondary button--block" to="/docs/faq/payment-troubleshooting">Problemi di pagamento</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">⚡ Velocità e cache</h3>
      <p className="cardDescription">Calendari dinamici bloccati nella cache e domande sull'ottimizzazione delle prestazioni SQL.</p>
      <Link className="button button--secondary button--block" to="/docs/faq/performance-cache">Guida alle prestazioni</Link>
    </div>
  </div>
</div>

---

### Riepilogo della sezione
- Queste guide nascono dall'esperienza maturata dal team di supporto di MHM Rentiva su migliaia di ticket di assistenza.
- Se il tuo problema non è trattato qui, usa lo strumento **System Diagnosis** nel pannello sviluppatori.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | La scheda sui pagamenti ora cita le domande su carrello, pagamento alla consegna e ospiti. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la pagina di panoramica con design a schede premium per la categoria FAQ. |
