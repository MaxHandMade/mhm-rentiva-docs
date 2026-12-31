---
id: financial-image-backlog
title: "Financiële afbeeldingen-backlog (assets)"
sidebar_label: "Financiële afbeeldingen-backlog"
sidebar_position: 10
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina houdt de huidige status bij van diagrammen, technische tekeningen en media-assets die in de financiële documentatie worden gebruikt.
:::

# 🖼️ Financiële afbeeldingen-backlog

Het documentatiesysteem gebruikt nu een hybride aanpak met **dynamische Mermaid-diagrammen** en **statische SVG**-pictogrammen. De onderstaande lijst laat zien welke technische pagina op welk visueel asset steunt.

## 📊 Inventaris van diagrammen en afbeeldingen

| Code | Bestandspad / type | Status | Paginaverwijzing |
| :--- | :--- | :--- | :--- |
| **FIN-MERMAID-OVERVIEW** | `Mermaid Code` | ✅ Actueel | Financieel overzicht |
| **FIN-IMG-LEDGER-001** | `ledger-001.svg` | 🔄 Herziening in behandeling | Grootboekmodel |
| **FIN-MERMAID-POLICY** | `Mermaid Code` | ✅ Actueel | Commissie en beleid |
| **FIN-MERMAID-GOV** | `Mermaid Code` | ✅ Actueel | Governance-controles |
| **FIN-IMG-ANALYTICS-001** | `analytics-001.svg`| ✅ Actueel | Analytische statistieken |
| **FIN-IMG-DB-001** | `db-001.svg` | ⚠️ Ontbreekt (V4.21) | Database-architectuur |
| **FIN-MERMAID-SIG** | `Mermaid Code` | ✅ Actueel | Audit-cryptografie en integriteit |

---

## 🛠️ Visuele standaarden

1. **Gebruik van Mermaid:** Voor architectuurstromen en sequentiediagrammen moet altijd de voorkeur worden gegeven aan Mermaid. Zo kunnen diagrammen eenvoudig worden bijgewerkt wanneer de documentatie wordt bijgewerkt.
2. **SVG-formaat:** SVG-bestanden onder `/static/img/docs/financial/` worden gebruikt voor vaste schema's en tabelrelaties.
3. **Naamgevingsconventie:** Volg het formaat `fin-fin-img-{category}-{index}.svg` strikt.

---

## 📅 Geplande toevoegingen (TODO)

- [ ] **Traject van een uitbetaling:** Sequentiediagram dat het traject van een uitbetalingsaanvraag van eindgebruiker tot bank laat zien.
- [ ] **Visualisatie van de crypto-hashketen:** Technische illustratie die laat zien hoe de SHA-256-keten aan elkaar is gekoppeld.
- [ ] **Belastingstroomdiagram:** Verdelingsdiagram van belastingregels (btw, bronbelasting) over het grootboek.

## Samenvatting van de sectie
- De afbeeldingen-backlog is de centrale checklist voor dynamische en statische assets.
- Alle nieuw toegevoegde Mermaid-diagrammen moeten in deze lijst worden geregistreerd.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Afbeeldingen-backlog gemoderniseerd om de migratie naar Mermaid en de nieuwe assetstructuur te weerspiegelen. |
| 26.02.2026 | 4.21.0-docs | Pagina genormaliseerd naar de standaard met één sjabloon. |
