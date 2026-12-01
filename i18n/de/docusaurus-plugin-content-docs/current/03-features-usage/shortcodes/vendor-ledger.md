---
title: "Anbieter-Finanzbuch"
description: "Anleitung und technische Referenz für den Shortcode des anbieterseitigen Finanzbuchs – paginierter Transaktionsverlauf mit Filterung."
sidebar_position: 29
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Die vollständige Aufteilung findest du unter [Editionen – Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite dokumentiert den Shortcode `[rentiva_vendor_ledger]` – das anbieterseitige Finanzbuch, das jede Transaktion (Provisionsgutschriften aus Buchungen, Erstattungen, Auszahlungen) auf dem Konto des aktuellen Anbieters auflistet. Nicht für die öffentliche Platzierung gedacht; das Anbieter-Panel hat einen eigenen Tab **Einnahmen & Auszahlungen**.
:::

# 📊 Anbieter-Finanzbuch (Finanztransaktionen)

## Inhalt
- Was dieser Shortcode ist
- Authentifizierung & Rollenprüfung
- Dargestellte Transaktionsarten
- Verwendung im Frontend (URL-Filter)
- Paginierung
- Leere Zustände
- Einordnung im Anbieter-Panel

## Was dieser Shortcode ist

`[rentiva_vendor_ledger]` stellt den Finanztransaktionsverlauf des Anbieters dar – pro Buchung verdiente Gutschriften, stornierte Erstattungen und geleistete Auszahlungen – und basiert auf dem zentralen Service `Ledger`. Jede Zeile zeigt Transaktionstyp, zugehörige Buchung (falls zutreffend), Betrag (formatiert über die Währungseinstellungen von WooCommerce) und Zeitstempel. Die Spalte **Status** wird in der Sprache der Website angezeigt.

Dies ist die **transparente Aufzeichnung** hinter der Einnahmenzahl des Anbieters im Dashboard. Wenn ein Kunde eines der Fahrzeuge des Anbieters bucht und bezahlt, landet hier automatisch ein Gutschrifteintrag; die Gutschrift geht immer an den Anbieter, dem das Fahrzeug gehört. Wenn der Admin eine Auszahlung verarbeitet, landet hier eine entsprechende Belastung. Wenn eine Buchung erstattet wird, wird ein Gegeneintrag für den Anbieter geschrieben, dessen Gutschrift damit storniert wird, sodass das Finanzbuch nie aus dem Gleichgewicht gerät. Eine Erstattung für eine Bestellung, die nie bezahlt wurde, schreibt nichts, bis die Bestellung bezahlt ist (dann werden Gutschrift und Erstattung gemeinsam geschrieben), und die eigenen Fahrzeuge der Website schreiben keine Zeilen.

## Authentifizierung & Rollenprüfung

Der Shortcode führt zwei Prüfungen durch:

1. `is_user_logged_in()` – anonyme Besucher erhalten einen leeren String.
2. Der aktuelle Benutzer muss die Rolle `rentiva_vendor` haben – Benutzer, die keine Anbieter sind, sehen den Hinweis „Zugriff verweigert. Nur Anbieter können das Finanzbuch anzeigen.“

Die Pro-Prüfung wird **von der Seite übernommen** – eine typische Platzierung ist eine Seite für Anbieter, die die Pro-Funktion `vendor_marketplace` erfordert.

## Dargestellte Transaktionsarten

| Art | Quelle | Richtung |
| :--- | :--- | :--- |
| Buchungsprovision | Wird für jede bezahlte Bestellung der Buchung (Anzahlung, Restbetrag, Preisänderung) geschrieben, wenn die Bestellung „In Bearbeitung“ ist (Nachnahme: „Abgeschlossen“), und zwar an den Eigentümer des gemieteten Fahrzeugs. Eine Gutschrift, deren Bestellung nicht mehr bezahlt ist, ist **In Wartestellung** und zählt nirgendwo, bis du sie freigibst | Gutschrift (+) |
| Erstattung | Wird geschrieben, wenn die Bestellung erstattet wird, gegen die Gutschrift, die sie storniert | Belastung (−) |
| Auszahlung | Die Auszahlungsabwicklung durch den Admin schreibt über `Ledger::debit()` | Belastung (−) |
| Manuelle Korrektur | Manuelle Finanzbucheinträge durch den Admin (selten) | Beides |

Der im Anbieter-Dashboard angezeigte laufende Saldo ist `SUM(credits) - SUM(debits)` über das Finanzbuch des Anbieters.

## Verwendung im Frontend

```shortcode
[rentiva_vendor_ledger]
```

Keine Shortcode-Attribute – der Shortcode liest Filter stattdessen aus dem URL-Query-String, wodurch jede Filterkombination teilbar, als Lesezeichen speicherbar und über eine Paginierungssteuerung des Anbieters verlinkbar bleibt:

| Query-Parameter | Zweck |
| :--- | :--- |
| `paged` | Seitennummer (serverseitig, Standard 1) |
| Weitere Filterargumente | Typ, Datumsbereich, Buchungs-ID – verarbeitet in `Ledger::query()` |

Der Shortcode validiert jeden Query-Parameter über dedizierte Hilfsfunktionen `get_query_int()` / `get_query_string()`; der Docblock vermerkt „complex shortcode wrappers limiting inputs securely via GET processing.“

## Paginierung

Serverseitig. Die Standard-Seitengröße beträgt **15 Einträge** pro Seite; `?paged=N` blättert weiter. Die Paginierungssteuerung unten im dargestellten Raster übernimmt alle aktiven URL-Filter, sodass beim Wechsel auf Seite 2 der Datumsbereich oder Typfilter erhalten bleibt, den der Benutzer auf Seite 1 angewendet hatte.

## Leere Zustände

| Zustand | Darstellung |
| :--- | :--- |
| Anbieter noch ohne Transaktionen | Platzhalter „Noch keine Transaktionen“ (z. B. ganz neuer Anbieter) |
| Filter schließt alle Zeilen aus | „Keine Transaktionen entsprechen diesen Filtern“ mit einem Link „Filter zurücksetzen“ |
| Benutzer, der kein Anbieter ist | Hinweis „Zugriff verweigert. Nur Anbieter können das Finanzbuch anzeigen.“ |
| Abgemeldeter Benutzer | Leerer String (stumm) |

## Einordnung im Anbieter-Panel

Das Anbieter-Panel baut seine Finanzansicht nicht mehr aus diesem Shortcode auf: Sein Tab **Einnahmen & Auszahlungen** enthält Saldokarten, ein Formular für Auszahlungsanfragen, den Auszahlungsverlauf mit Belegen sowie die Kontobewegungen, beschrieben unter [Anbieterverwaltung](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` bleibt als einfache Transaktionsliste für eine eigene Anbieterseite verfügbar.

Das kundenseitige Gegenstück für den Transaktionsverlauf ist `[rentiva_payment_history]` ([Referenz](./payment-history)), das die Zahlungen des Kunden statt der Einnahmen des Anbieters anzeigt.

## Zugehörige Architektur

- **`Ledger`-Service** (`MHMRentiva\Core\Financial\Ledger`) – die einzige maßgebliche Quelle für Anbietertransaktionen. Alle Schreibvorgänge im Finanzbuch laufen über diese Klasse, damit der laufende Saldo nie abweicht.
- **`CommissionBridge`** – reagiert auf Zahlungs-, Abschluss- und Erstattungsereignisse von WooCommerce und schreibt die Gutschrift sowie die gegenläufigen Erstattungseinträge, sodass der Prüfpfad in beide Richtungen nachvollziehbar bleibt.

## Siehe auch

- [Shortcode für Anbieterbuchungen](./vendor-bookings) – Buchungseingang auf Anbieterseite
- [Shortcode für den Zahlungsverlauf des Kunden](./payment-history) – das kundenseitige Gegenstück
- [Anbieter-Onboarding](/docs/vendor/onboarding) – Anleitung für den Betrieb
- [Dokumentation zum Auszahlungsbuch](/docs/vendor/payouts-ledger) – Auszahlungsablauf auf Adminseite + Buchhaltungsmodell


## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Die Spalte Status ist übersetzt. |
| 01.12.2026 | Pro 6.7.0 | Provision wird pro bezahlter Bestellung bei „In Bearbeitung“ geschrieben; zurückgehaltene Gutschriften; der Shortcode ist nicht mehr Teil des Anbieter-Panels. |
| 18.11.2026 | Pro 6.5.0 | Gutschrift geht an den Eigentümer des gemieteten Fahrzeugs; Erstattungen folgen der ursprünglichen Gutschrift; Quellen korrigiert. |