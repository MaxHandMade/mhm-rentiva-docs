---
title: "Fahrzeugeinreichung durch Anbieter"
description: "Nutzungsanleitung und technische Referenz für das Modul „Fahrzeugeinreichung durch Anbieter“."
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite beschreibt das Modul „Fahrzeugeinreichung durch Anbieter“ als Standardreferenz und deckt dabei sowohl technische als auch betriebliche Aspekte ab.
:::

# 🚗 Fahrzeugeinreichung durch Anbieter

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Modul „Fahrzeugeinreichung durch Anbieter“ dient dazu, die Prozesse zur Fahrzeugeinreichung durch **Anbieter** auf der MHM Rentiva-Plattform zu verwalten und Besuchern darzustellen.

## Verwendung

:::tip BILD FOLGT IN KÜRZE
Hier wird ein Screenshot ergänzt, der die Frontend-Ansicht (für Besucher) dieses Moduls zeigt.
:::

Um dieses Modul zu einer beliebigen Seite oder einem Beitrag hinzuzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_vehicle_submit]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Vendor Vehicle Submission“** auswählst.

### Parameter

Innerhalb des Shortcodes stehen die folgenden Parameter zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| - | - | Dieser Shortcode akzeptiert keine Parameter. |


## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der eingestellten Spaltenanzahl bzw. Breite.

### 🚀 Leistungsorientiert
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

### 🚗 Auswahl von Transfer-Standorten und -Routen (v4.23.0)

Seit v4.23.0 enthält das Formular zur Fahrzeugeinreichung Felder speziell für das Transfer-Modul.

#### Nach Stadt gefilterte Standortauswahl
Transfer-Standorte werden automatisch anhand des Meta-Werts `_vendor_city` des Anbieters gefiltert. Abgefragt über `LocationProvider::get_by_city()`. Anbieter können nur Standorte in ihrer eigenen Stadt sehen und auswählen.

- **Meta-Key:** `_mhmrentiva_transfer_locations` (Array)
- **Meta-Key:** `_mhmrentiva_transfer_routes` (Array)

#### Preiseingabe pro Route
Für jede ausgewählte Route kann der Anbieter innerhalb des vom Admin festgelegten Bereichs `min_price` / `max_price` einen eigenen Preis eingeben. Preise außerhalb dieses Bereichs werden abgelehnt.

- **Meta-Key:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Fallback:** Wenn kein Anbieterpreis festgelegt ist, wird der Wert `base_price` der Route verwendet.

#### Passagier- und Gepäckkapazität
- **Passagierkapazität:** Maximale Anzahl an Passagieren, die das Fahrzeug befördern kann.
- **Großes Gepäck:** Maximale Kapazität für große Koffer.
- **Kleines Gepäck:** Maximale Kapazität für kleine Taschen/Handgepäck.

#### Hochladen des Fahrzeugdokuments (Zulassung)
Der Anbieter kann den Fahrzeugschein über das Formular hochladen. Das Dokument wird vom Admin zur Verifizierung geprüft.

### 🖥️ Im Anbieter-Panel (6.7.0)

**+ Neues Inserat** im Anbieter-Panel öffnet dieses Formular direkt im Panel ([Anbieterverwaltung](/docs/vendor/vendor-management#vendor-panel)). Abschnitte: **Fahrzeugdetails**, **Kurzbeschreibung**, **Preis & technische Details**, **Leistungsart**, **Fahrzeugmerkmale und -ausstattung** und **Dokumente und Fotos**.

- **Stadt:** stammt aus **Mein Profil** des Anbieters und ist schreibgeschützt (ein Link führt zum Profil). Auch der Server beschränkt Stadt, Standort und Route darauf.
- **Abholort:** wird abgefragt, wenn der Anbieter Vermietungsstandorte zur Auswahl hat; reine Transfer-Fahrzeuge erhalten dieses Feld nicht. Farbe und Kilometerstand sind optional. **Hubraum (L)** wird bei einem Elektrofahrzeug nicht abgefragt.
- **Fotos:** sammeln sich an, während der Anbieter sie hinzufügt; das erste ist das Hauptbild, jedes kann entfernt werden, und ein Zähler zeigt, wie viele hochgeladen sind (zwischen dem unter **Einstellungen > Anbieter-Marktplatz** festgelegten Minimum und Maximum; standardmäßig 4 und 8).
- **Dokumente:** **Fahrzeugschein** und **Fahrzeugversicherung** sind nur für den Website-Administrator sichtbar.
- **Nach dem Absenden:** Bei einer Inseratsgebühr gelangt der Anbieter zur Zahlungsseite, und das Inserat geht nach der Bezahlung in die Prüfung; andernfalls geht es sofort in die Prüfung. Nach der Freigabe bleibt es für die Laufzeit des Inserats online. **Zu meinen Inseraten** führt zurück zum Panel.

## Hinweise für Entwickler

- **HTML-Struktur:** Alle Container beginnen mit der Klasse `.mhm-rentiva-vehicle-submit-wrapper`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.
- **Transfer-Felder:** Werden per JS-Umschalter ein- bzw. ausgeblendet, wenn die Leistungsart auf „Transfer“ oder „Beide“ gesetzt ist.

## Zusammenfassung des Abschnitts
- Das Formular zur Fahrzeugeinreichung durch Anbieter enthält neben den grundlegenden Fahrzeuginformationen die Auswahl von Transfer-Standorten/-Routen, Preise pro Route und Kapazitätsfelder.
- Die stadtbasierte Filterung stellt sicher, dass Anbieter nur Standorte in ihrer eigenen Region sehen können.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Formular im Anbieter-Panel dokumentiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 27.03.2026 | 4.23.0 | Nach Stadt gefilterte Auswahl von Transfer-Standorten/-Routen, Preise pro Route, Kapazitätsfelder und Hochladen der Zulassung dokumentiert. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
