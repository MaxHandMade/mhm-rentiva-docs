---
id: badge-standards
title: "Normes et guide d’utilisation des badges"
sidebar_label: "Normes des badges"
sidebar_position: 120
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-standard_v2-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce guide définit les normes, les codes couleur et les règles d’utilisation des badges visuels employés dans les pages de documentation de MHM Rentiva.
:::

# 🏷️ Normes et guide d’utilisation des badges

Des badges basés sur `Shields.io` servent à visualiser rapidement l’actualité et le niveau technique de chaque page de documentation.

---

## 🔝 1. Format actuel des badges (v4.27.2)

La séquence standard qui doit figurer en haut de chaque page :

```markdown
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)
```

---

## 🏛️ 2. Composants des badges

### Badge de version
- **Couleur :** Bleu (`blue`)
- **Format :** `version-{plugin_version}`
- **Utilisation :** Indique avec quelle version majeure de l’extension cette page est compatible.

### Badges de sécurité et de conformité
- **Couleur :** Vert (`green`) ou Vert foncé (`0f766e`)
- **Valeurs :**
  - `WPCS Compliant` : Conforme aux WordPress Coding Standards.
  - `Security Hardened` : Renforcement de la sécurité appliqué.
  - `SQL Safe` : Protégé contre les injections SQL.

### Badge de mise à jour
- **Couleur :** Orange (`orange`)
- **Format :** `last updated-DD.MM.YYYY`
- **Utilisation :** Indique la date de la dernière révision ou mise à jour de la page.

---

## 🎨 3. Paramètres de style

Tous les badges doivent utiliser les paramètres suivants pour garantir une cohérence visuelle :
- **`style=flat-square`** : Offre une apparence moderne aux angles droits.
- **`logo=...`** : Des logos de marque peuvent être ajoutés si nécessaire.

---

## 📏 4. Règles d’utilisation

1. **Position :** Les badges doivent être placés immédiatement après le frontmatter YAML et avant le titre principal (`#`).
2. **Ordre :** L’ordre standard est : **Version** → **Type de doc / Sécurité** → **Dernière mise à jour**.
3. **Espacement :** Laissez un seul espace entre les badges.
4. **Exactitude :** La date de mise à jour doit toujours correspondre à la date à laquelle la modification a été effectuée.

---

## 📝 5. Exemple

```markdown
---
id: sample-page
title: Sample Page
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Sample Title
Content goes here...
```

## Résumé de la section
- Une utilisation cohérente des badges confère à la documentation une apparence professionnelle.
- Toutes les pages ont été harmonisées selon le nouveau format depuis la v4.21.2.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Normes v4.21.2 et nouveaux codes couleur ajoutés. |
