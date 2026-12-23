---
id: vehicle-management
title: "Fahrzeugverwaltung (Einstellungen)"
sidebar_label: "Fahrzeugverwaltung"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Der Tab „Fahrzeugverwaltung“ enthält die Buchungsregeln deiner Flotte: wie lange, wie früh und wo ein Fahrzeug gemietet werden kann. Du erreichst ihn über **MHM Rentiva > Einstellungen > Fahrzeugverwaltung**.

---

## 💰 Preise stehen im Preiskalender

Seit 6.7.0 hat dieser Tab keine Preisfelder mehr. Grundpreis-Multiplikator, Multiplikatoren der Wochentage (früher der Wochenend-Multiplikator), Saisons und Sonderzeiträume stehen auf einer Seite: [Preiskalender](../03-features-usage/pricing-calendar.md). Das Update hat deine bisherigen Werte dorthin übernommen; die Preise haben sich nicht geändert.

Steuern kommen aus WooCommerce (**WooCommerce > Einstellungen > Steuer**).

---

## 📅 Einstellungen für Fahrzeugverfügbarkeit

Hier legst du die Regeln fest, wie lange und unter welchen Bedingungen Kunden Fahrzeuge mieten können.

- **Minimale / maximale Mietdauer:** Die minimale und maximale Anzahl an Tagen, für die Fahrzeuge gemietet werden können (Standard: 1 – 30 Tage). Die Regel wird im Buchungsformular, im Warenkorb und an der Kasse, bei manuellen Buchungen und beim Bearbeiten einer Buchung geprüft. Mitarbeitende können eine Ausnahme machen, siehe [Buchungen](../03-features-usage/bookings.md).
- **Tage für Vorausbuchung:** Wie weit im Voraus (ab heute) Kunden eine Buchung vornehmen können (z. B. 365 Tage).
- **Buchung am selben Tag erlauben:** Ist diese Option aktiviert, können Kunden eine Buchungsanfrage für den aktuellen Tag erstellen (Notfallmiete).
- **Standard-Mietstandort (Fallback):** Ist für ein Fahrzeug oder dessen Eigentümer (Anbieter) kein bestimmter Standort festgelegt, verwendet das System diesen „Fallback“-Standort.

---

### Zusammenfassung des Abschnitts
- Lege Preise im [Preiskalender](../03-features-usage/pricing-calendar.md) fest.
- Nutze **Verfügbarkeitsgrenzen**, um deine betrieblichen Rahmenbedingungen festzulegen (min./max. Tage).

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 | Preisfelder in den Preiskalender verschoben; die Grenzen für Miettage werden auf jedem Weg geprüft. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Dokumentation zur Fahrzeugverwaltung (Einstellungen) auf Grundlage eines Panel-Screenshots und einer Codeanalyse erstellt. |
