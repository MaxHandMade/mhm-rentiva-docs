---
title: "Kontonachrichten"
description: "Anleitung und technische Referenz für das Modul „Kontonachrichten“."
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung, oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt das Modul „Kontonachrichten“: den Bildschirm, auf dem ein angemeldeter Kunde Unterhaltungen liest und schreibt. Es ist der Tab **Nachrichten** in „Mein Konto“ und kann auch auf jeder beliebigen Seite platziert werden.
:::

# 🚗 Kontonachrichten

## Inhalt
- Verwendung
- Was der Kunde sieht
- Funktionen
- Hinweise für Entwickler

Das Modul „Kontonachrichten“ zeigt einem Kunden seine Unterhaltungen mit den Anbietern, an die er sich gewandt hat, und mit der Website-Verwaltung. Administratoren lesen dieselben Unterhaltungen unter **MHM Rentiva > Nachrichten**; siehe [Nachrichtensystem](../messages.md).

## Verwendung

:::tip BILD FOLGT IN KÜRZE
Hier wird ein Screenshot ergänzt, der die Frontend-Ansicht (für Kunden) dieses Moduls zeigt.
:::

Um dieses Modul zu einer beliebigen Seite oder einem Beitrag hinzuzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_messages]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Kontonachrichten“** auswählst, oder mit dem Elementor-Widget **Meine Nachrichten**. Ein Besucher, der nicht angemeldet ist, wird zuerst zur Anmeldung aufgefordert.

### Parameter

Die folgenden Parameter stehen im Shortcode zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` blendet die Navigation von „Mein Konto“ über den Nachrichten aus. |
| `show_thread_preview` | `0` | `1` zeigt die ersten Wörter der letzten Nachricht unter jedem Betreff an. |
| `class` | `(empty)` | Fügt dem Modul deine eigene CSS-Klasse hinzu. |

Die Option **Navigation ausblenden** wird in den Editoren nicht mehr angeboten. Bei aktivem WooCommerce (MHM Rentiva setzt es voraus) hatte sie nie eine Wirkung, daher sehen Seiten, die sie noch enthalten, unverändert aus.

## Was der Kunde sieht

- **Die Liste und die Unterhaltung** stehen nebeneinander; auf einem Smartphone sieht der Kunde jeweils nur eines davon. Jede Zeile zeigt, mit wem die Unterhaltung geführt wird, den Betreff, wie lange die letzte Aktivität zurückliegt, und eine Markierung (zum Beispiel **Neue Antwort**, **Wartet auf Antwort**, **Beantwortet** oder **Geschlossen**). Die Filter **Alle**, **Anbieter** und **Website-Verwaltung** grenzen die Liste ein.
- **Neue Nachricht:** Der Kunde wählt unter **An** eine seiner Buchungen (eine Buchung eines Fahrzeugs eines Anbieters geht an den Anbieter, eine Buchung eines eigenen Fahrzeugs der Website an die Website-Verwaltung) oder ein allgemeines Thema. Eine **Kategorie** wird nur bei einem allgemeinen Thema abgefragt. Eine Frage aus dem Profil eines Anbieters oder von einer Fahrzeugseite öffnet ein kürzeres Formular, **Frage an** den Anbieter oder die Website-Verwaltung, mit einer optionalen Liste **Welches Fahrzeug?**.
- **Innerhalb einer Unterhaltung** kann der Kunde antworten, **Der Website-Verwaltung melden** (eine kurze Notiz, die nur die Website-Verwaltung liest) und die Unterhaltung schließen. In einer geschlossenen Unterhaltung kann nicht mehr geschrieben werden.
- **Telefonnummern, E-Mail-Adressen und Links**, die die andere Seite schreibt, werden verborgen, bis der Kunde eine bestätigte Buchung bei diesem Anbieter hat; eine kleine Markierung wie „Telefon verborgen“ zeigt an, wo etwas entfernt wurde.
- **Limits:** Eine Nachricht umfasst höchstens 2.000 Zeichen, und ein Kunde kann pro Stunde 5 neue Unterhaltungen beginnen und 30 Nachrichten senden. Eine zweite Frage zum selben Fahrzeug oder zur selben Buchung wird der offenen Unterhaltung hinzugefügt. Jedes Textfeld zeigt sein Limit an („Bis zu 2.000 Zeichen.“).

## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Liste und Unterhaltung nebeneinander.

### 🚀 Auf Leistung ausgelegt
- **Nicht gecacht:** Der Bildschirm zeigt die Unterhaltungen einer einzelnen Person, daher wird er bei jedem Aufruf auf dem Server gerendert und nie als gecachtes HTML vorgehalten.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

## Hinweise für Entwickler

- **HTML-Struktur:** Das Wurzelelement des Moduls hat die Klasse `.rvs-msgs`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.
- **REST:** Der Kundenbildschirm verwendet keine REST-Routen mehr; die alten `/customer/messages*`-Routen wurden entfernt. Siehe [Messaging REST](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` wird ausgelöst, wenn ein Kunde oder ein Anbieter eine Unterhaltung meldet. Seine Argumente sind die ID der Unterhaltung und die meldende Partei.

## Zusammenfassung des Abschnitts
- „Kontonachrichten“ ist der eigene Nachrichtenbildschirm des Kunden: Liste, Unterhaltung, neue Nachricht und Meldung.
- Kontaktdaten bleiben verborgen, bis eine Buchung bestätigt ist, und Limits schützen Anbieter vor einer Flut von Nachrichten.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Navigation ausblenden wurde aus den Editoren entfernt (ohne Wirkung). |
| 01.12.2026 | Pro 6.7.0 | Bildschirm neu aufgebaut: Liste und Unterhaltung nebeneinander, Formulare für neue Nachrichten und Fragen an Anbieter, Meldung, Limits. Parameter `hide_nav` und `show_thread_preview` dokumentiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch eingeordnet und Bildplatzhalter hinzugefügt. |
