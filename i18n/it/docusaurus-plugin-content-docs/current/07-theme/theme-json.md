---
id: theme-json
title: "Configurazione del tema (theme.json)"
sidebar_label: "theme.json"
slug: /theme/theme-json
---
![Versione](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
`theme.json` è il centro di configurazione per stili, impostazioni e comportamenti globali. Definisce la tavolozza dei colori, la gerarchia tipografica, le scale di spaziatura e gli stili globali dei blocchi.
:::

## Impostazioni globali

### 🎨 Tavolozza dei colori

Il tema utilizza un sistema di colori completo e armonizzato:

| Slug | Colore | Nome | Utilizzo |
|------|-------|------|-------|
| `base` | `#FFFFFF` | Base | Sfondo globale. |
| `surface` | `#F7F7F7` | Surface | Sfondo per sezioni e schede. |
| `contrast` | `#222222` | Contrast | Testo principale e titoli. |
| `accent` | `#0066FF` | Accent | Link, stati attivi e azioni principali. |
| `cta` | `#FF5A5F` | CTA | Pulsanti di invito all'azione (ad es. Prenota ora). |
| `success` | `#00A699` | Success | Pagamenti ai venditori, etichette di stato confermato. |
| `warning` | `#FFB400` | Warning | Modifiche IBAN in sospeso o avvisi. |

### 🔡 Gerarchia tipografica

Font integrati: **Plus Jakarta Sans** (principale) e **Inter** (secondario).

| Scala (slug) | Dimensione | Nome |
|--------------|------|------|
| `display` | `clamp(3rem, 6vw, 4.5rem)` | Intestazioni d'impatto della homepage. |
| `xx-large` | `clamp(2rem, 4vw, 3rem)` | Titoli principali delle pagine. |
| `medium` | `1rem` | Testo standard del corpo. |
| `small` | `0.875rem` | Link del footer ed etichette dei metadati. |

### 📏 Sistema di spaziatura

Il tema utilizza livelli di spaziatura proporzionali da `3xs` a `3xl`:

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

## Stili globali

### Elementi principali

`theme.json` impone stili globali per garantire che i componenti generati dal plugin ereditino l'estetica corretta del tema:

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

### Vincoli di layout

- **Dimensione del contenuto**: `1280px` (larghezza standard).
- **Dimensione ampia**: `1440px` (per sezioni a larghezza piena o con allineamento ampio).

:::info Modifica v0.3.0
Il template `page.html` ora utilizza `content-wide` invece di `content-narrow`. Il valore `max-width` in `3-layout.css` è stato sincronizzato con `theme.json` tramite `var(--wp--style--global--content-size, 1280px)`. Ciò significa che modificando la dimensione del contenuto nell'editor del tema si aggiornano automaticamente anche le pagine del plugin.
:::

---

## Perché questa architettura è importante

Centralizzando tutti i design token in `theme.json`, il plugin `mhm-rentiva` può fare riferimento a queste variabili direttamente nel proprio CSS:

```css
/* Inheriting global theme colors in plugin components */
.mhm-payout-card {
    background-color: var(--wp--preset--color--surface);
    border-color: var(--wp--preset--color--accent-subtle);
}
```

**Questo "accoppiamento stretto"** garantisce che qualsiasi modifica globale dei colori nell'editor del tema si propaghi automaticamente a:
- Il widget di prenotazione
- Le schede di analisi dei venditori
- La griglia dei risultati di ricerca
- L'interfaccia di gestione dei pagamenti ai venditori

---

## Registro delle modifiche
| Data | Versione | Nota |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Traduzione inglese applicata alle sezioni in turco. |
| 27.03.2026 | v0.3.0 | Documentati il layout `content-wide` e la sincronizzazione delle variabili CSS. |
| 09.03.2026 | 4.21.0-docs | Creata la documentazione sulla configurazione del tema. |
