---
id: message-settings
title: "Nachrichten-Einstellungen"
sidebar_label: "Nachrichten-Einstellungen"
sidebar_position: 10
slug: /core-configuration/message-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen — Lite vs. Pro](/docs/) für die vollständige Aufteilung, oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Im Tab „Nachrichten-Einstellungen“ konfigurierst du das interne Chatsystem zwischen Kunden und Mitarbeitern, die Benachrichtigungseinstellungen und die Workflow-Kategorien. Du erreichst ihn über **MHM Rentiva > Einstellungen > Nachrichten-Einstellungen**. Auf dem Bildschirm **MHM Rentiva > Nachrichten** gibt es außerdem einen Link **Nachrichten-Einstellungen**; dessen Seite hat die Tabs **E-Mail-Adresse**, **Kategorien**, **Status** und **Kundenfragen** und speichert in dieselben Einstellungen.

:::important Pro-Funktion
Das Nachrichtensystem ist als Teil des Premium-Pakets verfügbar. Deine Lizenz muss diese Funktion unterstützen, damit die Einstellungen aktiv sind.
:::

---

## 🛠️ Verwaltungswerkzeuge

- **Unterhaltungen zurücksetzen:** Löscht den gesamten Nachrichtenverlauf dauerhaft aus der Datenbank (wird zur betrieblichen Bereinigung verwendet).
- **Diesen Tab zurücksetzen:** Setzt die Nachrichteneinstellungen auf ihre Werkseinstellungen zurück.

---

## 📂 Einstellungs-Tabs

Das Nachrichtensystem wird unter vier Hauptüberschriften konfiguriert:

### 1. Benachrichtigungen
- **Verwaltungs-E-Mail:** Die Zieladresse für Benachrichtigungen an Mitarbeiter (wenn leer, wird die globale Admin-E-Mail-Adresse verwendet).
- **Absendername:** Der Absendername, der in E-Mails zu Nachrichtenbenachrichtigungen angezeigt wird (wenn leer, wird der Website-Name verwendet).
- **Mitarbeiter bei neuen Kundennachrichten benachrichtigen:** Sendet Mitarbeitern eine E-Mail-Benachrichtigung, wenn eine neue Kundennachricht eingeht.
- **Kunden bei Antworten von Mitarbeitern benachrichtigen:** Sendet dem Kunden eine E-Mail, wenn ein Mitarbeiter auf eine Nachricht antwortet.

### 2. Systemregeln
- **Sichtbarkeit im Dashboard:** Aktiviert das Nachrichten-Widget im WordPress-Dashboard.
- **Widget-Kapazität:** Legt fest, wie viele aktuelle Nachrichten im Dashboard aufgelistet werden (Standard: 5, von 1 bis 20).
- **Automatische Antwort:** Sendet dem Kunden eine automatische Eingangsbestätigung per E-Mail, wenn er eine Nachricht sendet (standardmäßig deaktiviert).

### 3. Kategorien
Ermöglicht es, Nachrichten nach Thema einzuordnen. Die Standardkategorien sind:
- Allgemein, Buchung, Zahlung, Technischer Support, Beschwerde, Vorschlag.
- *Du kannst Kategorien umbenennen oder löschen und mit **Kategorie hinzufügen** neue hinzufügen.*

### 4. Workflow-Status
Werden verwendet, um den Lebenszyklus von Nachrichten zu verfolgen:
- Ausstehend, Beantwortet, Geschlossen.
- *Die drei Zustände sind fest vorgegeben; du kannst umbenennen, wie jeder angezeigt wird. Die Dringlichkeit wird über die Nachrichtenpriorität (Normal, Hoch, Dringend) festgelegt, nicht über einen Status.*

:::note Nachrichten aus dem Kontaktformular
Nachrichten, die über das Kontaktformular der Website gesendet werden, bilden eine separate Liste (**MHM Rentiva > Kontaktnachrichten**) mit eigenem Spamschutz; siehe [Kontaktformular](../03-features-usage/shortcodes/contact.md).
:::

---

## Kundenfragen {#customer-questions}

Diese Einstellung legt fest, wer die Frage eines Kunden zum Fahrzeug oder Profil eines Anbieters erhält. Sie befindet sich im Tab **Kundenfragen** unter **MHM Rentiva > Nachrichten > Nachrichten-Einstellungen**.

- **An den Anbieter des Fahrzeugs** (Standard): Die Frage geht an diesen Anbieter; du siehst jede Unterhaltung und kannst darin schreiben. Fragen zu den eigenen Fahrzeugen der Website und allgemeine Fragen kommen weiterhin bei dir an.
- **An die Website-Verwaltung:** Jede Frage kommt bei dir an. Bereits mit einem Anbieter offene Unterhaltungen laufen weiter.

Ohne den Anbieter-Marktplatz geht jede Frage an die Website-Verwaltung, und der Tab weist darauf hin. Wenn eine Website, die bereits Nachrichten genutzt hat, aktualisiert wird, informiert dich ein Hinweis einmalig darüber, dass Fragen jetzt an den Anbieter gehen. Das Speichern dieses Tabs oder ein Klick auf **Verwerfen** entfernt den Hinweis. Der Link **Ändern** oberhalb der Liste auf dem Nachrichten-Bildschirm öffnet diesen Tab.

Was danach passiert, erfährst du unter [Nachrichtensystem](../03-features-usage/messages.md#who-gets-a-customers-question).

---

### 🖼️ BILD: NACHRICHTEN-EINSTELLUNGEN
*(Tab „Einstellungen > Nachrichten-Einstellungen“, Bereich zur Verwaltung von Kategorien und Benachrichtigungen)*

---

### Zusammenfassung des Abschnitts
- Nutze **Benachrichtigungen**, um möglichst schnell auf Kundenanfragen reagieren zu können.
- Nutze **Kategorien**, um eingehende Anfragen an die zuständigen Abteilungen (Vertrieb, Support usw.) weiterzuleiten.
- Nutze den **Workflow**, um sicherzustellen, dass keine Kundenanfrage unbeantwortet bleibt.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Neue Einstellung **Kundenfragen**: Fragen zum Fahrzeug eines Anbieters gehen standardmäßig an den Anbieter. |
| 18.11.2026 | 6.5.0 | Feldnamen, Kategorien und die fest vorgegebenen Workflow-Status an den Bildschirm angepasst; Verweis auf Kontaktnachrichten und Spamschutz hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Dokumentation der Nachrichten-Einstellungen mit 4 Unter-Tabs und Details zur Kategorieverwaltung erstellt. |
