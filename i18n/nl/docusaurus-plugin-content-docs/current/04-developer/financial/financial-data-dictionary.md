---
id: financial-data-dictionary
title: "Financieel gegevenswoordenboek"
sidebar_label: "Financieel gegevenswoordenboek"
sidebar_position: 6
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een mogelijkheid van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina is de standaard referentiedocumentatie voor alle sleutelwoorden, databasevelden en technische definities die in de financiële module van MHM Rentiva worden gebruikt.
:::

# 📖 Financieel gegevenswoordenboek

Financiële gegevens in het MHM Rentiva-ecosysteem worden opgeslagen in drie hoofdlagen: **Globale instellingen (Options)**, **Gebruikersinformatie (User Meta)** en **Transactiegegevens (Payout/Booking Meta)**.

## ⚙️ Globale instellingen (Options)
Systeembrede financiële configuraties die in de tabel `wp_options` worden opgeslagen:

| Sleutel | Type | Beschrijving |
| :--- | :--- | :--- |
| `mhmrentiva_min_payout_amount` | `float` | Minimumsaldo dat een aanbieder moet hebben om een uitbetaling aan te vragen. |
| `mhmrentiva_global_payout_freeze` | `bool` | Noodschakelaar die alle uitbetalingen systeembreed stopzet. |
| `mhmrentiva_payout_webhook_secret`| `string` | Met HMAC ondertekende geheime sleutel die voor uitbetalingsmeldingen wordt gebruikt. |
| `mhmrentiva_commission_tiers` | `json` | Drempelwaarden die de kortingspercentages op basis van het verkoopvolume bepalen. |

---

## 👤 Financiële gegevens van aanbieders (User Meta)
Gegevens die per aanbieder in de tabel `wp_usermeta` worden opgeslagen:

| Sleutel | Type | Beschrijving |
| :--- | :--- | :--- |
| `_mhmrentiva_vendor_commission_rate` | `float` | Vast commissiepercentage dat specifiek voor deze aanbieder is ingesteld (Override). |
| `_mhmrentiva_vendor_payout_freeze` | `bool` | Blokkeringsstatus die alleen deze aanbieder verhindert uitbetalingen te ontvangen. |
| `_mhmrentiva_vendor_tier_id` | `string` | Het prestatieniveau waartoe de aanbieder momenteel behoort. |

---

## 💰 Uitbetalingsgegevens (Post Meta)
Metadata die onder het berichttype `mhmrentiva_payout` worden opgeslagen:

| Sleutel | Type | Beschrijving |
| :--- | :--- | :--- |
| `_mhmrentiva_payout_amount` | `float` | Aangevraagd of uitbetaald nettobedrag. |
| `_mhmrentiva_payout_status` | `string` | Status: `pending`, `processing`, `completed`, `rejected`. |
| `_mhmrentiva_payout_external_ref` | `string` | Referentienummer van de bank of de betaalgateway (Stripe enz.). |
| `_mhmrentiva_payout_rejection_reason` | `string` | Toelichting die bij afgewezen aanvragen wordt ingevoerd. |

---

## 🔑 Rechten (Capabilities)
WordPress-rechten die nodig zijn om financiële handelingen te beheren:

- **`mhmrentiva_approve_payout`**: Recht om uitbetalingsaanvragen goed te keuren.
- **`mhmrentiva_freeze_payout`**: Recht om uitbetalingen te bevriezen/blokkeren.
- **`mhmrentiva_view_financial_audit`**: Recht om auditlogs en Ledger-details te bekijken.

---

## 🔄 Overzicht van gegevensrelaties

```mermaid
graph LR
    U[User Meta] -- overrides --> P[Policy]
    O[Options] -- defines --> P
    P -- resolves --> C[Commission]
    C -- records --> L[Ledger]
    L -- sums to --> PM[Payout Meta]
```

## Samenvatting van de sectie
- Alle financiële sleutels worden opgeslagen met het voorvoegsel `_mhmrentiva_` (privé-meta).
- Kritieke handelingen (bijv. `payout_status`) kunnen alleen worden gewijzigd door gebruikers met de juiste rechten (Capabilities).
- Zie de pagina [Ledger-model](./financial-ledger-model) voor de velden in de Ledger-tabel.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt naar de huidige Meta- en Option-sleutels van de plugin. |
