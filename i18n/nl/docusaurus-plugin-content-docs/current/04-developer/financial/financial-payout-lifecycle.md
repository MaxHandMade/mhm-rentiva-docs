---
id: financial-payout-lifecycle
title: "Levenscyclus van uitbetalingen (state machine)"
sidebar_label: "Levenscyclus uitbetaling"
sidebar_position: 12
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de workflowstatussen, overgangsregels en beveiligingsdrempels die een uitbetalingsaanvraag doorloopt, van aanmaak tot afronding.
:::

# 🔄 Levenscyclus van uitbetalingen

MHM Rentiva gebruikt een strikte **goedkeurings-state machine** (Approval State Machine) om uitbetalingsprocessen te beheren. Elke overgang is onderworpen aan zowel de risicoscore van het systeem als menselijke tussenkomst (Maker-Checker).

---

## 🏗️ Statussen

Elke uitbetalingsaanvraag in het systeem bevindt zich in een van de volgende statussen:

| Status | Code | Beschrijving |
| :--- | :--- | :--- |
| **In afwachting** | `pending` | Verzoek zojuist aangemaakt, wacht op risicoanalyse. |
| **In beoordeling** | `under_review` | Handmatige beoordelingsfase voor verzoeken met gemiddeld risico. |
| **Goedgekeurd fase 1** | `approved_stage_1` | Goedkeuring op het eerste niveau verkregen (beoordeling voltooid). |
| **Goedgekeurd fase 2** | `approved_stage_2` | Fase van definitieve goedkeuring (Finalize). |
| **Tijdvergrendeld** | `time_locked` | Goedgekeurd, maar wacht binnen de "afkoelperiode". |
| **Uitgevoerd** | `executed` | Uitbetaling succesvol voltooid (grootboek afgesloten). |
| **Afgewezen** | `rejected` | Verzoek afgewezen, saldo teruggezet naar de aanbieder. |

---

## 🌳 Diagram van statusovergangen

```mermaid
stateDiagram-v2
    [*] --> Pending
    
    Pending --> UnderReview: Medium Risk
    Pending --> ApprovedStage2: Low Risk (Fast Track)
    Pending --> Rejected: Failed Check
    
    UnderReview --> ApprovedStage1: Reviewer Approved
    UnderReview --> Rejected: Reviewer Denied
    
    ApprovedStage1 --> ApprovedStage2: Finalizer Approved
    
    ApprovedStage2 --> TimeLocked: Locked for Cooling
    
    TimeLocked --> Executed: Lock Expired / Bypassed
    TimeLocked --> Rejected: Fraud Detected During Lock
    
    Executed --> [*]
    Rejected --> [*]
```

---

## 🛡️ Overgangsregels

### 1. Maker-Checker-scheiding
De persoon die een uitbetaling goedkeurt (`Checker`) kan niet dezelfde persoon zijn die deze heeft gestart of voorbereid (`Maker`). Deze regel wordt op codeniveau afgedwongen (`ApprovalStateMachine::validate_transition`) om intern wangedrag te voorkomen.

### 2. Fast-track
Verzoeken met een **LAGE** risicoscore kunnen rechtstreeks van `Pending` naar `Approved Stage 2` gaan, waarbij `Under Review` wordt overgeslagen. Dit is een gemak voor vertrouwde aanbieders om de operationele last te verminderen.

### 3. Atomaire updates
Statusovergangen worden **atomair** in de database uitgevoerd. De query `UPDATE ... WHERE current_state = old_state` voorkomt dat twee beheerders tegelijkertijd op dezelfde uitbetalingsaanvraag handelen (race condition).

---

## ⏳ Tijdvergrendeling en afronding
Wanneer `Approved Stage 2` wordt verleend, wordt het saldo atomair van het grootboek afgeschreven als `payout_debit`, maar de fysieke betaling wordt nog niet verzonden. Het geld wacht in de status `Time Locked`. Wanneer de vergrendelingsperiode afloopt, zet het systeem de uitbetaling automatisch op `Executed`.

## Samenvatting van deze sectie
- Statusovergangen worden beperkt door **een strikte matrix**; willekeurige overgangen zijn niet mogelijk.
- **Maker-Checker** is de fundamentele beveiligingspijler van het systeem.
- **Tijdvergrendeling** biedt de mogelijkheid tot "Terugdraaien" bij foutieve transacties.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met de statusmatrix van ApprovalStateMachine en de logica van de tijdvergrendeling. |
