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
| **MHM Rentiva-Buchungsdokumente** | Jedes Dokument der Buchungen der Person als eigene Zeile, zum Beispiel „Buchungsdokument: Fahrzeug-Übergabeprotokoll (Version 1)“: wann es versiegelt wurde, sein Fingerabdruck (sha256) und sein Inhalt sowie eine Zustellzeile für jede Art, auf die es übergeben wurde (per E-Mail gesendet, auf Papier übergeben, konnte nicht gesendet werden oder im Testmodus gesendet; die Testadresse wird nicht geschrieben). Wurde die Buchung entsperrt, sind Datum und Grund der Entsperrung enthalten. „Aufbewahrt bis“ erscheint nur, solange die Buchung aufbewahrt wird; eine entsperrte Buchung zeigt kein solches Datum. Mitarbeiter, die ein Dokument ausgestellt oder übergeben haben, und zusätzliche Fahrer werden nicht exportiert. |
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

- **Buchungen:** Abgeschlossene, stornierte, erstattete und nicht wahrgenommene Buchungen werden **anonymisiert**: Name, Kontaktdaten und Notizen werden entfernt; Datum, Fahrzeug und Betrag bleiben für deine Buchhaltung erhalten, und die Kopie in der Position der verknüpften WooCommerce-Bestellung wird ebenfalls anonymisiert. Die Dokumente und Zustellnachweise der Buchung werden mit ihr entfernt. Ausstehende, bestätigte oder laufende Buchungen werden **behalten** und im Ergebnis aufgeführt, da bei einer laufenden Miete weiterhin jemand erreichbar sein muss. Führe die Löschung erneut aus, sobald sie beendet sind.
- **Buchungen unter der Aufbewahrungssperre:** Eine Buchung, die durch die von dir festgelegte Aufbewahrungsfrist vollständig aufbewahrt wird (siehe [Mietdokumente](./rental-documents.md)), wird nicht anonymisiert. Das Ergebnis lautet „Buchung #N wird bis zum Ende der von dir festgelegten Aufbewahrungsfrist (Datum) vollständig aufbewahrt. Stelle die Anfrage nach diesem Datum erneut, damit sie anonymisiert wird.“, und die Anfrage wird abgeschlossen. Nach diesem Datum oder nachdem ein Administrator die Sperre aufgehoben hat, anonymisiert eine neue Anfrage die Buchung. Dokumente sind versiegelte Unterlagen, die Löschung bearbeitet also nie eines; sie entfernt sie nur zusammen mit einer anonymisierten Buchung. Kann eine Buchung nicht vollständig anonymisiert werden, weist das Ergebnis darauf hin; führe die Löschung dann in 15 Minuten erneut aus.
- **Kontaktnachrichten, E-Mail-Protokoll und Bewerbungsprotokoll:** werden gelöscht. Die E-Mail-Protokolleinträge einer aufbewahrten Buchung werden ebenfalls **behalten**, und das Ergebnis lautet „N E-Mail-Protokolleinträge werden bis zum Ende der Aufbewahrungsfrist ihrer Buchung aufbewahrt.“ Das betrifft die Dokument-E-Mails und die gewöhnlichen Bestätigungs- und Status-E-Mails.
- **Geplante Verarbeitung:** Wird die Buchung gerade bearbeitet, wenn die Anfrage eingeht (zum Beispiel wird gerade ein Dokument gesendet), wartet die Buchung etwa zwei Minuten, und die Löschung läuft erneut; das Ergebnis fordert dich auf, es noch einmal zu versuchen.
- **Kontodaten:** Die MHM-Rentiva-Kontodaten werden gelöscht. Das WordPress-Benutzerkonto wird **nicht** gelöscht; lösche es bei Bedarf unter **Benutzer**. Hatte der Kunde eine E-Mail-Benachrichtigung **ausgeschaltet**, bleibt diese Einstellung erhalten, damit das gelöschte Konto nicht erneut E-Mails erhält.
- **Verknüpfte WooCommerce-Bestellungen** behalten ihre Rechnungsdaten gemäß deiner WooCommerce-Datenschutzeinstellung.
- **Nachrichten (Pro):** Die Verläufe der Person werden vollständig gelöscht, einschließlich deiner Antworten. Ein Verlauf mit einer offenen Meldung bleibt bestehen, bis du die Meldung schließt, und das Ergebnis weist darauf hin. Ein Verlauf, dessen erste Nachricht oder eine Antwort zu einer Buchung gehört, die durch die von dir festgelegte Aufbewahrungsfrist aufbewahrt wird, wird **nicht** gelöscht: Das Ergebnis lautet „N Nachrichtenverläufe werden bis zum Ende der Aufbewahrungsfrist ihrer Buchung aufbewahrt.“ (das ist kein Fehler). Sobald die Frist endet oder die Sperre aufgehoben wird, löscht eine neue Anfrage ihn. Kann die Buchung nicht geprüft werden, wird der Verlauf ebenfalls nicht gelöscht, und das Ergebnis lautet „seine Buchung konnte nicht geprüft werden“.
- **Automatisches Leeren des Papierkorbs (Pro):** Ein Nachrichtenverlauf im Papierkorb, der zu einer aufbewahrten Buchung gehört, wird vom automatischen Leeren des WordPress-Papierkorbs (30 Tage) nicht gelöscht; er bleibt im Papierkorb, bis die Sperre endet. Das manuelle Löschen mit **Endgültig löschen** ist eine bewusste Handlung und wird nicht blockiert.
- **Automatische Kontenbereinigung (Pro):** Die Bereinigung inaktiver Kundenkonten behält einen Kunden, dessen Buchung unter der von dir festgelegten Aufbewahrungsfrist steht (auch Buchungen im Papierkorb) oder dessen Buchungen nicht gelesen werden können. Sie löscht oder anonymisiert dieses Konto nicht, auch dann nicht, wenn das Anonymisieren eingeschaltet ist.
- **Nachrichten an Kunden (Pro):** Die Verläufe eines Anbieters bleiben bei den Kunden erhalten, geschlossen und ohne Namen und Kontaktdaten des Anbieters.
- **Anbieterdaten (Pro):** Bewerbungen, Auszahlungen, das Kontobuch und Berichte werden aufgrund gesetzlicher Aufbewahrungspflichten **behalten**, und das Ergebnis weist darauf hin.
- **Anbieterverwarnungen und -sperre (Pro):** Die Verwarnungen werden gelöscht und der Vertrauenswert des Anbieters wird neu berechnet. Der Sperreintrag wird zur Missbrauchsvermeidung **behalten**, damit sich eine gesperrte Adresse nicht erneut bewerben kann, und das Ergebnis weist darauf hin. Können die Verwarnungen in diesem Moment nicht gelöscht werden, fordert dich das Ergebnis auf, die Löschung erneut auszuführen.
- **Einwilligungsnachweise (Pro):** werden gelöscht. Das Ergebnis erinnert dich außerdem daran, dass Kopien in Berichts-Caches innerhalb von 24 Stunden aktualisiert werden.

- **Was das Anonymisieren eines Kontos bewirkt (Pro 6.8.1):** Die automatische Konto-Bereinigung ersetzt den Benutzernamen durch `anonymous_<id>`, die E-Mail-Adresse durch `anonymous_<id>@anonymized.invalid` und den Anzeigenamen durch „Anonymous User“. Sie leert das Profil (Vor- und Nachname, Spitzname, Beschreibung, Website), Telefon und Adresse von MHM Rentiva, WooCommerce-Rechnungs- und Lieferfelder und gespeicherte Zahlungskarten, Anwendungspasswörter, Sitzungen und den dauerhaften Warenkorb und ändert das Passwort. An die alte Adresse geht keine Nachricht „Deine E-Mail-Adresse wurde geändert“. Die Wahl „Keine E-Mails senden“ bleibt erhalten. In einer Multisite wird nur ein Konto anonymisiert, das ausschließlich zu dieser Website gehört und kein Super-Admin ist.
- **Wenn ein Schritt scheitert:** Lehnt WordPress die Aktualisierung ab oder wird ein Schritt nicht abgeschlossen, wird das Konto nicht als anonymisiert markiert, das Fehlerprotokoll nennt „User anonymization failed“, und die nächste Bereinigung versucht es erneut.
- **Anbieter:** Ein gesperrtes oder ausgeschlossenes Anbieterkonto (auch wenn seine Rolle wieder Kunde ist) wird von der Bereinigung weder gelöscht noch anonymisiert; der Anbieterdatensatz unterliegt der gesetzlichen Aufbewahrung.
- **Behaltene Konten im Protokoll:** Ein aus gesetzlichen Gründen behaltenes Konto wird auf der Standard-Protokollstufe protokolliert („User retained…“, einmal pro Tag und Benutzer).

---

## Text für den Datenschutz-Leitfaden

Unter **Einstellungen > Datenschutz** (dem Leitfaden für die Datenschutzerklärung) fügt MHM Rentiva zwei Vorschläge hinzu, die du in deine eigene Datenschutzerklärung kopierst. Behalte, was auf deine Website zutrifft, und passe die Aufbewahrungsfristen an:

- **MHM Rentiva:** Abschnitte für **Buchungen**, **Kontaktformular**, **E-Mails und Protokolle** und **Dein Konto**, dazu ein Hinweis, dass mit den Datenbank-Werkzeugen von MHM Rentiva erstellte Datenbank-Backups diese Daten enthalten und durch eine Löschanfrage nicht verändert werden: Lösche alte Backups selbst.
- **Absatz zur Aufbewahrung:** Solange **Buchungsdokumente aufbewahren (Jahre)** über 0 liegt, ergänzt der Abschnitt **Buchungen** einen Absatz: Eine Buchung, die stattgefunden hat, wird bis zum Ende der Aufbewahrungsfrist vollständig aufbewahrt, und eine Löschanfrage, die vorher gestellt wird, wird mit der als aufbewahrt markierten Buchung abgeschlossen; stelle die Anfrage nach Ablauf der Frist erneut.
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

### Vorgeschlagener Absatz für die Datenschutzerklärung

Passe ihn an deine Website und deine Aufbewahrungsfrist an:

> Ist eine Aufbewahrungsfrist festgelegt, wird eine Buchung, die stattgefunden hat (eine, zu der du ein Dokument erhalten hast, oder eine, die bezahlt und bestätigt wurde), bis zum Ende dieser Frist vollständig aufbewahrt. Eine Löschanfrage, die vorher gestellt wird, wird mit der als aufbewahrt markierten Buchung abgeschlossen; stelle die Anfrage nach Ablauf der Frist erneut, damit die Buchung anonymisiert wird.

---

## Bereinigung des E-Mail-Protokolls und aufbewahrte Buchungen

Mit **Aufbewahrung der Protokolle (Tage)** in den E-Mail-Einstellungen löscht das E-Mail-Protokoll alte Einträge nach der von dir festgelegten Anzahl von Tagen. Diese tägliche Bereinigung überspringt die Einträge einer Buchung, die durch die von dir festgelegte Aufbewahrungsfrist aufbewahrt wird; sie prüft alle 30 Tage erneut und löscht sie, sobald die Sperre endet. Siehe [E-Mail-Konfiguration](../02-core-configuration/email-configuration.md).

:::info Seit 6.6.0
Der Export der Buchungsdokumente, die Aufbewahrungssperre bei der Löschung und die aufbewahrten E-Mail-Protokolleinträge sind neu in 6.6.0; die aufbewahrten Nachrichtenverläufe und die Kontenbereinigung sind neu in MHM Rentiva Pro 6.8.0.
:::

### Zusammenfassung des Abschnitts
- Verwende **Werkzeuge > Personenbezogene Daten exportieren / löschen**; MHM Rentiva ergänzt Buchungen, Kontaktnachrichten, E-Mail-Protokoll, Kontodaten und das Bewerbungsprotokoll (nur Löschung). Pro ergänzt Nachrichten, Anbieterdaten, Anbieterverwarnungen und Sperreinträge sowie Einwilligungsnachweise.
- Abgeschlossene Buchungen werden anonymisiert, laufende werden behalten, ebenso Buchungen unter der von dir festgelegten Aufbewahrungsfrist (mit ihren E-Mail-Protokolleinträgen und, mit Pro, ihren Nachrichtenverläufen).
- Kopiere die Abschnitte des Datenschutz-Leitfadens in deine Datenschutzerklärung.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Die Anonymisierung der automatischen Konto-Bereinigung ersetzt Benutzername, E-Mail und Anzeigenamen und löscht Profil-, MHM-Rentiva-, WooCommerce- und gespeicherte Kartendaten; ein gescheiterter Schritt gilt nicht als erledigt und wird wiederholt; gesperrte oder ausgeschlossene Anbieter werden nicht mehr gelöscht oder anonymisiert; behaltene Konten werden protokolliert. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Buchungsdokumente im Export; Löschung, Bereinigung des E-Mail-Protokolls, Nachrichtenverläufe und Kontenbereinigung beachten die von dir festgelegte Aufbewahrungsfrist. |
| 01.12.2026 | Pro 6.7.0 | Verläufe sind nicht in der Datei aus **Werkzeuge > Daten exportieren** enthalten und werden über die letzte Adresse eines gelöschten Kontos gefunden; Export- und Löschfunktionen für Anbieterverwarnungen, den Sperreintrag und Nachrichten an Kunden. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Seite erstellt: Export und Löschung personenbezogener Daten, Text für den Datenschutz-Leitfaden, Datenschutz-Einstellungen in Mein Konto. |
