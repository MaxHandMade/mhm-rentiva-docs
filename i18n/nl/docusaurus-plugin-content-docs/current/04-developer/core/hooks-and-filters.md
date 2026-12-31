---
id: hooks-and-filters
title: "Hooks en filters"
sidebar_label: "Hooks en filters"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina somt de uitbreidingspunten van MHM Rentiva (Lite) op die ontwikkelaars van add-ons en thema's gebruiken op de schermen voor klanten, in e-mails en in het proces van de resterende betaling. Ze zijn beschikbaar vanaf 6.5.0; de hooks voor boekingsdocumenten, bewaring en betaling die hieronder met "Sinds 6.6.0" zijn gemarkeerd, zijn nieuw in MHM Rentiva 6.6.0.
:::

---

## 🧩 Actions

### `mhmrentiva_vehicle_booking_box_after`

Wordt uitgevoerd aan het einde van het boekingsvak op de voertuigpagina, onder de garanties.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Toon je eigen blok (bijvoorbeeld een link "Vraag het de eigenaar"). `$vehicle_id` is de post-ID van het voertuig.

### `mhmrentiva_booking_detail_notice`

Wordt uitgevoerd boven het voertuiggedeelte van de boekingsdetails in Mijn account. Een listener toont één compleet meldingsblok (met eigen wrapper en markup), of niets. De uitvoer wordt eerst verzameld en de melding krijgt alleen een eigen rij als er iets is getoond, zodat een pagina waaraan niemand iets toevoegt haar lay-out behoudt.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Wat wordt getoond, wordt gefilterd met `wp_kses()` op basis van de lijst die het filter `mhmrentiva_booking_detail_notice_allowed_html` hieronder teruggeeft.

### `mhmrentiva_booking_detail_rows`

Wordt uitgevoerd na de rijen voor ophalen en inleveren van de boekingsdetails, binnen de lijst met rijen. Een listener toont complete rijen.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Sinds 6.6.0. Wordt uitgevoerd nadat een juridisch document (een huurovereenkomst, een overdrachts- of inleverrapport) op een boeking is verzegeld.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` is de verzegelde envelop.

### `mhmrentiva_agreement_frozen`

Sinds 6.6.0. Wordt uitgevoerd nadat de overeenkomst die de huurder heeft geaccepteerd op een boeking is verzegeld.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` is de verzegelde `rental_agreement`-envelop.

### `mhmrentiva_handover_sealed`

Sinds 6.6.0. Wordt uitgevoerd nadat een overdrachts- of inleverrapport is verzegeld, voordat het aan de huurder wordt gegeven.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` is `'handover_pickup'` of `'handover_return'`; `$doc` is de verzegelde envelop.

### `mhmrentiva_handover_delivered`

Sinds 6.6.0. Wordt uitgevoerd nadat een aflevering van een overdrachts- of inleverrapport is vastgelegd.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` is de aflevering: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` en `handed_by`.

### `mhmrentiva_setup_finished`

Wordt uitgevoerd na **Setup afronden** in de setupwizard, voordat de browser naar het dashboard wordt gestuurd. Sinds 6.8.0. Geen argumenten.

### `mhmrentiva_setup_skipped`

Wordt uitgevoerd na **Wizard overslaan**, voordat de browser naar het dashboard wordt gestuurd. Sinds 6.8.0. Geen argumenten.

---

## 🎚️ Filters

### Mijn account

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Menuslug => aantal. Een aantal van 0 toont niets. | Terwijl het menu Mijn account aan de front-end wordt opgebouwd. Lite telt zelf de komende boekingen en favorieten; gebruik dit om een aantal toe te voegen aan een item dat je extensie registreert, bijvoorbeeld "Berichten (3)". |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Endpoint-slugs en shortcode-tags. | Wanneer MHM Rentiva bepaalt welke stylesheets een scherm van Mijn account nodig heeft. Noem de schermen die je extensie opbouwt met de vernieuwde accountlaag van MHM Rentiva, zodat ze de nieuwe stijlen krijgen in plaats van de oude. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, in `wp_kses()`-vorm. | Wanneer de uitvoer van `mhmrentiva_booking_detail_notice` wordt opgeschoond. Geef de tags en attributen terug die je melding nodig heeft. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, standaard `5242880` (5 MB). | Wanneer een klant een betaalbewijs van een bankoverschrijving uploadt. De limiet komt nooit boven de eigen uploadlimiet van WordPress uit. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Een Unix-timestamp. | Wanneer een inleverdatum aan de klant wordt getoond: in Mijn account, het afdrukbare overzicht en de boekingse-mails. De kalender en de beschikbaarheid houden het eigen einde van de boeking aan. |

`mhmrentiva_booking_shown_end` mag het einde vervangen, niet verbergen: alles behalve een positief geheel getal behoudt het eigen einde van de boeking. De boekingsdetails en de e-mails geven de `_mhmrentiva_end_ts` van de boeking door; de tijdlijn geeft de inleverdatum en -tijd door die ze uit de inlevergegevens leest. Als je het einde verschuift, geef dan je eigen tijdstip terug, geen verschuiving ten opzichte van `$end_ts`, zodat elk scherm hetzelfde moment toont.

### Antwoordlinks

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, standaard `false`. | Bij een verzoek dat de queryvariabele `mhmrentiva_answer` bevat (een antwoordlink zonder inloggen die een add-on verstuurt). Geef `true` terug zodra je add-on het verzoek heeft beantwoord. |

Als niets zo'n link beantwoordt (de add-on is uitgeschakeld, de licentie is verlopen), krijgt de bezoeker één eenvoudige zin, "Deze link is niet meer geldig.", met HTTP-status 410 en `Referrer-Policy: no-referrer`, in plaats van de voorpagina van de site.

### E-mails

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Standaard: de tags en attributen van `wp_kses_allowed_html( 'post' )`. | Wanneer de inhoud van een e-mailsjabloon wordt opgeschoond voordat deze in de lay-out wordt geplaatst. |

E-mailsjablonen zijn opgebouwd uit vakken (`div`), links in knopstijl en kleine lettertjes, die `class` en `style` nodig hebben. De standaardlijst behoudt deze; scripts, event-handlers en scriptadressen worden verwijderd en stijlwaarden gaan door het safe-CSS-filter van core. Een callback geeft markup voor de e-mailinhoud terug: voeg nooit `script`-tags of event-handler-attributen toe.

### Resterende betaling

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` of `'online'`), `int $vehicle_id`. | Wanneer MHM Rentiva het beleid voor de resterende betaling van een voertuig nodig heeft voor een nieuwe boeking. De standaardwaarde is de instelling **Resterende betaling**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` of `'vendor'`, standaard `'site'`), `int $vehicle_id`. | Wanneer MHM Rentiva moet weten wie een voertuig verhuurt. Een betaalde boeking blijft aan haar kant, zodat ze niet naar een voertuig aan de andere kant kan worden verplaatst. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (standaard `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Wanneer een beheerder een boeking waaraan geld is verbonden (geïnd, of een bestelling onderweg) naar een ander voertuig aan dezelfde kant verplaatst. Geef een bericht terug om de verplaatsing te weigeren: het voertuig blijft, de rest van de Update wordt opgeslagen en het bericht wordt getoond. MHM Rentiva Pro gebruikt dit om een betaalde boeking bij haar aanbieder te houden. |

Een boeking legt het beleid vast waaronder ze is aangemaakt, zodat een latere wijziging van de instelling (of van deze filters) een bestaande boeking nooit anders interpreteert. MHM Rentiva Pro gebruikt beide filters: het voertuig van een aanbieder int het restbedrag online en staat aan de kant van de aanbieder.

### Commissie van aanbieders (MHM Rentiva Pro)

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (standaard `['cod']`), `WC_Order $order`. | Wanneer Pro bepaalt of een bestelling met status **In behandeling** betaald is. Voor deze betaalmethoden betekent In behandeling dat het geld nog niet is ontvangen: de commissie wordt geboekt bij **Afgerond**, en een bestelling die van Afgerond terug naar In behandeling gaat, houdt haar commissie vast. |

### Boekingsvergrendeling

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (standaard 10), `int $booking_id`. | Voordat een beslissing over een boeking wacht op de vergrendeling van de boeking (een annulering, een terugbetaling of de afrekening van een resterende betaling). De waarde wordt tussen 1 en 50 seconden gehouden. |

Als de vergrendeling niet op tijd kan worden verkregen, wordt de boeking als bezet gemeld.

### Prijzen en huurdagen

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Sinds 6.7.0. | Wanneer de regel voor één dag uit de prijskalender wordt gekozen. Zie [Prijskalender](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Sinds 6.7.0. | Wanneer het minimum aantal huurdagen wordt gecontroleerd, bij elk boekingspad. Nooit lager dan 1. |

### Voertuigkaarten

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Standaard leeg. | Terwijl een kaart van een huurvoertuig wordt opgebouwd, in beide kaartsjablonen. De markup wordt onder de titel van het voertuig getoond nadat deze door `wp_kses_post()` is gegaan. |

### Bedrijfsgegevens en landprofielen

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Sinds 6.6.0. Sleutels: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (array), `source`, `warnings` (string[]). | Wanneer de bedrijfsgegevens in de documenten van een boeking worden gelezen, voordat een document wordt verzegeld. Een `source` anders dan `'site'` geeft het blok de kop "Bemiddelingsplatform"; `extra['vendor_note']` (platte tekst) wordt getoond als de gegevens van de eigenaar van het voertuig. MHM Rentiva Pro gebruikt dit voor het voertuig van een aanbieder. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, met de `id()` van het profiel als sleutel. Sinds 6.6.0. | Wanneer de beschikbare landprofielen worden verzameld. Een item dat geen `CountryProfile` is, of onder een andere sleutel staat dan zijn eigen `id()`, wordt weggelaten. De keuzelijst **Landprofiel** wordt alleen getoond als er een profiel is geregistreerd. |

Een `CountryProfile` implementeert `id()`, `label()`, `recommended()`, `fields()` en `register()`.

### Boekingsdocumenten en -rapporten

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` of `'print'`). Sinds 6.6.0. | Wanneer de HTML van een document wordt opgebouwd. Het resultaat gaat door `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, documenttype => naam. Sinds 6.6.0. | Wanneer de naam van een documenttype nodig is. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Sinds 6.6.0. | Wanneer een document in de export van persoonsgegevens wordt opgenomen. `$payload` is de payload van het document zonder medewerkers en extra bestuurders. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (aanvankelijk leeg), `string $type`, `array $payload`, `int $booking_id`. Sinds 6.6.0. | Voordat een overdrachts- of inleverrapport wordt verzegeld. Voeg per ontbrekend onderdeel één fout toe, waarvan het bericht het onderdeel noemt; de medewerker kan doorgaan met een schriftelijke reden. |
| `mhmrentiva_handover_notice` | `string $text` (platte tekst), `string $key`, `int $booking_id`. Sinds 6.6.0. | Wanneer een notitie van het vak **Overdracht en inleveren** wordt getoond. `$key` is `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` of `'found_items'`. |

Documenttypen zijn `rental_agreement`, `agreement_addendum`, `handover_pickup` en `handover_return`.

### Bewaarvergrendeling

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (standaard `false`), `int $booking_id`, `string $until` (de eerste dag waarop de boeking niet meer wordt bewaard). Sinds 6.6.0. | Wanneer een boeking binnen de door jou ingestelde bewaartermijn op het punt staat naar de prullenbak te gaan, verwijderd of geanonimiseerd te worden. Geef `true` terug om haar vóór haar datum te laten gaan, bijvoorbeeld vanuit je eigen opschoontool. |

### Melding over vooruitbetaling en betalingsvenster voor bankoverschrijving

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (platte tekst, met het bedrag ingevuld), `array $context`: `surface` (`'checkout'` of `'order_pay'`), `amount`, `currency` en, bij order-pay, `order_id`. Sinds 6.6.0. | Wanneer de tekst van de melding over vooruitbetaling wordt opgebouwd. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, gateway-ID's van WooCommerce, standaard `array( 'bacs' )`. Sinds 6.6.0. | Wanneer wordt bepaald welke betaalmethoden het **Betalingsvenster voor bankoverschrijving (minuten)** krijgen. |

### Setupwizard

| Filter | Waarde en argumenten | Wanneer het wordt uitgevoerd |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps`, met de stap-id als sleutel, `int $api_version` (`SetupSteps::API_VERSION`, 1). Sinds 6.8.0. | Wanneer de stappen van de setupwizard worden gelezen. Een thema kan zijn eigen stappen in plaats van die van de plugin zetten. |

Elke stap bevat `label`, `render` (callable), `is_complete` (callable), `capability` en optioneel `save` (de `admin_post_*`-handler van het formulier van de stap) en `enqueue` (assets, alleen zolang de stap open is). De id moet zijn wat `sanitize_key()` overlaat en geen getal. Een stap zonder label, capability, callable `render` of callable `is_complete` wordt weggelaten. Als er niets geldigs overblijft, worden de eigen stappen van de plugin gebruikt.

---

## 🚙 Voorbeeldvoertuigen (voor themapakketten) {#sample-vehicles-api}

Sinds 6.8.0. De klassen staan in `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** maakt één gepubliceerd voorbeeldvoertuig aan en geeft de ID ervan of een `WP_Error` terug. Sleutels van `$record`: `token` (ID van de run), `key` en `title` (beide verplicht), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. De eerste afbeelding is de omslagafbeelding, de rest vormt de galerij.

- Een tweede aanroep met dezelfde `key` geeft het bestaande voertuig terug en **neemt de afbeeldingen die je meegeeft niet over**. Controleer of het voertuig bestaat voordat je afbeeldingen uploadt.
- Het voertuig wordt gemarkeerd met de metasleutel in `SampleVehicles::META` (`_mhmrentiva_sample`). Markeer voertuigen niet op een andere manier.
- `SampleVehicles::is_sample( $vehicle_id )` en `SampleVehicles::count()` geven antwoord op wat er op de site staat.

**`SampleGate::refuses( $vehicle_id )`** is true als de huidige gebruiker het voertuig niet mag huren omdat het een voorbeeld is. Alleen gebruikers met `manage_options` mogen dat. **`SampleGate::message()`** geeft de zin terug die aan bezoekers wordt getoond. Raadpleeg dit overal waar je eigen code een bezoeker laat huren.

**REST** (beheerders, `manage_options`):

| Methode en route | Wat het doet |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Geeft `groups` (`deletable`, `changed`, `booked`), `count` en `own` (voertuigen die je zelf hebt toegevoegd) terug. |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Verwijdert ongewijzigde voorbeelden, plus de gewijzigde die in `also` (array van ID's) staan. Maximaal 5 per verzoek; roep opnieuw aan zolang `remaining` boven 0 is. Geeft ook `deleted`, `kept`, `failed`, `kept_media` en de nieuwe lijst terug. |

---

## 📐 Wijzigingen om te kennen

- **Thema-overrides.** Deze sjablonen zijn gewijzigd: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` en `templates/account/booking-detail.php`. Een thema dat er een overschrijft, behoudt zijn oude kopie, zonder de regels voor de resterende betaling en de nieuwe hooks: werk de override bij.
- **Terugbetalingen.** `Payment\Refunds\Service::process()` en `processFullRefund()` kunnen een `WP_Error` teruggeven als de boeking bezet is.
- **Verwijderd.** `RemainingPaymentHandler::is_stamped()`. De subpagina's van Klanten tonen de wrappers `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` en `rv-cust-detail-page` niet meer.
- **Paginacache.** Leeg je paginacache na het bijwerken, zodat pagina's die door 6.4.x zijn gecachet de nieuwe boekingskaart en markup van Mijn account oppikken.

---

### Samenvatting van de sectie
- De bovenstaande actions en filters zijn de ondersteunde uitbreidingspunten van de boekingskaart, de boekingsdetails, het menu Mijn account, de e-mailopmaak, de resterende betaling, de boekingsdocumenten, de bewaarvergrendeling en de melding over vooruitbetaling.
- Uitvoer die via `mhmrentiva_booking_detail_notice` wordt getoond en de inhoud van e-mails worden gefilterd; breid de lijsten uit met de bijbehorende `*_allowed_html`-filters.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filter en actions voor de setupwizard; klassen voor voorbeeldvoertuigen en REST-route. |
| 23.12.2026 | 6.7.0 | Nieuwe filters `mhmrentiva_pricing_rule_for_date` en `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Nieuwe actions `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` en `mhmrentiva_handover_delivered`; nieuwe filters `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` en `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Nieuwe filters `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` en `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Nieuw filter `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Pagina aangemaakt met de hooks voor het boekingsvak, de boekingsdetails, Mijn account, antwoordlinks, de e-mailopmaak, de resterende betaling en de boekingsvergrendeling. |
