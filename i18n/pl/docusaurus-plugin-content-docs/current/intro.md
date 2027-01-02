---
slug: /
sidebar_position: 0
title: "Witamy"
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Dokumentacja MHM Rentiva

Witamy w oficjalnym centrum dokumentacji **MHM Rentiva** — wtyczki WordPress, która przenosi twoją działalność w zakresie wynajmu pojazdów na profesjonalny poziom. To centrum zawiera kompleksowy przewodnik zarówno dla właścicieli witryn, jak i dla deweloperów.

:::tip Szybki dostęp
Szukasz konkretnej funkcji? Skorzystaj z głównych kategorii poniżej, aby przejść bezpośrednio do potrzebnych informacji.
:::

## Edycje — Lite vs Pro

**MHM Rentiva (Lite)** to darmowa edycja opublikowana w WordPress.org. Obejmuje cały rdzeń wynajmu — zarządzanie flotą, dostępność, rezerwacje, klientów, płatność w WooCommerce, powiadomienia e-mail, strony konta klienta oraz wszystkie shortcode’y, bloki i widżety Elementor — **bez limitów pojazdów, rezerwacji czy ogłoszeń, bez ograniczeń czasowych funkcji i bez zablokowanych ekranów**. Jest w pełni przetłumaczona na dziewięć języków (turecki, niemiecki, hiszpański, francuski, włoski, portugalski brazylijski, niderlandzki, polski i rosyjski): interfejs, komunikaty i wiadomości e-mail.

**MHM Rentiva Pro** to *osobny, płatny dodatek* instalowany obok wersji Lite. Nie zastępuje Lite; dodaje do niej warstwę marketplace, transferów i zgodności z przepisami:

| Funkcja dostępna tylko w Pro | Zakres |
| --- | --- |
| **Marketplace z wieloma sprzedawcami** | Rejestracja i zatwierdzanie sprzedawców, panel sprzedawcy, ogłoszenia sprzedawców |
| **Wypłaty dla sprzedawców, prowizje i księga rozliczeń** | Naliczanie prowizji, rozliczanie, zatwierdzanie wypłat, księga rozliczeń |
| **Zgłoszenia sprzedawców i spory** | Zgłoszenia od sprzedawców do administratora i proces odwoławczy |
| **Transfery VIP + trasy oparte na lokalizacjach** | Wyszukiwanie/wyniki transferów, zarządzanie trasami, popularne trasy |
| **Wiadomości do klientów** | Wątki administrator ↔ klient |
| **Zaawansowane raporty** | Rozszerzone raportowanie wykraczające poza kokpit Lite |
| **Dedykowany ekran eksportu** | Osobna strona administracyjna eksportu |
| **Narzędzia RODO / przechowywania danych** | Eksport/usuwanie danych, zgody, cron przechowywania danych |

:::info Jak je odróżnić
Każda strona dokumentacji opisująca funkcję Pro ma u góry odznakę **![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square)**. Strony bez niej dokumentują funkcje Lite działające w darmowej edycji.

Funkcje Pro wymagają **ważnej licencji**, a nie są jedynie ukryte — jeśli Pro jest zainstalowana bez licencji, te ekrany pozostają wyłączone. Wersja Pro jest dostępna na stronie [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Pierwsze kroki</h3>
      <p className="cardDescription">Uruchom system w kilka minut. Przewodnik krok po kroku obejmujący wymagania, aktywację i wstępną konfigurację.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/reading-order">Zacznij teraz</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">⚙️ Podstawowa konfiguracja</h3>
      <p className="cardDescription">Ustawienia ogólne, bramki płatności WooCommerce, konfiguracja podatków i system powiadomień e-mail.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Skonfiguruj ustawienia</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🚗 Funkcje i użytkowanie</h3>
      <p className="cardDescription">W pełni wykorzystaj moduły zarządzania pojazdami, śledzenia rezerwacji, portalu klienta i raportowania.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reading-order">Przewodnik użytkownika</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Przewodnik dla deweloperów</h3>
      <p className="cardDescription">Dokumentacja REST API, listy hooków i filtrów oraz schemat bazy danych dla osób, które chcą dostosować wtyczkę.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/reading-order">Szczegóły techniczne</Link>
    </div>
  </div>
</div>

---

## 🔝 Popularne tematy
Szukasz szybkiej odpowiedzi? Przejrzyj najczęściej odwiedzane tematy:

- 💳 [Integracja płatności WooCommerce](./core-configuration/payments)
- 📧 [Dostosowywanie szablonów e-mail](./core-configuration/emails)
- 🏎️ [Dodawanie pojazdów i kalendarz dostępności](./features-usage/vehicles)
- 🧩 [Dokumentacja shortcode’ów](./features-usage/shortcodes/overview)
- ✅ [Lista kontrolna po instalacji](./getting-started/post-install-checklist)
- ➕ [Zarządzanie usługami dodatkowymi](./features-usage/additional-services-usage)
- 🛠️ [Rozwiązywanie problemów](./faq/common-issues)

---

## 🏗️ Zasoby techniczne
Szczegółowa dokumentacja techniczna dla deweloperów:

- 🧱 [Architektura modułów](./developer/core/technical-architecture)
- 💰 [Zarządzanie finansami](./developer/financial/governance-controls)
- 🧾 [Model danych księgi rozliczeń](./developer/financial/financial-ledger-model)
- 🧪 [Audyt kontrolerów](./developer/testing/test-suite)
- 🧠 [Architektura REST API](./api/overview)
- 🌐 [Dokumentacja REST API v1](./api/v1/rest-api-v1)

---

## 🤝 Ekosystem sprzedawców
- 🚀 [Rejestracja sprzedawców](./vendor/onboarding)
- 💳 [System wypłat i księgi rozliczeń](./vendor/payouts-ledger)
- 📊 [Analityka i wydajność](./vendor/analytics)
- 🛡️ [Bezpieczeństwo i prywatność](./vendor/security-privacy)

---

## 🌐 Wsparcie i społeczność
- **Zgłoś problem:** [GitHub Issues](https://github.com/MaxHandMade/mhm-rentiva/issues)
- **Forum społeczności:** [Wsparcie WordPress](https://wordpress.org/support/plugin/mhm-rentiva)
- **Blog deweloperski:** [Blog](/blog)

---

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Poprawka zanieczyszczenia ustawień przez testy + usunięcie zduplikowanego komunikatu o dodatku. |
| 23.04.2026 | 4.27.1 | Poprawka wycieku ustawień regionalnych i18n. |
| 23.04.2026 | 4.27.0 | Przygotowanie do zgłoszenia w WordPress.org. |
| 21.03.2026 | 4.21.5 | Wszystkie identyfikatory tras i mapowania kategorii zweryfikowane w 100%. |
