---
title: "Buchungsformular"
description: "Bedienungsanleitung und technische Referenz für das Modul „Buchungsformular“."
sidebar_position: 8
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite beschreibt das Modul „Buchungsformular“ als Standardreferenz und deckt sowohl technische als auch betriebliche Aspekte ab.
:::

# 🚗 Buchungsformular

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Modul „Buchungsformular“ dient dazu, **Buchungs**prozesse auf der MHM Rentiva-Plattform zu verwalten und Besuchern darzustellen.

## Verwendung

![Frontend-Ansicht dieses Shortcodes](/img/docs/screens/sc-booking-form.webp)

Um dieses Modul zu einer beliebigen Seite oder einem Beitrag hinzuzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Buchungsformular“** auswählst.

### Parameter

Innerhalb des Shortcodes stehen die folgenden Parameter zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Steuert das **Funktions**-Filterverhalten des Moduls. |
| `start_date` | `(empty)` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `end_date` | `(empty)` | Steuert das **Ablauf**verhalten des Moduls. |
| `show_vehicle_selector` | `1` | Steuert das **allgemeine** Anzeigeverhalten des Moduls. |
| `default_days` | `(from settings)` | Steuert das **Ablauf**verhalten des Moduls. |
| `show_addons` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |
| `class` | `(empty)` | Steuert das **allgemeine** Layoutverhalten des Moduls. |
| `redirect_url` | `(empty)` | Steuert das **Ablauf**verhalten des Moduls. |
| `enable_deposit` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |
| `form_title` | `(empty)` | Steuert das **Inhalts**verhalten des Moduls. |
| `show_vehicle_info` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |
| `show_time_select` | `1` | Sichtbarkeitsschalter. `1` (an) oder `0` (aus). |

### Anzahlung und Restzahlung

Wenn **Restzahlung** auf **Online, bis zum Ende des Zeitraums für die kostenlose Stornierung** eingestellt ist (siehe [Restzahlung](../../02-core-configuration/payments.md#remaining-payment)), lautet die Anzahlungsoption „Zahle jetzt die Anzahlung und den Restbetrag online, bevor der Zeitraum für die kostenlose Stornierung endet“. Die Anzahlungsoption wird nicht angeboten, wenn die Abholung näher liegt als die Stunden für die kostenlose Stornierung plus 24 Stunden; der Kunde zahlt dann den vollen Betrag. Eine auf diese Weise vorgenommene Buchung wird separat bezahlt: Sie kann sich den Warenkorb nicht mit anderen Artikeln teilen, und Gutscheine können nicht verwendet werden.


## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der konfigurierten Spaltenanzahl oder Breite.

### 🚀 Leistungsorientiert
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten geladen, auf denen das Modul verwendet wird.

## Gut zu wissen

### Mietvertrag
Wenn du **Mietvertrag erforderlich** aktivierst (siehe [Buchungseinstellungen](../../02-core-configuration/booking-settings.md)), zeigt das Formular unterhalb der Zusatzleistungen einen Abschnitt **Mietvertrag** an: ein scrollbares Textfeld und eine Checkbox **Ich habe den Mietvertrag gelesen und akzeptiere ihn.** Ein Kunde, der sie nicht anhakt, sieht „Akzeptiere den Mietvertrag, um deine Buchung abzuschließen.“, und die Buchung wird abgelehnt – im Browser und erneut auf dem Server. Datum und Uhrzeit der Zustimmung sowie die Version des Textes werden mit der Buchung gespeichert. Die Meldung erscheint nur einmal unter dem Feld, und der Tastaturfokus springt dorthin.

Wenn du den Text bearbeitest, während ein Kunde die Seite bereits geöffnet hat (oder eine zwischengespeicherte Kopie davon), wird seine Übermittlung mit „Der Mietvertrag wurde geändert. Lade die Seite neu und prüfe ihn vor der Buchung.“ abgelehnt, und er prüft den neuen Text. Bei Transfer-Buchungen wird der Vertrag nicht angezeigt.

### Rückgabe- und Abholdatum
- Liegt die Rückgabe vor der Abholung (oder fällt sie auf denselben Zeitpunkt), meldet das Formular „Das Rückgabedatum muss nach dem Abholdatum liegen.“ und hält **Buchung vornehmen** gesperrt, bis die Daten korrigiert sind.
- Eine bereits verstrichene Abholzeit kann von einem Kunden weder berechnet noch gebucht werden: „Die Abholzeit ist bereits verstrichen. Bitte wähle ein späteres Datum oder eine spätere Uhrzeit.“ Ein Administrator kann eine vergangene Buchung weiterhin manuell eintragen.

### Zeiten und Daten, die das Formular annimmt
- Abhol- und Rückgabezeiten stehen in halben Stunden zur Wahl; eine auf der Fahrzeugseite gewählte Abholung um 10:30 bleibt erhalten.
- Wird das Formular mit einem Abholdatum geöffnet, das nicht buchbar ist (vergangen, derselbe Tag bei abgeschalteter Option oder zu weit im Voraus), nennt es den Grund und beginnt mit leeren Datumsfeldern.
- Das Rückgabedatum darf um bis zu die maximale Mietdauer hinter der Grenze für Vorausbuchungen liegen. Eine lange Miete, die innerhalb der Grenze beginnt, wird nicht gekürzt.
- Besucher können kein [Beispielfahrzeug](../setup-wizard.md#sample-vehicles) wählen.

### Tage, die das Fahrzeug belegt
Sobald ein Fahrzeug gewählt ist, zeigen die Kalender für Abholung und Rückgabe, was der Kalender auf der Fahrzeugseite zeigt. Tage, die eine andere Buchung belegt, und Tage, die du von Hand gesperrt hast, sind rot, durchgestrichen und nicht wählbar.

- **Abholung:** Der Tag, an dem eine andere Miete beginnt, ist nicht wählbar. Der Tag, an dem eine Miete endet („frei ab \<Uhrzeit>“), ist wählbar.
- **Rückgabe:** Nach der Wahl der Abholung darf der Zeitraum den ersten belegten Tag nicht überschreiten. Freie Tage dahinter sind grau: Sie sind nicht gebucht, mit dieser Abholung aber nicht erreichbar.
- Der Tag, an dem eine andere Miete beginnt, kann der letzte Rückgabetag sein, wenn die Rückgabezeit nicht später liegt als die Uhrzeit, bis zu der der Kalender diesen Tag als frei zeigt: der Beginn dieser Miete, früher, wenn du einen Puffer zwischen Mieten eingestellt hast.
- Ein Tag mit nur einer kurzen Belegung darin (einige Stunden, zum Beispiel eine vom Personal eingetragene Buchung) bleibt für eine Rückgabe vor dieser Belegung und eine Abholung danach offen.

Die Konfliktprüfung des Servers bleibt unverändert.

### Wenn das Fahrzeug belegt ist
Ist das gewählte Fahrzeug für diese Daten bereits gebucht, meldet das Formular „Das ausgewählte Fahrzeug ist nicht verfügbar, aber wir können ähnliche Fahrzeuge vorschlagen:“ und listet freie Fahrzeuge für dieselben Daten auf, jeweils mit einem Button **Dieses Fahrzeug auswählen**, der die Daten beibehält.

:::info Seitencache nach dem Update auf 6.4.0
Leere nach dem Update einmal deinen Seitencache. Siehe [Leistung & Cache](../../06-faq/performance-cache.md).
:::

## Hinweise für Entwickler

- **HTML-Struktur:** Alle Container beginnen mit der Klasse `.mhm-rentiva-booking-form-wrapper`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.

## Zusammenfassung des Abschnitts
- Die Seite „Buchungsformular“ wurde mit einheitlichen Referenzüberschriften an die Standard-Dokumentationsstruktur angepasst.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 27.12.2026 | 6.8.0 | Halbe Stunden; nicht buchbares Abholdatum öffnet ein leeres Formular mit Grund; Rückgabe hinter der Vorausbuchungsgrenze; Beispielfahrzeuge. |
| 15.12.2026 | 6.6.2 | Die Kalender für Abholung und Rückgabe zeigen Tage, die eine andere Buchung belegt, und von Hand gesperrte Tage. |
| 02.12.2026 | 6.5.1 | Die Meldung zur Vereinbarung erscheint einmal unter dem Feld und erhält den Fokus. |
| 18.11.2026 | 6.4.0 | Mietvertrag, Datumsprüfungen und Vorschläge für ähnliche Fahrzeuge dokumentiert. |
| 01.12.2026 | 6.5.0 | Formulierung und Regeln der Anzahlungsoption bei Online-Restzahlung. |
| 11.10.2026 | 6.2.0 | `min_days`, `max_days`, `show_payment_options` und `default_payment` entfernt: 6.2.0 liest sie nicht mehr aus; die globalen Einstellungen gelten weiterhin. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
