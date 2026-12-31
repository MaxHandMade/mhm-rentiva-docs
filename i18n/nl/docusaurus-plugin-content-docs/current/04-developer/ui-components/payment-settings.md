---
id: payment-settings
title: "Architectuur van de PaymentSettings-klasse (UI & integratie)"
sidebar_label: "Betaalinstellingen (technisch)"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt de architectuur van de betaalinstellingen van MHM Rentiva uit en hoe de klasse `PaymentSettings` een brug slaat naar **WooCommerce** voor het beheer van betaalgateways — in plaats van ze zelf rechtstreeks te beheren.
:::

# 💳 PaymentSettings-klasse

MHM Rentiva volgt voor betalingsveiligheid en flexibiliteit het principe "Vind het wiel niet opnieuw uit" en laat alle betalingsverwerking over aan de **WooCommerce**-laag. `PaymentSettings` is een controlecentrum dat de gezondheid van deze integratie bewaakt.

---

## 🏗️ Architectuurstrategie: delegatie

De kern van MHM Rentiva verwerkt creditcard- of bankgegevens niet rechtstreeks. In plaats daarvan:
1.  **Frontend:** Wanneer het boekingsformulier is ingevuld, wordt er een WooCommerce-bestelling aangemaakt.
2.  **PaymentSettings:** Deze klasse controleert of WooCommerce actief is en verwijst de beheerder naar de juiste plek in de WC-instellingen.
3.  **Wettelijke naleving:** Betaalgegevens worden volgens de WC-standaarden opgeslagen; MHM Rentiva verwijst alleen naar de transactie-ID.

---

## 🛡️ Bewaking van de integratiestatus

De methode `render_payment_section_description()` controleert in realtime of het systeem betalingen kan accepteren:

```php
// Is WooCommerce loaded?
if ( class_exists( 'WooCommerce' ) ) {
    // Quick link to WC Settings and Status Active badge
} else {
    // Critical warning prompting the admin to install WC
}
```

---

## 🔗 Registratie en Settings API

`PaymentSettings` wordt geregistreerd als sectie op de centrale instellingenpagina van MHM Rentiva (`SettingsCore::PAGE`).

-   **Sectie-ID:** `mhmrentiva_general_payment_section`
-   **Hook:** `admin_init` (via de centrale `SettingsManager`).

---

## 📋 Gerelateerde klassen

Betaalinstellingen zijn niet beperkt tot alleen deze klasse; operationele instellingen zijn verdeeld over de volgende klassen:

| Klasse | Verantwoordelijkheid |
| :--- | :--- |
| `WooCommerceBridge` | Product- en bestellingskoppelingen. |
| `EmailSettings` | Configuratie van bevestigingsmails na betaling. |
| `MaintenanceSettings` | Rate limiting en beveiligingsregels op betaalpagina's. |

## Samenvatting van de sectie
- MHM Rentiva beheert geen betaalgateways; het gebruikt **WooCommerce** als motor.
- `PaymentSettings` geeft de instellingen en de verbindingsstatus van deze brug visueel weer.
- Gateway-specifieke instellingen (iyzico, Stripe, enz.) worden altijd via WC geconfigureerd.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina volledig herschreven om de WooCommerce-delegatiestrategie weer te geven. |
