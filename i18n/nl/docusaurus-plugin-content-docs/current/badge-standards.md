---
id: badge-standards
title: "Badgestandaarden & gebruikshandleiding"
sidebar_label: "Badgestandaarden"
sidebar_position: 120
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-standard_v2-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze handleiding legt de standaarden, kleurcodes en gebruiksregels vast voor de visuele badges die op de documentatiepagina's van MHM Rentiva worden gebruikt.
:::

# 🏷️ Badgestandaarden & gebruikshandleiding

Badges op basis van `Shields.io` worden gebruikt om de actualiteit en het technische niveau van elke documentatiepagina snel zichtbaar te maken.

---

## 🔝 1. Huidig badgeformaat (v4.27.2)

De standaardvolgorde die bovenaan elke pagina moet staan:

```markdown
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)
```

---

## 🏛️ 2. Badgeonderdelen

### Versiebadge
- **Kleur:** Blauw (`blue`)
- **Formaat:** `version-{plugin_version}`
- **Gebruik:** Geeft aan met welke hoofdversie van de plugin deze pagina compatibel is.

### Beveiligings- & compliancebadges
- **Kleur:** Groen (`green`) of donkergroen (`0f766e`)
- **Waarden:**
  - `WPCS Compliant`: Voldoet aan de WordPress Coding Standards.
  - `Security Hardened`: Beveiligingsversterking toegepast.
  - `SQL Safe`: Beschermd tegen SQL-injectie.

### Badge Bijgewerkt
- **Kleur:** Oranje (`orange`)
- **Formaat:** `last updated-DD.MM.YYYY`
- **Gebruik:** Toont wanneer de pagina voor het laatst is gecontroleerd of bijgewerkt.

---

## 🎨 3. Stijlparameters

Alle badges moeten de volgende parameters gebruiken voor visuele consistentie:
- **`style=flat-square`**: Zorgt voor een moderne uitstraling met rechte hoeken.
- **`logo=...`**: Merklogo's kunnen waar nodig worden toegevoegd.

---

## 📏 4. Gebruiksregels

1. **Positie:** Badges moeten direct na de YAML-frontmatter en vóór de hoofdkop (`#`) worden geplaatst.
2. **Volgorde:** De standaardvolgorde is: **Versie** → **Documenttype / Beveiliging** → **Laatst bijgewerkt**.
3. **Spatiëring:** Laat één spatie tussen de badges.
4. **Nauwkeurigheid:** De bijwerkdatum moet altijd de datum weergeven waarop de wijziging is doorgevoerd.

---

## 📝 5. Voorbeeld

```markdown
---
id: sample-page
title: Sample Page
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Sample Title
Content goes here...
```

## Samenvatting van de sectie
- Consistent gebruik van badges geeft de documentatie een professionele uitstraling.
- Alle pagina's zijn vanaf v4.21.2 naar het nieuwe formaat omgezet.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Standaarden van v4.21.2 en nieuwe kleurcodes toegevoegd. |
