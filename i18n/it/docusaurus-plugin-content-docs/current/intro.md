---
slug: /
sidebar_position: 0
title: "Benvenuto"
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Documentazione di MHM Rentiva

Benvenuto nel centro di documentazione ufficiale di **MHM Rentiva**, il plugin WordPress che porta la gestione del tuo noleggio di veicoli a un livello professionale. Questo centro offre una guida completa sia per i proprietari del sito sia per gli sviluppatori.

:::tip Accesso rapido
Cerchi una funzionalità specifica? Usa le categorie principali qui sotto per raggiungere direttamente le informazioni che ti servono.
:::

## Edizioni — Lite e Pro

**MHM Rentiva (Lite)** è l'edizione gratuita pubblicata su WordPress.org. Copre l'intero nucleo del noleggio — gestione della flotta, disponibilità, prenotazioni, clienti, checkout WooCommerce, notifiche email, le pagine dell'account cliente e tutti gli shortcode, i blocchi e i widget Elementor — **senza limiti su veicoli, prenotazioni o annunci, senza funzionalità a tempo e senza schermate bloccate**. Viene fornita completamente tradotta in nove lingue (turco, tedesco, spagnolo, francese, italiano, portoghese brasiliano, olandese, polacco e russo): l'interfaccia, gli avvisi e le email.

**MHM Rentiva Pro** è un *add-on a pagamento separato* installato insieme a Lite. Non sostituisce Lite; vi aggiunge sopra il livello marketplace, transfer e conformità:

| Funzionalità solo Pro | Cosa comprende |
| --- | --- |
| **Marketplace multi-venditore** | Onboarding e approvazione dei venditori, pannello venditore, annunci dei venditori |
| **Pagamenti ai venditori, commissioni e registro contabile** | Maturazione delle commissioni, sblocco, approvazione dei pagamenti ai venditori, registro contabile |
| **Segnalazioni e contestazioni dei venditori** | Segnalazioni dei venditori all'amministratore e flusso di ricorso |
| **Transfer VIP + percorsi basati sulle località** | Ricerca/risultati dei transfer, gestione dei percorsi, percorsi popolari |
| **Messaggistica con i clienti** | Conversazioni amministratore ↔ cliente |
| **Report avanzati** | Reportistica estesa oltre la dashboard di Lite |
| **Schermata di esportazione dedicata** | La pagina di amministrazione Esportazione autonoma |
| **Strumenti GDPR / conservazione dei dati** | Esportazione/cancellazione dei dati, consenso, cron di conservazione |

:::info Come distinguerle
Ogni pagina della documentazione che descrive una funzionalità Pro riporta in alto un badge **![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square)**. Le pagine senza badge documentano funzionalità Lite che funzionano nell'edizione gratuita.

Le funzionalità Pro sono vincolate a una **licenza valida**, non semplicemente nascoste: con Pro installato ma senza licenza, quelle schermate restano disattivate. Pro è disponibile su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Primi passi</h3>
      <p className="cardDescription">Metti in funzione il sistema in pochi minuti. Una guida passo passo per requisiti, attivazione e configurazione iniziale.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/reading-order">Inizia ora</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">⚙️ Configurazione di base</h3>
      <p className="cardDescription">Impostazioni generali, gateway di pagamento WooCommerce, configurazione delle imposte e sistemi di notifica email.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Configura le impostazioni</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🚗 Funzionalità e utilizzo</h3>
      <p className="cardDescription">Sfrutta al massimo la gestione dei veicoli, il monitoraggio delle prenotazioni, il portale clienti e i moduli di reportistica.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reading-order">Guida utente</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Guida per sviluppatori</h3>
      <p className="cardDescription">Riferimenti REST API, elenchi di hook/filtri e schema del database per chi vuole personalizzare il plugin.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/reading-order">Dettagli tecnici</Link>
    </div>
  </div>
</div>

---

## 🔝 Argomenti popolari
Cerchi una risposta rapida? Sfoglia gli argomenti più visitati:

- 💳 [Integrazione dei pagamenti WooCommerce](./core-configuration/payments)
- 📧 [Personalizzare i modelli email](./core-configuration/emails)
- 🏎️ [Aggiungere veicoli e calendario della disponibilità](./features-usage/vehicles)
- 🧩 [Riferimento degli shortcode](./features-usage/shortcodes/overview)
- ✅ [Checklist post-installazione](./getting-started/post-install-checklist)
- ➕ [Gestione dei servizi aggiuntivi](./features-usage/additional-services-usage)
- 🛠️ [Guida alla risoluzione dei problemi](./faq/common-issues)

---

## 🏗️ Risorse tecniche
Documentazione tecnica approfondita per sviluppatori:

- 🧱 [Architettura dei moduli](./developer/core/technical-architecture)
- 💰 [Governance finanziaria](./developer/financial/governance-controls)
- 🧾 [Modello dati del registro contabile](./developer/financial/financial-ledger-model)
- 🧪 [Audit dei controller](./developer/testing/test-suite)
- 🧠 [Architettura della REST API](./api/overview)
- 🌐 [Riferimento REST API v1](./api/v1/rest-api-v1)

---

## 🤝 Ecosistema dei venditori
- 🚀 [Onboarding dei venditori](./vendor/onboarding)
- 💳 [Sistema di pagamenti ai venditori e registro contabile](./vendor/payouts-ledger)
- 📊 [Analisi e prestazioni](./vendor/analytics)
- 🛡️ [Sicurezza e privacy](./vendor/security-privacy)

---

## 🌐 Supporto e community
- **Segnala un problema:** [GitHub Issues](https://github.com/MaxHandMade/mhm-rentiva/issues)
- **Forum della community:** [Supporto WordPress](https://wordpress.org/support/plugin/mhm-rentiva)
- **Blog per sviluppatori:** [Blog](/blog)

---

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Hotfix per l'inquinamento dei test delle impostazioni + deduplicazione dell'avviso Addon duplicato. |
| 23.04.2026 | 4.27.1 | Hotfix per la dispersione della lingua (i18n locale leak). |
| 23.04.2026 | 4.27.0 | Preparazione per l'invio a WordPress.org. |
| 21.03.2026 | 4.21.5 | Tutti gli ID dei percorsi e le mappature delle categorie verificati al 100%. |
