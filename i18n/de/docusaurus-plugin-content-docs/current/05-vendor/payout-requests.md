---
id: payout-requests
title: "Auszahlungsanfragen"
sidebar_label: "Auszahlungsanfragen"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und setzt voraus, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen — Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Wenn der Anbieter-Marktplatz aktiv ist, verwaltest du die Auszahlung der Einnahmen an die Anbieter auf dem Bildschirm **MHM Rentiva > Auszahlungsanfragen**.

:::info MHM Rentiva bewegt kein Geld
Du sendest die Zahlung von deiner eigenen Bank an die IBAN, die in der Anfrage angezeigt wird. Wenn du eine Anfrage in MHM Rentiva genehmigst, wird nur festgehalten, dass du bezahlt hast: Der Anbieter erhält den Beleg per E-Mail und der Betrag wird von seinem Guthaben abgezogen.
:::

---

## 📅 Ablauf einer Auszahlungsanfrage

1. **Anfrage:** Der Anbieter fordert im Anbieter-Panel eine Auszahlung an (**Einnahmen & Auszahlungen > Auszahlung anfordern**). Der Betrag muss den Mindestbetrag für Auszahlungen erreichen, und für den Anbieter muss eine IBAN hinterlegt sein. Ein Anbieter kann jeweils nur eine offene Anfrage haben. Auch ein Administrator kann eine Anfrage eröffnen: Wenn ein Anbieter gekündigt und gesperrt wird, fließt das gesamte Restguthaben in eine einzige Anfrage, ohne Mindestbetrag (sie ist als **Abschlussanfrage** gekennzeichnet).
2. **Prüfung:** Du siehst die wartenden Anfragen auf dem Bildschirm.
3. **Zahlung:** Du sendest den Betrag von deiner Bank.
4. **Genehmigung:** Du genehmigst die Anfrage und gibst die Überweisungsnummer der Bank ein. Der Beleg wird ausgestellt und die Anfrage erhält den Status **Bezahlt**.

### Der Bildschirm
- **Karten:** **Wartende Anfragen**, **Wartende Summe**, **Diesen Monat bezahlt** und **Wartet am längsten**.
- **Tabs:** **Wartet**, **Bezahlt**, **Abgelehnt**, **Fehlgeschlagen** und **Alle**, mit einer Anbietersuche und **Als CSV herunterladen**.
- **Tabelle:** Anfrage, Anbieter, Betrag, verfügbares Guthaben, IBAN, Datum, Status sowie die Buttons **Freigeben** und **Ablehnen**. Bei einer Anfrage ohne IBAN steht *Keine IBAN* mit einem Link zur Seite des Anbieters, wo du die Bankdaten erhalten kannst.
- **Freigeben:** Das Fenster zeigt Anbieter, Betrag und IBAN an (das Anzeigen der IBAN wird protokolliert). Du setzt das Häkchen bei *Ich habe den Betrag von meiner eigenen Bank an diese IBAN gesendet* und kannst die **Bankreferenz** hinzufügen, die auf dem Beleg gedruckt wird. Mit **Genehmigen und Beleg senden** schließt du den Vorgang ab. Wähle mehrere Zeilen aus und nutze **Ausgewählte genehmigen**, um sie gemeinsam zu genehmigen.
- **Ablehnen:** Ein **Ablehnungsgrund** ist erforderlich. Der Betrag bleibt im Guthaben des Anbieters; der Anbieter erhält den Grund per E-Mail und sieht ihn im Panel.
- **Eingefrorene Auszahlungen:** Solange **Einstellungen > Anbieter-Marktplatz > Anbieter-Auszahlungen > Alle Anbieter-Auszahlungen einfrieren** aktiviert ist, kann nichts genehmigt werden, und der Bildschirm weist darauf hin. Der **Mindestbetrag für Auszahlungen** befindet sich im selben Abschnitt.

## 🏧 Parameter für die Berechnung der Einnahmen

Das System berücksichtigt die folgenden Posten:
- **Gesamter Mietpreis:** Der Netto-Mietbetrag für das Fahrzeug.
- **Plattform-Provision:** Der Anteil, den der Admin einbehält.
- **Zusätzliche Einnahmen:** Zusätzliche Einkünfte aus Leistungen wie Versicherung, Kindersitz usw.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Bild folgt in Kürze: Liste der Auszahlungsanfragen</strong><br/>
  <em>Hier erscheint der Bildschirm zur Auszahlungsverwaltung von MHM Rentiva.</em>
</div>

---

## 📄 Auszahlungsabrechnungen (v4.61.0)

Wenn du eine Auszahlung genehmigst, erstellt das System automatisch eine **Zahlungsabrechnung** (_hakediş makbuzu_) für den Zeitraum, den diese Auszahlung abdeckt. Die Abrechnung ist **fortlaufend nummeriert** (z. B. `MKB-2026-0001`) und wird im Moment der Genehmigung als **unveränderlicher Datensatz** festgeschrieben — sie wird danach nie mehr überschrieben und gibt daher immer die Zahlen wieder, wie sie zum Zeitpunkt der Auszahlung an den Anbieter waren.

Die Abrechnung listet jede Kontobewegung im Zeitraum auf — Einnahmen und etwaige Strafen — zusammen mit den Summen des Zeitraums und dem ausgezahlten Betrag. Der Anbieter erhält automatisch eine **E-Mail** mit einem Link, über den er die Abrechnung in seinem Panel ansehen und drucken kann.

### Wo du sie findest

- **Admin:** Die Abrechnungsnummer und ein Link **Anzeigen** erscheinen auf dem Bildschirm **Auszahlungsanfragen** neben der genehmigten Auszahlung.
- **Anbieter:** Die Abrechnung erscheint in den Auszahlungsanfragen des Anbieters (**Beleg**), und die E-Mail verlinkt direkt darauf (geöffnet innerhalb der eigenen Sitzung des Anbieters im Panel).

### Aufschlüsselung der Provision

Jede Einnahmenzeile der Abrechnung zeigt die vollständige Aufteilung, sodass der Anbieter genau sieht, wie sein Nettobetrag berechnet wurde:

| Spalte | Bedeutung |
| :--- | :--- |
| **Brutto** | Der gesamte Buchungsbetrag vor Provision. |
| **Provision** | Der Satz der Plattform und der abgezogene Betrag (z. B. `%20 · 400.00`). |
| **Netto** | Was der Anbieter tatsächlich verdient hat (Brutto − Provision). |

Eine Zeile **„Abgezogene Provision gesamt“** für den Zeitraum summiert die Provision über alle Einnahmen der Abrechnung. Straf- und Erstattungszeilen zeigen „—“ bei Brutto/Provision (für sie fällt keine Provision an). Abrechnungen, die **vor v4.61.0** ausgestellt wurden, wurden nicht mit diesen Details erfasst und zeigen nur den Nettobetrag.

**Erstattungen im Zeitraum.** Erstattungen an Kunden stehen in einer eigenen Zeile, **Erstattungen im Zeitraum**, und zählen nicht als Strafen. Frühere Abrechnungen zeigen jede Erstattung nur einmal. Die Summen bleiben unverändert.

### Branding der Abrechnung

Die Abrechnung trägt die Identität deines Unternehmens. Unter **Einstellungen → Anbieter-Marktplatz → Auszahlungsabrechnung** kannst du Folgendes festlegen:

- Firmenname, Adresse, Finanzamt und Steuernummer, Telefon und E-Mail
- Ein Firmen-**Logo**
- Einen eigenen **Fußzeilenhinweis** (z. B. einen rechtlichen Haftungsausschluss)

Das Branding wird **beim Anzeigen der Abrechnung** angewendet, sodass Änderungen an diesen Einstellungen sofort auf jeder Abrechnung sichtbar sind — auch auf bereits ausgestellten.

---

## 🛠️ Technische Infrastruktur

Alle Einnahmenprotokolle werden atomar in der Tabelle `mhmrentiva_ledger` gespeichert. Eine Erstattung wird als Belastung bei dem Anbieter verbucht, dessen Gutschrift sie rückgängig macht. Abrechnungen werden als unveränderlicher Snapshot im Datensatz der genehmigten Auszahlung gespeichert und bei Bedarf gerendert.

---

### Zusammenfassung des Abschnitts
- **Auszahlung** ist das System, das die Einnahmen der Anbieter verwaltet.
- **Die Guthabenverfolgung** wird nach jeder Buchung automatisch aktualisiert.
- **Anfragen** werden mit der Genehmigung durch den Admin abgeschlossen.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Erstattungen an Kunden stehen in der Abrechnung in einer eigenen Zeile Erstattungen im Zeitraum. |
| 01.12.2026 | Pro 6.7.0 | Bildschirm „Auszahlungsanfragen“ dokumentiert: Du sendest die Zahlung, genehmigst mit der Bankreferenz oder lehnst mit einem Grund ab, Sammelgenehmigung, CSV, Abschlussanfragen, eine offene Anfrage pro Anbieter. |
| 29.06.2026 | 4.61.0 | Auszahlungsabrechnungen (nummeriert, druckbar), Aufschlüsselung der Provision und Branding der Abrechnung dokumentiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 18.03.2026 | 4.21.2 | Neues Dokument erstellt. |
