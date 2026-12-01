---
id: transfer-admin-panels
title: "Transfer-Admin-Bereiche (UI & Dashboards)"
sidebar_label: "Transfer-Admin-Bereiche"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung, oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt die technische Architektur und die Regeln für die Dateneingabe der Admin-Oberflächen, über die Rentivas Fahrzeug-Transfers (Flughafen-VIP, Überland usw.) verwaltet werden.
:::

# 🛣️ Transfer-Admin-Bereiche

Das Transfer-Modul arbeitet mit einer standortbasierten Netzstruktur, die sich von der normalen Fahrzeugvermietung unterscheidet. Die Klasse `TransferAdmin` steuert den einen Bildschirm, auf dem dieses Netz verwaltet wird: **MHM Rentiva > Standorte**, mit einem Tab **Standorte** und einem Tab **Routen**. Die Sicht des Website-Betreibers findest du unter [Standortverwaltung](../../03-features-usage/locations.md) und [Transfer-Routen](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Architekturkomponenten

- **Seite:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). Die PHP-Seite gibt nur den Titel, die Markierung für Hinweise und ein React-Root aus. Der Bildschirm ist der React-Einstiegspunkt `transfer-places` (`src-react/admin/transfer-places`).
- **Tabs:** Der Tab (`tab=routes`) und der Standortfilter der Routen (`location=<id>`) stehen in der URL, sodass ein Neuladen, ein Lesezeichen und Zurück/Vorwärts an derselben Stelle landen. `TransferAdmin::screen_url( $tab )` erstellt die Adresse.
- **Daten:** Der Bildschirm liest und schreibt über den REST-Controller `Places\PlacesRestController`, siehe [Standorte-REST](../../08-api/v1/locations-rest.md). Dieselben Regeln und derselbe Speicher stehen hinter den REST-Routen und den alten Formular-Handlern: `Places\PlaceRules` (Eingaberegeln), `Places\PlaceStore` (Speichern und Löschen), `Places\PlaceUsage` (was einen Datensatz verwendet), `Places\PlaceView` (was der Bildschirm liest).
- **Alte Adresse:** Die Seite `mhm-rentiva-transfer-routes` ist nicht mehr im Menü. Sie bleibt registriert, und `TransferAdmin::redirect_old_routes_page()` leitet sie auf den Tab „Routen“ weiter. Nur der Tab wird übernommen; ein alter `action=edit&id=`-Link öffnet den Tab ohne weitere Parameter.

---

## 📊 Karten

Jeder Tab zeigt drei Karten über seiner Liste.

- **Tab „Standorte“:** die Anzahl der Standorte (mit der Anzahl, die für Vermietung bzw. für Transfers geöffnet sind), die Anzahl der Routen und die neueste Transfer-Buchung.
- **Tab „Routen“:** die Anzahl der Routen (mit der Anzahl im Schaufenster), die Routen mit Fahrzeugen (mit der Fahrzeuganzahl) und die Routen mit Preis pro Kilometer (mit der Anzahl der Festpreis-Routen).

---

## Standorttypen

`TransferAdmin::get_location_types()` gibt die integrierten Typen sowie die benutzerdefinierten Typen aus den **Transfer-Einstellungen** zurück und leitet sie durch den Filter `mhmrentiva_location_types`:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Felder des Standortformulars

| Feld | Typ | Beschreibung |
|---|---|---|
| `name` | VARCHAR(255) | Name des Standorts |
| `city` | VARCHAR(100) | Stadt, ausgewählt aus der Städteliste; Anbieter sehen nur Standorte ihrer Stadt |
| `type` | VARCHAR(50) | Einer der oben genannten Typ-Schlüssel |
| `priority` | INT | Reihenfolge in Listen, niedrigere zuerst |
| `allow_rental` | TINYINT | Für Mietwagensuchen geöffnet |
| `allow_transfer` | TINYINT | Für Transfersuchen geöffnet |

---

## Routenformular und Preisfelder

| Feld | Typ | Beschreibung |
|---|---|---|
| `origin_id` | BIGINT | Abfahrtsort (muss Transfers zulassen) |
| `destination_id` | BIGINT | Ankunftsort (muss Transfers zulassen) |
| `distance_km` | FLOAT | Entfernung (km), größer als null |
| `duration_min` | INT | Geschätzte Dauer (Min.), größer als null |
| `pricing_method` | ENUM | `fixed` oder `calculated` (pro Kilometer) |
| `base_price` | DECIMAL(10,2) | Der Preis bzw. der Preis pro km. Pflichtfeld: Ein leerer Wert wird abgelehnt |
| `min_price` | DECIMAL(10,2) | Niedrigster Anbieterpreis (auf einer Route mit km-Preis der insgesamt niedrigste Preis) |
| `max_price` | DECIMAL(10,2) | Höchster Anbieterpreis, 0 für keinen |
| `is_featured` | TINYINT | Wird im Bereich der beliebten Routen zuerst angezeigt |

Im Anbieter-Marktplatz legen Anbieter ihre eigenen Preise innerhalb des Bereichs `min_price`/`max_price` fest.

### Regeln in `PlaceRules`

- Abfahrt und Ankunft müssen sich unterscheiden; eine zweite Route mit derselben Abfahrt und Ankunft wird abgelehnt (der Rückweg ist eine eigene Route).
- `max_price` darf nicht niedriger als `min_price` sein und auf einer Festpreis-Route auch nicht niedriger als `base_price`.
- Eine neue Route kann `with_reverse` mitführen: Die Gegenrichtung wird mit derselben Entfernung, Dauer und denselben Preisen angelegt. Beide werden zuerst validiert; würde eine davon abgelehnt, wird keine geschrieben.

### Löschschutz

`PlaceStore::delete_location()` und `delete_route()` lehnen mit einem 409-Fehler `in_use` ab, solange etwas den Datensatz verwendet. Ein Standort wird verwendet von einem Routenende, dem Mietstandort eines Fahrzeugs (`_mhmrentiva_location_id`), den Transferstandorten eines Fahrzeugs (`_mhmrentiva_transfer_locations`), einem Anbieterstandort (`_mhmrentiva_vendor_location_id`), einer Transfer-Buchung beliebigen Alters (`_mhmrentiva_transfer_origin_id` / `_destination_id`) oder der Einstellung `mhmrentiva_default_rental_location`. Eine Route wird von jedem Fahrzeug verwendet, das sie auflistet (`_mhmrentiva_transfer_routes`) oder einen Preis für sie festlegt (`_mhmrentiva_transfer_route_prices`). Der Bildschirm deaktiviert **Löschen** anhand derselben Zählungen.

---

## Meta-Box für Anbieterfahrzeuge (`VehicleTransferMetaBox.php`)

Wenn du im Admin-Bereich ein Fahrzeug eines Anbieters bearbeitest, zeigt `VehicleTransferMetaBox` die Stadtinformationen des Anbieters an. So sieht der Admin, auf die Routen welcher Stadt der Anbieter zugreifen kann.

---

## Speichern von Daten und Sicherheit

Die REST-Routen des Bildschirms erfordern `manage_options` und eine REST-Nonce. Die alten `admin_post`-Handler bleiben für ein weiteres Release registriert, für gespeicherte Lesezeichen und externe Formulare; sie behalten ihre Berechtigungs- und Nonce-Prüfungen bei und rufen dasselbe `PlaceStore` auf:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Das Speichern oder Löschen eines Standorts leert den Cache `LocationProvider`, und eine Änderung an einer Route leert den Cache `TransferRouteProvider`.

---

## 📦 Datenbank-Abwärtskompatibilität (DB-Fallback)

Transfer-Tabellen arbeiten mit dem modernen Präfix `rentiva_`. `PlaceTables` erkennt außerdem alte `mhm_rentiva_transfer_*`-Tabellen von älteren Websites und verwendet den aktuellen Namen, wenn beide vorhanden sind.

## Zusammenfassung des Abschnitts
- Der Transfer-Admin ist ein einziger React-Bildschirm mit einem Tab **Standorte** und einem Tab **Routen**.
- Der Bildschirm kommuniziert mit `Places\PlacesRestController`; die Regeln liegen in `PlaceRules` und `PlaceStore`.
- Ein Datensatz, der verwendet wird, kann weder auf dem Bildschirm noch auf dem Server gelöscht werden.
- Die Felder **min_price/max_price** legen den Preisbereich der Anbieter fest.
- `VehicleTransferMetaBox` zeigt Stadtinformationen beim Bearbeiten eines Anbieterfahrzeugs an.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Standorte und Transfer-Routen wurden zu einem React-Bildschirm mit zwei Tabs auf Basis von REST-Routen zusammengeführt; Löschschutz und Routenregeln hinzugefügt; die alte Seite „Transfer-Routen“ leitet auf den Tab „Routen“ weiter. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 27.03.2026 | 4.23.0 | Feld „Stadt“ zum Standortformular hinzugefügt, Feld max_price zum Routenformular hinzugefügt, Stadtinformationen des Anbieters in VehicleTransferMetaBox hinzugefügt. |
| 19.03.2026 | 4.21.2 | Seite aktualisiert, um die Statistikkarten von TransferAdmin und die moderne Standortstruktur abzubilden. |
