---
id: theme-overview
title: "Zgodność z motywami i standardy wizualne"
sidebar_label: "Przegląd"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Motyw](https://img.shields.io/badge/theme-v0.3.0-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🎨 Motyw i standardy wizualne

MHM Rentiva zapewnia płynną zgodność z nowoczesnymi motywami blokowymi WordPress (FSE) oraz motywami klasycznymi. Tutaj znajdziesz pełne wytyczne projektowe zapewniające spójność wizualną.

:::tip PRZEWODNIK PROJEKTOWY
Skorzystaj z poniższych kart, aby poznać architekturę motywu, hierarchię szablonów i opcje dostosowywania stylów.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏗️ Architektura motywu</h3>
      <p className="cardDescription">Wpływ wtyczki na motyw, zasady ładowania CSS/JS oraz integracja z Asset Managerem.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/introduction">Przegląd architektury</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📦 Szablony i wzorce</h3>
      <p className="cardDescription">Korzystanie z wzorców bloków, szablonów strony pojedynczego pojazdu i widoków listy.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/templates-patterns">Przewodnik po szablonach</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛠️ Obsługa theme.json</h3>
      <p className="cardDescription">Globalne palety kolorów, ustawienia typografii i parametry stylów wtyczki specyficzne dla motywu.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/theme-json">Reguły stylów</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Tworzenie motywów</h3>
      <p className="cardDescription">Hooki i mechanizmy nadpisywania dla deweloperów, którzy chcą zbudować własny motyw.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/development">Szczegóły dla deweloperów</Link>
    </div>
  </div>
</div>

---

### Najważniejsze informacje o motywie v0.3.0

| Parametr | Wartość |
|---|---|
| **Wersja motywu** | v0.3.0 |
| **Szablony (templates/)** | Łącznie 10 (front-page, page, single-vehicle, archive-vehicle, page-account, 404, archive, index, search, single) |
| **Wzorce (patterns/)** | Łącznie 31 (w kategoriach homepage, rentiva i 404) |
| **Pliki CSS** | Łącznie 6: `header.css`, `3-layout.css`, `components.css`, `utilities.css`, `plugin-pages.css`, `elementor-compat.css` |
| **Strony WordPress** | Ponad 10 stron (ze zlokalizowanymi slugami) |

### Uwagi dotyczące architektury
- Motyw jest zbudowany w architekturze **FSE (Full Site Editing)**.
- **Nakładka nawigacji mobilnej:** ciemny motyw (`#101922`), `backdrop-filter` przeniesiono do pseudoelementu `::before` (poprawka containing block).
- **header.html:** atrybut `style` dopasowano do komentarza bloku WP (poprawka walidacji bloku).
- **3-layout.css:** `@layer layout` USUNIĘTO; dodano `white-space: nowrap` dla `rv-trust-value` (poprawka karty statystyk 10 000+).
- **Szerokość strony:** używa `content-wide` zamiast `content-narrow`; maksymalna szerokość `3-layout.css` zsynchronizowana z `theme.json` za pomocą `var(--wp--style--global--content-size, 1280px)`.
- Wszystkie komponenty wizualne są zarządzane centralnie za pomocą `AssetManager`.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.23.0 | Dodano szczegóły motywu v0.3.0: 31 wzorców, 10 szablonów, 6 plików CSS, uwagi dotyczące architektury. |
| 19.03.2026 | 4.21.2 | Utworzono stronę przeglądu z kartami w stylu premium dla kategorii motywu. |
