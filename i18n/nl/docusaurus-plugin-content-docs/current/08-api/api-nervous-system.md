---
id: api-nervous-system
title: "Zenuwstelsel (interne communicatie)"
sidebar_label: "Zenuwstelsel"
sidebar_position: 10
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
MHM Rentiva gebruikt een communicatiearchitectuur met drie lagen ("Zenuwstelsel") om gebruikersinteracties te beheren en gegevens tussen modules te synchroniseren: **AJAX**, **REST API (v1)** en de **Interactivity API**.
:::

# 🧠 Zenuwstelsel: communicatiekanalen

De interne communicatiearchitectuur van de plugin is geoptimaliseerd voor hoge prestaties en lage latentie.

---

## ⚡ 1. AJAX-laag (admin-ajax.php)

Het primaire kanaal voor interacties in het aanbiedersdashboard en formulieren aan de voorkant.

| Hook (actie) | Verantwoordelijke controller | Functie |
| :--- | :--- | :--- |
| `mhmrentiva_fetch_vendor_stats` | `AnalyticsController` | Haalt KPI- en sparklinegegevens voor het dashboard op. |
| `mhmrentiva_request_payout` | `PayoutAjaxController` | Start uitbetalingsaanvragen atomisch. |
| `mhmrentiva_filter_results` | `SearchResults` | Filtert de voertuiglijst zonder de pagina opnieuw te laden. |
| `mhmrentiva_approve_iban` | `VendorOnboardingController` | Keurt IBAN-wijzigingen goed vanuit het beheerpaneel. |

---

## 🌐 2. REST API v1 (mhm-rentiva/v1)

De architectuur die communiceert met externe diensten (betaalproviders, mobiele apps) en complexe configuraties afhandelt.

### Kern-endpoints:
- **`/locations`:** Levert geografische locatiegegevens voor de transfer- en boekingsmodules.
- **`/health`:** Controleert databasetabellen, de licentiestatus en de PHP-omgeving.
- **`/payouts/{id}/callback`:** Gebruikt HMAC-verificatie om niet-ondertekende verzoeken van betaalsystemen te weigeren.
- **`/availability`:** Voert realtime beschikbaarheidscontroles in de kalender en prijsberekeningen uit via de Pricing Engine.

---

## 🧪 3. Interactivity API (WP 6.5+)

Wordt gebruikt voor blokgebaseerde en reactieve interfaces in lijn met de nieuwe standaarden van WordPress.

- **`mhmLive.endpoint`:** Wordt gebruikt om een statuswijziging aan de serverkant in realtime aan de voorkant weer te geven (bijv. de favorietenteller).
- **Filteren:** Zorgt voor asynchroon laden van gegevens met `data-wp-context`.
- **Micro-interacties:** Knopanimaties en feedback bij formuliervalidatie gebruiken deze laag.

---

## 🛡️ 4. Beveiliging en verificatie

De volgende beveiligingslagen zijn vereist voor alle communicatiekanalen:
- **Nonce (CSRF):** Verificatie van het veld `_wpnonce` bij elk AJAX-verzoek.
- **Capability:** Rolgebaseerde toegangscontrole via `current_user_can`.
- **AuthHelper:** Verificatie op basis van API-sleutels voor externe toegang.

## Samenvatting van deze sectie
- AJAX is geoptimaliseerd voor interacties in het gebruikersdashboard.
- REST API v1 is de toegangspoort tot systeemintegriteit en de buitenwereld.
- De Interactivity API biedt reactieve methoden voor een moderne, vloeiende gebruikerservaring.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over Interactivity API en AJAX-audit toegevoegd. |
