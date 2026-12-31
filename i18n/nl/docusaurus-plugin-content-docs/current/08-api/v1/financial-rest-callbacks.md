---
id: financial-rest-callbacks
title: "Betalingscallback-API (uitbetalingscallback)"
sidebar_label: "Uitbetalingscallback-API"
sidebar_position: 50
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Dit endpoint wordt gebruikt om uitbetalingsresultaten van externe betalingsverwerkers (banken, betalingsinstellingen) veilig te ontvangen en de Ledger-records op basis daarvan bij te werken.
:::

# 🧾 Betalingscallback-API

De uitbetalingscallback-API is de laatste stap in de financiële cyclus. Hij werkt de financiële status van het systeem bij op basis van signalen voor "Gelukt" of "Mislukt" die van buitenaf worden ontvangen.

---

## 📍 Details van het endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/payouts/{id}/callback`
- **Methode:** `POST`
- **Verificatie:** HMAC SHA-256 (verplicht)

---

## 🛡️ 1. Beveiliging en verificatie (HMAC)

Om vervalste meldingen te voorkomen, moet elk verzoek de volgende headers bevatten:
- **`X-MHM-Timestamp`:** UTC-tijdstempel van het moment waarop het verzoek is gedaan. Als het verschil met de servertijd meer dan 300 seconden bedraagt, wordt het verzoek geweigerd.
- **`X-MHM-Signature`:** De `HMAC SHA-256`-hashwaarde die is gegenereerd met de payload van het verzoek en de geheime sleutel (Secret Key).

---

## 📥 Body van het verzoek (payload)

```json
{
  "status": "confirmed",
  "external_reference": "TRX_998877",
  "reason": "" 
}
```

- **`status`:** `confirmed` (gelukt) of `failed` (mislukt).
- **`external_reference`:** Het transactiereferentienummer van de betalingsinstelling.
- **`reason`:** De reden van afwijzing als de betaling is mislukt.

---

## ⚙️ 2. Bedrijfsregels en bijwerken van de Ledger

Het systeem voert atomaire bewerkingen uit op de Ledger op basis van de binnenkomende status:

| Status | Bewerking | Beschrijving |
|---|---|---|
| **bevestigd** | Statusupdate | Het uitbetalingsrecord wordt gemarkeerd als `completed`. Er wordt geen nieuwe regel aan de Ledger toegevoegd (het saldo was al afgeschreven). |
| **mislukt** | `payout_reversal` | Omdat de betaling is mislukt, wordt het eerder afgeschreven saldo teruggestort aan de aanbieder. Er wordt een tegenboeking aan de Ledger toegevoegd. |
| **Dubbel verzoek** | Idempotentie | Als de betreffende `payout_id` al een definitieve status heeft, wordt er geen actie ondernomen en wordt `200 OK` teruggegeven. |

---

## 🚦 3. Foutafhandeling
- **401 Unauthorized:** Verificatie van de handtekening is mislukt.
- **404 Not Found:** Ongeldige uitbetalings-ID.
- **429 Too Many Requests:** Limiet (20 verzoeken/minuut) overschreden.

## Samenvatting van deze sectie
- De callback-API gebruikt HMAC-verificatie om de integriteit van financiële gegevens te waarborgen.
- Bij de status `failed` wordt een automatisch mechanisme voor het terugstorten van het saldo (`reversal`) uitgevoerd.
- Alle bewerkingen worden via `AdvancedLogger` vastgelegd als audittrail.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over HMAC-verificatie en terugboekingslogica toegevoegd. |
