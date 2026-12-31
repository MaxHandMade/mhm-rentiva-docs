---
id: core-configuration-reading-order
title: "Mapa podstawowej konfiguracji"
sidebar_label: "Kolejność czytania"
sidebar_position: 1
slug: /core-configuration/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# ⚙️ Mapa podstawowej konfiguracji

Po zainstalowaniu wtyczki ustawienia należy skonfigurować w logicznej kolejności, aby procesy operacyjne przebiegały bez zakłóceń. Ta sekcja obejmuje podstawowe kroki konfiguracji, które stanowią „serce” systemu.

:::tip PRZEWODNIK KONFIGURACJI
Korzystaj z poniższych kart podzielonych na kategorie, aby w pełni skonfigurować system. Każda karta zapewnia szybki dostęp do odpowiedniej grupy ustawień.
:::

---

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏢 1. Ustawienia ogólne</h3>
      <p className="cardDescription">Określ dane firmy, walutę i podstawowe tryby działania.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Ustawienia ogólne</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Rezerwacje</h3>
      <p className="cardDescription">Okresy wynajmu, stawki zaliczek i zachowanie rezerwacji.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/booking-settings">Rezerwacje</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💳 3. Płatności</h3>
      <p className="cardDescription">Skonfiguruj bramki płatności WooCommerce i zasady pobierania płatności.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/payments">Ustawienia płatności</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">📧 4. Powiadomienia</h3>
      <p className="cardDescription">Szablony e-maili, ustawienia SMTP i automatyczne powiadomienia.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/emails">Ustawienia e-mail</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #6366f1' }}>
      <h3 className="cardTitle">🏎️ 5. Pola pojazdów</h3>
      <p className="cardDescription">Dane techniczne (rodzaj paliwa, skrzynia biegów itp.) oraz definicje cech pojazdów.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/vehicle-settings">Ustawienia pojazdów</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #ec4899' }}>
      <h3 className="cardTitle">🔑 6. Licencja</h3>
      <p className="cardDescription">Aktywuj swój klucz, aby odblokować funkcje Pro.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/license">Zarządzanie licencją</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">⚡ 7. System i wydajność</h3>
      <p className="cardDescription">Pamięć podręczna, reguły bezpieczeństwa i kontrole stanu systemu.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/system-performance">System i szybkość</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #10b981' }}>
      <h3 className="cardTitle">🛠️ 8. Konserwacja i narzędzia</h3>
      <p className="cardDescription">Czyszczenie bazy danych, monitorowanie zadań cron i narzędzia diagnostyczne.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/maintenance">Strona konserwacji</Link>
    </div>
  </div>
</div>

---

## 📈 Diagram przebiegu konfiguracji

```mermaid
graph TD
    Start((START)) --> GS[1. General Settings]
    GS --> BS[2. Booking Management]
    BS --> PS[3. Payment Settings]
    PS --> ES[4. Email Gateways]
    ES --> AS[5. Vehicle Fields]
    AS --> LZ[6. License Activation]
    LZ --> SP[7. System & Security]
    SP --> UT[8. Maintenance & Diagnostics]
    UT --> End((COMPLETE))
```

---

### Podsumowanie sekcji
- Konfigurowanie ustawień we właściwej kolejności zapobiega konfliktom w systemie.
- Na koniec zaleca się sprawdzenie systemu za pomocą narzędzi **Konserwacja i diagnostyka**.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Utworzono mapę podstawowej konfiguracji z kartami w stylu premium. |
