---
id: vendor-overview
title: "Aanbiederseconomie en -beheer"
sidebar_label: "Overzicht"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina documenteert een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Aanbiederseconomie en -beheer

Het documentatieknooppunt over de levenscyclus, financiële handelingen en marktplaatsregels voor aanbieders die voertuigen verhuren via het MHM Rentiva-portaal.

:::tip AANBIEDERSBEHEER
Gebruik de kaarten hieronder voor gedetailleerde informatie over de onboarding van aanbieders, uitbetalingsprocessen en beveiligingsnormen.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Onboarding van aanbieders</h3>
      <p className="cardDescription">Registratie van nieuwe aanbieders, goedkeuring van profielen en een handleiding voor het uploaden van voertuigen naar het systeem.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Onboarding-handleiding</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Uitbetaling en grootboek</h3>
      <p className="cardDescription">Financiële grootboekregistraties, uitbetalingsaanvragen en beheer van betaalperioden.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Financiële details</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Analyse en prestaties</h3>
      <p className="cardDescription">Omzetstatistieken per aanbieder, bezettingsgraad van voertuigen en prestatiegegevens.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Aanbiedersstatistieken</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Beveiliging en privacy</h3>
      <p className="cardDescription">Bescherming van persoonsgegevens, aanbiedersovereenkomsten en veilige transactieprotocollen.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Beveiligingshandleiding</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 Betaald advertentiesysteem</h3>
      <p className="cardDescription">Advertentiekosten op basis van WooCommerce: betaalpoort voor nieuwe voertuigen, verlengingen en heradvertenties.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-paid-listing-system-v4241">Details advertentiekosten</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Levenscyclus van voertuigen</h3>
      <p className="cardDescription">Advertentieperiode van 90 dagen, pauzeren, verlengen, intrekken en vertrouwensscore.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-vehicle-lifecycle-management-v4240">Details levenscyclus</Link>
    </div>
  </div>
</div>

## 🔝 Snelle verwijzingen
- 💰 [Hoe maak je een uitbetalingsaanvraag aan?](/docs/vendor/payout-requests)
- 🏢 [Het aanbiederspaneel: wat aanbieders zien](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Scherm Aanbiedersbeheer: waarschuwingen, schorsing, blokkeringen](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [Commissie en het restant](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [Betaald advertentiesysteem](/docs/vendor/vendor-management#-paid-listing-system-v4241)

---

### Samenvatting van de sectie
- Deze sectie definieert de commerciële en technische brug tussen beheerder en aanbieder.
- Alle financiële transacties worden vastgelegd in het append-only **MHM Ledger**.
- Aanbieders werken in het aanbiederspaneel; jij beheert aanvragen, waarschuwingen, uitbetalingen en blokkeringen via **MHM Rentiva > Aanbiedersbeheer** en **MHM Rentiva > Uitbetalingsaanvragen**.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Snelle verwijzingen leiden nu naar het vernieuwde aanbiederspaneel en het scherm Aanbiedersbeheer. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 01.04.2026 | 4.24.1 | Kaarten Betaald advertentiesysteem en Levenscyclus van voertuigen toegevoegd. Snelle verwijzingen bijgewerkt. |
| 28.03.2026 | 4.23.1 | Versiebadge bijgewerkt; verwijzingen naar het herontwerp van het aanbiedersformulier en de SelectWoo-migratie in v4.23.1. |
| 26.03.2026 | 4.23.0 | Versiebadge bijgewerkt; verwijzingen naar de architectuur van transferlocaties in v4.23.0. |
| 19.03.2026 | 4.21.2 | Overzichtspagina met premium kaartontwerp aangemaakt voor de categorie aanbieders. |
