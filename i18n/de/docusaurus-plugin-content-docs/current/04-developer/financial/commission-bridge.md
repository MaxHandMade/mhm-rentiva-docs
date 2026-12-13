---
id: commission-bridge
title: "WooCommerce-Provisionsbrücke"
sidebar_label: "Provisionsbrücke"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion der Erweiterung **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt, wie die Komponente `CommissionBridge` den Datenfluss zwischen WooCommerce-Bestellungen und dem Finanzkern von MHM Rentiva (Ledger) steuert.
:::

# 🌉 WooCommerce-Provisionsbrücke

`CommissionBridge` fungiert als Übersetzer zwischen der E-Commerce-Ebene (WooCommerce) und der Ebene der Finanzbuchung (Ledger). Sie lauscht auf Bestellereignisse und wandelt sie in Ledger-Finanzeinträge um.

## 🚀 Auslösende Ereignisse (Hooks)

Die Brücke arbeitet, indem sie die folgenden kritischen WooCommerce-Ereignisse überwacht:

- **`woocommerce_payment_complete`**: Wird ausgelöst, wenn die Zahlung erfolgreich abgeschlossen wurde.
- **`woocommerce_order_status_processing`**: Wird ausgelöst, wenn eine Bestellung in „In Bearbeitung“ wechselt. Die Provision wird hier gebucht, sobald das Geld eingegangen ist.
- **`woocommerce_order_status_completed`**: Wird ausgelöst, wenn eine Bestellung manuell oder automatisch als abgeschlossen markiert wird.
- **`woocommerce_order_status_changed`**: Wird verwendet, um eine Gutschrift zurückzuhalten, wenn eine bezahlte Bestellung nicht mehr als bezahlt gilt.
- **`woocommerce_order_refunded`**: Wird verwendet, um bei Erstattungsvorgängen einen Gegeneintrag zu erstellen.

### Wann die Provision gebucht wird

Für **jede bezahlte Bestellung** einer Buchung eines Fahrzeugs eines Anbieters (Anzahlung, Restbetrag, Preisänderung) wird eine Gutschrift gebucht, jeweils mit eigener UUID, wenn die Bestellung „In Bearbeitung“, „Abgeschlossen“ oder „Erstattet“ ist. Zahlungsarten, die im Filter `mhmrentiva_pro_unpaid_processing_methods` aufgeführt sind (Standard `array( 'cod' )`, Zahlung bei Lieferung), erreichen „In Bearbeitung“, bevor das Geld eingezogen wird. Daher wird ihre Provision erst gebucht, wenn die Bestellung **Abgeschlossen** ist.

### Zurückgehaltene Gutschriften

Wechselt eine bezahlte Bestellung ohne vollständige Erstattung zu `cancelled`, `on-hold`, `pending` oder `failed`, wird keine Stornozeile gebucht. Der Ledger-Status der Gutschrift wird zu `held`. Diesen Status berücksichtigen weder Saldo, ausstehende Beträge, Gesamteinnahmen noch Auszahlungen, und der Verrechnungsjob überspringt ihn. Eine Administrator-Benachrichtigung (**Provision freigeben**, **Bestellung erstatten**, **Bestellung öffnen**) entscheidet darüber; eine vollständige Erstattung über WooCommerce hebt die Zurückhaltung auf, sobald ihre Erstattungszeilen die Gutschrift aufheben. Eine Bestellung, die eine online bezahlte Buchung zusammen mit anderen Artikeln enthält, kann nicht zugeordnet werden: Es wird keine Gutschrift gebucht, und die Benachrichtigung bietet **Ohne Provision schließen** an.

---

## 🔄 Ablauf der Finanzverarbeitung

Wenn eine Bestellung bezahlt wird, durchläuft das System diese Schritte:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Wichtige Funktionen und Logik

### 1. Idempotenz (Vermeidung doppelter Einträge)
Für jeden Eintrag wird eine eindeutige **UUID** im Format `pay_cmp_{order_id}_{booking_id}` erzeugt. Selbst wenn WooCommerce dasselbe Ereignis mehrmals auslöst, verhindert die Klasse `Ledger` dank dieser UUID doppelte Einträge.

### 2. Behandlung von Erstattungen und Gegeneinträgen
Wenn eine Bestellung erstattet wird (`on_order_refunded`), löscht das System den bestehenden Eintrag nicht, sondern erstellt einen neuen **Erstattungseintrag** mit umgekehrten Werten (`-` Saldo). Dies ist für die Integrität des finanziellen Prüfpfads erforderlich.

### 3. Synchronisierung der Kennzahlen
Sobald ein Finanzeintrag in den Ledger geschrieben wird, wird `MetricCacheManager` ausgelöst, damit die anbieter- und fahrzeugbezogenen Leistungsdiagramme sofort aktualisiert werden.

---

## 📋 Datenzuordnung

| WooCommerce-Feld | Ledger-Feld | Beschreibung |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Gibt an, dass die Quelle eine WC-Bestellung ist. |
| `order_total` | `gross_amount` | Gesamtbetrag inklusive Steuern. |
| `currency` | `currency` | Währung der Bestellung. |
| `_mhmrentiva_booking_id` | `reference_id` | MHM Rentiva-Buchungsreferenz. |

## Zusammenfassung des Abschnitts
- `CommissionBridge` wandelt WooCommerce-Ereignisse in finanzielle Transaktionsstrukturen um.
- Die **Gegeneintrags-Logik** verhindert das Löschen von Daten.
- Die Verwendung von **UUIDs** gewährleistet Datenkonsistenz (Idempotenz).

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Provision wird bei „In Bearbeitung“ für jede bezahlte Bestellung gebucht; zurückgehaltene Gutschriften. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Seite mit Erstattungslogik und Details zur Idempotenz aktualisiert. |
