---
id: hooks-and-filters
title: "Hooks und Filter"
sidebar_label: "Hooks und Filter"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite listet die Erweiterungspunkte von MHM Rentiva (Lite) auf, die Add-on- und Theme-Entwickler auf den kundenseitigen Bildschirmen, in E-Mails und im Ablauf der Restzahlung verwenden. Sie sind ab Version 6.5.0 verfügbar.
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

### Fahrzeugkarten

| Filter | Wert und Argumente | Wann er läuft |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Standardmäßig leer. | Beim Zeichnen einer Mietfahrzeugkarte, in beiden Kartenvorlagen. Das Markup wird unter dem Titel des Fahrzeugs ausgegeben, nachdem es durch `wp_kses_post()` gelaufen ist. |

---

## 📐 Wichtige Änderungen

- **Theme-Overrides.** Diese Vorlagen wurden geändert: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` und `templates/account/booking-detail.php`. Ein Theme, das eine davon überschreibt, behält seine alte Kopie ohne die Restzahlungszeilen und die neuen Hooks: Aktualisiere den Override.
- **Erstattungen.** `Payment\Refunds\Service::process()` und `processFullRefund()` können ein `WP_Error` zurückgeben, wenn die Buchung belegt ist.
- **Entfernt.** `RemainingPaymentHandler::is_stamped()`. Die Unterseiten der Kunden geben die Wrapper `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` und `rv-cust-detail-page` nicht mehr aus.
- **Seiten-Cache.** Leere nach dem Update deinen Seiten-Cache, damit von 6.4.x zwischengespeicherte Seiten die neue Buchungskarte und das neue Markup von „Mein Konto“ übernehmen.

---

### Zusammenfassung des Abschnitts
- Drei Actions und die oben genannten Filter sind die unterstützten Erweiterungspunkte für die Buchungskarte, die Buchungsdetails, das Menü „Mein Konto“, das E-Mail-Layout und die Restzahlung.
- Über `mhmrentiva_booking_detail_notice` ausgegebene Inhalte und E-Mail-Inhalte werden gefiltert; erweitere die Listen mit den entsprechenden `*_allowed_html`-Filtern.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Neue Filter `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` und `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Neuer Filter `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Seite erstellt mit den Hooks für Buchungsbox, Buchungsdetails, „Mein Konto“, Antwortlink, E-Mail-Layout, Restzahlung und Buchungssperre. |
