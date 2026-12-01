---
id: locations-rest
title: "Standortdienste (Locations REST)"
sidebar_label: "Locations REST"
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite beschreibt die Endpunkte, die die im System definierten Vermietungs- und Transfer-Standorte (Flughäfen, Hotels, Stadtzentren usw.) auflisten, sowie die Admin-Endpunkte, über die der Bildschirm „Standorte“ Standorte und Routen verwaltet.
:::

:::note Pro
Beide Gruppen von Endpunkten gehören zu MHM Rentiva Pro. Der Listen-Endpunkt benötigt eine aktive Pro-Lizenz.
:::

# 📍 Endpunkt für Standortdienste

Standortdaten werden für die Module „Rent-a-Car“ (Vermietung) und „Transfer“ aus einer zentralen Quelle bereitgestellt. Die Klasse `LocationProvider` verarbeitet die von diesem Endpunkt zurückgegebenen Daten, um UI-Komponenten zu befüllen.

---

## 📍 Endpunkt-Details
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Methode:** `GET`
- **Berechtigung:** Ein gültiger REST-Nonce (`X-WP-Nonce`-Header, wie ihn die plugineigenen Seiten senden) oder ein angemeldeter Administrator (`manage_options`). Anfragen werden pro IP-Adresse begrenzt (Rate Limiting).

---

## 🔍 1. Abfrageparameter

| Parameter | Typ | Werte | Beschreibung |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Welche Standorte zurückgegeben werden: die für Vermietungen geöffneten, die für Transfers geöffneten oder alle aktiven (Standard: `both`). |

Es werden nur aktive Standorte zurückgegeben, sortiert nach ihrer Reihenfolgenummer und anschließend nach Name.

---

## 📤 2. Beispiel für die Antwortstruktur

Die Antwort ist ein einfaches JSON-Array:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Die Werte kommen direkt aus der Datenbank, daher werden Zahlen als Strings geliefert. `type` ist der Typschlüssel (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` oder ein benutzerdefinierter Schlüssel).

---

## ⚡ 3. Performance und Caching

Da sich die Daten der Standortliste selten ändern, speichert `LocationProvider` die Liste für eine Stunde im Cache, jeweils pro `service_type`. Das Speichern oder Löschen eines Standorts auf dem Bildschirm „Standorte“ leert den Cache.

---

## 🛠️ 4. Admin-Endpunkte (Bildschirm „Standorte“)

Der Bildschirm „Standorte“ liest und schreibt über diese Routen. Alle benötigen die Berechtigung `manage_options` und einen REST-Nonce. Sie ersetzen die alten Formular-Handler, die noch für ein weiteres Release erhalten bleiben.

| Methode und Pfad | Zweck |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Alle Standorte mit ihren Verwendungen, die Kartenzähler, die Typliste und die Städteliste. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Einen Standort hinzufügen (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Einen Standort aktualisieren. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Einen Standort löschen (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Alle Routen mit ihren Fahrzeugen und die Kartenzähler. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Eine Route hinzufügen (201). Ist `with_reverse` gesetzt, wird auch der Rückweg hinzugefügt und die Antwort enthält `item` und `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Eine Route aktualisieren. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Eine Route löschen (204). |

**Body für Standorte:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Body für Routen:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` oder `calculated`), `base_price`, `min_price`, `max_price`, `is_featured` sowie `with_reverse` bei einer neuen Route.

### Fehler

- **422:** Eine Regel wurde verletzt. Die Fehlerdaten enthalten das zugehörige `field`, zum Beispiel eine Route mit identischem Start- und Zielort, eine zweite Route für dasselbe Paar, ein leeres `base_price` oder ein `max_price` unterhalb des Preises. Würde der Rückweg einer neuen Route abgelehnt, wird keine der beiden Routen gespeichert.
- **409 `in_use`:** Der Standort oder die Route wird noch verwendet (bei einem Standort: Routen, Fahrzeuge, Anbieter, Transfer-Buchungen oder die Einstellung für den Standard-Vermietungsstandort; bei einer Route: Fahrzeuge). Die Meldung nennt, wodurch er bzw. sie verwendet wird, und die Fehlerdaten enthalten die Anzahlen.
- **404:** Der Standort oder die Route existiert nicht.

---

## 🚀 5. Hinweise zum Betrieb
- **Transfer-Integration:** Die Berechnungen von Transfer-Entfernung und -Preis basieren auf den von diesem Endpunkt zurückgegebenen IDs.
- **Suchformulare:** Die Felder `name` und `city` befüllen die Standortlisten in den Suchformularen.

## Zusammenfassung des Abschnitts
- Der Standort-Endpunkt ist die Grundlage aller standortbasierten Module.
- Er filtert nach Diensttyp (`rental`, `transfer`, `both`) und wird eine Stunde lang gecacht.
- Über die Admin-Routen für Orte kann der Bildschirm „Standorte“ Standorte und Routen hinzufügen, ändern und löschen und lehnt das Löschen ab, solange der Datensatz noch verwendet wird.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parameter, Berechtigung und Antwort an den Code angepasst; Admin-Routen für Orte hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Details zu Koordinatenunterstützung, Diensttyp-Filtern und Caching hinzugefügt. |
