---
id: common-issues
title: "Häufige Probleme & Lösungen"
sidebar_label: "Häufige Probleme"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Diese Seite behandelt die häufigsten technischen und betrieblichen Probleme, auf die Nutzer und Administratoren von MHM Rentiva stoßen können, zusammen mit schnellen Lösungsschritten.
:::

# 🛠️ Häufige Probleme & Lösungen

Die folgenden Themen sind nach den Szenarien gegliedert, die in Support-Anfragen am häufigsten vorkommen.

---

## 📅 1. Probleme mit Buchungen & Kalender

### Eine Buchung wurde erstellt, erscheint aber nicht im Kalender?
- **Grund:** Der Kalender zeigt Buchungen mit dem Status `pending`, `confirmed`, `in_progress` oder `completed`. Eine stornierte oder erstattete Buchung, ein Nichterscheinen oder eine Buchung im Papierkorb wird nicht angezeigt.
- **Lösung:** Prüfe den Status in der Buchungsliste. Soll die Buchung den Kalender belegen, öffne sie wieder oder stelle sie wieder her.

### Du erhältst den Fehler „Ausgewählte Daten sind nicht verfügbar“?
- **Grund:** Für diese Daten besteht bereits eine andere bestätigte Buchung, oder das Fahrzeug befindet sich im Modus „Wartung“.
- **Lösung:** Prüfe individuelle Einschränkungen unter `Vehicle Settings > Availability` oder untersuche `Util::has_overlap()`-Konflikte.

### Besucher sehen „Die Preise können gerade nicht berechnet werden. Bitte versuche es erneut.“?
- **Ursache:** Der Preiskalender konnte nicht gelesen werden. Statt eines falschen Preises wird kein Preis angezeigt und nichts gebucht.
- **Lösung:** Meist ist es ein kurzes Datenbankproblem, das von selbst vergeht. Bleibt es bestehen, öffne **MHM Rentiva > Preiskalender**, prüfe die Werte und speichere die Änderungen; das Speichern repariert den Kalender. Siehe [Preiskalender](../03-features-usage/pricing-calendar.md).

### Eine Buchung wird wegen der Anzahl der Tage abgelehnt?
- **Ursache:** Die Miete ist kürzer oder länger als die Grenzen unter **Einstellungen > Fahrzeugverwaltung** oder kürzer als die Mindesttage eines Zeitraums im Preiskalender (Pro).
- **Lösung:** Ändere die Grenzen oder trage die Buchung selbst ein und setze das Häkchen bei **Außerhalb der Mietregeln speichern**. Siehe [Grenzen für Miettage](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Zahlung & WooCommerce-Integration

### Die Zahlung war erfolgreich, aber der Buchungsstatus hat sich nicht geändert?
- **Grund:** Das WooCommerce-Webhook- oder IPN-Signal (Instant Payment Notification) erreicht MHM Rentiva nicht.
- **Lösung:**
    1. Prüfe die Fehlerprotokolle unter WooCommerce > Status > Logs.
    2. Verwende `Order > Actions > Re-send Payment Notification` zum manuellen Auslösen.
    3. Überprüfe die Statuszuordnungen in der Klasse `WooCommerceBridge`.

### Fehler „Keine Zahlungsmethoden verfügbar“ auf der Zahlungsseite?
- **Grund:** Die für das Fahrzeug festgelegte Währung stimmt nicht mit der von der Zahlungsmethode akzeptierten Währung überein.
- **Lösung:** Prüfe die `CurrencyHelper`-Einstellungen und die Einschränkungen der WooCommerce-Zahlungsmethoden.

### Die Anzahlungsoption fehlt, ein Gutschein wird abgelehnt oder eine Buchung wurde wegen eines unbezahlten Restbetrags storniert?
- **Grund:** **Restzahlung** ist unter **Einstellungen > Buchungsverwaltung** auf **Online** gesetzt. Die Anzahlung wird nur angeboten, wenn genügend Zeit bleibt, den Rest zu bezahlen, eine online bezahlte Buchung wird separat ohne Gutscheine bezahlt, und ein unbezahlter Restbetrag storniert die Buchung zum Fristablauf.
- **Lösung:** Siehe [Restzahlung: Häufige Fragen](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Probleme mit Anbietern

### Kein Zugriff auf das Anbieter-Dashboard (Fehler 403)?
- **Grund:** Dem Benutzer wurde die Rolle `rentiva_vendor` nicht zugewiesen, oder das Konto hat den Status „Gesperrt“.
- **Lösung:** Aktiviere das Konto im Benutzerprofil und überprüfe die Rolle.

### Das Anbieter-Guthaben zeigt 0 an?
- **Grund:** Die Buchung hat den Status `completed` noch nicht erreicht, oder der Ledger-Eintrag wurde noch nicht `cleared`.
- **Lösung:** Lies den Abschnitt „Einnahmezyklus“ in der Dokumentation zu `Payouts & Ledger`.

---

## ⚡ 4. Probleme mit Performance & Oberfläche

### Änderungen werden im Frontend nicht angezeigt?
- **Grund:** Aggressives Seiten-Caching (WP Rocket, LiteSpeed usw.) oder der Browser-Cache.
- **Lösung:**
    1. Führe in den MHM Rentiva-Einstellungen einen „Cache Flush“ durch.
    2. Versuche, in Shortcodes den Parameter `cache="false"` zu verwenden.

### Auf einer Polylang- oder WPML-Website sehen Besucher Namen in einer anderen Sprache?
- **Seit 6.4.0:** Die Verfügbarkeitsmeldung auf der Fahrzeugseite sowie die Namen für Kraftstoff, Getriebe und Kategorie in der Such-Seitenleiste erscheinen in der jeweiligen Sprache des Besuchers. Die gemeinsam genutzten Caches von MHM Rentiva enthalten keinen Text; Kategorienamen werden aus den Begriffen deines Übersetzungs-Plugins gelesen.
- **Lösung, falls eine Sprache weiterhin falsche Namen anzeigt:** Übersetze die Fahrzeugkategorien in deinem Übersetzungs-Plugin und leere deinen Seiten-Cache.

### Wie richte ich eine Website in mehr als einer Sprache ein? {#multilingual-site}
Seit 6.10.0 führen Links, Fahrzeugadressen, das Sprachmenü und hreflang zur Seite in der Sprache des Besuchers. Getestet wurde das mit Polylang.
1. **Seiten:** Lege jede MHM Rentiva-Seite einmal pro Sprache an und verknüpfe die Seiten in deinem Sprach-Plugin als Übersetzungen voneinander.
2. **Fahrzeuge:** Übersetze sie nicht. Behalte von jedem Fahrzeug nur ein Exemplar; es wird in jeder Sprache angezeigt. Führt dein Sprach-Plugin für jede Sprache eine Kopie, hat jede Kopie ihren eigenen Kalender, und dasselbe Fahrzeug kann zweimal gemietet werden. MHM Rentiva warnt dich davor.
3. **Warenkorb, Kasse und Mein Konto:** Diese Seiten gehören zu WooCommerce, deshalb ordnet sie das WooCommerce-Add-on deines Sprach-Plugins zu. Nur mit dem kostenlosen Polylang erscheint die Kasse in der Hauptsprache.
4. **Anbieterseiten (Pro):** Das Anbieterverzeichnis und jede Anbieterseite haben in jeder Sprache eine Adresse. Das Wort in der Adresse ist in jeder Sprache dasselbe.

### Karten- oder Standortdienste funktionieren nicht?
- **Grund:** Ungültiger Google-Maps-API-Schlüssel oder eingeschränkter HTTP-Referer.
- **Lösung:** Teste den Schlüssel unter MHM Rentiva > Einstellungen > Tab „API“.

---

## 📝 Checkliste zur Fehlerbehebung
Wenn das Problem weiterhin besteht, gehe wie folgt vor:
1. Aktiviere den Modus `WP_DEBUG`.
2. Prüfe die `AdvancedLogger`-Einträge (Systemprotokolle).
3. Deaktiviere vorübergehend andere Plugins, um Plugin-Konflikte auszuschließen.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 02.01.2027 | 6.10.0 | Einrichtung einer mehrsprachigen Website. |
| 23.12.2026 | 6.7.0 | Nicht berechenbare Preise und wegen der Tagesanzahl abgelehnte Buchungen. |
| 01.12.2026 | 6.5.0 | Frage zur Restzahlung hinzugefügt. |
| 18.11.2026 | 6.4.0 | Hinweis zur Mehrsprachigkeit (Polylang/WPML) hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Ausführliche Punkte zur Fehlerbehebung für Buchungen, Zahlungen und Anbieter hinzugefügt. |
