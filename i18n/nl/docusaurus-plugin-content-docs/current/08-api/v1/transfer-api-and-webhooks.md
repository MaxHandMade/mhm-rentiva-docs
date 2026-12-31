---
id: transfer-api-and-webhooks
title: "Transferdiensten en webhookflows"
sidebar_label: "Transfer-API en webhooks"
sidebar_position: 100
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt de asynchrone werkingsstructuur van de transfermodule uit, het proces om iets aan de winkelwagen toe te voegen en het webhookverkeer met externe diensten.
:::

# 🛣️ Transferdiensten en webhookflows

Anders dan de verhuurmodule bevat de transfermodule prijsberekening van punt tot punt en aangepaste routeberekeningen. Deze processen worden hybride beheerd via AJAX en de REST API.

---

## 🛒 1. Boekingsflow voor transfers (frontend)

Interacties aan de klantzijde worden voor hoge prestaties via AJAX uitgevoerd:

- **Actie:** `rentiva_transfer_add_to_cart`
- **Beveiliging:** `rentiva_transfer_nonce`-verificatie is vereist.
- **Datamodel:** Toegevoegd aan de WooCommerce-winkelwagen met een `booking_type=transfer`-tag.
- **Workflow:** Het gekozen voertuigtype, het aantal passagiers en de route-informatie worden door `TransferPricingEngine` gevalideerd voordat ze in de winkelwagen worden weergegeven.
- **Extra diensten:** `selected_addons` geeft de ID's van de gekozen extra diensten weer en `addon_qty` koppelt een ID van een extra dienst aan het aantal ervan. Een aantal wordt begrensd tot het **Maximaal aantal** van de extra dienst; een optionele extra dienst die 0 keer wordt gevraagd, vervalt, en een verzoek zonder aantallen krijgt er van elk één. De winkelwagen- en bestelregel tonen "Naam × 2" wanneer er meer dan één wordt genomen.
- **Vluchtnummer:** `flight_number` wordt alleen gelezen wanneer de ophaallocatie een luchthaven is en **Vraag naar het vluchtnummer** is ingeschakeld. Het wordt bij de boeking opgeslagen in hoofdletters, met enkele spaties en maximaal 16 tekens.

---

## 📡 2. Webhook- en callbackmechanisme

Communicatie met externe betaalproviders en transferpartners verloopt via REST-endpoints.

### Callback voor uitbetaling en boeking
- **Route:** `/mhm-rentiva/v1/payouts/{id}/callback`
- **Verificatie:** Handtekeningcontrole op basis van `HMAC-SHA256`.
- **Flow:** Nadat een "Gelukt"-signaal van de betaaldienst is ontvangen, bevestigt `TransferService` de boeking en stuurt het meldingen naar de betrokken partijen (klant/aanbieder).

---

## 🏥 3. Statuscontrole van het systeem (health-endpoint)

Biedt externe observeerbaarheid (monitoring) van het systeem.

- **URL:** `/wp-json/mhm-rentiva/v1/health`
- **Toepassingen:** Uptime-monitoring, smoketests en liveness-controles na CI/CD.
- **Geretourneerde gegevens:** Status van databasetabellen, schrijfrechten voor de map `/tmp` en compatibiliteit van de PHP-versie.

---

## 🛡️ 4. Beveiliging en rate limiting

- **Algemene limiet:** 30 verzoeken per minuut voor zoek-endpoints van transfers.
- **Callbacklimiet:** Er gelden aangepaste limieten per PSP-identiteit, niet per IP.
- **Idempotentie:** Herhaalde verzoeken met hetzelfde meldings-ID worden niet verwerkt, maar `200 OK` wordt geretourneerd.

## Samenvatting van deze sectie
- De transfermodule gebruikt zowel de AJAX-laag (frontend) als de REST-laag (backend/extern) samen.
- Alle financiële interacties zijn onderworpen aan verificatie op basis van handtekeningen (`HMAC`).
- Met het endpoint `Health` kun je de operationele status van het systeem in realtime monitoren.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Aantallen extra diensten (`addon_qty`) en het vluchtnummer toegevoegd aan het verzoek om aan de winkelwagen toe te voegen. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Integratie van TransferPricingEngine, details over het health-endpoint en HMAC-verificatieflow toegevoegd. |
