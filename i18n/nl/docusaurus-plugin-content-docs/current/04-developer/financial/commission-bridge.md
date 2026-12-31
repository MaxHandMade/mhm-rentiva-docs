---
id: commission-bridge
title: "WooCommerce Commission Bridge"
sidebar_label: "Commission Bridge"
sidebar_position: 3
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft hoe de component `CommissionBridge` de gegevensstroom tussen WooCommerce-bestellingen en de financiële kern van MHM Rentiva (Ledger) beheert.
:::

# 🌉 WooCommerce Commission Bridge

`CommissionBridge` fungeert als vertaler tussen de e-commercelaag (WooCommerce) en de financiële registratielaag (Ledger). Hij luistert naar bestelgebeurtenissen en zet deze om in financiële Ledger-boekingen.

## 🚀 Triggergebeurtenissen (hooks)

De bridge werkt door de volgende kritieke WooCommerce-gebeurtenissen te monitoren:

- **`woocommerce_payment_complete`**: Wordt geactiveerd wanneer de betaling succesvol is afgerond.
- **`woocommerce_order_status_processing`**: Wordt geactiveerd wanneer een bestelling naar In behandeling gaat. De commissie wordt hier geboekt, zodra het geld binnen is.
- **`woocommerce_order_status_completed`**: Wordt geactiveerd wanneer een bestelling als afgerond wordt gemarkeerd, handmatig of automatisch.
- **`woocommerce_order_status_changed`**: Wordt gebruikt om een tegoed vast te houden wanneer een betaalde bestelling niet langer betaald is.
- **`woocommerce_order_refunded`**: Wordt gebruikt om een tegenboeking (Reverse Entry) aan te maken bij terugbetalingen.

### Wanneer de commissie wordt geboekt

Er wordt een tegoed geboekt voor **elke betaalde bestelling** van een boeking op een voertuig van een aanbieder (aanbetaling, restbedrag, prijswijziging), elk met een eigen UUID, wanneer de bestelling In behandeling, Afgerond of Terugbetaald is. Betaalmethoden die in het filter `mhmrentiva_pro_unpaid_processing_methods` staan (standaard `array( 'cod' )`, rembours) bereiken In behandeling voordat het geld is ontvangen, dus hun commissie wordt pas geboekt wanneer de bestelling **Afgerond** is.

### Vastgehouden tegoeden

Als een betaalde bestelling naar `cancelled`, `on-hold`, `pending` of `failed` gaat zonder volledige terugbetaling, wordt er geen tegenboeking geschreven. De ledgerstatus van het tegoed wordt `held`; dit wordt door geen enkel saldo, openstaand bedrag, verdiensten-totaal of uitbetaling meegeteld, en de verrekeningstaak slaat het over. Een beheerdersmelding (**Commissie vrijgeven**, **Bestelling terugbetalen**, **Bestelling openen**) beslist erover; een volledige terugbetaling via WooCommerce heft het vasthouden op zodra de terugbetalingsregels het tegoed tenietdoen. Een bestelling die een online betaalde boeking samen met andere artikelen bevat, kan niet worden toegewezen: er wordt geen tegoed geboekt en de melding biedt **Afsluiten zonder commissie** aan.

---

## 🔄 Financiële verwerkingsstroom

Wanneer een bestelling is betaald, volgt het systeem deze stappen:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Belangrijkste functies en logica

### 1. Idempotentie (voorkomen van dubbele boekingen)
Voor elke boeking wordt een unieke **UUID** in het formaat `pay_cmp_{order_id}_{booking_id}` gegenereerd. Zelfs als WooCommerce dezelfde gebeurtenis meerdere keren activeert, voorkomt de klasse `Ledger` dankzij deze UUID dubbele boekingen.

### 2. Afhandeling van terugbetalingen en tegenboekingen
Wanneer een bestelling wordt terugbetaald (`on_order_refunded`), verwijdert het systeem de bestaande boeking niet, maar maakt het een nieuwe **terugbetalingsboeking** met tegengestelde waarden (`-` saldo). Dit is nodig voor de integriteit van het financiële audittrail.

### 3. Synchronisatie van statistieken
Zodra een financiële boeking naar de Ledger is geschreven, wordt `MetricCacheManager` geactiveerd, zodat de prestatiegrafieken per aanbieder en per voertuig direct worden bijgewerkt.

---

## 📋 Gegevenstoewijzing

| WooCommerce-veld | Ledger-veld | Beschrijving |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Geeft aan dat de bron een WC-bestelling is. |
| `order_total` | `gross_amount` | Totaalbedrag inclusief belasting. |
| `currency` | `currency` | Valuta van de bestelling. |
| `_mhmrentiva_booking_id` | `reference_id` | Boekingsreferentie van MHM Rentiva. |

## Samenvatting van deze sectie
- `CommissionBridge` zet WooCommerce-gebeurtenissen om in financiële Transaction-structuren.
- **Tegenboekingslogica** voorkomt het verwijderen van gegevens.
- Het gebruik van **UUID** zorgt voor consistente gegevens (idempotentie).

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Commissie geboekt bij In behandeling voor elke betaalde bestelling; vastgehouden tegoeden. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met terugbetalingslogica en details over idempotentie. |
