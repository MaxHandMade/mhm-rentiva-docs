---
id: payout-csv-exporter
title: "Payout CSV Exporter (rapportage)"
sidebar_label: "Payout CSV Exporter"
sidebar_position: 13
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina documenteert een mogelijkheid van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de technische werking en de regels voor gegevensbeveiliging van het `PayoutCsvExporter`-component, waarmee je financiële uitbetalingsrecords in bulk kunt exporteren.
:::

# 📊 Payout CSV Exporter

`PayoutCsvExporter` is een hulpklasse die beheerders gebruiken om de uitbetalingsgeschiedenis te controleren of bulkgegevens op te halen voor bankkoppelingen. De gegevens worden rechtstreeks naar de browser gestreamd zonder ze in het geheugen te laden, wat zorgt voor hoge prestaties.

---

## 🛠️ Technische werking

### 1. Toegang en beveiliging
De export wordt uitgevoerd via een standaard WordPress-`admin_post`-hook:
- **Endpoint:** `/wp-admin/admin-post.php?action=mhmrentiva_export_payouts`
- **Controle van rechten:** Alleen gebruikers met de `manage_options`-rechten (Beheerder) hebben hier toegang toe.
- **Nonce-verificatie:** De geldigheid van het verzoek wordt gecontroleerd via een **WP Nonce** met de sleutel `mhmrentiva_export_payouts`.

### 2. Gegevensformaat (Excel-compatibiliteit)
Het systeem gebruikt **UTF-8 met BOM (Byte Order Mark)** zodat CSV-bestanden correct openen in Excel:
- **BOM:** De tekenreeks `\xEF\xBB\xBF` wordt aan het begin van het bestand toegevoegd.
- **Scheidingsteken:** Een standaard komma (`,`) wordt als scheidingsteken gebruikt.
- **Formule-escape:** Elke cel doorloopt dezelfde regel als de andere Pro-exports (`CsvCell`). Een cel die begint met `=`, `+`, `-` of `@` (ook na onzichtbare tekens, of na een `;`, `,`, tab, `|` of regeleinde binnen de cel) krijgt een `'` ervoor, zodat een spreadsheet de cel als tekst opent. Namen van aanbieders zijn het soort waarde dat hiermee wordt beschermd.

---

## 📋 Kolomstructuur van de CSV (mapping)

De kolommen in het geëxporteerde bestand en hun bronnen zijn als volgt:

| Kolomnaam | Gegevensbron | Beschrijving |
| :--- | :--- | :--- |
| `Payout ID` | `Post ID` | Unieke identificatie die door het systeem is toegekend. |
| `Vendor Name` | `WP_User` weergavenaam | Volledige naam van de aanbieder die wordt uitbetaald. |
| `Amount` | `_mhmrentiva_payout_amount` | Uitbetalingsbedrag (decimaal formaat). |
| `Currency` | WC-valuta | Basisvaluta van WooCommerce. |
| `CPT Status` | `post_status` | Status aan de WordPress-kant (In afwachting, Goedgekeurd, enz.). |
| `Processor Status`| `_mhmrentiva_payout_status` | Statuscode die door de betalingsverwerker is teruggegeven (n.v.t. indien in afwachting). |
| `Requested At` | `post_date_gmt` | UTC-tijdstempel van het verzoek. |

---

## 🔒 Beveiligingsprotocollen

### Maskering van PII (persoonsgegevens)
Omdat CSV-exports bedoeld zijn voor financiële controle, wordt gevoelige informatie van aanbieders (IBAN, btw-/fiscaal nummer) standaard niet in deze export opgenomen. Deze gegevens zijn alleen toegankelijk via de versleutelde meta-laag binnen het uitbetalingsrecord.

### Logging
Elke export wordt vastgelegd in de tabel `mhmrentiva_payout_audit` met de actie "export_triggered". Wie gegevens heeft gedownload, en wanneer, is te traceren in het forensische systeem.

---

## 💡 Notities voor ontwikkelaars

Gebruik de volgende methode aan de PHP-kant om de exportlink dynamisch te genereren:

```php
// Get a secure (Nonce-protected) Export URL
$export_url = \MHMRentiva\Admin\PostTypes\Payouts\PayoutCsvExporter::get_export_url();
```

## Samenvatting van de sectie
- `PayoutCsvExporter` gebruikt de **streaming**-methode voor grote hoeveelheden gegevens.
- De hele bewerking is beveiligd met **nonce**- en **rechten**controles.
- Exports zijn in **Excel-klaar (UTF-8 BOM)**-formaat.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Formule-escape in elke cel gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met de streaminglogica en de Excel-BOM-structuur in PayoutCsvExporter. |
