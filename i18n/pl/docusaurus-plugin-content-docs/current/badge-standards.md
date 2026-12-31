---
id: badge-standards
title: "Standardy odznak i przewodnik po ich użyciu"
sidebar_label: "Standardy odznak"
sidebar_position: 120
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-standard_v2-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten przewodnik określa standardy, kody kolorów i zasady używania odznak graficznych stosowanych na stronach dokumentacji MHM Rentiva.
:::

# 🏷️ Standardy odznak i przewodnik po ich użyciu

Odznaki oparte na `Shields.io` służą do szybkiego zobrazowania aktualności i poziomu technicznego każdej strony dokumentacji.

---

## 🔝 1. Aktualny format odznak (v4.27.2)

Standardowa sekwencja, która musi znajdować się na górze każdej strony:

```markdown
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)
```

---

## 🏛️ 2. Elementy odznak

### Odznaka wersji
- **Kolor:** niebieski (`blue`)
- **Format:** `version-{plugin_version}`
- **Zastosowanie:** wskazuje, z którą główną wersją wtyczki zgodna jest ta strona.

### Odznaki bezpieczeństwa i zgodności
- **Kolor:** zielony (`green`) lub ciemnozielony (`0f766e`)
- **Wartości:**
  - `WPCS Compliant`: zgodność ze standardami kodowania WordPress (WordPress Coding Standards).
  - `Security Hardened`: zastosowano wzmocnienie zabezpieczeń.
  - `SQL Safe`: ochrona przed atakami SQL Injection.

### Odznaka aktualizacji
- **Kolor:** pomarańczowy (`orange`)
- **Format:** `last updated-DD.MM.YYYY`
- **Zastosowanie:** pokazuje, kiedy strona była ostatnio sprawdzana lub aktualizowana.

---

## 🎨 3. Parametry stylu

Wszystkie odznaki muszą używać następujących parametrów, aby zachować spójność wizualną:
- **`style=flat-square`**: zapewnia nowoczesny wygląd z kwadratowymi krawędziami.
- **`logo=...`**: w razie potrzeby można dodać logo marki.

---

## 📏 4. Zasady użycia

1. **Położenie:** odznaki muszą być umieszczone bezpośrednio po frontmatterze YAML, a przed głównym nagłówkiem (`#`).
2. **Kolejność:** standardowa kolejność to: **Wersja** → **Typ dokumentu / Bezpieczeństwo** → **Ostatnia aktualizacja**.
3. **Odstępy:** zostaw jedną spację między odznakami.
4. **Dokładność:** data aktualizacji musi zawsze odpowiadać dacie wprowadzenia zmiany.

---

## 📝 5. Przykład

```markdown
---
id: sample-page
title: Sample Page
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Sample Title
Content goes here...
```

## Podsumowanie sekcji
- Spójne używanie odznak nadaje dokumentacji profesjonalny wygląd.
- Od wersji v4.21.2 wszystkie strony zostały ujednolicone do nowego formatu.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano standardy v4.21.2 i nowe kody kolorów. |
