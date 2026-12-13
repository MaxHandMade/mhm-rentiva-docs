---
id: export
title: "Export"
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Eine vollständige Gegenüberstellung findest du unter [Editionen — Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Der Export-Bildschirm schreibt deine Vermietungsdaten für Auswertungen, Buchhaltung oder Sicherungen in eine Datei. Du öffnest ihn über **MHM Rentiva > Export** oder über die Schaltfläche **Export** oben rechts in der Buchungsliste.

:::info Wer exportieren darf
Nur Benutzer mit der Berechtigung **manage options** (Administratoren) können den Bildschirm öffnen, eine Datei herunterladen oder die zugehörigen REST-Routen verwenden. Eine Rolle, die nur die WordPress-Berechtigung „export“ besitzt, wird mit einem 403-Fehler abgewiesen.
:::

---

## Auswählen, was exportiert wird

Drei Tabs, jeweils mit der Anzahl der enthaltenen Datensätze:

1. **Buchungen:** die Buchungsdatensätze mit Kunden-, Fahrzeug- und Zahlungsdetails.
2. **Fahrzeuge:** der Fahrzeugbestand mit Ausstattungsmerkmalen und Preisen.
3. **App-Protokolle:** die Protokolleinträge der Anwendung.

Der gewählte Tab wird in der Seitenadresse gespeichert.

![Bildschirm „Export“](/img/docs/screens/export-screen.webp)

*Export: Tabs, Filter, Vorschau, Dateibox und Exportverlauf*

---

## Filter

Das Feld **Welche Buchungen / Welche Fahrzeuge / Welche Einträge** grenzt die Datei ein. Ein leerer Filter berücksichtigt alle Datensätze.

| Tab | Filter |
| :--- | :--- |
| **Buchungen** | **Erstellt im Zeitraum** (Beliebiger Zeitraum, Heute, Gestern, Letzte 7 Tage, Letzte 30 Tage, Dieser Monat, Letzter Monat, Dieses Jahr, Letztes Jahr oder Benutzerdefinierter Zeitraum mit Start- und Enddatum), **Buchungsstatus**, **Zahlungsstatus**, **Zahlungsmethode** |
| **Fahrzeuge** | **Kategorie**, **Veröffentlichungsstatus** (Veröffentlicht oder Beliebiger Status), **Besitzer** (Alle Besitzer, Diese Website oder Anbieter) |
| **App-Protokolle** | **Erstellt im Zeitraum** |

Der Datumsfilter bezieht sich auf den Tag, an dem der Datensatz erstellt wurde, in der Zeitzone deiner Website. Ein Startdatum nach dem Enddatum wird abgewiesen, bevor etwas gesendet wird. Auf dem Smartphone lässt sich das Filterfeld einklappen.

## Vorschau

**Vorschau** zeigt, wie viele Datensätze passen, und eine Stichprobe von fünf Zeilen (eine Buchungsstichprobe enthält keine Kontaktdaten). Wenn du einen Filter änderst, wird die Vorschau geleert, sodass nie eine alte Anzahl neben neuen Filtern steht.

Wenn nichts passt, weist der Bildschirm darauf hin (bei Buchungen wird außerdem angezeigt, wann die erste bestätigte Buchung erfolgt ist), und die Download-Schaltfläche lautet **Nichts zum Herunterladen**. Eine leere Datei wird nie heruntergeladen; wenn du trotzdem eine leere Auswahl absendest, kehrst du mit einem Hinweis zum Bildschirm zurück.

## Das Dateifeld

- **Format:** **CSV** (lässt sich in Excel, Numbers und Google Sheets öffnen) oder **JSON** (zum Übertragen der Daten in ein anderes System).
- **Spalten in der Datei:** die Liste der Spalten, die die Datei enthalten wird.
- **Herunterladen:** Die Schaltfläche zeigt, sobald eine Vorschau vorliegt, wie viele Datensätze die Datei enthält.

### CSV-Dateien

- UTF-8 mit Byte Order Mark, damit Excel Buchstaben mit Akzenten und Umlaute korrekt liest.
- **Die Spaltenüberschriften sind in der Sprache der Website.** Datum und Uhrzeit sind in der **Zeit deiner Website** angegeben, im Format `2026-11-30 14:30`. Beträge haben zwei Dezimalstellen; IDs und Beträge bleiben Zahlen.
- Buchungsdateien enthalten: ID, Erstellt, Status, Zahlungsstatus, Gateway, Fahrzeug, Abholung, Rückgabe, Abholort, Rückgabeort, Fahrzeugstandort (heute), Gesamt, Gezahlter Betrag, Währung, Kundenname, Kunden-E-Mail und Kundentelefon. Die **Orte** für Abholung und Rückgabe werden nur bei Transfer-Buchungen ausgefüllt. **Fahrzeugstandort (heute)** ist der heutige Vermietungsstandort des Fahrzeugs, nicht der zum Zeitpunkt der Buchung, und bleibt bei Transfers leer.
- **Formel-Escaping:** Eine Zelle, die eine Tabellenkalkulation als Formel ausführen könnte (sie beginnt mit `=`, `+`, `-` oder `@`, mit oder ohne unsichtbare Zeichen davor), erhält ein vorangestelltes `'`, sodass sie als reiner Text geöffnet wird. Dieselbe Prüfung erfolgt nach einem `;`, `,`, Tabulator, `|` oder Zeilenumbruch innerhalb einer Zelle, da Tabellenkalkulationen in manchen Sprachen (etwa Türkisch und Deutsch) eine CSV-Datei bei `;` trennen. Das gilt für jede CSV- und XLS-Datei, die Pro schreibt: Exporte, Berichtsdateien und die Auszahlungs-CSV.

### JSON-Dateien

- Die Feldnamen sind englisch und fest vorgegeben. Datumsangaben sind im Format ISO 8601 mit dem Zeitzonen-Offset deiner Website; Zahlen sind Zahlen.
- Ein JSON-Export wird nicht bei 50 Zeilen abgeschnitten, und seine Anzahl an Datensätzen entspricht der Vorschau.

:::caution Veraltete JSON-Schlüssel, entfernt in 7.0
JSON-Dateien für Buchungen und Protokolle enthalten weiterhin den alten Schlüssel `date` (und bei Buchungen den alten Block `contact`) neben den neuen Schlüsseln `created` und `customer_name`, `customer_email`, `customer_phone`. Die alten Schlüssel werden in 7.0 entfernt; verwende die neuen.
:::

---

## Verlauf

Jede heruntergeladene Datei wird in die Tabelle **Verlauf** eingetragen: mit Datum, Datensatztyp, Format, Zeilenanzahl und Benutzer. Die Tabelle speichert die **letzten 50** Exporte. **Löschen** entfernt nur einen Eintrag aus dem Verlauf; die Datei selbst wird nicht gelöscht.

---

## Für Entwickler

Routen unter `/wp-json/mhm-rentiva/v1/admin/export/` (alle erfordern `manage_options`):

- `GET history` gibt den Verlauf zurück.
- `DELETE {id}` entfernt einen Verlaufseintrag.
- `POST preview` gibt die Anzahl der Datensätze und eine Stichprobe von fünf Zeilen für den gewählten Typ und die gewählten Filter zurück.

Die Datei selbst wird über einen einfachen Formular-POST an `admin-post.php` (Action `mhmrentiva_export`) mit einer Nonce erzeugt.

---

### Zusammenfassung des Abschnitts
- Exportiere Buchungen, Fahrzeuge oder App-Protokolle als CSV oder JSON, mit Filtern und Vorschau.
- Nur Administratoren (manage options) können exportieren; jede Tabellenkalkulationsdatei maskiert Formeln.
- Bei leerer Auswahl wird nichts heruntergeladen; der Verlauf speichert die letzten 50 Exporte.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Export neu aufgebaut: Tabs für Buchungen, Fahrzeuge und App-Protokolle, Filter, Vorschau, Dateifeld, Verlauf der letzten 50 Exporte. Berechtigung manage options erforderlich. CSV-Datumsangaben in der Zeit der Website, neue Buchungsspalten, Spaltenüberschriften in der Sprache der Website, JSON-Korrekturen, Formel-Escaping in jeder CSV- und XLS-Datei. Export-Schaltfläche in der Buchungsliste. |
| 12.05.2026 | 4.52.0 | Vollständige Migration zur React-SPA. Live-Vorschau der Datensätze, REST-gestützter Exportverlauf mit Löschen einzelner Einträge, beibehaltener CSV-Download über admin-post.php. ~780 Zeilen veraltetes PHP-Rendering entfernt. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 26.03.2026 | 4.23.0 | 4 kritische Export-Fehler behoben (post_type, Datensatzanzahl, Löschen im Verlauf, PHP-8-Typfehler). |
| 19.03.2026 | 4.21.2 | Exportmodule, Filteroptionen und Exportverlauf anhand der tatsächlichen Oberfläche erklärt. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |