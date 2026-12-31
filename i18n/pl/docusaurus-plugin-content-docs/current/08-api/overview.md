---
id: overview
title: "REST API i system nerwowy"
sidebar_label: "Przegląd"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🧠 REST API i system nerwowy

Witaj w centralnym systemie nerwowym, który zarządza przepływem danych między wszystkimi modułami MHM Rentiva, integracjami z systemami zewnętrznymi oraz komunikacją nowoczesnego interfejsu (Interactivity API).

:::tip PRZEWODNIK TECHNICZNY
Korzystaj z poniższych kart, aby uzyskać szczegółowe informacje techniczne o asynchronicznych warstwach systemu, bezpiecznych protokołach i planach na przyszłość.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🌐 Endpointy v1 (bieżące)</h3>
      <p className="cardDescription">Aktualnie aktywne endpointy REST. Dokumentacja referencyjna dotycząca wynajmu, usług lokalizacyjnych i audytów kondycji.</p>
      <Link className="button button--secondary button--block" to="/docs/api/v1/rest-api-v1">Dokumentacja v1</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🏗️ Planowanie v2 (przyszłość)</h3>
      <p className="cardDescription">Przejście systemu na podejście API-First. Obsługa aplikacji mobilnych, projekt JWT i plan rozwoju architektury API nowej generacji.</p>
      <Link className="button button--secondary button--block" to="/docs/api/rest-v2-planning">Plan v2</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛡️ Bezpieczeństwo i licencjonowanie</h3>
      <p className="cardDescription">Podpisywanie HMAC, zarządzanie kluczami API i protokoły komunikacji z zewnętrznym serwerem licencji.</p>
      <Link className="button button--secondary button--block" to="/docs/api/license-server-protocols">Szczegóły bezpieczeństwa</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🔍 Audyt i architektura</h3>
      <p className="cardDescription">Audyt kontrolerów, hierarchia systemu nerwowego i raporty optymalizacji wydajności.</p>
      <Link className="button button--secondary button--block" to="/docs/api/api-nervous-system">Analiza architektury</Link>
    </div>
  </div>
</div>

---

## 🔝 Popularne tematy techniczne
Tematy API, których programiści potrzebują najczęściej:

- 🛡️ [Metody uwierzytelniania API](./v1/auth-and-security)
- 🔑 [Korzystanie z menedżera kluczy API](./v1/api-key-manager)
- 🧾 [API wywołań zwrotnych płatności](./v1/financial-rest-callbacks)
- 🚦 [Kody błędów i limity żądań](./v1/rate-limits-and-errors)

---

### Podsumowanie sekcji
- Dokumenty w tej sekcji są przeznaczone dla programistów, którzy chcą zrozumieć infrastrukturę techniczną wtyczki.
- Wszystkie procesy przejścia `v1` i `v2` są przedstawione w ustandaryzowanej hierarchii.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 21.03.2026 | 4.21.3 | Naprawiono niedziałające linki (Dokumentacja v1, Plan v2 itp.) jako ścieżki względne. |
| 19.03.2026 | 4.21.2 | Utworzono stronę główną kategorii API w stylu kart premium. |
