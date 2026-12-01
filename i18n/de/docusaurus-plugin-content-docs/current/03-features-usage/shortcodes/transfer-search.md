---
title: "Transfer-Suchformular"
description: "Bedienungsanleitung und technische Referenz für das Modul „Transfer-Suchformular“."
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Unter [Editionen — Lite vs. Pro](/docs/) findest du die vollständige Aufteilung, oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt das Modul „Transfer-Suchformular“ als Standardreferenz und deckt dabei sowohl technische als auch betriebliche Aspekte ab.
:::

# 🚗 Transfer-Suchformular

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Transfer-Suchformular ist die Suchleiste, mit der Besucher nach einem **Transfer** suchen. Sie wählen aus, wo der Transfer beginnt und endet, wann er stattfindet und wie viele Personen und Gepäckstücke mitkommen, und die [Ergebnisseite](./transfer-results.md) zeigt die Fahrzeuge an, die diesen Transfer durchführen können.

## Verwendung

:::tip BILD FOLGT IN KÜRZE
Hier wird ein Screenshot ergänzt, der das Frontend-Erscheinungsbild (für Besucher sichtbar) dieses Moduls zeigt.
:::

Um dieses Modul in eine beliebige Seite oder einen Beitrag einzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_transfer_search]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Transfer-Suchformular“** auswählst.

### Parameter

Folgende Parameter stehen im Shortcode zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| `button_text` | leer | Text der Suchschaltfläche. Bei leerem Wert wird „Transfer suchen“ angezeigt. |
| `show_pickup` | `1` | `0` blendet das Feld **Von** aus. |
| `show_dropoff` | `1` | `0` blendet das Feld **Zielort** aus. |

## Was die Leiste enthält

- **Von** und **Zielort:** Listen der Standorte, die für Transfers verfügbar sind. Eine Schaltfläche zwischen ihnen vertauscht die beiden. Wird für beide derselbe Ort gewählt, wird dies abgelehnt, ebenso ein Paar, zwischen dem es keine Route gibt.
- **Datum** und **Uhrzeit.**
- **Passagiere und Gepäck:** Eine Schaltfläche, die eine kurze Zusammenfassung anzeigt, zum Beispiel „2 Passagiere · 1 Gepäckstück“. Sie öffnet Zähler für **Erwachsene** (ab 12 Jahren, mindestens 1), **Kinder** (bis 11 Jahre), **Große Gepäckstücke** und **Kleine Gepäckstücke**; mit **Fertig** wird sie geschlossen.
- **Transfer suchen:** Öffnet die Ergebnisseite.

Ein Link aus dem Bereich [beliebte Routen](./popular-routes.md) öffnet die Leiste mit bereits ausgewähltem **Von** und **Zielort** (die Abfrageparameter `origin_id` und `destination_id`).

## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der konfigurierten Spaltenanzahl bzw. Breite.

### 🚀 Leistungsorientiert
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

## Hinweise für Entwickler

- **HTML-Struktur:** Die Leiste ist in ein Element mit der Klasse `.rvs-transfer-search` eingebettet.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.

## Zusammenfassung des Abschnitts
- Die Suchleiste erfasst eine Route, ein Datum, eine Uhrzeit und ein kombiniertes Steuerelement für Passagiere und Gepäck.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Suchleiste neu gestaltet: Tausch-Schaltfläche und ein gemeinsames Steuerelement für Passagiere und Gepäck; Parameter aufgelistet. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
