---
id: layout-import-pipeline
title: "Importpijplijn voor lay-outs"
sidebar_label: "Lay-outpijplijn"
sidebar_position: 3
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt uit hoe ontwerpmanifesten (JSON) in het systeem worden geïmporteerd, welke validatiefasen er zijn en hoe het atomaire importproces werkt.
:::

# 🏗️ Importpijplijn voor lay-outs

MHM Rentiva gebruikt een thema-onafhankelijk ontwerpsysteem. Dit systeem werkt door JSON-bestanden te verwerken die **Layout Manifests** worden genoemd. Het proces doorloopt een validatiepijplijn met meerdere lagen om te voorkomen dat een foutief ontwerp het systeem breekt.

## 🛠️ Kerncomponenten

Het systeem wordt gecoördineerd via de volgende klassen:

| Component | Rol |
| :--- | :--- |
| `BlueprintValidator` | Controleert de structurele en logische juistheid van het JSON-manifestbestand. |
| `AtomicImporter` | Voert wijzigingen door binnen één databasetransactie. |
| `ContractRules` | Definieert strikte regels waaraan het ontwerp moet voldoen (bijv. een verbod op Tailwind-klassen). |
| `LayoutRollbackService` | Zet het systeem bij een fout terug naar het vorige stabiele ontwerp. |

---

## 🔄 Workflow (volgorde van de pijplijn)

Wanneer een ontwerpbestand wordt geüpload, doorloopt het de volgende fasen:

```mermaid
graph TD
    A[Load JSON Manifest] --> B{BlueprintValidator}
    B -- Invalid --> C[Report Error & Stop]
    B -- Valid --> D{ContractRules Check}
    D -- Forbidden Pattern Found --> E[Security Rejection]
    D -- Clean --> F[Start AtomicImporter]
    F --> G[Update Site Settings & Tokens]
    G --> H[Build Page Compositions]
    H --> I[Success: New Design Live]
```

---

## 🛡️ Beveiligings- en validatieregels

### 1. Structurele validatie (`BlueprintValidator`)
De volgende hoofdsleutels moeten in het manifestbestand aanwezig zijn:
- `version`: Manifestversie (v1.x wordt ondersteund).
- `pages`: Paginaontwerpen en slugdefinities.
- `tokens`: Variabelen voor kleur, typografie en witruimte.
- `components`: Lijst van gebruikte componenten.

### 2. Scan op verboden patronen (`ContractRules`)
De huidige architectuur verbiedt het gebruik van **Tailwind CSS**-klassen of zware inline stijldefinities in manifesten, om CSS-lekken en prestatieproblemen te voorkomen. Wanneer `BlueprintValidator` deze patronen detecteert, wordt de bewerking automatisch afgebroken.

---

## 💾 Atomaire bewerkingen en terugdraaien

De importbewerking werkt volgens een **atomair** principe (alles of niets).
- Als er een fout optreedt op pagina 9 van een manifest van 10 pagina's, worden ook de 8 pagina's die al zijn bijgewerkt teruggezet naar hun vorige staat.
- Dit wordt beheerd door `LayoutRollbackService` en bewaart de integriteit van de database.

---

## 🛠️ Notities voor ontwikkelaars

- **Manifestversie:** Momenteel worden alleen ontwerpen op basis van `1.0.0` ondersteund.
- **Cache:** Na een geslaagde import wordt de Object Cache van het platform (Redis/Memcached) automatisch geleegd.
- **Log:** Alle importbewerkingen kun je volgen via `AdvancedLogger` op het kanaal `layout_ingestion`.

## Samenvatting van de sectie
- De pijplijn werkt volgens het principe **"Eerst valideren, dan schrijven"**.
- Ontwerpfouten worden tijdens het importeren opgevangen, niet tijdens runtime.
- Bij een fout draait het systeem automatisch terug naar de vorige stabiele versie.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina genormaliseerd naar de v1.9-architectuur en de huidige validatorregels. |
