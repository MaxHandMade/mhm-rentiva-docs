---
id: auth-and-security
title: "API-authenticatie en beveiliging"
sidebar_label: "Authenticatie en beveiliging"
sidebar_position: 20
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Legt de beveiligingsprotocollen uit die worden gebruikt om de integriteit en vertrouwelijkheid van de gegevensuitwisseling in de API-laag van MHM Rentiva te waarborgen.
:::

# 🔐 API-beveiligingsarchitectuur

Het systeem hanteert een verificatiestrategie met meerdere lagen voor zowel interne als externe verzoeken.

---

## 🛡️ 1. Authenticatiemethoden

### A. Nonce-bescherming (CSRF) (intern)
Gebruikt voor interne AJAX- en Interactivity API-verzoeken.
- **Header:** `X-WP-Nonce`
- **Verificatie:** `check_ajax_referer()` of `rest_cookie_check_errors()`.

### B. API-sleutel (extern)
Beheerd via `AuthHelper` voor externe integraties.
- **Header:** `X-Rentiva-API-Key`
- **Functie:** De API-sleutel bepaalt het machtigingsniveau (lezen/schrijven) dat aan die sleutel is toegewezen.

### C. Verificatie van HMAC-handtekening (webhook)
Een cruciale beveiligingsstap voor betalingscallbacks.
- **Header:** `X-Rentiva-Signature`
- **Logica:** De hash die wordt gegenereerd met de binnenkomende JSON-body en de geheime sleutel wordt vergeleken met de waarde in de header.

---

## 🚦 2. Autorisatie

Na authenticatie wordt gecontroleerd of de gebruiker de bewerking mag uitvoeren:
- **`current_user_can('manage_options')`:** Bewerkingen op beheerdersniveau.
- **`current_user_can('rentiva_vendor')`:** Bewerkingen op aanbiedersniveau.
- **`Mode::featureEnabled()`:** Functiebeperking op basis van licentieniveau.

---

## 🚀 3. Beveiliging en opschoning van verzoeken

### Parametervalidatie
Alle endpoints valideren gegevens via een `args`-array:
```php
'id' => [
    'validate_callback' => function($param) {
        return is_numeric($param);
    },
    'sanitize_callback' => 'absint',
]
```

### Rate limiting
Overmatige verzoeken vanaf hetzelfde IP-adres of met dezelfde API-sleutel worden geblokkeerd via de methode `RateLimiter::check()`. Standaardlimiet: 60 verzoeken per minuut.

---

## 📦 4. Beveiliging van gegevenstransport
- **HTTPS:** HTTPS is vereist voor alle API-endpoints.
- **Geheimen:** API-sleutels worden versleuteld opgeslagen in de database.
- **Preflight (CORS):** Alleen verzoeken van toegestane origins worden geaccepteerd.

## Checklist
1. Is er een nonce-controle op alle POST-verzoeken?
2. Wordt de API-sleutel geverifieerd via `AuthHelper`?
3. Worden gevoelige waarden gemaskeerd in JSON-antwoorden?
4. Is `RateLimiter` actief?

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over nonce, API-sleutel, HMAC en rate limiting toegevoegd. |
