---
id: financial-commission-policy
title: "Commissie- en beleidssysteem"
sidebar_label: "Commissie en beleid"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft hoe commissietarieven worden bepaald, hoe beleid met versiebeheer (`PolicyService`) werkt en hoe prestatieprikkels (`TierService`) functioneren.
:::

# 🏷️ Commissie- en beleidssysteem

MHM Rentiva gebruikt een meerlaagse, deterministische **hiërarchie voor commissiebepaling** om commissietarieven te berekenen. Het systeem ondersteunt zowel globale regels als aangepaste commerciële afspraken (overrides).

## 📉 Bepalingshiërarchie

`CommissionResolver` bepaalt via een controle op 4 niveaus, van meest specifiek naar meest algemeen, welk tarief op een boeking van toepassing is:

| Prioriteit | Niveau | Meta / bron | Beschrijving |
| :--- | :--- | :--- | :--- |
| **1** | **Voertuig-override** | `_mhmrentiva_vendor_commission_rate` | Als er een specifiek tarief aan het voertuig zelf is toegewezen, heeft dit de hoogste prioriteit. |
| **2** | **Aanbieder-override** | `_mhmrentiva_vendor_commission_rate` | Als er een specifiek tarief aan de aanbiedergebruiker is toegewezen (en er geen voertuig-override bestaat), is dit van toepassing. |
| **3** | **Niveau-prikkel** | `TierService` | Er wordt een extra korting bovenop het globale tarief toegepast op basis van de prestaties van de aanbieder in de afgelopen 30 dagen. |
| **4** | **Globaal beleid** | `CommissionPolicy` | Als geen andere regel overeenkomt, wordt het standaard beleidstarief van het systeem toegepast. |

---

## 🌳 Beslisboom voor commissiebepaling

```mermaid
graph TD
    Start[Commission Calculation Started] --> V{Vehicle Override exists?}
    V -- Yes --> VR[Rate = Vehicle Rate]
    V -- No --> Vend{Vendor Override exists?}
    
    Vend -- Yes --> VendR[Rate = Vendor Rate]
    Vend -- No --> Tier{Eligible for Tier System?}
    
    Tier -- Yes --> TierR[Rate = Policy - Tier Discount]
    Tier -- No --> GP[Rate = Global Policy Rate]
    
    VR --> Result[CommissionResult]
    VendR --> Result
    TierR --> Result
    GP --> Result
```

---

## 📜 Beleidsversiebeheer en audit

Elk commissiepercentage in het systeem is gekoppeld aan een **beleidsobject** (`MHMRentiva\Core\Financial\CommissionPolicy`).

- **Onveranderlijke hash:** bij elke beleidswijziging wordt een unieke `version_hash` gegenereerd.
- **Auditconsistentie:** wanneer een grootboekregel wordt aangemaakt, worden de huidige `policy_id` en `version_hash` op het record vastgelegd. Zo kun je zelfs 2 jaar later nog aantonen waarom een bepaald tarief is gebruikt.
- **Tijdgebaseerde bepaling:** de methode `PolicyService::resolve_policy_at()` zoekt het beleid dat actief was op het moment dat de boeking werd aangemaakt. Wijzigingen met terugwerkende kracht breken oude records niet.

---

## 💎 Niveau- en prikkelsysteem

`TierService` is ontworpen om aanbieders met een hoog verkoopvolume te belonen:
- **Controle op netto-omzet:** berekend op basis van het saldo "Vrijgegeven" over de afgelopen 30 dagen.
- **Aanvullende korting:** de niveaukorting geldt alleen bovenop het **globale beleid**. Aanbieders met een aangepaste afspraak (override) kunnen niet ook nog van de niveaukorting profiteren.

## Samenvatting van deze sectie
- Bepalingsvolgorde: **Voertuig > Aanbieder > Niveau > Globaal**.
- Alle beslissingen zijn gebaseerd op **deterministisch** en **versiebeheerd** beleid.
- Bij elke berekening wordt een momentopname van het beleid vastgelegd voor financiële audits.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met hiërarchie op 4 niveaus en logica voor niveaukorting. |
