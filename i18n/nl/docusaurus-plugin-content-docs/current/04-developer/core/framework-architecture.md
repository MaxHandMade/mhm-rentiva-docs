---
id: framework-architecture
title: "Architectuur van het verhuurframework (Leasing Framework)"
sidebar_label: "Architectuur en aanpassing"
sidebar_position: 2
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt uit hoe MHM Rentiva zijn model voor verhuurobjecten beheert, wat de technische verschillen zijn tussen de Lite- en Pro-versie en hoe het flexibele attribuutsysteem werkt.
:::

# 🏗️ Architectuur van het verhuurframework

MHM Rentiva is niet alleen een plugin voor voertuigverhuur; het is een flexibel **verhuurframework** dat je kunt aanpassen voor auto's, fietsen, boten of vergelijkbare verhuurobjecten.

## 🛠️ Modulaire architectuur (Lite vs Pro)

Lite heeft geen licentielaag. De oude klasse `MHMRentiva\Admin\Licensing\Mode` is in 5.2.0 uit Lite verwijderd, en daarmee ook elke capaciteitslimiet: Lite heeft **geen limieten voor voertuigen, boekingen, klanten, galerijen of extra diensten**.

Licenties bestaan alleen in de add-on MHM Rentiva Pro. Pro controleert zijn eigen poort, `MHMRentiva\Pro\Edition`, voordat het elk van zijn modules registreert.

### 📊 Functies van de Pro-licentie
| Pro-module | Poort |
| :--- | :--- |
| Aanbiedersmarktplaats, uitbetalingen, aanbiedersrapporten, levenscyclus van advertenties | `Edition::canUseVendorMarketplace()` (licentiefunctie `vendor_marketplace`) |
| Berichten | `Edition::canUseMessages()` (`messaging`) |
| Rapporten | `Edition::canUseAdvancedReports()` (`advanced_reports`) |
| Uitgebreide export (CSV en JSON) | `Edition::canUseExport()` (`export`) |
| AVG-tools | `Edition::canUseGdpr()` (`gdpr_tools`) |
| VIP-transfer | `Edition::isPro()` (elke actieve licentie) |

De licentieserver geeft ook `full_rest_api` en `custom_emails` uit, maar geen enkele code leest ze: ze ontgrendelen niets.

---

## 🧬 Scheiding tussen kern en attributen

Het platform verdeelt gegevens in twee hoofdgroepen op basis van operationele prioriteit:

### 1. Kernvelden
:::danger Kunnen niet worden verwijderd / uitgeschakeld
Deze velden zijn verplicht voor de prijsberekening, boekingen en facturatie-engine van het systeem.
:::
- **Prijzen:** Dagelijkse basisprijs en belastingtarieven.
- **Beschikbaarheid:** Voorraadbeheer op basis van de kalender.
- **Identiteit van het object:** Kenteken, serienummer of unieke ID.

### 2. Attribuutvelden
:::tip Aanpasbaar
Velden die je kunt toevoegen of volledig kunt verwijderen, afhankelijk van je bedrijfsmodel.
:::
- **Objectdetails:** Brandstoftype, transmissie, aantal zitplaatsen.
- **Extra parameters:** Velden die worden beheerd via `MHMRentiva\Core\Attribute\AllowlistRegistry` en als parameters in shortcodes kunnen worden gebruikt.

---

## 🧩 Flexibiliteit van modules (Clean Slate)

De plugin hanteert een **"Clean Slate"**-beleid. Hiermee kun je de interface vereenvoudigen door functies uit te schakelen die je niet nodig hebt:

- **Plugin-instellingen:** Ongebruikte velden kun je verbergen via de tabbladen onder `MHM Rentiva > Settings`.
- **UI-pipeline:** Wanneer een veld verborgen is, wordt het automatisch verwijderd uit zowel de beheerformulieren in de backend als de specificatietabel aan de frontend.

## Samenvatting van deze sectie
- Het systeem dwingt limieten af via de klasse `Mode`.
- **Pro** verwijdert alle technische limieten, zodat onbeperkt schalen mogelijk is.
- De architectuur past zich aan verhuurmodellen buiten voertuigen aan (door de technische attributen te wijzigen).

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correctie: de capaciteitstabel van Lite (3 voertuigen, 50 boekingen…) is verwijderd; die limieten en de klasse `Mode` zijn in 5.2.0 uit Lite verdwenen. In plaats daarvan worden de Pro-poorten `Edition` en hun licentiefuncties vermeld. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met Lite/Pro-limieten en actuele details over de architectuur. |
