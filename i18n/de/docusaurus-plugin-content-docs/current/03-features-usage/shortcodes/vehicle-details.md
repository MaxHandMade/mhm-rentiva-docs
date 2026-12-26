---
title: "Fahrzeugdetails"
description: "Nutzungsanleitung und technische Referenz für das Modul „Fahrzeugdetails“."
sidebar_position: 20
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite beschreibt das Modul „Fahrzeugdetails“ als Standardreferenz und deckt sowohl technische als auch betriebliche Aspekte ab.
:::

# 🚗 Fahrzeugdetails

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Modul „Fahrzeugdetails“ dient dazu, Detailinformationen zu **Fahrzeugen** auf der MHM Rentiva-Plattform zu verwalten und Besuchern zu präsentieren.

## Verwendung

![Frontend-Ansicht dieses Shortcodes](/img/docs/screens/sc-vehicle-details.webp)

Um dieses Modul zu einer beliebigen Seite oder einem Beitrag hinzuzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Fahrzeugdetails“** auswählst.

### Parameter

Folgende Parameter stehen im Shortcode zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Steuert das Filterverhalten des Moduls für **Merkmale**. |
| `show_gallery` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |
| `show_features` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `show_pricing` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `show_booking` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |
| `show_calendar` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |
| `show_price` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `show_booking_button` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `show_favorite_button` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `show_compare_button` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `class` | `(empty)` | Steuert das **allgemeine** Layoutverhalten des Moduls. |


## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der eingestellten Spaltenanzahl bzw. Breite.

### 🚀 Leistungsorientiert
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

## Gut zu wissen

- **Galerie:** Die Fotos liegen in einem Raster aus zwei Reihen. Bei fünf oder mehr Fotos ist das erste groß und vier kleine liegen daneben; sind es mehr als fünf, zeigt das letzte Quadrat „Alle Fotos (N)“. Bei einem bis vier Fotos behält das Raster dieselben zwei Reihen bei (ein Foto füllt die Breite; vier ergeben ein großes Foto, zwei Quadrate daneben und ein breites Foto darunter), sodass die Buchungsbox nicht nach unten verschoben wird. Ein Klick öffnet die Vollbildansicht. Auf dem Smartphone scrollen die Fotos seitlich, mit einem Zähler wie „1 / 4“.
- **Browsertitel:** Der Browser-Tab, ein Suchergebnis und ein geteilter Link zeigen den Namen des Fahrzeugs gefolgt vom Namen der Website. Wenn die Adresse kein Fahrzeug nennt, behält die Seite ihren eigenen Titel, und ein SEO-Plugin, das den Titel selbst festlegt, behält die Kontrolle darüber.
- **Belegte Daten:** Wird die Seite mit bereits gebuchten Daten geöffnet (zum Beispiel aus einer Suche), zeigt die Buchungskarte den Tagespreis statt eines Gesamtbetrags oder einer Anzahlung und schlägt unter „Alternative Fahrzeuge“ bis zu zwei ähnliche Fahrzeuge vor, die an diesen Daten frei sind. Jedes hat einen Button **Dieses Fahrzeug auswählen**, der die Seite dieses Fahrzeugs mit denselben Daten öffnet. Wenn der Kunde die Daten ändert, werden Verfügbarkeit und Preis sofort aktualisiert.
- **Belegte Tage in den Kalendern:** Die Kalender für Abholung und Rückgabe der Karte markieren Tage, die eine andere Buchung belegt, und von Hand gesperrte Tage wie das [Buchungsformular](./booking-form.md): rot, durchgestrichen, nicht wählbar; der Rückgabezeitraum darf einen belegten Tag nicht überschreiten; der Tag, an dem eine andere Miete beginnt, ist der letzte mögliche Rückgabetag, bis zum Beginn dieser Miete; ein Tag mit nur einer kurzen Belegung bleibt davor und danach offen.
- **Miettage:** Die Buchungskarte folgt wie die Suchleiste den **Standard-Miettagen** aus den Buchungseinstellungen (nie unter der Mindestmietdauer).
- **Vergangene oder ungültige Daten:** Eine bereits verstrichene Abholzeit oder eine Rückgabe vor der Abholung wird nicht berechnet; die Karte zeigt den Grund an („Die Abholzeit ist bereits verstrichen. Bitte wähle ein späteres Datum oder eine spätere Uhrzeit.“ / „Das Rückgabedatum muss nach dem Abholdatum liegen.“).
- **Smartphone:** Die Verfügbarkeitslegende (Ausgewählt, Teilweise verfügbar, Gebucht, Geschlossen) wird in eine zweite Zeile umbrochen, statt überzulaufen.
- **Zahlenformat:** Kilometerstand und Hubraum richten sich nach der Sprache der Seite („18,500 km“ und „1.6 L“ auf Englisch, „18.500 km“ und „1,6 L“ auf Türkisch).
- **Frage zu diesem Fahrzeug stellen (Pro):** Unter der Buchungsbox steht eine Zeile, die angibt, wer antwortet: der Anbieter (Name, Bewertung und „Antwortet in der Regel innerhalb von 2 Stunden“, sobald der Anbieter mindestens dreimal geantwortet hat) oder „Hast du eine Frage? Die Website-Verwaltung antwortet.“ Der Button **Frage zu diesem Fahrzeug stellen** öffnet das Frageformular unter Mein Konto > Nachrichten; ein nicht angemeldeter Besucher meldet sich zuerst an und kehrt dann zum Formular zurück. Die Zeile wird bei deinem eigenen Inserat sowie bei einem Anbieter, dem nicht geschrieben werden kann, nicht angezeigt. Siehe [Nachrichtensystem](../messages.md).
- **Mehrere Sprachen:** Auf einer Website mit Polylang oder WPML erscheint die Verfügbarkeitsmeldung in der jeweiligen Sprache des Besuchers.
- **Ohne Daten geöffnet:** Die Buchungskarte beginnt mit Daten, an denen das Fahrzeug frei ist.
- **Unbekanntes Fahrzeug:** Die Adresse eines Fahrzeugs, das es nicht gibt oder das nicht veröffentlicht ist, zeigt die „Seite nicht gefunden“ deiner Website (404).
- **Beispielfahrzeug:** Besucher sehen statt der Buchungskarte **Dies ist ein Beispielfahrzeug und kann nicht gemietet werden.** Siehe [Beispielfahrzeuge](../setup-wizard.md#sample-vehicles).

## Hinweise für Entwickler

- **HTML-Struktur:** Alle Container beginnen mit der Klasse `.mhm-rentiva-vehicle-details-wrapper`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.

## Zusammenfassung des Abschnitts
- Die Seite „Fahrzeugdetails“ wurde an die Standardstruktur der Dokumentation mit einheitlichen Referenzüberschriften angepasst.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 27.12.2026 | 6.8.0 | Öffnet mit freien Daten; unbekanntes Fahrzeug liefert 404; Hinweis beim Beispielfahrzeug. |
| 15.12.2026 | 6.6.2 | Die Kalender der Karte markieren Tage, die eine andere Buchung belegt, und von Hand gesperrte Tage. |
| 02.12.2026 | 6.5.1 | Die Buchungskarte folgt den Standard-Miettagen. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galerie mit einem bis vier Fotos, Fahrzeugname im Browsertitel, „Frage zu diesem Fahrzeug stellen“ unter der Buchungsbox. |
| 18.11.2026 | 6.4.0 | Vorschläge bei belegten Daten, Datumsmeldungen, Zahlenformat und mehrsprachige Verfügbarkeitsmeldung. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
