---
id: rate-limits-and-errors
title: "API-foutafhandeling en rate limiting"
sidebar_label: "Rate limit en foutcodes"
sidebar_position: 90
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Een set regels die wordt gebruikt om de continuïteit van de MHM Rentiva API-diensten te waarborgen en foutstatussen in een gestandaardiseerde taal te rapporteren.
:::

# 🚦 API-foutafhandeling en rate limiting

Het systeem gebruikt de klassen `RateLimiter` en `ErrorHandler` zowel om kwaadwillende aanvallen (brute-force, DoS) te blokkeren als om consistente foutmeldingen naar clients terug te sturen.

---

## 🛑 1. Rate limiting

Rate limits worden toegepast per API-sleutel (v1) of per IP-adres (Public).

| Laag | Limiet (verzoeken/minuut) | Resultaat bij overschrijding |
|---|---|---|
| **Publieke API** | 30 | HTTP 429 |
| **Geauthenticeerd (API-sleutel)** | 60 | HTTP 429 |
| **Admin/intern** | 120 | HTTP 429 |

**Beveiligingen:**
- **`RateLimiter::check()`:** Dwingt de verzoeklimiet af binnen gedefinieerde tijdvensters (sliding window).
- **Logging:** Overschrijdingen van de limiet worden via `AdvancedLogger` vastgelegd op het niveau `SECURITY_WARNING`.

---

## ❌ 2. Standaard foutcodes

Alle API-responses gebruiken standaard HTTP-statuscodes en eigen applicatiefoutcodes.

| HTTP-code | Applicatiecode | Beschrijving |
|---|---|---|
| **400** | `INVALID_PARAMS` | Ontbrekende of onjuist opgemaakte parameter. |
| **401** | `AUTH_REQUIRED` | Authenticatieheader ontbreekt of is ongeldig. |
| **403** | `PERMISSION_DENIED` | De gebruiker of sleutel heeft geen toestemming voor deze bewerking. |
| **404** | `RESOURCE_NOT_FOUND` | Geen record gevonden met de opgegeven ID. |
| **409** | `STATE_CONFLICT` | De bewerking is niet verenigbaar met de huidige status van de resource (bijv. het boeken van een niet-beschikbaar voertuig). |
| **429** | `RATE_LIMIT_EXCEEDED` | Limiet voor verzoeken per minuut overschreden. |
| **500** | `INTERNAL_ERROR` | Er is een onverwachte serverfout opgetreden. |

---

## 🛠️ 3. Logging en correlatie-ID

Het systeem genereert bij elke foutresponse een **correlatie-ID** (bijv. `req_abc123`):
- **Tip voor ontwikkelaars:** Technische foutdetails (stack trace enz.) worden nooit in de foutbody teruggegeven. In plaats daarvan wordt een ID teruggegeven waarmee je de betreffende vermelding in de logs kunt terugvinden.
- **`ErrorHandler::format_error()`:** Vangt alle fouten centraal af, logt ze en levert ze in een veilig JSON-formaat aan clients.

---

## 📤 4. Voorbeeld van een foutresponse

```json
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Bu işlem için 'rentiva_vendor' yetkisi gereklidir.",
    "correlation_id": "err_1773849524"
  }
}
```

## Samenvatting van de sectie
- `RateLimiter` beschermt het systeem; `ErrorHandler` standaardiseert de communicatie.
- Fouten worden nooit als ruwe PHP-fouten teruggegeven, maar als opgemaakte JSON.
- De correlatie-ID maakt het eenvoudig om fouten in productie te traceren.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over rate limit-lagen, applicatiefoutcodes en correlatie-ID toegevoegd. |
