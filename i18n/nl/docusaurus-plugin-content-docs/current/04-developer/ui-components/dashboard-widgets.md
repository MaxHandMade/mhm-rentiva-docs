---
id: dashboard-widgets
title: "Architectuur van dashboardwidgets (UI & analytics)"
sidebar_label: "Dashboardwidgets"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de architectuur van KPI-kaarten, widgets en analysecomponenten die zowel in het WordPress-beheerpaneel als in de frontend-dashboards voor gebruikers worden gebruikt.
:::

# Architectuur van dashboardwidgets

In de documentatie van MHM Rentiva verwijst "widget" naar zelfstandige UI-blokken die gegevens visualiseren en interacties bieden. Deze blokken werken in twee hoofdlagen: **Frontend (Elementor)** en **Beheer (aangepaste lijsttabellen)**.

---

## 1. Frontend-widgetlaag (Elementor)

Alle visuele componenten in de frontend-panelen (klant/aanbieder) worden beheerd via de klasse `ElementorIntegration`.

### Kern-KPI-widgets
Alle KPI-kaarten halen hun gegevens asynchroon op via `TrendService`:
- **Widget Mijn boekingen:** Toont het aantal actieve boekingen en groeitrends.
- **Widget Betalingsgeschiedenis:** Toont de inkomsten en betalingsgeschiedenis van de aanbieder in een tabel.
- **Widget Mijn berichten:** Geeft het aantal ongelezen berichten in realtime weer.

---

## 2. Beheerwidgetlaag

Widgets in het beheerpaneel worden beheerd door de klassen `DashboardPage.php`, `Reports.php`, `Messages.php` en `RevenueReport.php`.

### Statistiekenwidget (Stats)
- **Ontwerp:** 2×2-rasterindeling met pictogrammen en kleuren via inline CSS.
- **Cache:** Prefix van de cachesleutel `mhmrentiva_dashboard_stats` (opgelost in v4.23.0; vorige onjuiste prefix: `mhm_dashboard_stats`).
- **Bestand:** `Reports.php`

### Omzetgrafiek
- **Datumnotatie:** Gelokaliseerde datums via `date_i18n(get_option('date_format'))`.
- **Dataset annuleringen:** Geannuleerde boekingen worden apart weergegeven met een rode stippellijn.
- **Tijdzone:** Gebruikt `wp_date('Y-m-01')` in plaats van `gmdate('Y-m-01')` (voor maandelijkse omzetdatums).
- **Bestanden:** `RevenueReport.php` + `reports-charts.js`

### Komende activiteiten
- **Tijdweergave:** `start_date + start_time` worden gecombineerd en weergegeven (eerdere 00:00-bug opgelost).
- **Weergave-ID:** WC-bestellings-ID weergegeven via `mhmrentiva_get_display_id()` met een klikbare link.
- **Bestand:** `Reports.php`

### Recente boekingen
- **ID-weergave:** Compatibiliteit met WC-bestellings-ID via `mhmrentiva_get_display_id()`.
- **Bestanden:** `recent-bookings.php` + `transfer-widget.php`

### Berichtenwidget
- **Ontwerp:** Zelfstandige inline CSS, badge voor ongelezen berichten, initialen als avatar en een "tijd geleden"-notatie.
- **Bestand:** `Messages.php`

### Kalenderpop-up
- **Tijdweergave:** `_mhmrentiva_start_time`/`_mhmrentiva_end_time`-velden via `get_post_meta()` (in plaats van SQL JOIN).
- **Bestand:** `BookingColumns.php`

### Lijsttabel uitbetalingen (`PayoutListTable.php`)
De centrale tabel voor financiële handelingen, met:
- **Analysekolommen:** Huidig saldo, Aangevraagd bedrag en Transactiestatus.
- **Bulkacties:** Bulkgoedkeuring van openstaande betalingen met één klik.
- **Bankcompatibiliteit:** Werkt transactiestatussen (Bevestigd / Mislukt) in realtime bij vanuit de Processor-laag.

---

## 3. Toegangsbeheer voor Lite-/Pro-widgets

Geen enkele widget op het beheerdashboard is voorbehouden aan Pro:

| Widget | Toegang | Controle |
|---|---|---|
| Statistiekenwidget | Lite + Pro | — |
| Recente boekingen | Lite + Pro | — |
| Omzetgrafiek | Lite + Pro | — |
| Komende activiteiten | Lite + Pro | — |
| Pro-snelacties (Rapporten, Aanbieders, Berichten, Exporteren) | Pro | elk op een eigen licentiefunctie, via de filter `mhmrentiva_dashboard_quick_actions` |

---

## 4. Afhandeling van tijdzone en datum

Vanaf v4.23.0 gebruiken alle dashboardwidgets de WordPress-tijdzone:

| Vorige (onjuist) | Huidige (juist) | Beschrijving |
|---|---|---|
| `time()` | `current_time('timestamp')` | Aftelberekeningen |
| `strtotime('today')` | `strtotime(wp_date('Y-m-d'))` | Begin van de dag |
| `gmdate('Y-m-01')` | `wp_date('Y-m-01')` | Maandelijkse omzetdatums |

**Bestanden:** `DashboardPage.php`, `upcoming-operations.php`, `Reports.php`

---

## 5. Statussynchronisatie

`update_post_meta`-aanroepen activeren de hook `save_post` niet. Er zijn extra hooks toegevoegd om ervoor te zorgen dat het dashboard de status correct weergeeft:
- `updated_post_meta` — wanneer bestaande meta verandert
- `added_post_meta` — wanneer nieuwe meta wordt toegevoegd

**Bestand:** `DashboardPage.php`

---

## 6. WooCommerce-integratie

- **Voertuigafbeelding in e-mail:** De filter `woocommerce_order_item_thumbnail` voegt een voertuigafbeelding toe aan e-mails van WC-bestellingen.
- **Bestand:** `WooCommerceBridge.php`

---

## 7. Gegevensstroom en prestaties

Widgets gebruiken een **Tier-1-cache**-laag om de databasebelasting te minimaliseren:

```mermaid
graph TD
    A[Widget Render] --> B{Cache Hit?}
    B -- Yes --> C[Fast Render]
    B -- No --> D[TrendService::get_trend]
    D --> E[WP_Query / Ledger Sum]
    E --> F[Save to Cache - 1 Hour]
    F --> C
```

---

## 8. Beveiligingsregels

- **Gegevensisolatie:** Een aanbieder kan alleen zijn eigen gegevens zien (`post_author`-overeenkomst).
- **Controle van bevoegdheden:** De knop voor bulkgoedkeuring op `PayoutListTable` is alleen zichtbaar voor gebruikers met de bevoegdheid `mhmrentiva_approve_payout`.
- **Nonce-beveiliging:** Alle AJAX-verzoeken via Elementor-widgets worden geverifieerd met de nonce-sleutel `mhmrentiva_elementor`.

## Samenvatting van deze sectie
- Frontend-widgets zijn gebaseerd op **Elementor** en gebruiken `TrendService`.
- Beheerwidgets worden beheerd door de klassen `DashboardPage`, `Reports`, `Messages` en `RevenueReport`.
- Omzetgrafiek en Komende activiteiten werken in Lite; Pro voegt alleen snelkoppelingen voor snelacties naar de eigen schermen toe.
- Alle widgets gebruiken de WordPress-tijdzone (`current_time`, `wp_date`).
- Prefix van de cachesleutel: `mhmrentiva_dashboard_stats`.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correctie: Omzetgrafiek en Komende activiteiten zijn niet alleen voor Pro; de niet-verifieerbare rij voor de berichtenwidget is verwijderd en de snelacties van Pro zijn toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | 12 correcties aan dashboardwidgets gedocumenteerd: tijdzone, statussynchronisatie, kalendertijd, ID-compatibiliteit, WC-e-mailafbeelding, berichtenontwerp, omzetgrafiek, statistiekencache, Lite/Pro-afscherming. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met de Elementor-integratie en de KPI-structuur van TrendService. |
