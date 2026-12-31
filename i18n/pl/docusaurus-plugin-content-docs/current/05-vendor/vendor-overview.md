---
id: vendor-overview
title: "Ekonomia i zarządzanie sprzedawcami"
sidebar_label: "Przegląd"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Ekonomia i zarządzanie sprzedawcami

Centrum dokumentacji obejmujące cykl życia, operacje finansowe i zasady marketplace dla sprzedawców, którzy wynajmują pojazdy za pośrednictwem portalu MHM Rentiva.

:::tip ZARZĄDZANIE SPRZEDAWCAMI
Korzystaj z poniższych kart, aby znaleźć szczegółowe informacje o wdrażaniu sprzedawców, procesach wypłat i standardach bezpieczeństwa.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Wdrażanie sprzedawców</h3>
      <p className="cardDescription">Rejestracja nowych sprzedawców, zatwierdzanie profili i przewodnik po dodawaniu pojazdów do systemu.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Przewodnik wdrażania</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Wypłaty i księga</h3>
      <p className="cardDescription">Zapisy w księdze finansowej, wnioski o wypłatę i zarządzanie okresami płatności.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Szczegóły finansowe</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Analityka i wydajność</h3>
      <p className="cardDescription">Statystyki przychodów dla każdego sprzedawcy, wskaźniki obłożenia pojazdów i dane o wydajności.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Statystyki sprzedawców</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Bezpieczeństwo i prywatność</h3>
      <p className="cardDescription">Ochrona danych osobowych, umowy ze sprzedawcami i protokoły bezpiecznych transakcji.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Przewodnik bezpieczeństwa</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 System płatnych ogłoszeń</h3>
      <p className="cardDescription">Opłata za ogłoszenie oparta na WooCommerce: bramka płatności dla nowych pojazdów, odnowień i ponownych publikacji.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-paid-listing-system-v4241">Szczegóły opłaty za ogłoszenie</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Cykl życia pojazdu</h3>
      <p className="cardDescription">90-dniowy okres publikacji, wstrzymywanie, odnawianie, wycofywanie i wskaźnik niezawodności.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-vehicle-lifecycle-management-v4240">Szczegóły cyklu życia</Link>
    </div>
  </div>
</div>

## 🔝 Szybkie odnośniki
- 💰 [Jak utworzyć wniosek o wypłatę?](/docs/vendor/payout-requests)
- 🏢 [Panel sprzedawcy: co widzą sprzedawcy](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Ekran Zarządzanie sprzedawcami: ostrzeżenia, zawieszenia, blokady](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [Prowizja i pozostała część](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [System płatnych ogłoszeń](/docs/vendor/vendor-management#-paid-listing-system-v4241)

---

### Podsumowanie sekcji
- Ta sekcja definiuje handlowy i techniczny pomost między administratorem a sprzedawcą.
- Wszystkie transakcje finansowe są zapisywane w księdze **MHM Ledger**, do której można tylko dopisywać wpisy.
- Sprzedawcy pracują w panelu sprzedawcy; ty zarządzasz wnioskami, ostrzeżeniami, wypłatami i blokadami w **MHM Rentiva > Zarządzanie sprzedawcami** oraz **MHM Rentiva > Wnioski o wypłatę**.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Szybkie odnośniki prowadzą teraz do przebudowanego panelu sprzedawcy i ekranu Zarządzanie sprzedawcami. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 01.04.2026 | 4.24.1 | Dodano karty System płatnych ogłoszeń i Cykl życia pojazdu. Zaktualizowano szybkie odnośniki. |
| 28.03.2026 | 4.23.1 | Zaktualizowano znaczek wersji; odnośniki do przeprojektowanego formularza sprzedawcy i migracji do SelectWoo z wersji 4.23.1. |
| 26.03.2026 | 4.23.0 | Zaktualizowano znaczek wersji; odnośniki do architektury lokalizacji transferów z wersji 4.23.0. |
| 19.03.2026 | 4.21.2 | Utworzono stronę przeglądu z kartami w stylu premium dla kategorii sprzedawców. |
