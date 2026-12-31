---
id: vendor-overview
title: "Economia e gestione dei venditori"
sidebar_label: "Panoramica"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Economia e gestione dei venditori

Il punto di riferimento della documentazione che copre il ciclo di vita, le operazioni finanziarie e le regole del marketplace per i venditori che noleggiano veicoli tramite il portale MHM Rentiva.

:::tip GESTIONE DEI VENDITORI
Usa le schede qui sotto per trovare informazioni dettagliate sull'onboarding dei venditori, sui processi di pagamento al venditore e sugli standard di sicurezza.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Onboarding dei venditori</h3>
      <p className="cardDescription">Registrazione di nuovi venditori, approvazione del profilo e una guida al caricamento dei veicoli nel sistema.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Guida all'onboarding</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Pagamenti ai venditori e registro contabile</h3>
      <p className="cardDescription">Registrazioni del registro contabile, richieste di pagamento al venditore e gestione dei periodi di pagamento.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Dettagli finanziari</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Analisi e prestazioni</h3>
      <p className="cardDescription">Statistiche dei ricavi per venditore, tassi di occupazione dei veicoli e dati sulle prestazioni.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Statistiche dei venditori</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Sicurezza e privacy</h3>
      <p className="cardDescription">Protezione dei dati personali, accordi con i venditori e protocolli di transazione sicuri.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Guida alla sicurezza</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 Sistema di annunci a pagamento</h3>
      <p className="cardDescription">Costo di pubblicazione basato su WooCommerce: pagamento obbligatorio per nuovi veicoli, rinnovi e ripubblicazioni.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-paid-listing-system-v4241">Dettagli sulla tariffa di inserzione</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Ciclo di vita del veicolo</h3>
      <p className="cardDescription">Periodo di pubblicazione di 90 giorni, pausa, rinnovo, ritiro dell'annuncio e punteggio di affidabilità.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-vehicle-lifecycle-management-v4240">Dettagli sul ciclo di vita</Link>
    </div>
  </div>
</div>

## 🔝 Riferimenti rapidi
- 💰 [Come creare una richiesta di pagamento al venditore?](/docs/vendor/payout-requests)
- 🏢 [Il pannello venditore: cosa vedono i venditori](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Schermata Gestione venditori: avvisi, sospensioni, ban](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [La commissione e l'importo restante](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [Sistema di annunci a pagamento](/docs/vendor/vendor-management#-paid-listing-system-v4241)

---

### Riepilogo della sezione
- Questa sezione definisce il ponte commerciale e tecnico tra amministratore e venditore.
- Tutte le transazioni finanziarie vengono registrate nel registro **MHM Ledger**, in cui è possibile solo aggiungere voci.
- I venditori lavorano nel pannello venditore; tu gestisci candidature, avvisi, pagamenti ai venditori e ban da **MHM Rentiva > Gestione venditori** e **MHM Rentiva > Richieste di pagamento al venditore**.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | I riferimenti rapidi ora portano al pannello venditore ricostruito e alla schermata Gestione venditori. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 01.04.2026 | 4.24.1 | Aggiunte le schede Sistema di annunci a pagamento e Ciclo di vita del veicolo. Riferimenti rapidi aggiornati. |
| 28.03.2026 | 4.23.1 | Badge della versione aggiornato; riferimenti alla riprogettazione del modulo venditore e alla migrazione a SelectWoo della v4.23.1. |
| 26.03.2026 | 4.23.0 | Badge della versione aggiornato; riferimenti all'architettura delle località di transfer della v4.23.0. |
| 19.03.2026 | 4.21.2 | Creata la pagina di panoramica con design a schede premium per la categoria venditori. |
