---
id: features-usage-reading-order
title: "Funkcje i mapa drogowa użytkowania"
sidebar_label: "Kolejność czytania"
sidebar_position: 1
slug: /features-usage/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🚗 Funkcje i mapa drogowa użytkowania

Aby w pełni wykorzystać wszystko, co oferuje MHM Rentiva, zalecamy postępowanie zgodnie z poniższą kolejnością operacyjną.

:::tip PRZEWODNIK UŻYTKOWANIA
Korzystaj z poniższych kart podzielonych na kategorie, aby zarządzać codziennymi operacjami wynajmu, dodawać pojazdy i generować raporty.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏎️ 1. Pojazdy i flota</h3>
      <p className="cardDescription">Dodawanie pojazdów, zarządzanie kategoriami, cennik i globalne ustawienia pojazdów.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/vehicles">Zarządzanie pojazdami</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Śledzenie rezerwacji</h3>
      <p className="cardDescription">Zarządzaj przychodzącymi zgłoszeniami, monitoruj kalendarz i przeglądaj szczegóły rezerwacji.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/bookings">Rezerwacje</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">✨ 3. Usługi dodatkowe i VIP</h3>
      <p className="cardDescription">Usługi dodatkowe, takie jak foteliki dziecięce i ubezpieczenie, oraz definiowanie tras transferów VIP.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/additional-services-usage">Usługi dodatkowe</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💬 4. Klienci i komunikacja</h3>
      <p className="cardDescription">Zarządzanie portalem klienta, program lojalnościowy i wewnętrzny system wiadomości.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/customers">Zarządzanie klientami</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--12 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">📊 5. Raporty i analityka</h3>
      <p className="cardDescription">Wykresy wyników biznesowych, raporty przychodów i eksport danych.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reports">Raporty i eksport</Link>
    </div>
  </div>
</div>

---

## 📈 Cykl operacyjny

```mermaid
graph TD
    A[<b>1. Add Vehicle</b>] --> B[<b>2. Receive Booking</b>]
    B --> C[<b>3. Operations / Delivery</b>]
    C --> D[<b>4. Customer Relations</b>]
    D --> E[<b>5. Reporting & Analytics</b>]
    E --> A
    
    style A fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
    style B fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style C fill:#fff1f2,stroke:#e11d48,stroke-width:2px
    style D fill:#faf5ff,stroke:#9333ea,stroke-width:2px
    style E fill:#fffbeb,stroke:#d97706,stroke-width:2px
```

---

### Podsumowanie sekcji
- Ta sekcja obejmuje procesy codziennego korzystania z wtyczki.
- Cykl operacyjny został zaprojektowany z myślą o zrównoważonym prowadzeniu firmy zajmującej się wynajmem.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 21.03.2026 | 4.21.3 | Wszystkie linki w kartach (Pojazdy, Rezerwacje, Usługi dodatkowe itp.) poprawiono na ścieżki względne. |
| 19.03.2026 | 4.21.2 | Utworzono mapę drogową funkcji i użytkowania z kartami w wersji premium. |
