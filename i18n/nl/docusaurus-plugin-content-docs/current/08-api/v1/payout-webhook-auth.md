---
id: payout-webhook-auth
title: "Authenticatie van betaalwebhooks"
sidebar_label: "Uitbetalingswebhook-auth"
sidebar_position: 80
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
`PayoutWebhookAuth` is een gespecialiseerde beveiligingslaag die wordt gebruikt om de echtheid te verifiëren van meldingen (webhooks) die binnenkomen van externe betaaldiensten.
:::

# 🔒 Authenticatie van betaalwebhooks

MHM Rentiva onderwerpt elke betaalmelding die van buitenaf wordt ontvangen aan een strikt verificatieproces om de integriteit van financiële gegevens te waarborgen.

---

## 🛡️ 1. Authenticatiemodel

Dit onderdeel werkt als uitbreiding van de klasse `AuthHelper` en gebruikt uitsluitend de speciale sleutels die zijn gedefinieerd voor betaaldienstverleners (PSP's).

- **Bronverificatie:** Controleert of verzoeken uitsluitend afkomstig zijn van bekende IP-adressen of een geldige applicatie-identiteit hebben.
- **Geheime sleutel:** Voor elke PSP-integratie wordt een unieke `Webhook Secret` gedefinieerd.

---

## ✍️ 2. Handtekeningverificatie

De meest gebruikte beveiligingsmethode is `HMAC-SHA256`. Het proces bestaat uit de volgende stappen:

1. **Header uitlezen:** De waarde `X-Rentiva-Signature` wordt uit de header van het verzoek opgehaald.
2. **Hash genereren:** Aan de serverzijde wordt een nieuwe hash berekend met de binnenkomende onbewerkte body van het verzoek en de `Webhook Secret` van het systeem.
3. **Vergelijking:** De berekende hash wordt met `hash_equals()` (bestand tegen timingaanvallen) vergeleken met de handtekening in de header.

---

## ⏳ 3. Bescherming tegen replay en overmatige verzoeken

### Tijdstempelcontrole
Het tijdstempel in het verzoek wordt vergeleken met de servertijd. Als het verschil groter is dan 5 minuten (300 s), wordt het verzoek beschouwd als een "replay-aanval" en geweigerd.

### Webhook-snelheidsbegrenzer
- Als er per seconde meer dan één melding binnenkomt voor hetzelfde transactie-ID, verwerkt het systeem alleen de eerste.
- De klasse `WebhookRateLimiter` beheert dubbele aanroepen (herhaalpogingen) die afkomstig zijn van de betaalprovider.

---

## ⚙️ 4. Idempotente verwerkingsstrategie

Als de betaaldienstverlener dezelfde succesvolle melding (`confirmed`) opnieuw verstuurt:
- Controleert het systeem de status van die bewerking in de database.
- Als de bewerking al "Afgerond" is, wordt er geen Ledger-bewerking uitgevoerd, maar wordt `200 OK` teruggestuurd naar de dienstverlener om aan te geven dat het proces is afgerond.

## Samenvatting van deze sectie
- `PayoutWebhookAuth` is de belangrijkste beveiligingslaag die financiële manipulatie voorkomt.
- Het gebruik van `hash_equals` beschermt tegen timingaanvallen.
- Replaybescherming voorkomt dat oude of onderschepte verzoeken opnieuw worden uitgevoerd.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over HMAC-SHA256, hash_equals en bescherming tegen replay-aanvallen toegevoegd. |
