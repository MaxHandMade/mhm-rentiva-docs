---
title: "Transfer-Ergebnisse"
description: "Bedienungsanleitung und technische Referenz für das Modul „Transfer-Ergebnisse“."
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt das Modul „Transfer-Ergebnisse“ als Standardreferenz und deckt sowohl technische als auch betriebliche Aspekte ab.
:::

# 🚗 Transfer-Ergebnisse

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Modul „Transfer-Ergebnisse“ listet die Fahrzeuge auf, die den Transfer durchführen können, nach dem ein Besucher mit dem [Suchformular](./transfer-search.md) gesucht hat.

## Verwendung

:::tip BILD FOLGT IN KÜRZE
Hier wird ein Screenshot ergänzt, der das Frontend-Erscheinungsbild (für Besucher sichtbar) dieses Moduls zeigt.
:::

Um dieses Modul zu einer beliebigen Seite oder einem Beitrag hinzuzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_transfer_results]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Transfer-Ergebnisse“** auswählst.

### Parameter

Die folgenden Parameter stehen im Shortcode zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| `layout` | `list` | `list` zeigt eine breite Karte pro Zeile, `grid` zeigt mehrere. Besucher können mit den Schaltflächen **Liste** und **Raster** wechseln. |
| `columns` | `2` | Karten pro Zeile in der Rasteransicht (1 bis 4). |
| `order` | `asc` | `asc` listet die günstigsten zuerst, `desc` die teuersten zuerst. Die Seite öffnet sich in dieser Reihenfolge und wird beim Laden nicht erneut sortiert. |
| `show_price` | `1` | Preis auf jeder Karte. |
| `show_booking_button` | `1` | Die Schaltfläche **Auswählen**. |
| `show_passenger_count` | `1` | „Bis zu N Passagiere“ auf jeder Karte. |
| `show_luggage_info` | `1` | Die Gepäckkapazität auf jeder Karte. |
| `show_route_info` | `1` | Die Entfernung auf jeder Karte. |
| `show_vehicle_details` | `1` | Die Fahrtdauer auf jeder Karte. |
| `show_favorite_button`, `show_compare_button` | `1` | Die Schaltflächen für Favoriten und Vergleich. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | Die Route, Datum und Uhrzeit sowie Personen und Gepäckstücke in der Suchzusammenfassung. |

## Was die Seite anzeigt

- **Deine Suche:** Die Route, Datum und Uhrzeit sowie die Anzahl der Personen und Gepäckstücke, mit einem Link **Suche ändern** zurück zum Suchformular.
- **Fahrzeugtyp:** Eine Reihe von Filtern (**Alle** und jeder Fahrzeugtyp) mit der Anzahl der Fahrzeuge auf der Route.
- **Sortierung:** **Preis: aufsteigend**, **Preis: absteigend** oder **Kapazität: größte zuerst**.
- **Liste oder Raster:** Jedes Fahrzeug ist eine eigene Karte mit Foto, Typ, Kapazität, Gepäck und Fahrtdauer sowie dem Preis **Gesamtsumme**. Wenn mehrere Personen reisen, wird zusätzlich der Preis pro Person angezeigt. Auf dem Smartphone zeigt die Karte den Preis, die Favoriten-Schaltfläche und **Auswählen** in einer Zeile.
- **Anbieterzeile:** Ein Fahrzeug, das einem Anbieter gehört, trägt ein Etikett **Händler**, den Namen des Anbieters (ein Link zum Profil des Anbieters) und die Bewertung des Anbieters, sofern vorhanden.
- **Auswählen:** Öffnet den Dialog **Vervollständigen Sie Ihre Fahrt** (Flugnummer bei einer Abholung am Flughafen, Zusatzleistungen und Gesamtbetrag) und legt den Transfer anschließend in den Warenkorb. Siehe [VIP-Transfer](../vip-transfer.md).
- **Keine Ergebnisse:** „Keine Transfers gefunden“ mit einer Schaltfläche **Suche ändern**.

## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der konfigurierten Spaltenanzahl oder Breite.

### 🚀 Leistungsorientiert
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

## Hinweise für Entwickler

- **HTML-Struktur:** Die Seite ist in ein Element mit der Klasse `.rvs-transfer-results` eingeschlossen; jede Fahrzeugkarte verwendet `.rvs-transfer-card`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.

## Zusammenfassung des Abschnitts
- Die Ergebnisseite zeigt eine Karte pro Fahrzeug mit Typfilter, Sortierung, Listen- oder Rasteransicht und der Anbieterzeile.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Ergebnisseite neu gestaltet: Routenzusammenfassung, Typfilter, Sortierung, Liste und Raster, Anbieterzeile; Parameter aufgeführt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
