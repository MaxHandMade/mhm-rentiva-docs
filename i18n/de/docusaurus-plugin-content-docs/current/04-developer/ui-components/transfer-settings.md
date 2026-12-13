---
id: transfer-settings
title: "Transfer-Einstellungen (globale Konfiguration)"
sidebar_label: "Transfer-Einstellungen"
sidebar_position: 8
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und setzt voraus, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Siehe [Editionen — Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt die Klasse `TransferSettings`, die das globale Verhalten des Transfer-Moduls festlegt (Zahlungsregeln, Anzahlungssätze, benutzerdefinierte Standorttypen und Regeln für die Abholung am Flughafen).
:::

# ⚙️ Transfer-Einstellungen

`TransferSettings` ist die zentrale Klasse, die die finanziellen und strukturellen Regeln für Transfer-Vorgänge festlegt. Sie ist vollständig in die moderne `SettingsHelper`- und `SettingsCore`-Architektur von MHM Rentiva integriert.

---

## 🏗️ Einstellungsgruppen und Felder

Die Klasse verwaltet im Admin-Bereich unter der ID `mhmrentiva_transfer_section` die folgenden Einstellungen:

### 1. Zahlungsverhalten (Zahlungsart)
Legt das Zahlungsmodell fest, das der Kunde bei einer Transfer-Buchung verwendet:
- **Vollständige Zahlung erforderlich:** Der gesamte Betrag wird zum Zeitpunkt der Buchung erhoben.
- **Anzahlung (Prozentsatz):** Es wird nur ein festgelegter Prozentsatz (Anzahlung) erhoben. Bei einem Fahrzeug mit eigenem Anzahlungssatz wird stattdessen dieser Satz verwendet.

### 2. Anzahlungssatz
Der Satz, der angewendet wird, wenn das Zahlungsmodell auf „Prozentsatz“ eingestellt ist.
- **Standard:** 20 %
- **Bereich:** 1 % – 100 % (typsichere `number_field`-Validierung).

### 3. Benutzerdefinierte Standorttypen
Typen, die zusätzlich zu den Standard-Standorttypen (Flughafen, Hotel usw.) manuell eingegeben werden, um betriebliche Anforderungen zu erfüllen.
- **Format:** Eingabe über ein `textarea_field`, eine Kategorie pro Zeile.
- **Beispiel:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Abholung am Flughafen
Ein zweiter Abschnitt, `mhmrentiva_transfer_airport_section`, enthält die Regeln für Transfers, die an einem Standort vom Typ `airport` beginnen. Ein benutzerdefinierter Typ namens „Flughafen“ zählt nicht; nur der integrierte Schlüssel gilt.
- `mhmrentiva_transfer_free_wait_min`: kostenlose Warteminuten nach der Landezeit. Standard 60, begrenzt auf 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: ein Betrag pro 15 Minuten in der Währung der Website, der zur Information angezeigt und an den Fahrer gezahlt wird. Standardmäßig leer. Er wird mit `CurrencyHelper::to_amount()` eingelesen (sodass „12,5“ als 12.5 gilt), und ein Wert, der nicht größer als 0 oder größer als 100000 ist, wird leer gespeichert.
- `mhmrentiva_transfer_ask_flight`: ob das optionale Feld für die Flugnummer angezeigt wird. Standardmäßig aktiviert.

`WaitPolicy::current()` liest diese Werte live aus. `WaitPolicy::for_booking( $id )` gibt die Werte zurück, mit denen eine Buchung erstellt wurde (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), sodass eine spätere Änderung der Einstellungen nicht überschreibt, was einem bestehenden Kunden angezeigt wurde.

---

## 🛠️ Technische Integration

### Registrierung
Die Einstellungsfelder werden typsicher über `SettingsHelper` registriert:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Zugriffsmethoden
Für den sicheren Zugriff auf diese Einstellungen aus anderen Teilen des Codes stehen statische Methoden zur Verfügung:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` und `WaitPolicy::ask_flight()` für die Flughafenwerte

---

## 🛡️ Validierungsregeln

- **Bereinigung:** Zeichenkettenwerte werden über `sanitize_text_field` gefiltert, Textarea-Werte über `sanitize_textarea_field`.
- **Validierung:** Numerische Felder werden über `absint` in Ganzzahlen umgewandelt und dürfen die festgelegten Min./Max.-Werte nicht überschreiten.

## Zusammenfassung des Abschnitts
- Alle globalen Regeln für das Transfer-Modul werden von dieser Klasse verwaltet.
- Die Einstellungen werden als integrierter Abschnitt auf der allgemeinen Einstellungsseite von MHM Rentiva dargestellt.
- Auf die Zahlungsregeln wird direkt von `TransferBookingHandler` zugegriffen.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Einstellungen für die Abholung am Flughafen hinzugefügt; Bereich des Anzahlungssatzes auf 1–100 korrigiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Klasse TransferSettings aktualisiert, um Zahlungsmodelle und Standorttypen abzubilden. |
