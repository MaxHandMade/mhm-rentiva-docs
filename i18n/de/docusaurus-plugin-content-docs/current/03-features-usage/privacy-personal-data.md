---
id: privacy-personal-data
title: "Datenschutz und personenbezogene Daten"
sidebar_label: "Datenschutz"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva klinkt sich in die WordPress-eigenen Werkzeuge für personenbezogene Daten ein. Wenn ein Kunde wissen möchte, welche Daten du über ihn gespeichert hast, oder deren Löschung verlangt, bearbeitest du die Anfrage unter **Werkzeuge > Personenbezogene Daten exportieren** und **Werkzeuge > Personenbezogene Daten löschen**, und MHM Rentiva ergänzt beide um seine Daten. Außerdem fügt es deinem Leitfaden für die Datenschutzerklärung einen fertigen Abschnitt hinzu.

> Mit **(Pro)** gekennzeichnete Teile erfordern **MHM Rentiva Pro**. Sie funktionieren auch nach Ablauf einer Lizenz weiter, weil die Daten und die Rechte des Kunden an ihnen bestehen bleiben.

---

## Personenbezogene Daten exportieren

Gib die E-Mail-Adresse des Kunden ein; der Export sammelt Folgendes (die WordPress-eigenen Werkzeuge exportieren das WordPress-Konto und die von WooCommerce die Rechnungsfelder). Nachrichtenverläufe sind nicht Teil der Inhaltsdatei aus **Werkzeuge > Daten exportieren**; sie werden ausschließlich hier exportiert:

| Gruppe | Was enthalten ist |
| :--- | :--- |
| **MHM Rentiva-Buchungen** | Jede Buchung der Person, einschließlich Gastbuchungen (zugeordnet über die E-Mail-Adresse): Nummer, Status, Fahrzeug, Abhol- und Rückgabedatum, Name, E-Mail, Telefon, Notizen, Gesamtbetrag, Zahlungsstatus, Angaben zu Stornierung und Erstattung, Link zum Zahlungsbeleg und Notiz, die Zeile **Mietvertrag akzeptiert** (Datum und Textversion) sowie die Verlaufsnotizen der Buchung, einschließlich Mitarbeiternotizen. Wer storniert hat und das interne Aktionsprotokoll werden nicht exportiert. |
| **MHM Rentiva-Kontaktnachrichten** | Datum, Typ, Name, E-Mail, Telefon, Firma, Nachricht, Einwilligung, IP-Adresse, Browser und Name des Anhangs. |
| **MHM Rentiva-E-Mail-Protokoll** | Datum und Betreff der gesendeten E-Mails. |
| **MHM Rentiva-Kontodaten** | Telefon, Adresse, Lieblingsfahrzeuge, Fahrzeuge zum Vergleichen, letzte Anmeldung und Aktivität sowie die Benachrichtigungseinstellungen (Willkommens-E-Mail, Buchungsbenachrichtigungen, Marketing-E-Mails). |
| **MHM Rentiva Pro-Nachrichten (Pro)** | Die Nachrichtenverläufe der Person: Betreff, Buchungsnummer und jede Nachricht, mit Angabe, wer sie geschrieben hat (die Person, der Anbieter oder die Website), sowie die Meldung der Person an die Website, falls vorhanden. Ein Verlauf wird über die Adresse des Kontos gefunden und auch über die letzte Adresse eines inzwischen gelöschten Kontos. |
| **MHM Rentiva Pro-Nachrichten an Kunden (Pro)** | Was ein Anbieter an Kunden geschrieben hat, mit Datum, sowie die eigenen Meldungen des Anbieters an die Website. |
| **MHM Rentiva Pro-Anbieterdaten (Pro)** | Anbieterprofil, jede Bewerbung, jede Auszahlung (einschließlich abgelehnter, mit ihrem Status) und die Berichte, Seite für Seite. Das Bankkonto (IBAN) erscheint **nur mit den letzten 4 Ziffern**. |
| **MHM Rentiva Pro-Anbieterverwarnungen und -sperre (Pro)** | Die Verwarnungen der Website an einen Anbieter (Grund, Notiz, Datum, der Verlauf, aus dem sie stammt, wann der Anbieter sie gelesen hat und wann sie zurückgenommen wurde) sowie der Sperreintrag, falls der Anbieter gekündigt und gesperrt wurde (Datum, Grund). Nach Aufhebung einer Sperre wird der Eintrag über die Adresse gefunden und zeigt die Adresse nicht mehr im Klartext. |
| **MHM Rentiva Pro-Einwilligungsnachweise (Pro)** | Wann die Datenschutzeinwilligung erteilt oder widerrufen wurde. |

---

## Personenbezogene Daten löschen

Die Löschung folgt diesen Regeln:

- **Buchungen:** Abgeschlossene, stornierte, erstattete und nicht wahrgenommene Buchungen werden **anonymisiert**: Name, Kontaktdaten und Notizen werden entfernt; Datum, Fahrzeug und Betrag bleiben für deine Buchhaltung erhalten, und die Kopie in der Position der verknüpften WooCommerce-Bestellung wird ebenfalls anonymisiert. Ausstehende, bestätigte oder laufende Buchungen werden **behalten** und im Ergebnis aufgeführt, da bei einer laufenden Miete weiterhin jemand erreichbar sein muss. Führe die Löschung erneut aus, sobald sie beendet sind. Kann eine Buchung nicht vollständig anonymisiert werden, weist das Ergebnis darauf hin; führe die Löschung dann in 15 Minuten erneut aus.
- **Kontaktnachrichten, E-Mail-Protokoll und Bewerbungsprotokoll:** werden gelöscht.
- **Kontodaten:** Die MHM Rentiva-Kontodaten werden gelöscht. Das WordPress-Benutzerkonto wird **nicht** gelöscht; lösche es bei Bedarf unter **Benutzer**. Hatte der Kunde eine E-Mail-Benachrichtigung **ausgeschaltet**, bleibt diese Einstellung erhalten, damit das gelöschte Konto nicht erneut E-Mails erhält.
- **Verknüpfte WooCommerce-Bestellungen** behalten ihre Rechnungsdaten gemäß deiner WooCommerce-Datenschutzeinstellung.
- **Nachrichten (Pro):** Die Verläufe der Person werden vollständig gelöscht, einschließlich deiner Antworten. Ein Verlauf mit einer offenen Meldung bleibt bestehen, bis du die Meldung schließt, und das Ergebnis weist darauf hin.
- **Nachrichten an Kunden (Pro):** Die Verläufe eines Anbieters bleiben bei den Kunden erhalten, geschlossen und ohne Namen und Kontaktdaten des Anbieters.
- **Anbieterdaten (Pro):** Bewerbungen, Auszahlungen, das Kontobuch und Berichte werden aufgrund gesetzlicher Aufbewahrungspflichten **behalten**, und das Ergebnis weist darauf hin.
- **Anbieterverwarnungen und -sperre (Pro):** Die Verwarnungen werden gelöscht und der Vertrauenswert des Anbieters wird neu berechnet. Der Sperreintrag wird zur Missbrauchsvermeidung **behalten**, damit sich eine gesperrte Adresse nicht erneut bewerben kann, und das Ergebnis weist darauf hin. Können die Verwarnungen in diesem Moment nicht gelöscht werden, fordert dich das Ergebnis auf, die Löschung erneut auszuführen.
- **Einwilligungsnachweise (Pro):** werden gelöscht. Das Ergebnis erinnert dich außerdem daran, dass Kopien in Berichts-Caches innerhalb von 24 Stunden aktualisiert werden.

---

## Text für den Datenschutz-Leitfaden

Unter **Einstellungen > Datenschutz** (dem Leitfaden für die Datenschutzerklärung) fügt MHM Rentiva zwei Vorschläge hinzu, die du in deine eigene Datenschutzerklärung kopierst. Behalte, was auf deine Website zutrifft, und passe die Aufbewahrungsfristen an:

- **MHM Rentiva:** Abschnitte für **Buchungen**, **Kontaktformular**, **E-Mails und Protokolle** und **Dein Konto**, dazu ein Hinweis, dass mit den Datenbank-Werkzeugen von MHM Rentiva erstellte Datenbank-Backups diese Daten enthalten und durch eine Löschanfrage nicht verändert werden: Lösche alte Backups selbst.
- **MHM Rentiva Pro (Pro):** Abschnitte für **Nachrichten** (einschließlich dessen, dass ein Anbieter den Vornamen und die Initiale des Kunden sieht und dass Kontaktdaten verborgen bleiben, bis eine Buchung bestätigt ist), **Anbieter** (einschließlich der Verwarnungen und des Sperreintrags) und **Einwilligung**, dazu ein Hinweis, dass Berichts-Caches Kopien von Kundennamen und E-Mail-Adressen bis zu 24 Stunden lang enthalten, dass in `uploads/mhm-rentiva-exports/` gespeicherte Berichts-CSV-Dateien nicht automatisch gelöscht werden (lösche sie, wenn du sie nicht mehr benötigst) und dass das Administrator-Prüfprotokoll, das erfasst, welcher Mitarbeiter Bank- oder Dokumentdaten angesehen hat, aufbewahrt wird.

---

## Datenschutz-Einstellungen in Mein Konto (Pro)

Kunden sehen diese in **Mein Konto**:

- **Karte zur Datenschutzeinwilligung:** Solange der Kunde keine Einwilligung erteilt hat, erscheint oben im Dashboard von Mein Konto innerhalb der Seite eine Karte mit **Akzeptieren** und **Ablehnen**. Sie ist kein Pop-up mehr, das über anderen Seiten erscheint.
- Bereich **Datenschutz-Einstellungen**: **Datenexport anfordern**, **Datenlöschung anfordern** und, erst nachdem der Kunde seine Einwilligung erteilt hat, **Einwilligung widerrufen**.

**Datenexport anfordern** und **Datenlöschung anfordern** starten eine Standard-WordPress-Anfrage, die der Kunde per E-Mail bestätigt (eine neue Bestätigungs-E-Mail kann alle 10 Minuten gesendet werden). Nach der Bestätigung bearbeitest du die Anfrage über die oben genannten **Werkzeuge**-Seiten. Die auf der Karte angezeigte Einwilligung ist dieselbe Antwort, die die Einwilligungsprüfung des Buchungsformulars ausliest.

:::info Geändert in 6.4.0
Export und Löschung personenbezogener Daten, der Text für den Datenschutz-Leitfaden und die Anfragen in Mein Konto sind neu in 6.4.0. **Einwilligung widerrufen** erscheint jetzt erst, nachdem der Kunde seine Einwilligung erteilt hat, und die Einwilligungskarte befindet sich oben im Dashboard von Mein Konto, statt sich in einem Feld über der Seite zu öffnen.
:::

---

### Zusammenfassung des Abschnitts
- Verwende **Werkzeuge > Personenbezogene Daten exportieren / löschen**; MHM Rentiva ergänzt Buchungen, Kontaktnachrichten, E-Mail-Protokoll, Kontodaten und das Bewerbungsprotokoll (nur Löschung). Pro ergänzt Nachrichten, Anbieterdaten, Anbieterverwarnungen und Sperreinträge sowie Einwilligungsnachweise.
- Abgeschlossene Buchungen werden anonymisiert, laufende werden behalten.
- Kopiere die Abschnitte des Datenschutz-Leitfadens in deine Datenschutzerklärung.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Verläufe sind nicht in der Datei aus **Werkzeuge > Daten exportieren** enthalten und werden über die letzte Adresse eines gelöschten Kontos gefunden; Export- und Löschfunktionen für Anbieterverwarnungen, den Sperreintrag und Nachrichten an Kunden. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Seite erstellt: Export und Löschung personenbezogener Daten, Text für den Datenschutz-Leitfaden, Datenschutz-Einstellungen in Mein Konto. |
