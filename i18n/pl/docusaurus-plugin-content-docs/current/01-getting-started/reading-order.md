---
id: getting-started-reading-order
title: "Przewodnik na start i mapa drogowa"
sidebar_label: "Kolejność czytania"
sidebar_position: 1
slug: /getting-started/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🚀 Przewodnik na start i mapa drogowa

Witaj w dokumentacji MHM Rentiva! Zalecamy wykonanie poniższych kroków po kolei, aby jak najsprawniej zainstalować i skonfigurować wtyczkę.

:::tip SZYBKA KONFIGURACJA
Korzystaj z poniższych kart, aby szybko przejść do kluczowych dokumentów na start: instalacji, kreatora i listy kontrolnej.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">📦 1. Instalacja i wymagania</h3>
      <p className="cardDescription">Sprawdzenie zgodności serwera, instalacja wtyczki i kroki aktywacji licencji.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/installation">Przewodnik instalacji</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🧙 2. Kreator konfiguracji</h3>
      <p className="cardDescription">Przewodnik krok po kroku po kreatorze konfiguracji, który w kilka minut przygotuje twój system do pracy.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/setup-wizard">Uruchom kreator</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--12 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">✅ 3. Lista kontrolna przed uruchomieniem</h3>
      <p className="cardDescription">Przeprowadź ostateczny przegląd, aby upewnić się, że wszystko jest na swoim miejscu, zanim uruchomisz stronę.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/post-install-checklist">Lista kontrolna</Link>
    </div>
  </div>
</div>

---

## 📈 Wizualna mapa procesu

```mermaid
graph LR
    A[<b>1. Installation</b><br/>Install the Plugin] --> B[<b>2. Wizard</b><br/>Configure Settings]
    B --> C[<b>3. Checklist</b><br/>Go Live]
    
    style A fill:#f0fdfa,stroke:#0f766e,stroke-width:2px
    style B fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style C fill:#fffbeb,stroke:#d97706,stroke-width:2px
```

---

### Podsumowanie sekcji
- Ten przewodnik został zoptymalizowany tak, aby jak najszybciej uruchomić twój system.
- Każdy krok opiera się na konfiguracji z poprzedniego.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Utworzono mapę drogową w stylu kart premium dla przewodnika na start. |
