---
id: developer-reading-order
title: "Mapa przewodnika dla deweloperów"
sidebar_label: "Kolejność czytania"
sidebar_position: 1
slug: /developer/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 💻 Mapa przewodnika dla deweloperów

Aby zrozumieć architekturę techniczną MHM Rentiva i rozwijać rozwiązania na bazie wtyczki, zalecamy czytanie dokumentacji w poniższej kolejności.

:::tip START TECHNICZNY
Przygotowano hierarchiczną ścieżkę nauki, która zaczyna się od podstawowej struktury wtyczki i obejmuje również silnik finansowy oraz warstwy API.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">⚙️ 1. Rdzeń i architektura</h3>
      <p className="cardDescription">Podstawowe komponenty, takie jak struktura modułów, architektura transferów i Layout Pipeline.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/core/framework-architecture">Struktura rdzenia</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🌐 2. API i komunikacja</h3>
      <p className="cardDescription">Endpointy REST v1/v2, bezpieczeństwo webhooków i hierarchia usług.</p>
      <Link className="button button--secondary button--block" to="/docs/api/overview">Przewodnik po API</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💰 3. Silnik finansowy</h3>
      <p className="cardDescription">Model księgi (Ledger), zasady prowizji, zarządzanie wypłatami i kryptograficzna integralność audytu.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/financial/governance-controls">Architektura finansowa</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🧪 4. Testy i operacje</h3>
      <p className="cardDescription">Strategie testów jednostkowych, symulacje webhooków i listy kontrolne przed uruchomieniem produkcyjnym.</p>
      <Link className="button button--secondary button--block" to="/docs/api/controller-audit">Przewodnik po testach</Link>
    </div>
  </div>
</div>

---

## 🔝 Najważniejsze materiały techniczne
Inne dokumenty, do których deweloperzy często zaglądają:

- 📑 [Własne typy treści](/docs/developer/post-types)
- 🎨 [Komponenty interfejsu i kokpit](/docs/developer/ui-components/dashboard-widgets)
- 🔒 [Standardy bezpieczeństwa i prywatności](/docs/vendor/security-privacy)

---

### Podsumowanie sekcji
- Dokumentacja techniczna jest uporządkowana według łańcucha zależności.
- W pierwszej kolejności zalecamy sekcje **Rdzeń + API**, a w drugiej **Finanse + Testy**.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 21.03.2026 | 4.21.3 | Zaktualizowano niedziałające linki (Architektura finansowa, Przewodnik po testach) do poprawnych ścieżek. |
| 19.03.2026 | 4.21.2 | Utworzono mapę przewodnika dla deweloperów z kartami w stylu premium. |
