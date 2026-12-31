---
id: payouts-ledger
title: "Uitbetalingen en grootboek"
sidebar_label: "Uitbetalingen en grootboek"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
MHM Rentiva gebruikt een financiële engine genaamd "Model B" — onveranderlijk en altijd controleerbaar. Dit document legt uit hoe de verdiensten van aanbieders worden berekend en hoe uitbetalingsprocessen atomair worden beheerd.
:::

# 💳 Financiële engine en uitbetalingscyclus

Het systeem berekent het saldo van aanbieders met een grootboek waaraan alleen regels worden toegevoegd, in plaats van met een dynamisch saldoveld.

---

## 🏗️ 1. Grootboekstructuur van Model B

Het grootboek is de enige bron van waarheid voor alle financiële gegevens in het systeem.

### Principe van onveranderlijkheid
- **Bijwerken/verwijderen verboden:** geen enkele grootboekregel kan worden bijgewerkt of verwijderd.
- **Correctieboekingen:** een foutieve transactie kan alleen worden gecorrigeerd met een tegenboeking.
- **SaaS-isolatie:** elke boeking is gekoppeld aan een `tenant_id`.

### Soorten boekingen
| Type | Richting | Beschrijving |
|---|---|---|
| `commission_credit` | `+` | Verdiensten uit één betaalde bestelling van een boeking, geschreven wanneer de bestelling de status Verwerken heeft (rembours: Voltooid). |
| `payout_debit` | `−` | Saldoverlaging door een goedgekeurde uitbetalingsaanvraag. |
| `refund` | `−` | Terugbetaling van een geannuleerde boeking. |

### Wie wordt gecrediteerd en hoe terugbetalingen werken

- **De eigenaar van het voertuig krijgt de creditering.** De commissiecreditering wordt geschreven naar de aanbieder die eigenaar is van het gehuurde voertuig, ongeacht wie de boeking heeft aangemaakt (een klant bij het afrekenen of een beheerder die deze handmatig invoert). Het bedrag **In afwachting (vrijgave)** en **Boekingen, afgelopen 30 dagen** in het aanbiederspaneel tellen de boekingen van de voertuigen van die aanbieder.
- **Je eigen vloot schrijft geen regel.** Een voertuig dat van de site is in plaats van van een aanbieder, levert geen grootboekregel op.
- **Een terugbetaling draait de bijbehorende creditering terug.** Een terugbetaling wordt afgetrokken van de aanbieder wiens creditering zij terugdraait, tegen het commissiepercentage van die creditering, ook als het voertuig later van eigenaar is gewisseld.
- **Geen creditering, geen debitering.** Een terugbetaling op een bestelling die nooit is betaald (bijvoorbeeld een bankoverschrijving die werd terugbetaald terwijl deze nog in verwerking was) schrijft niets en de aanbieder wordt niet gedebiteerd. Als de bestelling later wordt betaald, worden de creditering en de terugbetaling samen geschreven, tegen het commissiepercentage van de creditering; een bestelling per bankoverschrijving die volledig wordt terugbetaald voordat ze is betaald, laat niets achter op de rekening van de aanbieder.
- **De profielbadge van de aanbieder** wordt bijgewerkt wanneer een huur is voltooid.
- **Licentie verlopen:** zolang Pro actief is, blijft het grootboek geschreven worden, ook wanneer de licentie is verlopen of wordt verlengd. Uitbetalingen wachten op de licentie.

### Status van crediteringen

| Status | Betekenis |
|---|---|
| `pending` | Net geschreven. Wordt in het aanbiederspaneel getoond als **In afwachting (vrijgave)**; nog niet uitbetaalbaar. |
| `cleared` | Een taak die elk uur draait, geeft een creditering 7 dagen na het schrijven vrij. Alleen vrijgegeven crediteringen tellen mee in het **Beschikbaar saldo**. |
| `held` | De bestelling is niet langer betaald zonder volledige terugbetaling (een rembours-bestelling die van Voltooid terug naar Verwerken is gezet, telt als niet betaald). Geen enkel saldo, openstaand bedrag, verdiensten­totaal of uitbetaling telt deze mee; het aanbiederspaneel toont **In de wacht**. Je geeft de creditering vrij, of je betaalt de bestelling terug in WooCommerce (een volledige terugbetaling geeft haar vanzelf vrij). |

Zie [Aanbiedersbeheer](/docs/vendor/vendor-management#commission-and-the-remainder) voor wanneer een creditering wordt geschreven en hoe de melding werkt.

:::info Gewijzigd in Pro 6.5.0
Vóór 6.5.0 kon de commissie worden gecrediteerd aan de klant die de boeking maakte, en kon een terugbetaling op een eigen voertuig van de site de klant debiteren. Regels die vóór de update zijn geschreven, worden niet gecorrigeerd.
:::

In het aanbiederspaneel toont elke grootboekregel zijn status met een vertaalde naam en kleur, niet met het onbewerkte Engelse woord: een vastgehouden regel toont **In de wacht** (sinds Pro 6.8.1).

---

## ⚛️ 2. Atomair uitbetalingsproces (`AtomicPayoutService`)

Goedkeuringen van uitbetalingen vinden plaats binnen een **transactie** op databaseniveau. Zo wordt het hele proces teruggedraaid als een stap mislukt.

### Processtappen:
1. **Voorafgaande controle:** verificatie van saldo en status (buiten de transactie).
2. **START TRANSACTION:** DB-vergrendeling gestart.
3. **Gelijktijdigheidsbewaking:** `post_status` wordt opnieuw uit de DB gelezen (voorkomen van race conditions).
4. **Grootboek schrijven:** boeking `payout_pending_debit` wordt aangemaakt.
5. **CPT bijwerken:** de uitbetalingspost krijgt de status `publish`.
6. **COMMIT:** alle bewerkingen worden bij succes vastgelegd.

---

## 🛡️ 3. Beschermingslagen tegen dubbele uitgaven

Er zijn vier beschermingslagen tegen het risico op dubbele uitgaven:

| Laag | Mechanisme | Niveau |
|---|---|---|
| **L1: Applicatie** | Controle van `vendor_has_pending_payout()`. | PHP / AJAX |
| **L2: Saldo** | Validatie van `Ledger::get_balance() >= amount`. | Domeinlogica |
| **L3: Transactie** | InnoDB-rijvergrendeling en bewaking van gelijktijdige status. | Database |
| **L4: Idempotentie** | Unieke UUID in `payout_{id}`-formaat. | Unieke DB-sleutel |

---

## ⚙️ 4. Technische API-referentie

### Saldo opvragen
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Een uitbetalingsaanvraag aanmaken
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Meldingen en hooks

| Hook | Trigger | Ontvanger |
|---|---|---|
| `mhmrentiva_payout_approved` | Wanneer een uitbetaling atomair is goedgekeurd. | Aanbieder |
| `mhmrentiva_payout_rejected` | Wanneer een uitbetaling door de beheerder is afgewezen. | Aanbieder |

## Samenvatting van de sectie
- De grootboektabel gebruikt een `APPEND-ONLY`-architectuur.
- `AtomicPayoutService` garandeert databaseconsistentie via transacties.
- Het voorkomen van dubbele uitgaven (idempotentie) wordt afgedwongen op UUID-niveau.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | Het aanbiedersgrootboek toont elke status met de vertaalde naam; een vastgehouden regel toont **In de wacht**. |
| 03.12.2026 | Pro 6.7.2 | Grootboek wordt geschreven terwijl de licentie is verlopen; rembours die terug naar Verwerken is gezet, wordt vastgehouden. |
| 01.12.2026 | Pro 6.7.0 | Creditering per betaalde bestelling bij Verwerken geschreven; de status `held` gedocumenteerd. |
| 18.11.2026 | Pro 6.5.0 | Gedocumenteerd: commissie gecrediteerd aan de eigenaar van het voertuig, terugbetalingen tegen de oorspronkelijke creditering, geen regel voor de eigen vloot van de site. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over de Model B-engine, atomaire transacties en SaaS-isolatie toegevoegd. |
