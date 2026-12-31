---
id: payout-list-table
title: "Uitbetalingslijsttabel (beheer-UI)"
sidebar_label: "Uitbetalingslijsttabel"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina documenteert een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Dit document beschrijft de technische mogelijkheden en de operationele werking van de klasse `PayoutListTable`, die het scherm "Uitbetalingsaanvragen" in het beheerpaneel beheert.
:::

# 🧾 Uitbetalingslijsttabel

`PayoutListTable` is het belangrijkste UI-onderdeel aan de beheerkant van de financiële governancelaag van MHM Rentiva. Het is gebouwd op de klasse `WP_List_Table` en presenteert complexe financiële gegevens in een leesbaar formaat waarmee je direct aan de slag kunt.

---

## 🏗️ Kernverantwoordelijkheden

1.  **Analyseweergave:** Realtime weergave van saldi van aanbieders en aangevraagde uitbetalingsbedragen.
2.  **Veilig filteren:** Alleen uitbetalingsaanvragen met een geldige status worden weergegeven.
3.  **Transactiebeheer:** Bulkgoedkeuring en integratie van CSV-export.

---

## 📊 Kolomstructuur en gegevensbronnen

Elke kolom in de tabel wordt gevoed vanuit verschillende lagen van de database:

| Kolom | Gegevensbron | Beschrijving |
| :--- | :--- | :--- |
| **Aanbieder** | `WP_User` | Weergavenaam en ID van de aanbieder die het verzoek heeft ingediend. |
| **Bedrag** | `post_meta` | Aangevraagd uitbetalingsbedrag (opgemaakt met `wc_price`). |
| **Saldo** | `Ledger` | Huidig beschikbaar saldo van de aanbieder in de Ledger-tabel. |
| **Status** | `post_status` | Status van het verzoek (In afwachting, Goedgekeurd, Afgewezen). |
| **Aangevraagd**| `post_date` | Datum waarop het verzoek is aangemaakt (met GMT-normalisatie). |

---

## ⚡ Bulkacties

### Bulkgoedkeuring
Beheerders kunnen meerdere verzoeken selecteren en het centrale goedkeuringsmechanisme activeren:
- **Methode:** `process_bulk_approve()`
- **Hoe het werkt:** Roept `GovernanceService::process_approval` aan voor elke geselecteerde ID.
- **Idempotentie:** Alleen verzoeken met status `pending` worden verwerkt; verzoeken die al zijn goedgekeurd worden overgeslagen (bescherming tegen dubbele afschrijving).

---

## 🔄 Status- en kleurcodes

De tabel geeft transactiestatussen weer met dynamische kleuren:
- 🟡 **In afwachting:** Wacht op goedkeuring.
- 🔵 **Goedgekeurd:** Goedgekeurd (betaalopdracht uitgegeven).
- 🟢 **Bevestigd:** Afgerond (voltooid aan de kant van de bank/betaalverwerker).
- 🔴 **Afgewezen / Mislukt:** Afgewezen of er is een fout opgetreden.

## 🛡️ Beveiliging en autorisatie

- **Capability:** De capability `mhmrentiva_approve_payout` is vereist om bulkacties uit te voeren.
- **Nonce:** Alle bulkacties doorlopen de standaard WP-beveiliging.
- **Idempotentiebewaking:** Binnen `PayoutListTable` wordt vóór elke bewerking een `post_status`-controle uitgevoerd om dubbele verwerking op codeniveau te voorkomen.

## Samenvatting van de sectie
- `PayoutListTable` is een interne beheertool die het financiële grootboek weergeeft.
- Gegevens worden op hybride wijze opgehaald uit `Ledger` en `post_meta`.
- Bulkgoedkeuring doorloopt het **GovernanceService**-filter.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Klasse PayoutListTable bijgewerkt met bulkgoedkeuring en ledger-integratie. |
