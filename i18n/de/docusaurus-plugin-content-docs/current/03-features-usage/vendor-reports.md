---
id: vendor-reports
title: "Anbietermeldungen & Einsprüche"
sidebar_label: "Anbietermeldungen"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen — Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info React-SPA (seit v4.40.0)
Die Admin-Seite „Anbietermeldungen“ wurde in v4.40.0 (Faz 6) auf eine **React-SPA** umgestellt. Die Daten werden über `/wp-json/mhm-rentiva/v1/vendor-reports/*`-REST-Endpunkte abgerufen. Komponenten: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Flash-Meldungen nutzen das `window.mhmRentivaVendorReports.flash`-Muster (PHP `enqueue_assets()` liest `$_GET['updated']`/`$_GET['error']`, bevor `history.replaceState` die Parameter entfernt).
:::

Das System der Anbietermeldungen gibt Anbietern einen strukturierten Kanal, um Probleme an den Plattform-Administrator weiterzuleiten und Einspruch gegen automatische Aktionen (etwa Strafen beim Zurückziehen) einzulegen. Eine eigene Tabelle, ein gemeinsames Modal, eine Admin-Seite — fünf verschiedene Kontexte lösen es aus. **Erfordert eine Pro-Lizenz.**

Eingeführt in [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## Was ist eine Anbietermeldung?

Eine Anbietermeldung ist eine strukturierte Nachricht eines Anbieters an dich, den Administrator. Sie ist **keine** Nachricht an Kunden und **keine** öffentliche Bewertung. Das System unterstützt fünf Kontexte:

| Kontext | Verwendet für | Wo der Anbieter sie startet (Anbieter-Panel) |
| :--- | :--- | :--- |
| `booking` | Probleme mit Kunden (Nichterscheinen, Schaden, Streitfall) oder eine Buchung, die der Anbieter nicht erfüllen kann | **Problem melden** in einer Buchungszeile und auf der Seite **Details** der Buchung |
| `mhmrentiva_vehicle` | Eine Änderung an einem Inserat, die im Panel nicht bearbeitet werden kann (Kategorie, Preis, Fotos), oder ein Problem mit einem pausierten Inserat | **Problem melden** in einer Inseratszeile und in einer pausierten Zeile im Verlauf unter **Vertrauenswert** |
| `vehicle_action` | Begründung beim Zurückziehen oder Pausieren: Sie setzt die Strafe aus | Das Fenster, das sich öffnet, wenn der Anbieter auf **Zurückziehen** oder **Pausieren** klickt |
| `penalty` | Einspruch gegen eine bereits erhobene Strafe | **Einspruch gegen die Strafe** im Verlauf unter **Vertrauenswert** |
| `general` | Eine freie Nachricht an dich | **Dem Administrator schreiben** unter **Vertrauenswert** und **Mein Profil** |

Alle fünf teilen sich eine Datenstruktur (eine Zeile in `wp_mhmrentiva_vendor_reports`) und denselben Admin-Bildschirm. Ein Anbieter kann nur sein eigenes Inserat, eine Buchung seines eigenen Fahrzeugs oder eine gegen ihn verhängte Strafe melden.

---

## Ablauf für Anbieter — eine Meldung einreichen

### Aus einer Buchung
1. Der Anbieter öffnet **Buchungen** im Anbieter-Panel.
2. Jede Zeile enthält **Problem melden** (auch die Seite **Details** der Buchung).
3. Ein Fenster öffnet sich mit einem Titel und einer Beschreibung (mindestens 20 Zeichen).
4. Beim Absenden wird die Meldung als `open` gespeichert und du erhältst eine E-Mail.

### Ein Inserat zurückziehen oder pausieren
Standardmäßig kostet das Zurückziehen eines Inserats Vertrauenspunkte und schreibt eine Strafe ins Hauptbuch: einen Anteil am durchschnittlichen Monatsumsatz des Anbieters, der mit der Anzahl der Rückzüge in den letzten 12 Monaten steigt (Standardwerte 10 %, 25 % und 50 %, unter **Einstellungen > Anbieter-Marktplatz > Einstellungen für Strafen beim Zurückziehen**). Der Anbieter kann begründen, warum:

1. Unter **Meine Inserate** klickt der Anbieter auf **Zurückziehen** (oder **Pausieren**).
2. Das Fenster zeigt die Kosten: bisherige Rückzüge, die Strafe, den Vertrauenswert vorher und nachher sowie die Wartezeit bis zum erneuten Inserieren.
3. Die Begründung ist optional. **Leer:** Der Anbieter akzeptiert die Strafe. **Mindestens 20 Zeichen:** Es handelt sich um einen Einspruch, der als `vehicle_action`-Meldung gespeichert wird, und die Strafe wartet auf deine Entscheidung.
4. Das Inserat wird in beiden Fällen sofort zurückgezogen (bzw. pausiert).
5. Solange der Einspruch offen oder in Prüfung ist, ist die Strafe ausgesetzt. Lehnst du ihn ab, wird die Strafe erhoben; gibst du ihm statt, wird die Strafe zurückgenommen und der Rückzug zählt nicht.

Zieht ein Anbieter erneut zurück, während ein Einspruch offen ist, wird die neue Begründung derselben Meldung hinzugefügt; die Beträge werden addiert und deine Entscheidung gilt für alle. Eine Entscheidung fällt nur einmal: Eine geschlossene Meldung kann nicht wieder geöffnet werden. Für ein Inserat, das der Anbieter nicht zurückziehen kann, gibt es keinen Einspruch. **Pausieren** kostet Vertrauenspunkte, aber kein Geld, daher gibt es keine Strafe, gegen die Einspruch eingelegt werden könnte.

### Einspruch gegen eine erhobene Strafe
Unter **Vertrauenswert > Verlauf von Wert und Strafen** hat eine erhobene Strafe die Option **Einspruch gegen die Strafe**. Der Anbieter schreibt die Begründung und die Meldung wird als `penalty` gespeichert. Die Zeile zeigt dann den Status des Einspruchs (**Offen**, **In Prüfung**, **Erledigt**, **Abgelehnt**). Ein angenommener Einspruch erstattet die Strafe zurück und der Verlauf zeigt *Einspruch stattgegeben*.

### Den Administrator kontaktieren
**Dem Administrator schreiben** (unter **Vertrauenswert** und **Mein Profil**) öffnet das Fenster mit dem Kontext `general` für eine frei formulierte Nachricht: Vorschläge, Fragen zum Konto oder alles, was zu keinem der anderen vier passt. Für Unterhaltungen mit der Website kann der Anbieter auch **Nachrichten > Der Website-Verwaltung schreiben** nutzen.

---

## Ablauf für Admins — eine Meldung bearbeiten

### Listenseite

**MHM Rentiva > Anbietermeldungen** öffnet eine seitenweise Liste, gefiltert nach Status (Standard: `open`) und Kontext. Spalten:

- Meldungs-ID
- Name + ID des Anbieters
- Kontextbezeichnung (Buchung / Fahrzeug / Fahrzeugaktion / Strafeinspruch / Allgemein)
- Titel (Link zur Detailansicht)
- Status-Badge
- Erstellungsdatum
- Aktionsbutton (Detailansicht öffnen)

### Detailseite

Ein Klick auf eine Meldung öffnet die Detailansicht mit:

- Titel der Meldung (Überschrift)
- Status, Anbieter, Kontext (mit context_id-Link, falls zutreffend)
- Zeitstempel der Einreichung
- Vollständige Beschreibung in einem formatierten Block
- Vorhandene Admin-Notiz (falls vorhanden)
- Aktionsformular (nur für nicht abgeschlossene Meldungen):
  - Optionales Textfeld für eine Admin-Notiz
  - Drei Absende-Buttons: **Als erledigt markieren**, **Ablehnen**, **Als in Prüfung markieren**

### Auswirkungen der Entscheidung

| Kontext | „Als erledigt markieren“ | „Ablehnen“ |
| :--- | :--- | :--- |
| `booking` | Statusaktualisierung + E-Mail an den Anbieter | Ebenso |
| `mhmrentiva_vehicle` | Ebenso | Ebenso |
| `vehicle_action` | Der Rückzug zählt nicht und die ausgesetzte Strafe wird zurückgenommen | Die ausgesetzte Strafe wird erhoben: Der Wert sinkt und die Belastung wird ins Hauptbuch geschrieben |
| `penalty` | Die Strafe wird zurückgenommen (eine ausgleichende Hauptbuchbuchung) und der Verlauf zeigt *Einspruch stattgegeben* | Die Strafe bleibt bestehen; der Einspruch wird geschlossen |
| `general` | Statusaktualisierung + E-Mail | Ebenso |

Beide Entscheidungen senden dem Anbieter eine E-Mail (Vorlage `vendor_report_resolved`) mit der Admin-Notiz und dem neuen Status.

### Als in Prüfung markieren

Setzt `status=in_review`. Die Aussetzung der Strafe bleibt aktiv (in_review gilt für den Filter-Callback als „offen“). Keine E-Mail an den Anbieter — dies ist eine interne Markierung zur Sichtung.

---

## Der Strafen-Filter — `mhmrentiva_before_apply_penalty`

Zwei Filter-Hook-Punkte umschließen den Punktabzug und den Hauptbucheintrag. Plugins oder Themes können sich in diesen Filter einhängen, um weitere Aussetzungsgründe über Anbietermeldungen hinaus einzuführen:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

Das plugineigene `PenaltySuspensionHook` registriert sich mit Priorität 10. Jeder Filter-Callback, der `false` zurückgibt, blockiert die Strafe für diesen Hook-Aufruf; eine offene vendor_action-Meldung ist nur einer von mehreren möglichen Gründen.

---

## Datenbank

Neue eigene Tabelle `{prefix}mhmrentiva_vendor_reports`:

| Spalte | Typ | Hinweise |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Primärschlüssel |
| `vendor_id` | BIGINT UNSIGNED | Indiziert |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | Ganzzahl-ID, Hauptbuch-UUID oder NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Mindestens 20 Zeichen, in der Service-Schicht erzwungen |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL bis zur ersten Admin-Aktion |
| `admin_user_id` | BIGINT UNSIGNED | NULL bis zur ersten Admin-Aktion |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Wird gesetzt, wenn der Status in einen Endzustand wechselt (resolved/rejected) |

Indizes: `vendor_id`, `context_type`, `context_id`, `status`, zusammengesetzt `(vendor_id, status)`, zusammengesetzt `(context_type, context_id, status)` (der häufig genutzte Pfad für die Suche nach offenen Meldungen), `created_at`.

Migrationsklasse: `src/Core/Database/Migrations/VendorReportsMigration.php`. Registriert in `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` wurde von 3.5.0 auf 3.6.0 angehoben, um die Migration auf bestehenden Installationen auszulösen.

---

## Lite vs. Pro

Das gesamte System der Anbietermeldungen ist durch `Mode::canUseVendorMarketplace()` abgesichert. In Lite-Tarifen:

- Das Admin-Untermenü **Anbietermeldungen** wird nicht registriert.
- Der AJAX-Handler gibt 403 zurück.
- Das gemeinsame Modal wird nicht eingebunden.
- Der Filter-Callback für Strafen ist weiterhin registriert, gibt aber immer `apply` unverändert zurück (keine offenen Meldungen, da Anbieter keine einreichen können).

Im Ergebnis ziehen Lite-Anbieter Fahrzeuge auf die alte Weise zurück — direkte Strafe, keine Erfassung einer Begründung, kein Einspruchsweg. Ein Upgrade auf Pro schaltet das vollständige System frei.

Um dies lokal zu testen, aktiviere eine echte Lizenz auf der lokalen Website — seit 5.0.0 gibt es keine Konstante oder Einstellung, die Pro ohne verifiziertes Lizenz-Token freischaltet.

---

## Erweiterungspunkte für Entwickler

| Hook / Klasse | Zweck |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filter — steuert den Punktabzug und den Hauptbucheintrag. Signatur mit 5 Argumenten. |
| `mhmrentiva_vendor_report_created` | Action — wird ausgelöst, nachdem eine Meldung gespeichert wurde. Das E-Mail-Subsystem lauscht darauf. 3 Argumente. |
| `mhmrentiva_vendor_report_resolved` | Action — wird ausgelöst, nachdem der Status in einen Endzustand gewechselt ist. 3 Argumente (report_id, vendor_id, new_status). |
| `VendorReportRepository` | Öffentliche API: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | Öffentliche API: `create_report()`, `resolve_report()`, `reject_report()` |

---

## React-Komponenten (v4.40.0+)

| Komponente | Zweck |
| :--- | :--- |
| `VendorReportsPage` | Root — Steuerung von Listen- und Detailansicht |
| `FilterBar` | Filtersteuerung für Status und Kontext |
| `ReportTable` | Seitenweise, filterbare Meldungsliste |
| `DetailView` | Vollständige Meldungsdetails mit Anbieterinfos und Beschreibung |
| `ActionForm` | Formular zum Erledigen / Ablehnen / Als in Prüfung markieren mit Admin-Notiz |
| `StatusBadge` | Farbcodiertes Status-Badge (open / in_review / resolved / rejected) |

**REST-Endpunkte:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — seitenweise Liste, filterbar nach Status und Kontext
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — Details einer einzelnen Meldung

Alle Endpunkte erfordern die Berechtigung `manage_options`.

---

### Änderungsprotokoll

| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Zahlen vor einem Substantiv (Tage, Buchungen, Fahrzeuge) und die Meldung zur Mindestlänge nutzen in allen mitgelieferten Sprachen Singular und Plural. |
| 01.12.2026 | Pro 6.7.0 | Anbieterseite für das neu aufgebaute Anbieter-Panel überarbeitet: wo jede Meldung beginnt, das Fenster zum Zurückziehen und Pausieren, Einsprüche, angenommene und abgelehnte Entscheidungen. |
| 06.05.2026 | 4.40.0 | Vollständige Migration auf React-SPA. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Flash-Flag-Muster über `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 05.04.2026 | 4.35.0 | Erste Version — System der Anbietermeldungen eingeführt. 5 Kontexte (booking, vehicle, vehicle_action, penalty, general), Filter zur Aussetzung von Strafen, eigene DB-Tabelle. |

---

## Siehe auch

- [Release Notes v4.35.0](/blog/rentiva-v4.35.0-release) — Einführung der Funktion
- [Fahrzeug-Lebenszyklus](./vehicle-lifecycle) — Ablauf für Pausieren/Zurückziehen/Ablauf, in den der Kontext `vehicle_action` eingebunden ist
- [Anbieter-Bewerbung](./shortcodes/vendor-apply) — wie Anbieter überhaupt dem Marktplatz beitreten
