---
id: booking-settings
title: "Buchungsverwaltung (Einstellungen)"
sidebar_label: "Buchungsverwaltung"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Im Tab „Buchungsverwaltung“ konfigurierst du die zeitlichen Regeln des Mietprozesses, die automatischen Stornierungsmechanismen und die Einstellungen für E-Mail-Benachrichtigungen. Du erreichst ihn über **MHM Rentiva > Einstellungen > Buchungsverwaltung**.

---

## 📋 Grundlegende Buchungseinstellungen

- **Standard-Miettage:** Die standardmäßige Mietdauer, die im Buchungsformular im Frontend vorausgewählt ist, bevor ein Datum gewählt wird (z. B. 1 Tag). Auch die Suchleiste startet mit diesem Wert (nie unter der Mindestmietdauer); früher stand sie fest auf 3 Tagen. Die Buchungskarte auf der Fahrzeugseite folgt ihm. Der Wert bleibt zwischen der minimalen und der maximalen Anzahl an Miettagen.

---

## ⏳ Einstellungen zur Zeitverwaltung

Hier werden der Lebenszyklus und die betrieblichen Vorlaufzeiten von Buchungen verwaltet.

- **Stornierungsfrist (Stunden):** Legt fest, bis wie viele Stunden vor Beginn der Buchung der Kunde das Recht zur Stornierung behält (z. B. 24 Stunden).
- **Zahlungsfrist (Minuten):** Die Zeit, die nach dem Anlegen einer Buchung für den Abschluss der Zahlung zur Verfügung steht, gerechnet ab dem Moment, in dem die Buchung gemacht wird. Mindestens 5 Minuten. Damit Buchungen bei verspäteter Zahlung nicht storniert werden, schalte stattdessen **Automatische Stornierung aktivieren** aus, statt eine Zahl einzugeben.
- **Zahlungsfenster für Banküberweisung (Minuten):** Die Zeit, die ein Kunde, der per Banküberweisung zahlt, bekommt, bis die Zahlung bestätigt ist (5 bis 10080 Minuten). Bleibt das Feld leer, gilt die Zahlungsfrist. Das Fahrzeug bleibt in dieser Zeit reserviert, und die Buchung wird automatisch storniert, wenn die Zahlung nicht bestätigt wird (solange die automatische Stornierung aktiv ist). Wenn du Überweisungen während des Arbeitstags bestätigst, wähle ein längeres Fenster (zum Beispiel 1440 = 24 Stunden), sonst werden Zahlungen, die nachts eingehen, storniert; ein längeres Fenster bedeutet aber auch, dass jemand, der nicht zahlt, das Fahrzeug länger blockieren kann. Seit 6.6.0. Siehe [Zahlungen](./payments.md).
    - Seit 6.10.0 beginnt eine **erste Installation** mit 1440 Minuten (24 Stunden). Eine Website, die MHM Rentiva bereits nutzt, behält ihren eigenen Wert; ist er kürzer als ein Tag, fragt das Dashboard einmal nach, mit den Buttons **Banküberweisungen 24 Stunden geben** und **Bei … Minuten bleiben**.
    - Liegt die Abholung früher, endet die Zeit mit der Abholung.
- **Automatische Stornierung aktivieren:** Setzt Buchungen, deren Zahlungsfrist abgelaufen ist, automatisch auf den Status „Storniert“. Solange sie aktiv ist, sieht ein Kunde, der per Banküberweisung zahlt, auf der Danke-Seite und am Ende der Buchungs-E-Mail, bis wann er die Überweisung senden muss (Buchungszeitpunkt plus **Zahlungsfrist (Minuten)**). Siehe [Zahlungen](./payments.md).
- **Restzahlung:** Wie der Restbetrag einer Buchung mit Anzahlung eingezogen wird. **Bei der Abholung** (Standard) funktioniert wie bisher. **Online, bis zum Ende des Zeitraums für die kostenlose Stornierung** lässt den Kunden den Restbetrag über einen Zahlungslink bezahlen, bevor die kostenlose Stornierung endet; eine Buchung, die zu dieser Frist noch nicht bezahlt ist, wird storniert und die Anzahlung wird nicht erstattet. Wenn du die Einstellung als „Online“ speicherst, wird ein Hinweis angezeigt, der erklärt, was sich ändert. Bereits bestehende Buchungen behalten die Bedingungen, unter denen sie abgeschlossen wurden. Siehe [Restzahlung](./payments.md#remaining-payment).
- **Pufferzeit (Minuten):** Ein Zeitraum für „Vorbereitung und Reinigung“, der zwischen zwei Buchungen eingefügt wird. Während dieser Zeit wird das Fahrzeug im Kalender als belegt angezeigt.

---

![Einstellungen > Tab „Buchungsverwaltung“](/img/docs/screens/settings-booking.webp)

*Einstellungen > Tab „Buchungsverwaltung“, Fristen und das Feld „Restzahlung“ auf „Online“*

---

## 🔔 Benachrichtigungseinstellungen

Steuert die automatischen E-Mail-Benachrichtigungen, die bei wichtigen Schritten im Prozess versendet werden.

- **Bestätigungs-E-Mails senden:** Sendet dem Kunden eine automatische Benachrichtigung, wenn eine Buchung bestätigt wird.
- **Erinnerungs-E-Mails senden:** Sendet dem Kunden vor Beginn der Buchung eine Erinnerungs-E-Mail.
- **Admin-Benachrichtigungen:** Sendet dem Website-Administrator eine E-Mail-Benachrichtigung, wenn eine neue Buchung angelegt wird.
- **E-Mail bei automatischer Stornierung senden:** Benachrichtigt den Kunden, wenn eine Buchung wegen Überschreitung der Zahlungsfrist automatisch storniert wird.

Die vier E-Mails des Ablaufs für die Online-Restzahlung haben auf der Seite [Benachrichtigungsvorlagen](./notification-templates.md) jeweils einen eigenen Schalter **Aktiviert**.

---

## 📜 Mietvertrag

Eine Vereinbarung, die der Kunde im Buchungsformular vor der Buchung liest und akzeptiert.

- **Mietvertrag erforderlich:** Wenn aktiviert, müssen Kunden den Vertrag vor der Buchung akzeptieren. Der Zeitpunkt und die Version des akzeptierten Textes werden mit der Buchung gespeichert. Standardmäßig deaktiviert, damit bei einer Website, die aktualisiert wird, das Buchungsformular unverändert bleibt.
- **Vertragstext:** Leer lassen, um die integrierte Vorlage zu verwenden (sieben Abschnitte, übersetzt für türkische Websites). Die Vorlage ist ein Ausgangspunkt, keine Rechtsberatung: Prüfe sie und passe sie an dein Unternehmen und das geltende Recht vor Ort an. Formatierung: `# Heading`, `**bold**`, `- list item`, `---` Zeile.

Was passiert, wenn die Option aktiviert ist:

- Das Buchungsformular zeigt unter den Zusatzleistungen ein scrollbares Feld **Mietvertrag** mit dem Kontrollkästchen „Ich habe den Mietvertrag gelesen und akzeptiere ihn.“ an. Eine Buchung ohne Häkchen wird abgelehnt, sowohl im Browser als auch auf dem Server. Siehe [Buchungsformular](../03-features-usage/shortcodes/booking-form.md).
- Wenn du den Text änderst, wird ein Kunde, dessen Seite vor der Änderung geöffnet oder im Cache war, gebeten, die Seite neu zu laden und den neuen Text zu prüfen.
- Auf dem Bearbeitungsbildschirm der Buchung zeigt das Feld **Kundenkonto** „Mietvertrag: Akzeptiert“ mit Datum und Version an. Eine Buchung, die du manuell eingegeben hast, zeigt „Keine Zustimmung (Admin-Buchung)“ an.
- Die Zustimmung ist im Export personenbezogener Daten enthalten (als „Mietvertrag akzeptiert“).
- Bei Transfer-Buchungen wird der Vertrag nicht angezeigt.
- Seit 6.6.0 wird der vom Kunden akzeptierte Text beim Anlegen der Buchung als Dokument versiegelt, sodass du dem Mieter später eine exakte Kopie übergeben kannst. Schlägt das Versiegeln fehl, werden die Buchung und ihre Zahlung trotzdem abgeschlossen, und im Feld **Dokumente** der Buchung kannst du das Versiegeln über eine Schaltfläche nachholen. Siehe [Mietdokumente](../03-features-usage/rental-documents.md).

---

## 🧾 Hinweis zur Vorauszahlung {#-prepayment-notice}

![Einstellungen > Buchungsverwaltung: Hinweis zur Vorauszahlung](/img/docs/screens/settings-prepayment-notice.webp)

Teilt dem Kunden vor der Buchung mit, welchen Betrag er als Vorauszahlung akzeptiert. Jede Bestätigung wird mit der Buchung gespeichert. Standardmäßig deaktiviert, damit eine Website, die aktualisiert wird, ihren Checkout unverändert behält. Seit 6.6.0.

- **Hinweis zur Vorauszahlung anzeigen:** Zeigt den Hinweis über der Schaltfläche, die die Buchung im Checkout bestätigt, und auf der Zahlungsseite, wenn eine Buchung später bezahlt wird. Beim Bezahlen des Restbetrags wird er nicht angezeigt.
- **Wie bestätigt wird:** **Als Text angezeigt** (der Kunde liest ihn nur) oder **Der Kunde setzt ein Häkchen** (ohne Häkchen kann keine Buchung abgeschlossen werden).
- **Hinweistext:** Leer lassen, um den Standardsatz zu verwenden. `{prepayment_amount}` wird durch den beim Abschluss der Buchung fälligen Betrag ersetzt (die Anzahlung, wenn eine Anzahlung erhoben wird).

Jede Anzeige wird mit der Buchung gespeichert: wo sie angezeigt wurde, der Text, der Betrag, die Bestätigung und ob die Seite den Hinweis tatsächlich angezeigt hat. Entfernt dein Theme den Hinweis aus dem Checkout oder von der Zahlungsseite, lautet der Eintrag „nicht überprüft“. Siehe [Zahlungen](./payments.md) und das Feld **Dokumente** der Buchung unter [Mietdokumente](../03-features-usage/rental-documents.md).

---

## 🏢 Unternehmensangaben und Buchungsunterlagen

![Einstellungen > Buchungsverwaltung: Unternehmensangaben und Buchungsunterlagen](/img/docs/screens/settings-business-details.webp)

Das Mietunternehmen, wie es in den Buchungsdokumenten genannt wird, und wie lange diese Dokumente aufbewahrt werden. Seit 6.6.0. Alles beginnt leer oder ausgeschaltet, ein Update ändert also nichts, bis du es ausfüllst.

- **Offizieller Firmenname:** Der eingetragene Name des Unternehmens, das die Fahrzeuge vermietet.
- **Geschäftsadresse:** Mehrere Zeilen sind erlaubt.
- **Steuernummer**, **Handelsregisternummer**, **Telefon des Unternehmens**, **E-Mail des Unternehmens**.
- **Kontakt bei Panne und Unfall:** Wen der Mieter nach einer Panne oder einem Unfall anruft, zum Beispiel eine rund um die Uhr erreichbare Telefonnummer.
- **Buchungsdokumente aufbewahren (Jahre):** Von 0 bis 10. Der Standardwert **0** schaltet die Aufbewahrungssperre aus. Bei einem Wert über 0 kann eine Buchung mit Dokumenten so viele Jahre lang weder gelöscht noch anonymisiert werden. Eine Verringerung der Zahl verkürzt das bereits festgelegte Datum bestehender Dokumente nicht. Wie die Sperre funktioniert und wie ein Administrator sie aufhebt, steht unter [Mietdokumente](../03-features-usage/rental-documents.md).
- **Länderprofil:** Erscheint nur, wenn ein Plugin ein Profil registriert. Es ergänzt die Dokumentfelder eines Landes und zeigt die Einstellungen, die es vorschlägt; es ändert sich nichts, bevor du sie übernimmst. Ist das Plugin eines von dir gewählten Profils ausgeschaltet, bleibt die Auswahl bestehen und lautet „(Plugin nicht aktiv)“.

---

## 💡 Technische Hinweise

:::important Cron-Abhängigkeit
Die Funktionen „Automatische Stornierung“ und „Erinnerungs-E-Mails“ setzen voraus, dass das WordPress-Cron-System aktiv ist. Du kannst diese Aufgaben im Tab **Einstellungen > Cronjob-Monitor** überwachen.
:::

---

### Zusammenfassung des Abschnitts
- Nutze die **Zeitverwaltung**, um Zahlungs- und Stornierungsregeln festzulegen.
- Nutze die **Pufferzeit**, um Zeit für die betriebliche Vorbereitung einzuplanen.
- Nutze die **automatischen Benachrichtigungen**, um die Kommunikation zwischen Kunden und Administratoren zu automatisieren.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Banküberweisungen bekommen bei einer ersten Installation 24 Stunden; die Zeit endet spätestens mit der Abholung. |
| 14.12.2026 | 6.6.0 | Hinweis zur Vorauszahlung, Unternehmensangaben und Buchungsunterlagen (mit der Aufbewahrungsfrist) und Zahlungsfenster für Banküberweisung hinzugefügt; der akzeptierte Vertrag wird versiegelt; die Zahlungsfrist akzeptiert keine 0 mehr. |
| 03.12.2026 | 6.5.2 | Die Standard-Miettage bleiben zwischen Minimum und Maximum; bei aktiver automatischer Stornierung sieht der Überweisungskunde die Zahlungsfrist. |
| 02.12.2026 | 6.5.1 | Die Standard-Miettage gelten jetzt auch für die Suchleiste und die Buchungskarte der Fahrzeugseite. |
| 01.12.2026 | 6.5.0 | Einstellung „Restzahlung“ hinzugefügt. |
| 18.11.2026 | 6.4.0 | Abschnitt „Mietvertrag“ hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Dokumentation zur Buchungsverwaltung auf Basis eines Screenshots des Panels und einer Codeanalyse aktualisiert. |
