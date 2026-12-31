---
id: security-and-privacy-operations
title: "Beveiligings- en privacyprocessen"
sidebar_label: "Beveiliging en privacy"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze handleiding behandelt gegevensbescherming in de infrastructuur van MHM Rentiva, naleving van de AVG/KVKK en processen voor incidentrespons.
:::

# 🔒 Beveiligings- en privacyprocessen

MHM Rentiva werkt volgens het principe "Security by Design" en houdt strikte controle over gegevens vanaf het moment dat ze worden verzameld tot het moment dat ze worden vernietigd.

---

## 🛡️ Beveiligingslagen en hulpmiddelen

### 🔑 Toegangsbeheer (`AuthHelper`)
Alle beheerders- en API-toegang verloopt via `AuthHelper::verify_request()`.
- **Controle van rechten:** Operationele acties kunnen worden beperkt met het aangepaste recht `rentiva_financial_manager` in plaats van `manage_options`.
- **Rotatie van API-sleutels:** API-sleutels moeten elke 90 dagen worden vervangen als voorzorgsmaatregel tegen mogelijke compromittering.

### 🛡️ Invoerbeveiliging (`SecurityHelper`)
Elke waarde die de database binnenkomt, gaat door `SecurityHelper::validate_*`-methoden:
- **XSS-bescherming:** HTML-inhoud wordt via `wp_kses` gefilterd aan de hand van een whitelist.
- **SQLi-bescherming:** Ruwe SQL is verboden; alle query's worden geparametriseerd met `$wpdb->prepare()`.

---

## ⚖️ Gegevensprivacy (privacy en AVG)

### 🧹 Anonimisering van gegevens
Wanneer een gebruikersaccount wordt verwijderd of de wettelijke bewaartermijn verloopt:
- wordt `PrivacyManager::anonymize_user_data()` geactiveerd, waarbij namen, e-mailadressen en IP-adressen worden gemaskeerd als `deleted_u_{id}`.
- **Regel:** Financiële `Ledger`-records worden geanonimiseerd, maar niet verwijderd, om de integriteit van de boekhouding te behouden.

- **Bewaartermijn die je instelt (Pro 6.8.0):** het automatisch opschonen van inactieve klantaccounts verwijdert of anonimiseert geen klant van wie een boeking wordt bewaard gedurende de bewaartermijn die je instelt (inclusief boekingen in de prullenbak), of van wie de boekingen niet kunnen worden gelezen. Dit geldt zowel voor verwijderen als voor anonimiseren. Het opschonen schrijft per klant één logregel per dag, op het niveau "info", zodat deze niet zichtbaar is op het standaard logniveau "error".

### 📅 Beleid voor gegevensbewaring
- **Weblogs:** Worden na 30 dagen automatisch verwijderd.
- **Auditlogs:** Worden zoals wettelijk vereist 2 jaar alleen-lezen bewaard.

---

## 🚨 Protocol voor incidentrespons

Wanneer een datalek of afwijking wordt gedetecteerd:
1. **Isolatie:** Getroffen IP-adressen worden via `RateLimiter` wereldwijd geblokkeerd.
2. **Momentopname:** De huidige staat van de database wordt geback-upt voor forensisch onderzoek.
3. **Analyse:** `AdvancedLogger`-records worden doorzocht om de omvang van het lek te bepalen.
4. **Melding:** Getroffen gebruikers en autoriteiten worden binnen de wettelijke termijn op de hoogte gebracht (72 uur voor de AVG).

---

## 🔄 Diagram van de beveiligingsstroom

```mermaid
graph TD
    A[Request] --> B{AuthHelper?}
    B -- Denied --> C[403 Forbidden]
    B -- Approved --> D{SecurityHelper?}
    D -- Clean --> E[Process]
    D -- Malicious --> F[WAF Block & Log]
```

## Samenvatting van deze sectie
- Beveiligingsprocessen volgen het principe van "Least Privilege" (minimale rechten).
- `Ledger`-gegevens vormen het meest gevoelige deel van het systeem; direct ingrijpen is verboden.
- Privacy en beveiliging worden gewaarborgd door continue monitoring.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met SecurityHelper en anonimiseringsprotocollen. |
