---
id: rental-documents
title: Mietdokumente
sidebar_label: Mietdokumente
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Seit 6.6.0
Mietdokumente sind neu in 6.6.0. Alles hier ist standardmäßig ausgeschaltet oder leer; ein Update ändert nichts, bis du es einschaltest.
:::

:::caution Haftungsausschluss
MHM Rentiva ist Software. Sie erfasst und stellt Dokumente aus, aber deine rechtlichen Pflichten bleiben bei dir. Lass den Text des Mietvertrags und die Hinweise, die du verwendest, von deinem Anwalt prüfen.
:::

MHM Rentiva kann eine versiegelte Aufzeichnung darüber führen, was dem Kunden mitgeteilt und was von ihm akzeptiert wurde, sowie über den Zustand, in dem das Fahrzeug übergeben und zurückgegeben wurde. Mit diesen Aufzeichnungen arbeitest du auf dem Buchungsbildschirm, in zwei Feldern: **Dokumente** und **Übergabe und Rückgabe**.

Richte zuerst deine Unternehmensangaben und die Aufbewahrungsfrist ein: siehe [Buchungseinstellungen](../02-core-configuration/booking-settings.md), Abschnitt **Unternehmensangaben und Buchungsunterlagen**. Die Dokumente nennen dein Unternehmen mit diesen Angaben. Zur türkischen Fahrzeugvermietungs-Verordnung 2027 siehe [Türkische Fahrzeugvermietungs-Verordnung (2027) und MHM Rentiva](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Was gespeichert wird

Ein Dokument wird beim Erstellen **versiegelt**: Sein Inhalt wird festgeschrieben und erhält einen Fingerabdruck, sodass er danach nicht mehr geändert werden kann. Eine Berichtigung überschreibt ein Dokument nie; sie eröffnet eine neue Version, und die frühere Version bleibt erhalten.

| Dokument | Wann es erstellt wird |
| :--- | :--- |
| **Hinweis zur Vorauszahlung** | Jedes Mal, wenn der Hinweis im Checkout angezeigt wird (wenn der Hinweis zur Vorauszahlung eingeschaltet ist). Die Aufzeichnung hält die Textversion, den Betrag, den Modus, ob der Kunde das Kästchen angekreuzt hat und ob die Seite ihn tatsächlich angezeigt hat fest. |
| **Mietvertrag** | Wenn der Kunde den Vertragstext im Checkout akzeptiert (**Mietvertrag erforderlich** eingeschaltet). Der vom Kunden akzeptierte Text wird zusammen mit Unternehmen, Mieter, Fahrzeug, Daten, Abhol- und Rückgabeorten, Zusatzleistungen, Summen und Stornierungsbedingungen versiegelt. |
| **Fahrzeugübergabeprotokoll** | Wenn du es unter **Übergabe und Rückgabe** ausstellst. |
| **Fahrzeugrückgabeprotokoll** | Wenn du es unter **Übergabe und Rückgabe** ausstellst. |

:::note Nicht gespeicherte Buchungen
Eine Buchung, die noch nicht gespeichert ist, hat keine Dokumente. Das Feld **Dokumente** sagt: „Speichere zuerst die Buchung: Dokumente werden für eine gespeicherte Buchung ausgestellt.“ Speichere die Buchung und stelle dann Dokumente aus.
:::

## Das Feld „Dokumente“

![Das Feld „Dokumente“ einer Buchung: Vorauszahlungshinweis, Mietvertrag, Übergabeprotokoll und die Zeile zur Aufbewahrung](/img/docs/screens/booking-documents-box.webp)

Das Feld **Dokumente** steht in der Seitenspalte des Buchungsbildschirms. Es zeigt:

- **Hinweis zur Vorauszahlung:** jede Anzeige, mit der Textversion und ob sie auf der Zahlungsseite angezeigt wurde („Auf der Zahlungsseite angezeigt“) oder ohne Überprüfung der Anzeige bestätigt wurde („Bestätigt; die Anzeige auf der Seite wurde nicht überprüft“). Die Seite wird nicht überprüft, wenn dein Theme den Hook für den Checkout-Hinweis entfernt.
- **Mietvertrag:** die Version, wann der Kunde ihn akzeptiert hat, ob er online akzeptiert („Online angenommen“) oder auf Papier unterschrieben wurde, den Zustellstatus, den Fingerabdruck und die Zeile **Aufbewahrung**.
- **Übergabe- und Rückgabeprotokolle** mit ihren Versionen und ihrem Zustellstatus.

### Den Vertrag versiegeln

Der akzeptierte Vertragstext wird beim Anlegen der Buchung automatisch versiegelt. Schlägt das Versiegeln fehl, wird die Zahlung trotzdem abgeschlossen, und das Feld zeigt eine Schaltfläche **Versiegeln**; klicke darauf, um den vom Kunden akzeptierten Text zu versiegeln. Bei einer Buchung ohne Akzeptanzeintrag (der Vertrag war ausgeschaltet oder das Team hat die Buchung eingegeben) gibt es keine Kopie zum Übergeben, und das Feld nennt den Grund.

### Die Kopie dem Mieter übergeben

- **Kopie übergeben** sendet den versiegelten Vertrag per E-Mail an den Mieter (E-Mail-Template **Kopie des Mietvertrags (Kunde)**).
- **Drucken** öffnet eine Druckansicht. Nachdem du sie übergeben hast, klicke auf **Als übergeben markieren**, um es festzuhalten.
- Eine Buchung ohne E-Mail-Adresse kann nur auf Papier übergeben werden.
- Haben sich Fahrzeug, Daten oder Gesamtbetrag geändert, nachdem der Mieter akzeptiert hat, enthält die Kopie einen Nachtrag, **Änderungen nach der Annahme**, der beide Werte zeigt. Dieselbe Änderung wird nur einmal hinzugefügt.

Jede Übergabe wird festgehalten: „Per E-Mail gesendet“, „Auf Papier übergeben“ oder dass die E-Mail nicht gesendet werden konnte.

- Haben sich Fahrzeug, Termine oder Gesamtbetrag geändert, nachdem der Mieter zugestimmt hat, und die Liste der Änderungen ist noch nicht gespeichert, speichert **Drucken** sie nicht mehr von selbst. Die Seite warnt „Übergib diese Kopie nicht“ und bietet **Speichern und drucken** an, das die Liste speichert und den Vertrag damit erneut öffnet.
- Eine Papierkopie wird nur bestätigt (**Gedruckten Vertrag und Protokoll als übergeben markieren** im Feld „Übergabe und Rückgabe“, **Als übergeben markieren** im Feld „Dokumente“), wenn die Liste der Änderungen gespeichert ist und die Kopie nach der letzten Änderung gedruckt wurde. Andernfalls sollst du „Drucken“ öffnen, **Speichern und drucken** wählen, diese Kopie übergeben und dann bestätigen; wurde die Kopie vor der Änderung gedruckt, drucke sie erneut. Eine per E-Mail gesendete Kopie speichert die Liste wie bisher selbst.
- Für eine Buchung im Papierkorb werden kein Übergabe- oder Rückgabeprotokoll, keine Vertragskopie und kein Übergabenachweis erstellt. Stelle sie zuerst wieder her; danach lässt sie sich wieder bearbeiten.

### Testmodus

Ist der E-Mail-Testmodus eingeschaltet (siehe [E-Mail-Konfiguration](../02-core-configuration/email-configuration.md)), geht eine aus dem Feld gesendete Kopie nur an deine Testadresse. Das Feld zeigt „Im Testmodus gesendet – hat den Mieter nicht erreicht“. Eine im Testmodus gesendete Kopie gilt nicht als übergeben: Wenn du den Testmodus ausschaltest, erhält der Mieter trotzdem noch eine echte Kopie. Eine Übergabe im Testmodus hinterlässt eine Notiz im Buchungsverlauf.

## Das Feld „Übergabe und Rückgabe“

![Der Reiter „Übergabe“ im Feld „Übergabe und Rückgabe“, bevor das Protokoll ausgestellt wird](/img/docs/screens/booking-handover-form.webp)

![Der Reiter „Rückgabe“ mit den Werten bei Übergabe neben den Werten bei Rückgabe](/img/docs/screens/booking-return-tab.webp)

Das Feld **Übergabe und Rückgabe** hat die Tabs **Übergabe** und **Rückgabe**. Es funktioniert, ohne die Buchung erneut zu speichern, und jeder Tab zeigt, wie der Mieter das Protokoll erhält.

**Übergabeprotokoll.** Erfasse Uhrzeit und Ort, den Kilometerstand, den Kraftstoff- oder Ladestand, Schäden und Mängel, die das Fahrzeug bereits hat, die Ausstattungsprüfung (ein nicht angekreuzter Punkt wird als fehlend festgehalten), die Fahrer (Name und ob der Führerschein vorgelegt wurde und zum Fahrzeug passt; Führerscheinnummern werden nicht erfasst), den Mitarbeiter und eine Notiz. Eine einzige Aktion übergibt dem Mieter zuerst die Kopie des Vertrags und dann das Protokoll. Hat die Buchung keinen Akzeptanzeintrag, gibst du zum Fortfahren einen Grund an, der auf dem Protokoll vermerkt wird. Beim Ausstellen kannst du den Buchungsstatus außerdem auf „in Bearbeitung“ setzen. Notizen zu Schäden und Mängeln sind mehrzeilig: Zeilenumbrüche bleiben im Protokoll und auf der gedruckten Kopie erhalten („Wo am Fahrzeug“ bleibt einzeilig).

**Rückgabeprotokoll.** Es zeigt die Werte der Übergabe neben den Werten bei der Rückgabe. Schäden aus der Übergabe werden als „bei der Übergabe“ übernommen, und neue Schäden werden hinzugefügt. Eine **Kontaktlose Rückgabe (der Mieter hat das Fahrzeug abgestellt)** hält fest, wann der Mieter es abgestellt hat; wird das Protokoll nicht per E-Mail gesendet, warnt dich das Feld. Du kannst im Fahrzeug gefundene Gegenstände erfassen und die Buchung auf abgeschlossen setzen. Ein Rückgabeprotokoll setzt ein Übergabeprotokoll voraus, das der Mieter erhalten hat; ohne ein solches gibst du einen Grund an, der auf dem Protokoll vermerkt wird.

**Zustellung.** Wähle E-Mail, eine gedruckte Kopie oder beides. Beim gedruckten Weg werden der Vertrag, der Nachtrag und das Protokoll auf einer Seite gedruckt, und **Gedruckten Vertrag und Protokoll als übergeben markieren** hält sie gemeinsam fest. Bis die Zustellung bestätigt ist, zeigt das Feld „Versiegelt, dem Mieter noch nicht übergeben“, mit **Per E-Mail senden** und **Drucken**.

**Berichtigungen.** Ein Protokoll, das übergeben wurde, kann nicht bearbeitet werden. **Berichtigung erstellen (öffnet Version N)** eröffnet eine neue Version; die Gründe der früheren Version werden übernommen, und die frühere Version bleibt gültig, bis die neue ausgestellt ist. Für eine stornierte oder erstattete Buchung kann kein neues Protokoll erstellt werden.

Die E-Mail-Templates heißen **Fahrzeug-Übergabeprotokoll (Kunde)** und **Fahrzeug-Rückgabeprotokoll (Kunde)**; sie enthalten den Beschwerdekanal, den du als Kontakt bei Panne und Unfall festgelegt hast.

Auf schmalen Bildschirmen rutschen die Kurzwahlen für den Tankstand (Viertel, Hälfte, Dreiviertel und voll) gemeinsam in die nächste Zeile (seit 6.6.1).

## Fahrzeuge von Anbietern (Pro)

Gehört ein Fahrzeug einem Anbieter von **MHM Rentiva Pro**, sind die Unternehmensangaben auf seinen Dokumenten weiterhin die der Website. Die Dokumente stellen dem Block der Website die Überschrift **Vermittlungsplattform** voran und ergänzen eine Zeile **Fahrzeugeigentümer** mit den Angaben des Anbieters: der Name des Kontoinhabers (oder der Anzeigename), die Stadt sowie das Finanzamt und die 10-stellige Steuernummer. Eine 11-stellige Nummer ist eine persönliche Ausweisnummer und gelangt nie in das Dokument des Mieters. Die Angaben sind die eigene Erklärung des Anbieters und werden nicht überprüft; der Kontoinhaber ist das Auszahlungsfeld, der angezeigte Name ist also der, den der Anbieter eingetragen hat. Die Zeile wird beim Versiegeln des Dokuments festgeschrieben.

Im Feld **Dokumente** sieht das Team einen Hinweis: „Dieses Fahrzeug gehört einem Anbieter. Die Unternehmensangaben auf seinen Dokumenten sind die der Website.“ Websites ohne Anbieter sehen keine Änderung. Das funktioniert auch nach Ablauf einer Lizenz weiter.

## Aufbewahrungssperre

Liegt **Buchungsdokumente aufbewahren (Jahre)** über 0, wird eine Buchung, die stattgefunden hat, bis zum Ende der von dir festgelegten Aufbewahrungsfrist vollständig aufbewahrt. Eine Buchung hat stattgefunden, wenn der Mieter ein Dokument erhalten hat oder wenn sie bezahlt wurde und danach bestätigt, in Bearbeitung oder abgeschlossen ist.

**Was die Sperre bewirkt:**

- Die Buchung kann nicht in den Papierkorb verschoben oder gelöscht werden; die Links zum Papierkorb und zum Löschen werden nicht angezeigt.
- Eine Anfrage zur Löschung personenbezogener Daten anonymisiert sie nicht. Die Anfrage wird abgeschlossen, und die Buchung wird als bis zu einem Datum aufbewahrt gemeldet; stelle die Anfrage nach diesem Datum erneut.
- Die Sammelaktionen **In den Papierkorb verschieben**, **Endgültig löschen** und **Papierkorb leeren** überspringen gesperrte Buchungen, und ein Hinweis meldet, wie viele aufbewahrt wurden: „N Buchungen bis zum Ende der von dir festgelegten Aufbewahrungsfrist behalten (frühestens: Datum)“.
- Die E-Mail-Protokolleinträge der Buchung werden ebenfalls aufbewahrt (siehe [Datenschutz und personenbezogene Daten](./privacy-personal-data.md)).

**Wann sie beginnt und endet.** Die Frist wird ab dem letzten Dokument gerechnet oder ab dem Moment, in dem die Buchung zum ersten Mal die Voraussetzungen erfüllte (bei einer Buchung, die vor dem Update existierte, ab dem Ende der Miete). Eine Verringerung der Jahreszahl verkürzt ein bestehendes Datum nicht; eine Erhöhung verlängert es ab dem letzten Dokument. Einmal begonnen, bleibt die Sperre bestehen, auch wenn Status oder Zahlung später rückgängig gemacht werden.

**Die Zeile „Aufbewahrung“.** Das Feld **Dokumente** zeigt das Datum: „aufbewahrt bis“ das Datum. Es zeigt dies nur, solange die Buchung gesperrt ist; eine entsperrte Buchung zeigt kein Datum „aufbewahrt“.

### Mit einem Grund entsperren

Ein Administrator kann auf **Aufbewahrungssperre aufheben** klicken, den **Grund** eintragen und mit **Sperre aufheben** bestätigen. Nutze das nur, wenn die Dokumente nicht mehr aufbewahrt werden müssen, zum Beispiel aufgrund einer Entscheidung eines Gerichts oder einer Behörde, oder wenn eine Buchung irrtümlich als bezahlt markiert wurde. Die Aufhebung wird mit deinem Namen, der Uhrzeit und dem Grund festgehalten, und im Buchungsverlauf wird eine Notiz hinzugefügt. Sie ist nicht möglich, solange die Miete läuft; mache es, nachdem das Fahrzeug zurückgegeben wurde. Wird später ein neues Dokument versiegelt, kehrt die Sperre zurück.

:::caution Das Plugin entfernen
Entfernst du MHM Rentiva mit eingeschaltetem **BEI DER DEINSTALLATION ALLE DATEN LÖSCHEN**, werden die Buchungen, die noch unter der von dir festgelegten Aufbewahrungsfrist stehen, zusammen mit ihren Aufzeichnungen behalten. Der Deinstallationsbericht nennt dir die Anzahl. Die übrigen Daten werden wie gewohnt gelöscht. Siehe [Wartung](../02-core-configuration/maintenance.md).
:::

Das Öffnen der Druckseite eines Vertrags bringt eine aufgehobene Sperre nicht zurück; das tut nur das Speichern. Würde das Speichern der Änderungsliste die Sperre zurückbringen, steht das über der Schaltfläche **Speichern und drucken** (seit 6.6.1).

## Buchungen, deren personenbezogene Daten gelöscht wurden

Wurden die personenbezogenen Daten einer Buchung gelöscht, haben ihre Felder keine Schaltflächen und sagen: „Die personenbezogenen Daten dieser Buchung wurden gelöscht; es kann kein neues Dokument ausgestellt werden.“ Wurde in diesem Moment gerade eine Kopie gesendet und kam die Löschung zuerst, wird die E-Mail gesendet, aber keine Zustellung erfasst, und ein Hinweis sagt das. Eine Löschanfrage, die eintrifft, während ein Dokument gesendet wird, hält die Buchung etwa zwei Minuten an („Diese Anfrage wird noch bearbeitet. Versuchen Sie es in ein paar Sekunden erneut.“) und läuft dann erneut.

### Zusammenfassung des Abschnitts
- Dokumente werden auf dem Buchungsbildschirm erstellt (**Dokumente**, **Übergabe und Rückgabe**); ein versiegeltes Dokument wird nie bearbeitet, nur mit einer neuen Version berichtigt.
- Übergib jedes Protokoll per E-Mail oder auf Papier; der Testmodus zählt nie als übergeben.
- Liegt **Buchungsdokumente aufbewahren (Jahre)** über 0, können Buchungen, die stattgefunden haben, bis zum Ende der von dir festgelegten Aufbewahrungsfrist weder gelöscht noch anonymisiert werden. Hebe die Sperre mit einem Grund auf, wenn es sein muss.
- Nicht gespeicherte Buchungen und Buchungen, deren personenbezogene Daten gelöscht wurden, erhalten keine neuen Dokumente.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Notizen zu Schäden und Mängeln in Übergabe- und Rückgabeprotokollen sind mehrzeilig. |
| 15.12.2026 | 6.6.1 | Die Druckseite eines Vertrags speichert nichts und bringt keine aufgehobene Aufbewahrungssperre zurück; **Speichern und drucken** speichert die Änderungsliste; eine Papierkopie wird nur mit ihren aktuellen Änderungen bestätigt; für eine Buchung im Papierkorb entstehen keine Dokumente oder Übergabenachweise; Tankstand-Kurzwahlen rutschen auf schmalen Bildschirmen gemeinsam in die nächste Zeile. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Seite erstellt: Feld „Dokumente“, Übergabe- und Rückgabeprotokolle, Fahrzeuge von Anbietern, Aufbewahrungssperre. |
