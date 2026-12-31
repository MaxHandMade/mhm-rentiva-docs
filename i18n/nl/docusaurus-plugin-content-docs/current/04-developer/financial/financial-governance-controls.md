---
id: governance-controls
title: "Governance- en beveiligingscontroles"
sidebar_label: "Governancecontroles"
sidebar_position: 7
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor het volledige overzicht, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de risicoanalyse, de goedkeuringshiërarchie en de auditmechanismen in het financiële uitbetalingsproces.
:::

# ⚖️ Governancecontroles

`GovernanceService` is een intelligente governancelaag die is ontworpen om de juistheid en veiligheid van financiële transacties te waarborgen. Los van de financiële werking beantwoordt deze laag alleen de vraag: "Wie mag wat goedkeuren, en met welk risico?"

## 🛡️ Belangrijkste beveiligingslagen

### 1. Bevriezingscontroles
Voordat een transactie wordt gestart, voert het systeem een bevriezingscontrole in twee fasen uit:
- **Globale bevriezing:** Als de instelling `mhmrentiva_global_payout_freeze` actief is, stoppen alle uitbetalingen onmiddellijk.
- **Aanbiederbevriezing:** Verzoeken van aanbieders met de meta `_mhmrentiva_vendor_payout_freeze` worden afgewezen.

### 2. Risico-engine (deterministische risicoanalyse)
Het systeem berekent voor elke uitbetalingsaanvraag een risicoscore op basis van de volgende criteria:
- **Leeftijd van de aanbieder:** Nieuwere aanbieders krijgen een hogere risicoscore.
- **Annuleringspercentage:** Aanbieders met een hoog terugbetalings-/annuleringspercentage worden gemarkeerd voor controle.
- **Bedragslimiet:** Uitbetalingen boven bepaalde drempels worden automatisch gemarkeerd als "Hoog risico".

### 3. Maker-Checker (principe van dubbele goedkeuring)
Om interne fraude te voorkomen, kan geen enkele beheerder in zijn eentje een uitbetaling goedkeuren die hij zelf heeft gestart of aangemaakt:
- **Maker:** De persoon die het verzoek heeft aangemaakt of de eerste beoordeling heeft uitgevoerd.
- **Checker:** Een andere bevoegde persoon die de definitieve goedkeuring geeft.
- *Uitzondering:* Alleen senior beheerders met de capability `mhmrentiva_override_maker_checker` kunnen deze regel omzeilen (en de actie wordt vastgelegd in het forensische logboek).

---

## 🔄 Governance-workflow

```mermaid
graph TD
    A[Payout Request] --> B{Freeze Check}
    B -- Active --> Error[Transaction Rejected]
    B -- Inactive --> C[Risk Engine: Score Context]
    
    C --> D{Risk Level?}
    D -- High Risk --> E[Auto-Flag & Freeze]
    D -- Mid/Low --> F{Level 1 Approval}
    
    F --> G{Maker == Checker?}
    G -- Yes --> H{Bypass Capability?}
    H -- No --> Error
    H -- Yes --> I[Level 2 Final Approval]
    G -- No --> I
    
    I --> J[Time-Lock: Cooling Period]
    J --> K[Atomic Execute]
```

---

## 🏛️ Audittrail

Alle governancebeslissingen worden **onveranderlijk** opgeslagen in de tabel `wp_mhmrentiva_payout_audit`:
- **IP-hash:** Het IP-spoor van de uitvoerder wordt als SHA-256 opgeslagen om de privacy te beschermen.
- **Actieconstanten:** Acties zoals `submit_payout`, `review_payout`, `finalize_payout`, `bypass_time_lock` worden vastgelegd.
- **Metadata-JSON:** De actuele risicoscore, de workflowstatus en contextuele details worden bij elke gebeurtenis vastgelegd.

---

## ⏳ Tijdsloten
Goedgekeurde uitbetalingen met een hoge waarde worden in de fase `STATE_TIME_LOCKED` geplaatst. Gedurende deze periode worden de middelen gereserveerd, maar niet direct naar het betaalkanaal (webhook) verzonden. Deze "afkoelperiode" is de laatste verdedigingslinie om foutieve of verdachte transacties terug te draaien.

## Samenvatting van deze sectie
- Beveiligingshiërarchie: **Bevriezing > Risico-engine > Maker-Checker > Tijdslot**.
- Alle beslissingen zijn permanent traceerbaar in de tabel **payout_audit**.
- `GovernanceService` voorkomt misbruik van het proces, geen financiële fouten.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met de risico-engine en de Maker-Checker-structuur van GovernanceService. |
