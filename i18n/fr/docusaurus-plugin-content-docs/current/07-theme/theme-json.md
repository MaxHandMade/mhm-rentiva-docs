---
id: theme-json
title: "Configuration du thème (theme.json)"
sidebar_label: "theme.json"
slug: /theme/theme-json
---
![Version](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
`theme.json` est le point central de configuration des styles globaux, des réglages et du comportement. Il définit la palette de couleurs, la hiérarchie typographique, les échelles d’espacement et les styles de blocs globaux.
:::

## Réglages globaux

### 🎨 Palette de couleurs

Le thème utilise un système de couleurs complet et harmonisé :

| Slug | Couleur | Nom | Utilisation |
|------|-------|------|-------|
| `base` | `#FFFFFF` | Base | Arrière-plan global. |
| `surface` | `#F7F7F7` | Surface | Arrière-plan des sections et des cartes. |
| `contrast` | `#222222` | Contrast | Texte principal et titres. |
| `accent` | `#0066FF` | Accent | Liens, états actifs et actions principales. |
| `cta` | `#FF5A5F` | CTA | Boutons d’appel à l’action (par exemple, Réserver maintenant). |
| `success` | `#00A699` | Success | Versements, libellés de statut confirmé. |
| `warning` | `#FFB400` | Warning | Modifications d’IBAN en attente ou alertes. |

### 🔡 Hiérarchie typographique

Polices intégrées : **Plus Jakarta Sans** (principale) et **Inter** (secondaire).

| Échelle (slug) | Taille | Nom |
|--------------|------|------|
| `display` | `clamp(3rem, 6vw, 4.5rem)` | En-têtes à fort impact de la page d’accueil. |
| `xx-large` | `clamp(2rem, 4vw, 3rem)` | Titres principaux des pages. |
| `medium` | `1rem` | Texte courant standard. |
| `small` | `0.875rem` | Liens du pied de page et libellés de métadonnées. |

### 📏 Système d’espacement

Le thème utilise des paliers d’espacement proportionnels de `3xs` à `3xl` :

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

## Styles globaux

### Éléments de base

`theme.json` impose des styles globaux afin que les composants générés par l’extension héritent de l’esthétique correcte du thème :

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

### Contraintes de mise en page

- **Taille du contenu** : `1280px` (largeur standard).
- **Taille large** : `1440px` (pour les sections pleine largeur ou en alignement large).

:::info Modification de la v0.3.0
Le modèle `page.html` utilise désormais `content-wide` au lieu de `content-narrow`. La valeur `max-width` dans `3-layout.css` a été synchronisée avec `theme.json` via `var(--wp--style--global--content-size, 1280px)`. Ainsi, modifier la taille du contenu dans l’éditeur de thème met également à jour automatiquement les pages de l’extension.
:::

---

## Pourquoi cette architecture est importante

En centralisant tous les jetons de design dans `theme.json`, l’extension `mhm-rentiva` peut référencer ces variables directement dans son CSS :

```css
/* Inheriting global theme colors in plugin components */
.mhm-payout-card {
    background-color: var(--wp--preset--color--surface);
    border-color: var(--wp--preset--color--accent-subtle);
}
```

**Ce « couplage fort »** garantit que toute modification globale de couleur dans l’éditeur de thème se propage automatiquement à :
- Le widget de réservation
- Les cartes d’analyse des vendeurs
- La grille des résultats de recherche
- L’interface de gestion des versements

---

## Journal des modifications
| Date | Version | Remarque |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Traduction anglaise appliquée aux sections en turc. |
| 27.03.2026 | v0.3.0 | Documentation de la mise en page `content-wide` et de la synchronisation des variables CSS. |
| 09.03.2026 | 4.21.0-docs | Création de la documentation de configuration du thème. |
