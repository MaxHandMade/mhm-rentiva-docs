---
id: theme-json
title: "Themaconfiguratie (theme.json)"
sidebar_label: "theme.json"
slug: /theme/theme-json
---
![Versie](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
`theme.json` is de centrale configuratieplek voor globale stijlen, instellingen en gedrag. Het definieert het kleurenpalet, de typografische hiërarchie, de spacingschalen en de globale blokstijlen.
:::

## Globale instellingen

### 🎨 Kleurenpalet

Het thema gebruikt een uitgebreid, op elkaar afgestemd kleursysteem:

| Slug | Kleur | Naam | Gebruik |
|------|-------|------|-------|
| `base` | `#FFFFFF` | Base | Globale achtergrond. |
| `surface` | `#F7F7F7` | Surface | Achtergrond voor secties en kaarten. |
| `contrast` | `#222222` | Contrast | Primaire tekst en koppen. |
| `accent` | `#0066FF` | Accent | Links, actieve statussen en primaire acties. |
| `cta` | `#FF5A5F` | CTA | Call-to-actionknoppen (bijv. Nu boeken). |
| `success` | `#00A699` | Success | Uitbetalingen, statuslabels voor bevestigd. |
| `warning` | `#FFB400` | Warning | Openstaande IBAN-wijzigingen of meldingen. |

### 🔡 Typografische hiërarchie

Geïntegreerde lettertypen: **Plus Jakarta Sans** (primair) en **Inter** (secundair).

| Schaal (slug) | Grootte | Naam |
|--------------|------|------|
| `display` | `clamp(3rem, 6vw, 4.5rem)` | Opvallende koppen op de homepage. |
| `xx-large` | `clamp(2rem, 4vw, 3rem)` | Primaire paginakoppen. |
| `medium` | `1rem` | Standaard broodtekst. |
| `small` | `0.875rem` | Footerlinks en metadatalabels. |

### 📏 Spacingsysteem

Het thema gebruikt proportionele spacingstappen van `3xs` tot `3xl`:

```json
{
  "slug": "xs",
  "size": "0.75rem",
  "name": "XS"
},
{
  "slug": "m",
  "size": "1.5rem",
  "name": "M"
}
```

---

## Globale stijlen

### Kernelementen

`theme.json` dwingt globale stijlen af, zodat door de plugin gegenereerde componenten de juiste vormgeving van het thema overnemen:

```json
"styles": {
  "typography": {
    "fontFamily": "var(--wp--preset--font-family--jakarta)",
    "lineHeight": "1.65"
  },
  "elements": {
    "button": {
      "border": { "radius": "9999px" },
      "color": { "background": "var(--wp--preset--color--accent)" }
    }
  }
}
```

### Lay-outbeperkingen

- **Inhoudsbreedte**: `1280px` (standaardbreedte).
- **Brede breedte**: `1440px` (voor secties over de volledige breedte of brede uitlijning).

:::info Wijziging in v0.3.0
De template `page.html` gebruikt nu `content-wide` in plaats van `content-narrow`. De waarde `max-width` in `3-layout.css` is via `var(--wp--style--global--content-size, 1280px)` gesynchroniseerd met `theme.json`. Dit betekent dat het wijzigen van de inhoudsbreedte in de thema-editor automatisch ook de pluginpagina's bijwerkt.
:::

---

## Waarom deze architectuur belangrijk is

Door alle designtokens te centraliseren in `theme.json`, kan de plugin `mhm-rentiva` deze variabelen rechtstreeks in zijn CSS gebruiken:

```css
/* Inheriting global theme colors in plugin components */
.mhm-payout-card {
    background-color: var(--wp--preset--color--surface);
    border-color: var(--wp--preset--color--accent-subtle);
}
```

**Deze "nauwe koppeling"** zorgt ervoor dat elke globale kleurwijziging in de thema-editor automatisch wordt doorgevoerd in:
- De boekingswidget
- Analysekaarten voor aanbieders
- Raster met zoekresultaten
- Interface voor uitbetalingsbeheer

---

## Wijzigingslog
| Datum | Versie | Opmerking |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Engelse vertaling toegepast op Turkse secties. |
| 27.03.2026 | v0.3.0 | Lay-out van `content-wide` en synchronisatie van CSS-variabelen gedocumenteerd. |
| 09.03.2026 | 4.21.0-docs | Documentatie over themaconfiguratie aangemaakt. |
