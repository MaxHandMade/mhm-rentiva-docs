---
id: payouts-ledger
title: "Auszahlungen & Hauptbuch"
sidebar_label: "Auszahlungen & Hauptbuch"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen — Lite vs. Pro](/docs/) für die vollständige Aufteilung, oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
MHM Rentiva verwendet eine Finanz-Engine namens „Model B“ – unveränderlich und jederzeit prüfbar. Dieses Dokument erklärt, wie die Einnahmen der Anbieter berechnet werden und wie Auszahlungsprozesse atomar verwaltet werden.
:::

# 💳 Finanz-Engine & Auszahlungszyklus

Das System berechnet die Guthaben der Anbieter mithilfe eines Hauptbuchs, an das nur angehängt wird (append-only), statt über ein dynamisches Guthabenfeld.

---

## 🏗️ 1. Struktur des Model-B-Hauptbuchs

Das Hauptbuch ist die einzige maßgebliche Quelle für alle Finanzdaten im System.

### Prinzip der Unveränderlichkeit
- **Aktualisieren/Löschen verboten:** Keine Zeile des Hauptbuchs kann aktualisiert oder gelöscht werden.
- **Korrekturbuchungen:** Eine fehlerhafte Transaktion kann nur durch eine Stornobuchung korrigiert werden.
- **SaaS-Isolierung:** Jeder Eintrag ist mit einer `tenant_id` verknüpft.

### Buchungsarten
| Typ | Richtung | Beschreibung |
|---|---|---|
| `commission_credit` | `+` | Einnahmen aus einer bezahlten Bestellung einer Buchung, geschrieben, sobald die Bestellung den Status „In Bearbeitung“ hat (Nachnahme: „Abgeschlossen“). |
| `payout_debit` | `−` | Guthabenminderung aus einer genehmigten Auszahlungsanfrage. |
| `refund` | `−` | Erstattung aus einer stornierten Buchung. |

### Wer die Gutschrift erhält und wie Erstattungen funktionieren

- **Der Eigentümer des Fahrzeugs erhält die Gutschrift.** Die Provisionsgutschrift wird dem Anbieter geschrieben, dem das gemietete Fahrzeug gehört, unabhängig davon, wer die Buchung angelegt hat (ein Kunde an der Kasse oder ein Administrator, der sie manuell erfasst). Die Werte **Ausstehend (in Abrechnung)** und **Buchungen, letzte 30 Tage** im Anbieter-Panel zählen die Buchungen der Fahrzeuge dieses Anbieters.
- **Deine eigene Flotte schreibt keine Zeile.** Ein Fahrzeug, das der Website und nicht einem Anbieter gehört, erzeugt keine Zeile im Hauptbuch.
- **Eine Erstattung kehrt die zugehörige Gutschrift um.** Eine Erstattung wird von dem Anbieter abgezogen, dessen Gutschrift sie umkehrt, und zwar zum Provisionssatz dieser Gutschrift – auch wenn das Fahrzeug später den Eigentümer gewechselt hat.
- **Keine Gutschrift, keine Belastung.** Eine Erstattung für eine Bestellung, die nie bezahlt wurde (zum Beispiel eine Banküberweisung, die erstattet wurde, während sie noch in Bearbeitung war), schreibt nichts, und der Anbieter wird nicht belastet. Wird die Bestellung später bezahlt, werden Gutschrift und Erstattung gemeinsam zum Provisionssatz der Gutschrift geschrieben; eine per Banküberweisung bezahlte Bestellung, die vor der Zahlung vollständig erstattet wird, hinterlässt nichts auf dem Konto des Anbieters.
- **Das Abzeichen im Anbieterprofil** wird aktualisiert, wenn eine Miete abgeschlossen ist.
- **Lizenz abgelaufen:** Solange Pro aktiv ist, wird das Hauptbuch weiter geschrieben, auch wenn die Lizenz abgelaufen ist oder verlängert wird. Auszahlungen warten auf die Lizenz.

### Status der Gutschrift

| Status | Bedeutung |
|---|---|
| `pending` | Gerade geschrieben. Wird im Anbieter-Panel als **Ausstehend (in Abrechnung)** angezeigt; noch nicht auszahlbar. |
| `cleared` | Ein stündlicher Job gibt eine Gutschrift 7 Tage nach ihrer Erstellung frei. Nur freigegebene Gutschriften zählen zum **Verfügbares Guthaben**. |
| `held` | Die Bestellung gilt nicht mehr als bezahlt, ohne vollständig erstattet worden zu sein. Sie wird in keinem Guthaben, keinem ausstehenden Betrag, keiner Einnahmensumme und keiner Auszahlung berücksichtigt; das Anbieter-Panel zeigt **In Wartestellung**. Du gibst sie frei oder erstattest die Bestellung in WooCommerce (eine vollständige Erstattung gibt sie automatisch frei). Eine Nachnahme-Bestellung, die von Abgeschlossen auf In Bearbeitung zurückgesetzt wird, gilt als nicht bezahlt. |

Siehe [Anbieterverwaltung](/docs/vendor/vendor-management#commission-and-the-remainder), um zu erfahren, wann eine Gutschrift geschrieben wird und wie die Benachrichtigung funktioniert.

:::info Geändert in Pro 6.5.0
Vor 6.5.0 konnte die Provision dem Kunden gutgeschrieben werden, der die Buchung vorgenommen hatte, und eine Erstattung für ein Fahrzeug der Website selbst konnte den Kunden belasten. Zeilen, die vor dem Update geschrieben wurden, werden nicht korrigiert.
:::

Im Anbieterbereich zeigt jeder Hauptbucheintrag seinen Status mit übersetztem Namen und Farbton statt mit dem rohen englischen Wort: Ein gehaltener Eintrag heißt **In Wartestellung** (seit Pro 6.8.1).

---

## ⚛️ 2. Atomarer Auszahlungsprozess (`AtomicPayoutService`)

Auszahlungsgenehmigungen erfolgen innerhalb einer **Transaktion** auf Datenbankebene. Dadurch wird der gesamte Vorgang zurückgerollt, falls ein Schritt fehlschlägt.

### Prozessschritte:
1. **Vorabprüfung:** Prüfung von Guthaben und Status (außerhalb der Transaktion).
2. **START TRANSACTION:** DB-Sperre wird gesetzt.
3. **Schutz vor Nebenläufigkeit:** `post_status` wird erneut aus der DB gelesen (Vermeidung von Race Conditions).
4. **Hauptbuch-Eintrag:** Ein `payout_pending_debit`-Eintrag wird erstellt.
5. **CPT-Aktualisierung:** Der Auszahlungsbeitrag wird auf den Status `publish` gesetzt.
6. **COMMIT:** Bei Erfolg werden alle Vorgänge dauerhaft gespeichert.

---

## 🛡️ 3. Schutzebenen gegen doppelte Ausgaben

Vier Schutzebenen bestehen gegen das Risiko doppelter Ausgaben (Double-Spending):

| Ebene | Mechanismus | Stufe |
|---|---|---|
| **L1: Anwendung** | `vendor_has_pending_payout()`-Prüfung. | PHP / AJAX |
| **L2: Guthaben** | `Ledger::get_balance() >= amount`-Validierung. | Domänenlogik |
| **L3: Transaktion** | InnoDB-Zeilensperre und Schutz des Status vor Nebenläufigkeit. | Datenbank |
| **L4: Idempotenz** | Eindeutige UUID im Format `payout_{id}`. | DB Unique Key |

---

## ⚙️ 4. Technische API-Referenz

### Guthabenabfrage
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Erstellen einer Auszahlungsanfrage
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Benachrichtigungen & Hooks

| Hook | Auslöser | Empfänger |
|---|---|---|
| `mhmrentiva_payout_approved` | Wenn die Auszahlung atomar genehmigt wird. | Anbieter |
| `mhmrentiva_payout_rejected` | Wenn die Auszahlung vom Admin abgelehnt wird. | Anbieter |

## Zusammenfassung des Abschnitts
- Die Hauptbuch-Tabelle verwendet eine `APPEND-ONLY`-Architektur.
- `AtomicPayoutService` garantiert die Datenbankkonsistenz durch Transaktionen.
- Der Schutz vor doppelten Ausgaben (Idempotenz) wird auf UUID-Ebene durchgesetzt.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | Das Anbieter-Hauptbuch zeigt jeden Status mit übersetztem Namen; ein gehaltener Eintrag heißt **In Wartestellung**. |
| 03.12.2026 | Pro 6.7.2 | Das Hauptbuch wird auch bei abgelaufener Lizenz geschrieben; eine auf In Bearbeitung zurückgesetzte Nachnahme-Bestellung wird zurückgehalten. |
| 01.12.2026 | Pro 6.7.0 | Gutschrift pro bezahlter Bestellung bei „In Bearbeitung“ geschrieben; Status `held` dokumentiert. |
| 18.11.2026 | Pro 6.5.0 | Dokumentiert: Provision wird dem Eigentümer des Fahrzeugs gutgeschrieben, Erstattungen werden gegen die ursprüngliche Gutschrift gebucht, keine Zeile für die eigene Flotte der Website. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Details zu Model-B-Engine, atomaren Transaktionen und SaaS-Isolierung hinzugefügt. |
