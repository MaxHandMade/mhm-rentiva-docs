---
id: badge-standards
title: "Standard dei badge e guida all'uso"
sidebar_label: "Standard dei badge"
sidebar_position: 120
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-standard_v2-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa guida definisce gli standard, i codici colore e le regole d'uso dei badge visivi utilizzati nelle pagine della documentazione di MHM Rentiva.
:::

# 🏷️ Standard dei badge e guida all'uso

I badge basati su `Shields.io` vengono usati per mostrare a colpo d'occhio l'attualità e il livello tecnico di ogni pagina della documentazione.

---

## 🔝 1. Formato attuale dei badge (v4.27.2)

La sequenza standard che deve comparire in cima a ogni pagina:

```markdown
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)
```

---

## 🏛️ 2. Componenti dei badge

### Badge della versione
- **Colore:** blu (`blue`)
- **Formato:** `version-{plugin_version}`
- **Uso:** indica con quale versione principale del plugin è compatibile questa pagina.

### Badge di sicurezza e conformità
- **Colore:** verde (`green`) o verde scuro (`0f766e`)
- **Valori:**
  - `WPCS Compliant`: conforme ai WordPress Coding Standards.
  - `Security Hardened`: rafforzamento della sicurezza applicato.
  - `SQL Safe`: protetto dalla SQL Injection.

### Badge di aggiornamento
- **Colore:** arancione (`orange`)
- **Formato:** `last updated-DD.MM.YYYY`
- **Uso:** mostra quando la pagina è stata revisionata o aggiornata l'ultima volta.

---

## 🎨 3. Parametri di stile

Tutti i badge devono usare i seguenti parametri per garantire la coerenza visiva:
- **`style=flat-square`**: offre un aspetto moderno, con angoli squadrati.
- **`logo=...`**: è possibile aggiungere i loghi dei marchi dove necessario.

---

## 📏 4. Regole d'uso

1. **Posizione:** i badge devono essere inseriti subito dopo il frontmatter YAML e prima del titolo principale (`#`).
2. **Ordine:** l'ordine standard è: **Versione** → **Tipo di documento / Sicurezza** → **Ultimo aggiornamento**.
3. **Spaziatura:** lascia un solo spazio tra un badge e l'altro.
4. **Precisione:** la data di aggiornamento deve sempre corrispondere alla data in cui è stata apportata la modifica.

---

## 📝 5. Esempio

```markdown
---
id: sample-page
title: Sample Page
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Sample Title
Content goes here...
```

## Riepilogo della sezione
- Un uso coerente dei badge conferisce alla documentazione un aspetto professionale.
- Tutte le pagine sono state uniformate al nuovo formato a partire dalla v4.21.2.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti gli standard della v4.21.2 e i nuovi codici colore. |
