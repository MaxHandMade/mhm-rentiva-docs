---
id: notification-templates
title: "Benachrichtigungs-Templates"
sidebar_label: "Benachrichtigungs-Templates"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Der Tab „Benachrichtigungs-Templates“ ist die zentrale Stelle, an der du alle E-Mail-Inhalte (HTML), die an Kunden und Administratoren gesendet werden, anpassen, testen und wiederherstellen kannst – einschließlich der Rückkehr zum „Gold-Standard“-Design. Du erreichst ihn über **MHM Rentiva > Einstellungen > Benachrichtigungs-Templates**. Wenn ein Feld leer ist, verwendet das System das Gold-Standard-Layout.

---

## 🛠️ Verwaltungswerkzeuge

Oben rechts auf der Seite befinden sich zwei wichtige Buttons:
- **E-Mail-Einstellungen:** Bietet schnellen Zugriff auf globale Einstellungen wie Absendername und Farbe.
- **Gold-Standard wiederherstellen:** Dient dazu, Fehler in Templates zu beheben oder zum ursprünglichen professionellen Design zurückzukehren.

---

## 📂 Template-Kategorien

Die Benachrichtigungen sind in Tabs gruppiert:

### 1. Buchungsbenachrichtigungen
Grundlegende Nachrichten rund um den Mietvorgang des Kunden. Jede hat (sofern zutreffend) einen eigenen Schalter **Aktiviert**, einen **Betreff** und einen **Inhalt (HTML)**:
- **E-Mail bei neuer Buchung:** Wird an den Kunden gesendet, wenn eine Buchung angelegt wird. Der Standard-Betreff lautet „Buchung eingegangen: #…“ – die Buchung ist eingegangen, aber noch nicht bestätigt; die Bestätigung erhält der Kunde über die Status-E-Mail, sobald die Zahlung eingeht.
- **E-Mail bei Statusänderung der Buchung:** Statusaktualisierungen wie „Bestätigt“ oder „Ausstehend“.
- **Admin-Benachrichtigung:** Die Meldung an dich, wenn eine neue Buchung eingeht (die Empfängeradresse legst du selbst fest).
- **E-Mail bei automatischer Stornierung:** Wird gesendet, wenn die Zahlungsfrist abläuft.
- **E-Mail bei manueller Stornierung:** Wird gesendet, wenn Mitarbeiter eine Buchung stornieren.
- **Stornierungs-E-Mail an dich:** Die Kopie der Stornierungs-E-Mail, die an den Administrator geht, hat einen eigenen Text, der für dich geschrieben ist statt in der Ansprache an den Kunden.
- **Eine Benachrichtigung pro Stornierung** (seit 6.6.1): Wird eine Buchung über den Stornierungsablauf von MHM Rentiva storniert (Stornierung über Mein Konto, Anzahlungsbildschirm oder Erstattungsprüfung), erhältst du nur die Stornierungsmeldung, nicht zusätzlich **Statusänderung (Admin)**. Eine Statusänderung im Bearbeitungsbildschirm, eine automatische Stornierung und eine stornierte WooCommerce-Bestellung senden weiterhin **Statusänderung (Admin)**.
- **Erinnerung an die Abholung:** Wird kurz vor der Abholung gesendet; führt Abholung und Rückgabe auf.
- **Willkommens-E-Mail für Kunden:** Wird nach der ersten Buchung des Kunden gesendet.
- **E-Mails zur Restzahlung:** vier Kunden-E-Mails für die Online-Restzahlung (siehe [Restzahlung](./payments.md#remaining-payment)). Jede hat nur einen Schalter **Aktiviert**; ihr Text wird hier nicht bearbeitet.
  - **Erinnerung an die Restzahlung (Kunde):** wird 24 Stunden vor Fälligkeit der Zahlung gesendet.
  - **Storniert: Restzahlung nicht eingegangen (Kunde):** wird gesendet, wenn ein unbezahlter Restbetrag zur Stornierung der Buchung führt.
  - **Buchung geändert: Restzahlung (Kunde):** wird gesendet, wenn eine Änderung durch dein Team die Zahlungsfrist verschiebt; die Buchung wird nicht automatisch storniert.
  - **Zahlung nach Stornierung eingegangen (Kunde):** wird gesendet, wenn eine Zahlung eingeht, nachdem die Buchung storniert wurde.
  Den Zahlungslink selbst sendet **Link zur Restzahlung (Kunde)**, wenn du bei einer Buchung auf **Zahlungslink senden** klickst.
- **E-Mails zu Mietdokumenten** (Seit 6.6.0): drei Kunden-E-Mails, die ein Buchungsdokument enthalten und gesendet werden, wenn du dem Mieter das Dokument über das Feld **Dokumente** oder **Übergabe und Rückgabe** der Buchung übergibst (siehe [Mietdokumente](../03-features-usage/rental-documents.md)):
  - **Kopie des Mietvertrags (Kunde):** die Kopie des Vertrags, den der Mieter akzeptiert hat.
  - **Fahrzeug-Übergabeprotokoll (Kunde):** das Protokoll über den Zustand des Fahrzeugs bei der Übergabe.
  - **Fahrzeug-Rückgabeprotokoll (Kunde):** das Protokoll über den Zustand des Fahrzeugs bei der Rückgabe.
- **E-Mails zu Mietanfragen** (seit 6.9.0): drei Kunden-E-Mails für [Zahlung bei Abholung](./payments.md#pay-at-pickup). Sie werden aufgelistet, solange diese Zahlungsart gewählt ist; Betreff und Text kannst du ändern. Anfragen, die noch warten, wenn du eine andere Zahlungsart wählst, erhalten sie trotzdem.
  - **Mietanfrage eingegangen (Kunde):** wird anstelle der E-Mail zur neuen Buchung gesendet, wenn ein Kunde eine Anfrage sendet.
  - **Mietanfrage freigegeben (Kunde):** wird gesendet, wenn du die Anfrage freigibst.
  - **Mietanfrage abgelehnt (Kunde):** wird gesendet, wenn du die Anfrage ablehnst oder nicht rechtzeitig beantwortest.

Betreff und Inhalt, die du in diesen Feldern siehst, werden genau so gesendet. Wenn du die Einstellungsseite mit einem früheren Standard-Betreff gespeichert hast, wird der neue Standard angezeigt und verwendet; ein selbst geschriebener Betreff bleibt erhalten.

### 2. Erstattungs-E-Mails
Templates speziell für Erstattungsvorgänge:
- **Erstattungs-E-Mail an den Kunden:** Der erstattete Betrag, die Buchungsnummer und wie das Geld zum Kunden gelangt.
- **Erstattungs-E-Mail an den Administrator:** Informationen für den Administrator zur buchhalterischen und betrieblichen Nachverfolgung.

Wenn eine Erstattung manuell ausgezahlt wird (Banküberweisung, bar), erhält der Kunde statt der WooCommerce-E-Mail „Deine Bestellung wurde erstattet“ die MHM-Rentiva-E-Mail „Die Erstattung wird dir manuell ausgezahlt“. Ist die MHM-Rentiva-E-Mail deaktiviert oder hat die Buchung keine gültige Adresse, wird wie bisher die WooCommerce-E-Mail gesendet. Bei einer Erstattung, die das Zahlungs-Gateway selbst zurückzahlt, bleibt die WooCommerce-E-Mail unverändert. Wenn du die manuelle Auszahlung einer Erstattung bestätigst, erhält der Kunde eine zweite E-Mail: „…deine Erstattung wurde dir ausgezahlt“, mit der Auszahlungsreferenz, falls du eine eingegeben hast.

### 3. Nachrichten- und Anbieterbenachrichtigungen (Pro)
> Diese Tabs erscheinen, wenn **MHM Rentiva Pro** aktiv ist.

- **Nachrichtenbenachrichtigungen:** Hinweis auf neue Nachrichten an die Mitarbeiter, die Antwort-E-Mail an den Kunden und die automatische Eingangsbestätigung.
- **Anbieterbenachrichtigungen:** E-Mails für den Anbieter-Marktplatz. Der Bereich **Buchungsbenachrichtigungen** (**Neue Reservierung (Anbieter)** und **Reservierungsstatus geändert (Anbieter)**) akzeptiert diese Platzhalter: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (die Art der Leistung, **Autovermietung** oder **Transfer**), `{{booking.payment_status_label}}` und `{{status_change.new_status_label}}`. Ein selbst geschriebener Inhalt enthält keine Tabelle der Transfer-Route; das Standard-Template zeigt sie bei Transfers an.
- Eine Statusänderung, die der Anbieter selbst vorgenommen hat, wird ihm nicht per E-Mail zurückgemeldet. Eine Änderung durch das System (die Stornierung einer abgelaufenen Buchung, ein Abschluss) erreicht den Anbieter immer.
- **Anbieterkonto**-Templates (bearbeite sie über **Betreff** und **Inhalt (HTML)**; sie haben keinen Schalter **Aktiviert**): **Anbieter freigegeben**, **Anbieter abgelehnt**, **Anbieter gesperrt**, **Website-Verwarnung** (wird nur an den Anbieter gesendet, wenn die Website ihn verwarnt), **Anbieterstatus gekündigt** (wird einmalig gesendet, wenn die Website den Anbieterstatus kündigt und das Konto sperrt), **Bankdaten von der Website gespeichert** (wird an einen Anbieter mit gekündigtem Status gesendet, jedes Mal wenn die Website seine Bankdaten speichert), **Antrag eingegangen** und **Neuer Antrag (Admin)**.
- **Transfer-E-Mails (Pro).** Diese werden vom Transfer-Ablauf gesendet. Sie haben keinen Schalter **Aktiviert** und ihr Text wird nicht auf dieser Seite bearbeitet: **Überschneidung durch Flugverspätung (Anbieter)** und **Überschneidung durch Flugverspätung (Admin)** (eine gemeldete Flugverspätung überschneidet sich mit der nächsten Buchung des Fahrzeugs), **Fahrzeugwechsel (Kunde)** (fragt den Kunden nach dem Ersatzfahrzeug), **Fahrzeugwechsel (Anbieter und Administrator)** (die Antwort des Kunden oder die Bestätigung des Teams) und **Kunden anrufen (Anbieter und Administrator)** (weniger als zwei Stunden bis zur Übergabe und der Kunde hat nicht zugestimmt).

### 4. E-Mail-Vorschau
Siehe unten.

---

## 🔍 E-Mail-Vorschau & Tests

Nutze den Tab **E-Mail-Vorschau**, um den aktuellen Stand der Templates zu prüfen:
- **Live-Vorschau:** Zeigt, wie die E-Mail im Posteingang des Kunden aussehen wird.
- **Test senden:** Wähle ein bestimmtes Template aus und sende eine „Test-E-Mail“ an eine beliebige Adresse, um die Zustellung zu überprüfen.

---

## 🎨 Boxen und Buttons in Templates

Template-Inhalte können Boxen (`div`), Links im Button-Stil (die Klasse `cta-button`) und Kleingedrucktes verwenden. Sie behalten ihre Klasse und ihren Stil in der E-Mail, sodass ein Button oder eine Infobox wie gestaltet angezeigt wird und nicht als einfacher Link. Skripte, Event-Handler und Skript-Adressen werden weiterhin entfernt. Entwickler können das erlaubte HTML mit dem Filter `mhmrentiva_email_layout_allowed_html` erweitern (siehe [Hooks und Filter](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Verfügbare dynamische Tags (Platzhalter)

Füge die folgenden Codes in `{}`-Klammern in den Template-Inhalt ein, damit die Daten automatisch eingesetzt werden. Die Tag-Liste wird außerdem oberhalb jedes Tabs angezeigt. Die vollständige Liste findest du auf der Seite [E-Mails & Benachrichtigungen](./emails.md):
- `{booking_id}`: Buchungsnummer.
- `{vehicle_title}`: Fahrzeugname.
- `{pickup_date}` / `{dropoff_date}`: Daten.
- `{pickup_time}` / `{return_time}`: Uhrzeiten.
- `{pickup_datetime}` / `{return_datetime}`: Datum und Uhrzeit zusammen (nur das Datum, wenn keine Uhrzeit gespeichert ist).
- `{total_price}`: Gesamtbetrag.
- `{contact_name}` / `{salutation_name}`: Kundenname; der zweite ist für Anreden gedacht und gibt „geschätzter Kunde“ aus, wenn kein Name vorhanden ist.
- `{site_name}`: Der Name deiner Website.
- Nur in den drei E-Mails zu Mietanfragen: `{request_reference}` (die Buchungsnummer, ergänzt um den Namen des Fahrzeugs, wenn mehrere zusammen angefragt wurden), `{request_deadline}` (letzter Zeitpunkt für die Antwort), `{request_due_label}` und `{request_due}` (Beschriftung und Betrag, der bei Abholung zu zahlen ist) sowie `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (ein Satz, der sich nach der Zahlung richtet, zum Beispiel „Du musst jetzt nichts bezahlen.“).

**Werte werden als Text ausgegeben.** Was ein Tag in den E-Mail-Text einsetzt (der Name eines Kunden, ein Fahrzeugtitel, eine Nachricht), wird als Text und nicht als HTML ausgegeben; ein Link oder Markup, das in einen Namen eingetippt wurde, wird in der E-Mail nicht zum Link. Tags, deren Name auf `url` endet (zum Beispiel `{my_account_url}`), werden als Linkadresse bereinigt. Die Betreffzeile bleibt unverändert. Die gespeicherten E-Mail-Texte von MHM Rentiva Pro (Anbieter-, Nachrichten-, Auszahlungs- und Fahrzeug-E-Mails) verhalten sich ab Pro 6.7.2 genauso.

**Frist für die Überweisung.** Solange die automatische Stornierung aktiv ist, endet die Buchungs-E-Mail an den Kunden bei einer Bestellung per Banküberweisung mit der Uhrzeit, bis zu der die Überweisung gesendet werden muss. Sie wird nach dem Text angehängt, ein bearbeiteter Text behält sie also (siehe [Zahlungen](./payments.md)).

![Buchungs-E-Mail mit Überweisungsfrist](/img/docs/screens/email-transfer-deadline.webp)

*Buchungs-E-Mail bei Überweisung, am Ende mit der Frist für die Überweisung*

---

## ✉️ Eine E-Mail aus einer Buchung an einen Kunden senden

Auf der Bearbeitungsseite einer Buchung kannst du in der Box **E-Mail an Kunden senden** einen Typ auswählen – Buchungsbestätigung, Buchungserinnerung, Buchungsstornierung oder individuelle Nachricht. Betreff und Inhalt werden hier aus dem Template befüllt und du kannst sie vor dem Senden ändern. Ein unverändertes Template wird genau wie die automatische E-Mail versendet; wenn du den Betreff änderst, wird dieser zum Titel der E-Mail. Ist das Senden deaktiviert oder der Testmodus aktiv, weist dich die Box darauf hin; hat der Kunde Benachrichtigungen deaktiviert, wird ein Hinweis hinzugefügt. Der Versand wird im Buchungsverlauf protokolliert.

---

![Einstellungen > Tab „Benachrichtigungs-Templates“](/img/docs/screens/settings-email-templates.webp)

*Einstellungen > Tab „Benachrichtigungs-Templates“, Template-Liste und Vorschau-Werkzeug*

---

### Zusammenfassung des Abschnitts
- Starte mit einem professionellen E-Mail-Design mithilfe des **Gold-Standards**.
- Personalisiere Nachrichten mit **dynamischen Tags**.
- Nutze das **Vorschau-Werkzeug**, um Fehler vor der Veröffentlichung zu beheben.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| XX.01.2027 | 6.9.0 | Drei E-Mails einer Mietanfrage und ihre Tags. |
| 15.12.2026 | 6.6.1 | Eine Stornierung über den Stornierungsablauf von MHM Rentiva sendet dem Administrator eine Benachrichtigung statt zwei. |
| 14.12.2026 | 6.6.0 | Drei E-Mails zu Mietdokumenten hinzugefügt: Kopie des Mietvertrags, Fahrzeug-Übergabeprotokoll und Fahrzeug-Rückgabeprotokoll (Kunde). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Tag-Werte werden als Text ausgegeben; Überweisungsfrist am Ende der Buchungs-E-Mail. |
| 02.12.2026 | 6.5.1 | Die Administrator-Kopie der Stornierungs-E-Mail hat einen eigenen Text. |
| 01.12.2026 | 6.5.0 | Vier E-Mails zur Restzahlung, Boxen und Buttons in Templates sowie die Platzhalterliste für Anbieter hinzugefügt. |
| 18.11.2026 | 6.4.0 | Template-Typen, Datum-und-Uhrzeit-Tags, `{salutation_name}`, Betreff „Buchung eingegangen“ für neue Buchungen, Erstattungs-E-Mails für manuell ausgezahlte Erstattungen und die Box „E-Mail an Kunden senden“ dokumentiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Dokumentation der Benachrichtigungs-Templates mit 4 Tabs und Details zum Vorschau-Werkzeug erstellt. |
