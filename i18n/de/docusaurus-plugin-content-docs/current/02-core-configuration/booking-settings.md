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
- **Zahlungsfrist (Minuten):** Die Zeit, die nach dem Anlegen einer Buchung für den Abschluss der Zahlung zur Verfügung steht. Mit `0` deaktivierst du die Zeitbegrenzung.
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
| 03.12.2026 | 6.5.2 | Die Standard-Miettage bleiben zwischen Minimum und Maximum; bei aktiver automatischer Stornierung sieht der Überweisungskunde die Zahlungsfrist. |
| 02.12.2026 | 6.5.1 | Die Standard-Miettage gelten jetzt auch für die Suchleiste und die Buchungskarte der Fahrzeugseite. |
| 01.12.2026 | 6.5.0 | Einstellung „Restzahlung“ hinzugefügt. |
| 18.11.2026 | 6.4.0 | Abschnitt „Mietvertrag“ hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Dokumentation zur Buchungsverwaltung auf Basis eines Screenshots des Panels und einer Codeanalyse aktualisiert. |
