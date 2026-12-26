---
id: hooks-and-filters
title: "Hooks und Filter"
sidebar_label: "Hooks und Filter"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite listet die Erweiterungspunkte von MHM Rentiva (Lite) auf, die Add-on- und Theme-Entwickler auf den kundenseitigen Bildschirmen, in E-Mails und im Ablauf der Restzahlung verwenden. Sie sind ab Version 6.5.0 verfügbar; die unten mit „Seit 6.6.0“ gekennzeichneten Hooks zu Buchungsdokumenten, Aufbewahrung und Zahlung sind neu in MHM Rentiva 6.6.0.
:::

---

## 🧩 Actions

### `mhmrentiva_vehicle_booking_box_after`

Wird am Ende der Buchungsbox auf der Fahrzeugseite unterhalb der Zusicherungen ausgelöst.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Gib deinen eigenen Block aus (zum Beispiel einen Link „Den Eigentümer fragen“). `$vehicle_id` ist die Beitrags-ID des Fahrzeugs.

### `mhmrentiva_booking_detail_notice`

Wird oberhalb des Fahrzeugbereichs der Buchungsdetails in „Mein Konto“ ausgelöst. Ein Listener gibt einen vollständigen Hinweisblock aus (mit eigenem Wrapper und Markup) oder gar nichts. Die Ausgabe wird zuerst gesammelt, und der Hinweis erhält nur dann eine eigene Zeile, wenn etwas ausgegeben wurde – eine Seite, der niemand etwas hinzufügt, behält also ihr Layout.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Die Ausgabe wird mit `wp_kses()` anhand der Liste gefiltert, die der unten beschriebene Filter `mhmrentiva_booking_detail_notice_allowed_html` zurückgibt.

### `mhmrentiva_booking_detail_rows`

Wird nach den Zeilen für Abholung und Rückgabe in den Buchungsdetails innerhalb der Zeilenliste ausgelöst. Ein Listener gibt vollständige Zeilen aus.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Seit 6.6.0. Wird ausgelöst, nachdem ein Rechtsdokument (ein Mietvertrag, ein Übergabe- oder Rückgabeprotokoll) für eine Buchung versiegelt wurde.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` ist der versiegelte Umschlag.

### `mhmrentiva_agreement_frozen`

Seit 6.6.0. Wird ausgelöst, nachdem der vom Mieter akzeptierte Vertrag für eine Buchung versiegelt wurde.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` ist der versiegelte `rental_agreement`-Umschlag.

### `mhmrentiva_handover_sealed`

Seit 6.6.0. Wird ausgelöst, nachdem ein Übergabe- oder Rückgabeprotokoll versiegelt wurde, bevor es dem Mieter übergeben wird.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` ist `'handover_pickup'` oder `'handover_return'`; `$doc` ist der versiegelte Umschlag.

### `mhmrentiva_handover_delivered`

Seit 6.6.0. Wird ausgelöst, nachdem eine Übergabe eines Übergabe- oder Rückgabeprotokolls erfasst wurde.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` ist die Übergabe: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` und `handed_by`.

### `mhmrentiva_setup_finished`

Wird nach **Einrichtung abschließen** im Einrichtungsassistenten ausgelöst, bevor der Browser zum Dashboard geschickt wird. Seit 6.8.0. Keine Argumente.

### `mhmrentiva_setup_skipped`

Wird nach **Assistent überspringen** ausgelöst, bevor der Browser zum Dashboard geschickt wird. Seit 6.8.0. Keine Argumente.

---

## 🎚️ Filter

### Mein Konto

| Filter | Wert und Argumente | Wann er ausgeführt wird |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Menü-Slug => Anzahl. Bei einer Anzahl von 0 wird nichts angezeigt. | Während das Menü „Mein Konto“ im Frontend gezeichnet wird. Lite zählt anstehende Buchungen und Favoriten selbst; verwende diesen Filter, um einem Eintrag, den deine Erweiterung registriert, eine Anzahl hinzuzufügen, zum Beispiel „Nachrichten (3)“. |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Endpunkt-Slugs und Shortcode-Tags. | Wenn MHM Rentiva entscheidet, welche Stylesheets ein Bildschirm in „Mein Konto“ benötigt. Nenne die Bildschirme, die deine Erweiterung mit der neu gestalteten Kontoebene von MHM Rentiva zeichnet, damit sie die neuen statt der alten Styles erhalten. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, im Format `wp_kses()`. | Wenn die Ausgabe von `mhmrentiva_booking_detail_notice` bereinigt wird. Gib die Tags und Attribute zurück, die dein Hinweis benötigt. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, Standard `5242880` (5 MB). | Wenn ein Kunde einen Überweisungsbeleg hochlädt. Das Limit liegt nie über dem eigenen Upload-Limit von WordPress. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Ein Unix-Zeitstempel. | Wenn dem Kunden ein Rückgabedatum angezeigt wird: in „Mein Konto“, in der druckbaren Zusammenfassung und in den Buchungs-E-Mails. Kalender und Verfügbarkeit behalten das eigene Ende der Buchung bei. |

`mhmrentiva_booking_shown_end` darf das Ende ersetzen, aber nicht ausblenden: Alles außer einer positiven Ganzzahl behält das eigene Ende der Buchung bei. Die Buchungsdetails und die E-Mails übergeben das `_mhmrentiva_end_ts` der Buchung; die Zeitleiste übergibt das Rückgabedatum und die Uhrzeit, die sie aus den Rückgabedaten liest. Wenn du das Ende verschiebst, gib deinen eigenen Zeitpunkt zurück und keinen Versatz von `$end_ts`, damit jeder Bildschirm denselben Moment anzeigt.

### Antwortlinks

| Filter | Wert und Argumente | Wann er ausgeführt wird |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, Standard `false`. | Bei einer Anfrage, die die Query-Variable `mhmrentiva_answer` enthält (ein Antwortlink ohne Anmeldung, den ein Add-on versendet). Gib `true` zurück, sobald dein Add-on die Anfrage beantwortet hat. |

Wenn niemand auf einen solchen Link antwortet (das Add-on ist deaktiviert, seine Lizenz ist abgelaufen), erhält der Besucher statt der Startseite der Website einen einzigen schlichten Satz, „Dieser Link ist nicht mehr gültig.“, mit dem HTTP-Status 410 und `Referrer-Policy: no-referrer`.

### E-Mails

| Filter | Wert und Argumente | Wann er ausgeführt wird |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Standard: die Tags und Attribute von `wp_kses_allowed_html( 'post' )`. | Wenn der Inhalt einer E-Mail-Vorlage bereinigt wird, bevor er in das Layout eingebettet wird. |

E-Mail-Vorlagen bestehen aus Boxen (`div`), Links im Button-Stil und Kleingedrucktem, die `class` und `style` benötigen. Die Standardliste behält diese bei; Skripte, Event-Handler und Skriptadressen werden entfernt, und Style-Werte durchlaufen den Safe-CSS-Filter des Cores. Ein Callback gibt Markup für den E-Mail-Inhalt zurück: Füge niemals `script`-Tags oder Event-Handler-Attribute hinzu.

### Restzahlung

| Filter | Wert und Argumente | Wann er ausgeführt wird |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` oder `'online'`), `int $vehicle_id`. | Wenn MHM Rentiva die Restzahlungsrichtlinie eines Fahrzeugs für eine neue Buchung benötigt. Der Standard ist die Einstellung **Restzahlung**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` oder `'vendor'`, Standard `'site'`), `int $vehicle_id`. | Wenn MHM Rentiva wissen muss, wer ein Fahrzeug vermietet. Eine bezahlte Buchung bleibt auf ihrer Seite und kann daher nicht auf ein Fahrzeug der anderen Seite verschoben werden. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (Standard `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Wenn ein Administrator eine Buchung mit gebundenem Geld (eingegangen oder mit laufender Bestellung) auf ein anderes Fahrzeug derselben Seite verschiebt. Gib eine Meldung zurück, um das Verschieben abzulehnen: Das Fahrzeug bleibt, der Rest von Aktualisieren wird gespeichert und die Meldung angezeigt. MHM Rentiva Pro nutzt ihn, um eine bezahlte Buchung bei ihrem Anbieter zu halten. |

Eine Buchung speichert die Richtlinie, unter der sie erstellt wurde, sodass eine spätere Änderung der Einstellung (oder dieser Filter) eine bestehende Buchung nie neu interpretiert. MHM Rentiva Pro verwendet beide Filter: Das Fahrzeug eines Anbieters zieht den Restbetrag online ein und gehört zur Anbieterseite.

### Anbieterprovision (MHM Rentiva Pro)

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (Standard `['cod']`), `WC_Order $order`. | Wenn Pro entscheidet, ob eine Bestellung in **In Bearbeitung** bezahlt ist. Bei diesen Zahlungsarten bedeutet In Bearbeitung, dass das Geld noch nicht eingegangen ist: Die Provision wird bei **Abgeschlossen** verbucht, und eine Bestellung, die von Abgeschlossen auf In Bearbeitung zurückgesetzt wird, hält ihre Provision zurück. |

### Buchungssperre

| Filter | Wert und Argumente | Wann er ausgeführt wird |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (Standard 10), `int $booking_id`. | Bevor eine Entscheidung über eine Buchung auf die Sperre der Buchung wartet (eine Stornierung, eine Erstattung oder die Abrechnung einer Restzahlung). Der Wert wird zwischen 1 und 50 Sekunden gehalten. |

Wenn die Sperre nicht rechtzeitig erlangt werden kann, wird die Buchung als belegt gemeldet.

### Preise und Miettage

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Seit 6.7.0. | Wenn die Regel eines Tages aus dem Preiskalender gewählt wird. Siehe [Preiskalender](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Seit 6.7.0. | Wenn die Mindestmiettage geprüft werden, auf jedem Buchungsweg. Nie unter 1. |

### Fahrzeugkarten

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Standardmäßig leer. | Beim Zeichnen einer Mietfahrzeugkarte, in beiden Kartenvorlagen. Das Markup wird unter dem Titel des Fahrzeugs ausgegeben, nachdem es durch `wp_kses_post()` gelaufen ist. |

### Unternehmensangaben und Länderprofile

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Seit 6.6.0. Schlüssel: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (Array), `source`, `warnings` (string[]). | Wenn die Unternehmensangaben gelesen werden, die die Dokumente einer Buchung tragen, bevor ein Dokument versiegelt wird. Ein `source` ungleich `'site'` stellt dem Block die Überschrift „Vermittlungsplattform“ voran; `extra['vendor_note']` (einfacher Text) wird als Angaben des Fahrzeugeigentümers gedruckt. MHM Rentiva Pro nutzt ihn für das Fahrzeug eines Anbieters. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, nach der `id()` des Profils indiziert. Seit 6.6.0. | Wenn die verfügbaren Länderprofile gesammelt werden. Ein Eintrag, der kein `CountryProfile` ist oder unter einem anderen Schlüssel als seiner eigenen `id()` steht, wird ausgelassen. Die Auswahl **Länderprofil** erscheint nur, wenn ein Profil registriert ist. |

Ein `CountryProfile` implementiert `id()`, `label()`, `recommended()`, `fields()` und `register()`.

### Buchungsdokumente und Protokolle

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` oder `'print'`). Seit 6.6.0. | Wenn das HTML eines Dokuments erzeugt wird. Das Ergebnis läuft durch `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, Dokumenttyp => Name. Seit 6.6.0. | Wenn der Name eines Dokumenttyps benötigt wird. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Seit 6.6.0. | Wenn ein Dokument in den Export personenbezogener Daten übernommen wird. `$payload` ist der Inhalt des Dokuments ohne Mitarbeiter und zusätzliche Fahrer. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (zunächst leer), `string $type`, `array $payload`, `int $booking_id`. Seit 6.6.0. | Bevor ein Übergabe- oder Rückgabeprotokoll versiegelt wird. Füge pro fehlendem Punkt einen Fehler hinzu, dessen Meldung den Punkt nennt; der Mitarbeiter kann mit einer schriftlichen Begründung fortfahren. |
| `mhmrentiva_handover_notice` | `string $text` (einfacher Text), `string $key`, `int $booking_id`. Seit 6.6.0. | Wenn ein Hinweis des Feldes **Übergabe und Rückgabe** angezeigt wird. `$key` ist `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` oder `'found_items'`. |

Die Dokumenttypen sind `rental_agreement`, `agreement_addendum`, `handover_pickup` und `handover_return`.

### Aufbewahrungssperre

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (Standard `false`), `int $booking_id`, `string $until` (der erste Tag, an dem die Buchung nicht mehr aufbewahrt wird). Seit 6.6.0. | Wenn eine Buchung unter der von dir festgelegten Aufbewahrungsfrist in den Papierkorb verschoben, gelöscht oder anonymisiert werden soll. Gib `true` zurück, um sie vor ihrem Datum freizugeben, zum Beispiel aus deinem eigenen Bereinigungswerkzeug. |

### Hinweis zur Vorauszahlung und Zahlungsfenster für Banküberweisung

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (einfacher Text, Betrag eingesetzt), `array $context`: `surface` (`'checkout'` oder `'order_pay'`), `amount`, `currency` und bei order-pay `order_id`. Seit 6.6.0. | Wenn der Text des Hinweises zur Vorauszahlung erzeugt wird. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, WooCommerce-Gateway-IDs, Standard `array( 'bacs' )`. Seit 6.6.0. | Wenn entschieden wird, welche Zahlungsmethoden das **Zahlungsfenster für Banküberweisung (Minuten)** erhalten. |

### Einrichtungsassistent

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps` (Schlüssel ist die Schritt-ID), `int $api_version` (`SetupSteps::API_VERSION`, 1). Seit 6.8.0. | Beim Einlesen der Schritte des Einrichtungsassistenten. Ein Theme kann eigene Schritte an die Stelle der Plugin-Schritte setzen. |

Jeder Schritt enthält `label`, `render` (callable), `is_complete` (callable), `capability` und optional `save` (den `admin_post_*`-Handler des Formulars) sowie `enqueue` (Assets, nur während der Schritt offen ist). Die ID muss das sein, was `sanitize_key()` übrig lässt, und darf keine Zahl sein. Ein Schritt ohne Label, Capability, aufrufbares `render` oder `is_complete` wird weggelassen. Bleibt kein gültiger Schritt, gelten die Schritte des Plugins.

---

## 🚙 Beispielfahrzeuge (für Theme-Pakete) {#sample-vehicles-api}

Seit 6.8.0. Die Klassen liegen in `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** legt ein veröffentlichtes Beispielfahrzeug an und liefert dessen ID oder einen `WP_Error`. Schlüssel von `$record`: `token` (ID des Laufs), `key` und `title` (beide Pflicht), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. Das erste Bild ist das Titelbild, die übrigen bilden die Galerie.

- Ein zweiter Aufruf mit demselben `key` liefert das vorhandene Fahrzeug und **übernimmt die übergebenen Bilder nicht**. Prüfe vor dem Hochladen, ob das Fahrzeug existiert.
- Das Fahrzeug wird mit dem Meta-Schlüssel in `SampleVehicles::META` (`_mhmrentiva_sample`) markiert. Markiere Fahrzeuge nicht auf anderem Weg.
- `SampleVehicles::is_sample( $vehicle_id )` und `SampleVehicles::count()` sagen, was auf der Website ist.

**`SampleGate::refuses( $vehicle_id )`** ist wahr, wenn der aktuelle Benutzer das Fahrzeug nicht mieten darf, weil es ein Beispiel ist. Nur Benutzer mit `manage_options` dürfen. **`SampleGate::message()`** liefert den Satz für Besucher. Frage überall nach, wo dein eigener Code Besucher mieten lässt.

**REST** (Administratoren, `manage_options`):

| Methode und Route | Wirkung |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Liefert `groups` (`deletable`, `changed`, `booked`), `count` und `own` (von dir angelegte Fahrzeuge). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Löscht unberührte Beispiele und die in `also` (Array von IDs) genannten geänderten. Höchstens 5 pro Anfrage; rufe erneut auf, solange `remaining` über 0 ist. Liefert außerdem `deleted`, `kept`, `failed`, `kept_media` und die neue Liste. |

---

## 📐 Wichtige Änderungen

- **Theme-Overrides.** Diese Vorlagen wurden geändert: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` und `templates/account/booking-detail.php`. Ein Theme, das eine davon überschreibt, behält seine alte Kopie ohne die Restzahlungszeilen und die neuen Hooks: Aktualisiere den Override.
- **Erstattungen.** `Payment\Refunds\Service::process()` und `processFullRefund()` können ein `WP_Error` zurückgeben, wenn die Buchung belegt ist.
- **Entfernt.** `RemainingPaymentHandler::is_stamped()`. Die Unterseiten der Kunden geben die Wrapper `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` und `rv-cust-detail-page` nicht mehr aus.
- **Seiten-Cache.** Leere nach dem Update deinen Seiten-Cache, damit von 6.4.x zwischengespeicherte Seiten die neue Buchungskarte und das neue Markup von „Mein Konto“ übernehmen.

---

### Zusammenfassung des Abschnitts
- Die oben genannten Actions und Filter sind die unterstützten Erweiterungspunkte für die Buchungskarte, die Buchungsdetails, das Menü „Mein Konto“, das E-Mail-Layout, die Restzahlung, Buchungsdokumente, die Aufbewahrungssperre und den Hinweis zur Vorauszahlung.
- Über `mhmrentiva_booking_detail_notice` ausgegebene Inhalte und E-Mail-Inhalte werden gefiltert; erweitere die Listen mit den entsprechenden `*_allowed_html`-Filtern.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filter und Actions des Einrichtungsassistenten; Klassen und REST-Route für Beispielfahrzeuge. |
| 23.12.2026 | 6.7.0 | Neue Filter `mhmrentiva_pricing_rule_for_date` und `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Neue Actions `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` und `mhmrentiva_handover_delivered`; neue Filter `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` und `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Neue Filter `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` und `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Neuer Filter `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Seite erstellt mit den Hooks für Buchungsbox, Buchungsdetails, „Mein Konto“, Antwortlink, E-Mail-Layout, Restzahlung und Buchungssperre. |
