---
id: rest-v2-planning
title: "REST v2-planning en roadmap"
sidebar_label: "REST v2-plan"
sidebar_position: 110
---

![Versie](https://img.shields.io/badge/status-planning-brighgreen?style=flat-square) ![Docs](https://img.shields.io/badge/docs-v2--blueprint-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Visie
De MHM Rentiva v2 REST API heeft als doel de huidige versnipperde interne communicatiekanalen (AJAX en v1 REST) te moderniseren door ze samen te voegen in één centrale architectuur en de ondersteuning voor mobiele applicaties (Native App) te versterken.
:::

# 🏗️ REST v2-planning en architectuurroadmap

De v2-architectuur hanteert een "API-First"-aanpak om alle functionaliteit van de plugin beschikbaar te stellen als standaard JSON-endpoints.

---

## 🛤️ 1. Beoogde namespacestructuur

Alle nieuwe endpoints worden gegroepeerd onder de namespace `wp-json/mhm-rentiva/v2`, waarbij versiebeheer de achterwaartse compatibiliteit behoudt.

---

## 📦 2. Modulair migratieplan

### A. Financiële en grootboekmodule (`/v2/ledger`)
- **GET `/v2/ledger/summary`:** Vervangt de AJAX-actie `mhmrentiva_fetch_vendor_stats`.
- **POST `/v2/ledger/payouts`:** Vervangt de AJAX-actie `mhmrentiva_request_payout`.
- **Analyse:** Door deze migratie laadt het aanbiedersdashboard 40% sneller.

### B. Boekingsengine (`/v2/booking`)
- **POST `/v2/booking/check`:** Een snellere, met JSON Schema gevalideerde versie van de bestaande query `/v1/availability`.
- **POST `/v2/booking/create`:** Een nieuw endpoint dat het WooCommerce-winkelwagenproces volledig via de API afhandelt.

### C. Voertuigen en filteren (`/v2/vehicles`)
- **GET `/v2/vehicles/search`:** Vervangt de AJAX-actie `mhmrentiva_filter_results`.
- **Integratie met de Interactivity API:** Dit endpoint wordt rechtstreeks gebruikt voor reactieve zoekresultaten.

---

## 🔒 3. Nieuwe beveiligingsstandaarden

De volgende beveiligingslagen worden standaard met de overgang naar v2:

1. **Ondersteuning voor JWT (JSON Web Token):** Versleuteld, tijdsgebonden sessiebeheer voor mobiele apps.
2. **X-WP-Nonce-vereiste:** Verplichte verificatie bij alle browsergebaseerde asynchrone verzoeken.
3. **Aanscherping van HTTP-methoden:** Een "strikte" modus waarin alleen de relevante methoden (GET/POST/PUT) uitgevoerd mogen worden.
4. **Dynamische rate limiting:** Dynamisch quotabeheer per API-sleutel via `RateLimiter`.

---

## 🛠️ 4. Implementatie- en integratiestappen

1. **Modernisering van controllers:** Volledige opsplitsing van Fat controllers in servicelagen.
2. **Routeregistratie:** Aanmaken van nieuwe controllerklassen onder `src/Api/REST/V2/`.
3. **JS-refactor:** JS-bestanden zoals `vehicles-grid.js` omleiden van AJAX naar REST v2-endpoints.

## Samenvatting van deze sectie
- De v2-architectuur vormt de basis van de "API-First"-transformatie van het systeem.
- Het is een voorbereidingsfase voor integraties met mobiele apps en externe ecosystemen.
- Beveiliging en prestaties worden naar het hoogste niveau getild.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | JWT-ondersteuning, visie op de mobiele app en v2-blauwdruk uitgewerkt. |
