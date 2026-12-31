---
id: transfer-and-webhook-testing
title: "Teststrategie voor transfers en webhooks"
sidebar_label: "Transfer-/webhooktests"
sidebar_position: 4
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de testprocessen voor de asynchroon werkende transfermodule van MHM Rentiva en de extern beschikbare webhook-endpoints.
:::

# 🛰️ Testmodel voor transfers en webhooks

De transfer- en webhooklagen zijn de meest kritieke endpoints waarlangs het systeem met de buitenwereld communiceert. Daarom zijn de testscenario's gebaseerd op het principe "Safe Reject" (veilig weigeren).

---

## 🛣️ Transfer- en locatietests

Tests die via `HybridLocationTest.php` worden uitgevoerd, controleren de logica voor zoeken op locatie en routeberekening:
- **Hybride datalogica:** Controleert of locaties consistent worden opgehaald uit zowel metadata als aangepaste tabellen.
- **Route-integriteit:** Test of het systeem de juiste "Fallback" (foutmelding of alternatieve route) geeft voor niet-gedefinieerde routes.
- **Asynchroon zoeken:** Voert prestatie- en nauwkeurigheidstests uit op zoekopdrachten op locatie vanaf de frontend.

---

## 🛡️ Webhookbeveiliging en rate limiting

Meldingen van externe bronnen (bank, betaalprovider enz.) worden met `WebhookRateLimiterTest.php` streng gecontroleerd:
- **Rate limiting:** Abnormale verkeerspieken (DDoS- of brute-forcepogingen) vanaf hetzelfde IP-adres of dezelfde bron worden direct geblokkeerd.
- **Payloadvalidatie:** Verificatie van de handtekening (HMAC) en validatie van het JSON-schema van binnenkomende data.
- **Idempotentie:** Voorkomt dat dezelfde webhookmelding dubbel wordt verwerkt.

---

## ⚠️ Negatieve scenario's (randgevallen)

De volgende situaties worden altijd getest om de veerkracht van het systeem te meten:
- **Conflict tussen lijnen:** Proberen een voertuig tegelijkertijd op twee verschillende transferroutes te boeken.
- **Ongeldige webhookhandtekening:** Verzoeken met een onjuiste of verlopen handtekening moeten `401 Unauthorized` retourneren.
- **Ontbrekende parameter:** Afhandeling van verzoeken met ontbrekende coördinaten of stadsgegevens tijdens de routeberekening.

---

## 📊 Testflowdiagram (webhook)

```mermaid
graph LR
    A[External Request] --> B{Rate Limiter?}
    B -- Valid --> C{Signature Check?}
    B -- Blocked --> H[429 Too Many Requests]
    C -- Valid --> D[Message Processing]
    C -- Invalid --> I[401 Unauthorized]
    D --> E[Ledger Update]
```

## Samenvatting van deze sectie
- Webhooktests stellen beveiliging centraal.
- Transfertests valideren de "Hybride locatie"-architectuur.
- Beide modules ondergaan veerkrachttests tegen asynchrone fouten (time-out, race condition).

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt volgens de standaarden van HybridLocationTest en WebhookRateLimiterTest. |
