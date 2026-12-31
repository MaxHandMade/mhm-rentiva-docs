---
id: introduction
title: "Introductie van het thema"
sidebar_label: "Introductie"
slug: /theme/introduction
---
![Versie](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Het `mhm-rentiva-theme` is een modern, krachtig **Full Site Editing (FSE)**-thema dat speciaal is ontworpen als aanvulling op de `mhm-rentiva`-pluginsuite. Het biedt een naadloze, uniforme vormgeving voor zowel statische inhoud als dynamische verhuurfuncties.
:::

## Overzicht

In tegenstelling tot traditionele WordPress-thema's maakt het `mhm-rentiva-theme` gebruik van de nieuwste blokgebaseerde mogelijkheden van WordPress. Dit betekent dat elk onderdeel van de site — van de header en footer tot de voertuigoverzichten en het aanbiedersdashboard — rechtstreeks in de site-editor kan worden aangepast.

### Waarom het de "perfecte match" is

Het thema en de plugin worden samen ontwikkeld om het volgende te garanderen:
1. **Uniforme vormgeving**: consistent gebruik van typografie (Plus Jakarta Sans) en kleurenpaletten.
2. **Geoptimaliseerde lay-outs**: kant-en-klare blokpatronen voor veelvoorkomende verhuurscenario's (hero-zoekfunctie, voertuigdetails, resultatenraster).
3. **Prestaties**: minimale PHP-logica, gebaseerd op standaard Gutenberg-blokken en een lichtgewicht CSS-utilitysysteem.
4. **Reactiviteit**: ingebouwde ondersteuning voor de AJAX-gestuurde componenten van de plugin (dashboard, uitbetalingen, zoeken).

---

## Technische stack

- **Kern**: WordPress Block API (Gutenberg).
- **Styling**: `theme.json` voor globale stijlen + atomaire CSS-utilities voor kleine aanpassingen.
- **Typografie**: `Plus Jakarta Sans` voor koppen en `Inter` voor broodtekst.
- **Pictogrammen**: `Material Symbols Outlined` (Google Fonts).
- **FSE-sjablonen**: HTML-gebaseerde sjablonen voor standaard en aangepaste berichttypen (bijv. `single-vehicle`, `archive-vehicle`).

---

## Visuele hiërarchie (blokstructuur)

Belangrijke pagina's volgen een modulaire blokstructuur:

### Voertuigdetailpagina (`single-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│         [Vehicle Images Slider]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│ [Vehicle Specs]   │  [Booking Widget]    │
│ [Description]     │  (Sticky in Sidebar) │
│ [Features List]   │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│        [Similar Vehicles Pattern]        │
├──────────────────────────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Belangrijke mappen

- `/templates`: HTML-structuur voor pagina's en berichten.
- `/parts`: herbruikbare sitedelen zoals `header` en `footer`.
- `/patterns`: complexe blokcombinaties (bijv. homepage-hero, dienstenraster).
- `/assets`: themaspecifieke CSS-componenten en JavaScript voor interactiviteit van de UI.

---

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|------|---------|------|
| 2026-03-09 | 1.0.0-docs | Eerste documentatie met introductie van het thema. |
