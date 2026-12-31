---
id: transfer-settings
title: "Transferinstellingen (globale configuratie)"
sidebar_label: "Transferinstellingen"
sidebar_position: 8
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een mogelijkheid van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de klasse `TransferSettings`, die het globale gedrag van de transfermodule bepaalt (betaalregels, aanbetalingspercentages, aangepaste locatietypes en regels voor ophalen op de luchthaven).
:::

# ⚙️ Transferinstellingen

`TransferSettings` is de centrale klasse die de financiële en structurele regels voor transferactiviteiten bepaalt. Ze is volledig geïntegreerd in de moderne `SettingsHelper`- en `SettingsCore`-architectuur van MHM Rentiva.

---

## 🏗️ Instellingsgroepen en velden

De klasse beheert de volgende instellingen in het beheerpaneel onder de ID `mhmrentiva_transfer_section`:

### 1. Betaalgedrag (betaaltype)
Bepaalt het betaalmodel dat de klant gebruikt bij het maken van een transferboeking:
- **Volledige betaling vereist:** Het volledige bedrag wordt geïnd op het moment van boeken.
- **Aanbetaling (percentage):** Alleen een opgegeven percentage (aanbetaling) wordt geïnd. Een voertuig met een eigen aanbetalingspercentage gebruikt in plaats daarvan dat percentage.

### 2. Aanbetalingspercentage
Het percentage dat wordt toegepast wanneer het betaalmodel is ingesteld op "Percentage".
- **Standaard:** 20%
- **Bereik:** 1% – 100% (typeveilige `number_field`-validatie).

### 3. Aangepaste locatietypes
Handmatig ingevoerde types om aan operationele behoeften te voldoen, naast de standaard locatietypes (Luchthaven, Hotel, enz.).
- **Formaat:** Ingevoerd via een `textarea_field`, één categorie per regel.
- **Voorbeeld:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Ophalen op de luchthaven
Een tweede sectie, `mhmrentiva_transfer_airport_section`, bevat de regels voor transfers die beginnen op een locatie van het type `airport`. Een aangepast type met de naam "Airport" telt niet mee; alleen de ingebouwde sleutel telt.
- `mhmrentiva_transfer_free_wait_min`: gratis wachtminuten na de landingstijd. Standaard 60, begrensd tot 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: een bedrag per 15 minuten in de valuta van de site, ter informatie getoond en aan de chauffeur betaald. Standaard leeg. Het wordt gelezen met `CurrencyHelper::to_amount()` (dus "12,5" is 12.5), en een waarde die niet boven 0 ligt of boven 100000 ligt, wordt leeg opgeslagen.
- `mhmrentiva_transfer_ask_flight`: of het optionele veld voor het vluchtnummer wordt getoond. Standaard aan.

`WaitPolicy::current()` leest deze live. `WaitPolicy::for_booking( $id )` geeft de waarden terug waarmee een boeking is aangemaakt (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), zodat een latere wijziging van de instellingen niet herschrijft wat een bestaande klant te zien kreeg.

---

## 🛠️ Technische integratie

### Registratie
Instellingsvelden worden typeveilig geregistreerd via `SettingsHelper`:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Accessors
Er zijn statische methoden beschikbaar om deze instellingen veilig te benaderen vanuit andere delen van de code:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` en `WaitPolicy::ask_flight()` voor de luchthavenwaarden

---

## 🛡️ Validatieregels

- **Opschoning:** Tekenreekswaarden worden gefilterd via `sanitize_text_field`; textarea-waarden via `sanitize_textarea_field`.
- **Validatie:** Numerieke velden worden via `absint` omgezet naar gehele getallen en mogen de opgegeven min./max.-waarden niet overschrijden.

## Samenvatting van de sectie
- Alle globale regels voor de transfermodule worden door deze klasse beheerd.
- De instellingen worden gepresenteerd als een geïntegreerde sectie op de algemene instellingenpagina van MHM Rentiva.
- Naar de betaalregels wordt rechtstreeks verwezen door `TransferBookingHandler`.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Instellingen voor ophalen op de luchthaven toegevoegd; bereik van het aanbetalingspercentage gecorrigeerd naar 1–100. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Klasse TransferSettings bijgewerkt om betaalmodellen en locatietypes weer te geven. |
