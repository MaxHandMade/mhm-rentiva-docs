---
id: vehicle-lifecycle
title: "Beheer van de levenscyclus van voertuigen"
sidebar_label: "Levenscyclus"
sidebar_position: 4
slug: /features-usage/vehicle-lifecycle
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Beheer van de levenscyclus van voertuigen regelt de volledige levensduur van elk voertuig op het platform — van activering tot verloop, van terugtrekking tot opnieuw aanbieden — via een op regels gebaseerde toestandsmachine. **Vereist een Pro-licentie.**

---

## Toestandsmachine

Elk voertuig bevindt zich in een van de volgende 5 statussen:

| Status | Beschrijving |
|-------|-------------|
| `pending_review` | Voertuig wacht op beoordeling, nog niet live |
| `active` | Voertuig is actief; klanten kunnen het bekijken en huren |
| `paused` | Aanbieder heeft het tijdelijk gepauzeerd; voertuig is verborgen |
| `expired` | Advertentieperiode van 90 dagen is verstreken; voertuig is niet meer zichtbaar |
| `withdrawn` | Aanbieder heeft het teruggetrokken; voertuig heeft het platform verlaten |

### Toegestane overgangen

```
pending_review → active         (admin approval)
active         → paused         (vendor pause)
active         → withdrawn      (vendor withdraw)
paused         → active         (vendor resume)
paused         → withdrawn      (vendor withdraw)
expired        → active         (vendor renew)
withdrawn      → active         (vendor re-list)
```

Niet-gedefinieerde overgangen worden geweigerd door `VehicleLifecycleManager`.

---

## Advertentieperiode van 90 dagen

- Wanneer een voertuig overgaat naar `active`, begint een **aftelling van 90 dagen**.
- Een dagelijkse cron spoort voertuigen op waarvan de tijd verstreken is en zet ze op `expired`.
- Waarschuwingsmails worden automatisch naar de aanbieder verzonden:
  - **10 dagen** voor het verlopen
  - **3 dagen** voor het verlopen

> Een aanbieder kan voor een verlopen voertuig een nieuwe periode van 90 dagen starten met de actie **"Verlengen"**.

---

## Selfservice-acties voor aanbieders

Aanbieders kunnen hun voertuigen beheren zonder tussenkomst van een beheerder:

### Pauzeren
Het actieve voertuig wordt tijdelijk uit de advertenties gehaald. Dit heeft geen invloed op openstaande boekingen — het voertuig kan simpelweg geen nieuwe boekingen ontvangen.

### Hervatten
Het gepauzeerde voertuig wordt opnieuw geactiveerd. De resterende advertentietijd loopt door (de tijd telt niet af zolang het voertuig gepauzeerd is).

### Terugtrekken
Het voertuig wordt permanent van het platform verwijderd. **Er kan een boete van toepassing zijn** (zie hieronder).

### Verlengen
Een verlopen voertuig wordt opnieuw geactiveerd en er begint een nieuwe periode van 90 dagen.

### Opnieuw aanbieden
Een teruggetrokken voertuig wordt weer aan het platform toegevoegd. De historische boeteteller blijft behouden.

---

## Boetesysteem voor terugtrekking

Er wordt een oplopende boete toegepast om willekeurige terugtrekking van voertuigen door aanbieders te ontmoedigen:

| Aantal terugtrekkingen | Boetepercentage |
|------------------|--------------|
| 1e terugtrekking | Gratis |
| 2e terugtrekking | **10%** van de gemiddelde maandomzet |
| 3e en verder | **25%** van de gemiddelde maandomzet |

**Voortschrijdend venster van 12 maanden:** de boeteteller telt terugtrekkingen binnen de afgelopen 12 maanden. Terugtrekkingen ouder dan 12 maanden worden niet meegeteld.

Inhoudingen worden automatisch in het grootboek vastgelegd en afgetrokken van de volgende berekening van de uitbetaling.

### Reden van terugtrekking vastleggen & bezwaar (v4.35.0)

Sinds [v4.35.0](/blog/rentiva-v4.35.0-release) kunnen aanbieders een reden opgeven bij het terugtrekken van een voertuig. Het vorige `confirm()`-dialoogvenster van de browser is vervangen door de gedeelde **meldingsmodal voor aanbieders**, die om een reden vraagt (minimaal 20 tekens). Wanneer een reden wordt opgegeven:

1. Er wordt een `vehicle_action`-melding ingediend met `status=open` voordat de AJAX-aanroep voor de terugtrekking wordt uitgevoerd.
2. Binnen `VehicleLifecycleManager::withdraw()` controleert het nieuwe filter `mhmrentiva_before_apply_penalty` of er een openstaande melding is. De callback `PenaltySuspensionHook` retourneert `false`, waardoor **zowel de scoreaftrek als de grootboekafschrijving wordt geschorst**.
3. Het voertuig gaat nog steeds over naar `withdrawn` (berichtstatus, levenscyclus-meta en afkoeldatum worden allemaal ingesteld), maar de financiële boete wordt gepauzeerd in afwachting van beoordeling door de beheerder.

De beheerder beoordeelt het bezwaar in **MHM Rentiva → Bayi Raporları**:

- **Opgelost** (reden van de aanbieder geaccepteerd) → geen actie. Score en grootboek zijn nooit aangeraakt. De aanbieder verliest nul punten en nul TL.
- **Afgewezen** (beheerder handhaaft de boete) → `apply_deferred_penalty()` wordt uitgevoerd: `ReliabilityScoreCalculator::update()` herberekent (de terugtrekking staat in de status, dus de score daalt) en `PenaltyRecorder::record_penalty()` schrijft de uitgestelde grootboekafschrijving weg. De boete geldt met terugwerkende kracht.

Inzendingen zonder POST-parameter `reason` blijven achterwaarts compatibel — ze passen de boete zoals voorheen direct toe. Zie de pagina [Meldingen van aanbieders](./vendor-reports) voor de volledige documentatie van het systeem.

---

## Anti-misbruik: bescherming van geblokkeerde datums

Om prijsmanipulatie te voorkomen:

- Een aanbieder kan een voertuig met een actieve boeking niet annuleren en het voor dezelfde datums tegen een hogere prijs opnieuw aanbieden.
- Datums van boekingen die door de aanbieder zijn geannuleerd, blijven **30 dagen** gesloten voor nieuwe boekingen.
- `AntiGamingBlocker` slaat deze blokkeringen op met de meta-sleutel `_mhmrentiva_anti_gaming_blocks`.

---

## Betrouwbaarheidsscore van aanbieders

Voor elke aanbieder wordt een vertrouwensscore tussen 0 en 100 berekend:

- Dagelijks opnieuw berekend door `ReliabilityScoreCalculator`.
- **Factoren in de formule:**
  - Percentage voltooide boekingen (positief)
  - Annuleringspercentage (negatief)
  - Frequentie van terugtrekkingen (negatief)
  - Duur van pauzes (licht negatief)

| Score | Interpretatie |
|-------|----------------|
| 80–100 | Betrouwbare aanbieder |
| 60–79 | Gemiddeld |
| 40–59 | Vraagt aandacht |
| 0–39 | Hoog risico |

De beheerder ziet de huidige score van elke aanbieder in de gebruikerslijst.

---

## E-mailmeldingen voor de levenscyclus

Er zijn automatische e-mailsjablonen voor alle statusovergangen:

| Gebeurtenis | Ontvanger |
|-------|-----------|
| Voertuig geactiveerd | Aanbieder |
| Voertuig gepauzeerd | Aanbieder |
| Pauze beëindigd | Aanbieder |
| Voertuig teruggetrokken | Aanbieder + beheerder |
| Waarschuwing 10 dagen | Aanbieder |
| Waarschuwing 3 dagen | Aanbieder |
| Advertentieperiode verlopen | Aanbieder + beheerder |
| Voertuig verlengd | Aanbieder |
| Voertuig opnieuw aangeboden | Aanbieder |

---

## Beheerinterface

### Kolom in voertuigenlijst
De levenscyclusstatus van elk voertuig wordt weergegeven met een badge in kleurcode:
- Groen Actief
- Geel Gepauzeerd
- Rood Verlopen
- Zwart Teruggetrokken

### Metabox bij voertuig bewerken
De metabox **"Levenscyclus"** op het bewerkscherm van het voertuig toont:
- Indicator van de huidige status
- Knop voor statusovergang (toegestane overgangen)
- Vervaldatum van de advertentieperiode
- Boeteteller voor terugtrekkingen

### Gebruikerslijst
Aan de rijen van aanbieders is een kolom met de vertrouwensscore toegevoegd.

---

## Actief-filter op de frontend

6 frontend-shortcodes filteren nu automatisch voertuigen die in onderhoud zijn of een passieve status hebben eruit:

- `[rentiva_vehicles_grid]`
- `[rentiva_vehicles_list]`
- `[rentiva_featured_vehicles]`
- `[rentiva_vehicle_details]`
- `[rentiva_search_results]`
- `[rentiva_transfer_results]`

Voertuigen met de status `expired` of `withdrawn` worden via `MetaQueryHelper` automatisch uitgesloten van query's.

---

> **Opmerking:** Beheer van de levenscyclus van voertuigen vereist een **Pro**-licentie. In de Lite-editie worden voertuigen alleen beheerd via de WordPress-berichtstatus (`publish`/`draft`); de toestandsmachine, het boetesysteem en de vertrouwensscore zijn niet beschikbaar.
