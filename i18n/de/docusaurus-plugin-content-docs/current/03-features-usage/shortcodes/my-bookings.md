---
title: "Kontobuchungen"
description: "Nutzungsleitfaden und technische Referenz für das Modul „Account Bookings“."
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite beschreibt das Modul „Account Bookings“ als Standardreferenz und deckt sowohl technische als auch betriebliche Aspekte ab.
:::

# 🚗 Kontobuchungen

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Modul „Account Bookings“ dient dazu, **Konto**-Buchungsprozesse auf der MHM Rentiva-Plattform zu verwalten und Besuchern anzuzeigen.

## Verwendung

:::tip BILD FOLGT IN KÜRZE
Hier wird ein Screenshot ergänzt, der die Frontend-Ansicht (für Besucher) dieses Moduls zeigt.
:::

Um dieses Modul zu einer beliebigen Seite oder einem Beitrag hinzuzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_my_bookings limit="10"]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Account Bookings“** auswählst.

### Parameter

Folgende Parameter stehen im Shortcode zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| `limit` | `10` | Maximale Anzahl der anzuzeigenden Einträge. |
| `status` | `(empty)` | Steuert das **Workflow**-Verhalten des Moduls. |
| `order` | `DESC` | Steuert die **allgemeine** Sortierrichtung des Moduls. |
| `hide_nav` | `false` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |

Die Optionen **Navigation ausblenden** und **Fahrzeugbild anzeigen** werden in den Editoren nicht mehr angeboten. Bei aktivem WooCommerce (MHM Rentiva setzt es voraus) hatten sie nie eine Wirkung, daher sehen Seiten, die sie noch enthalten, unverändert aus.


## Die Seite „Mein Konto“ {#my-account-page}

Die Bildschirme für Buchungen, Favoriten, Zahlungen und Nachrichten befinden sich auf der WooCommerce-Seite **Mein Konto**. Das Menü ist eine **einzelne Reihe von Tabs über dem Inhalt**. Tabs, die nicht in die Seitenbreite passen, landen in einem Menü **Mehr**, und auf dem Smartphone lässt sich die Reihe seitlich scrollen. Ein Tab zeigt eine Anzahl an, wenn es etwas zu zählen gibt, zum Beispiel „Meine Buchungen (2)“ für bevorstehende Buchungen.

### Buchungsdetails

Öffne eine Buchung, um Fahrzeug, Daten, Beträge und Zeitverlauf zu sehen.

Restzahlungsbestellungen erscheinen in der Zeitleiste als **Restbetrag bezahlt** (seit 6.6.1).

- **Abholung** und **Rückgabe** zeigen Datum und Uhrzeit, jeweils mit dem Standort darunter.
- Bei einer **Transfer**-Buchung lautet die zweite Zeile **Ankunft**: Die Abholzeile zeigt den Abfahrtsort und die Ankunftszeile das Ziel, und der Zeitverlauf verwendet dieselben beiden Orte. Die druckbare Zusammenfassung zeigt **Strecke** (Start → Ziel). Bei einer Miete wird weiterhin der Standort des Fahrzeugs angezeigt.
- Wenn für die Buchung ein Restbetrag offen ist, öffnet ein Button **Restbetrag bezahlen** eine Zahlung dafür. Wird der Restbetrag online bezahlt, zeigt die Buchung außerdem, bis wann zu zahlen ist und was passiert, wenn nicht gezahlt wird (siehe [Restzahlung](../../02-core-configuration/payments.md#remaining-payment)). Für eine solche Buchung wird kein Hochladen eines Belegs angeboten.
- Wird der Restbetrag bei der Abholung bezahlt und ist die Anzahlung noch nicht eingegangen, wird **Restbetrag bezahlen** nicht angezeigt. Die Buchung zeigt „Deine Anzahlung ist noch nicht eingegangen. Wir melden uns wegen der Zahlung bei dir.“
- Ein Überweisungsbeleg kann ein JPG, PNG oder PDF bis 5 MB sein (oder das Upload-Limit des Servers, falls es niedriger ist).

![Buchungsdetails in „Mein Konto“](/img/docs/screens/account-booking-remaining.webp)

*Mein Konto > Details einer Buchung mit Anzahlung, deren Restbetrag online bezahlt wird*

## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der eingestellten Spaltenanzahl oder Breite.

### 🚀 Leistungsorientiert
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

## Hinweise für Entwickler

- **HTML-Struktur:** Alle Container beginnen mit der Klasse `.mhm-rentiva-my-bookings-wrapper`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.

## Zusammenfassung des Abschnitts
- Die Seite „Account Bookings“ wurde an die Standardstruktur der Dokumentation mit einheitlichen Referenzüberschriften angepasst.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 15.12.2026 | 6.6.1 | Restzahlungsbestellungen erscheinen in der Buchungszeitleiste als **Restbetrag bezahlt**. |
| 03.12.2026 | 6.5.2 | Kein Restbetrag bezahlen, bevor die Anzahlung eingegangen ist; Größenlimit für Belege. |
| 02.12.2026 | 6.5.1 | Navigation ausblenden und Fahrzeugbild anzeigen wurden aus den Editoren entfernt (ohne Wirkung). |
| 01.12.2026 | 6.5.0 | Menü „Mein Konto“ als Tab-Reihe mit einem Menü „Mehr“; Start und Ziel des Transfers in den Buchungsdetails; Zeilen zur Restzahlung. |
| 11.10.2026 | 6.2.0 | `orderby` entfernt: 6.2.0 liest es nicht mehr aus. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
