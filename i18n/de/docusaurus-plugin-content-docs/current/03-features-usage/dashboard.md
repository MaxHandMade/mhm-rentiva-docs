---
id: dashboard
title: "Dashboard"
sidebar_label: "Dashboard"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Das Dashboard zeigt dir dein Geschäft auf einen Blick: Buchungszahlen, offene Beträge, die nächsten sieben Tage und schnelle Verknüpfungen. Du erreichst es über **MHM Rentiva > Dashboard**. Der Seitentitel lautet „Dashboard“ mit dem Untertitel „MHM Rentiva · Übersicht“.

![MHM Rentiva Dashboard](/img/docs/screens/dashboard.webp)

Admin-Hinweise erscheinen wie auf jedem MHM-Rentiva-Bildschirm unter dem Seitentitel. Die eigenen Hinweise von WordPress zu Updates, Wartung und zur PHP-Version erscheinen hier ebenfalls (vor 6.6.0 waren sie ausgeblendet). Wenn eine Online-Restzahlung eine Entscheidung erfordert (eine unbezahlte Forderung nach der Abholung, eine abgelaufene Reservierung des Betrags, eine Zahlung, die nach einer Stornierung eingegangen ist usw.), zählt ein Hinweis hier die betroffenen Buchungen und verlinkt auf sie; siehe [Restzahlung](../02-core-configuration/payments.md#remaining-payment). Auf einem Smartphone scrollen breite Tabellen wie **Neueste Buchungen** innerhalb ihres eigenen Kastens, statt die Seite zu verbreitern.

---

## 📊 Übersichtskarten

Oben befinden sich vier Karten. Sie zeigen Gesamtwerte zusammen mit dem Wert dieses Monats und der Veränderung gegenüber dem Vormonat:

- **Buchungen gesamt:** alle Buchungen außer stornierten und erstatteten, mit der Anzahl dieses Monats.
- **Buchungswert:** der Preis bestätigter, laufender und abgeschlossener Buchungen. Es handelt sich um den gebuchten Betrag, nicht um eingenommenes Geld; was noch offen ist, steht im Kasten **Zahlungen**.
- **Aktive Fahrzeuge:** die derzeit aktiven Fahrzeuge im Verhältnis zur Gesamtzahl.
- **Vermietet in diesem Monat:** die Anzahl verschiedener Kunden, die in diesem Monat eine Buchung vorgenommen haben (stornierte und erstattete Buchungen werden nicht gezählt).

:::info Geändert in 6.4.0
Stornierte und erstattete Buchungen werden nicht mehr in **Buchungen gesamt**, der Anzahl dieses Monats oder **Vermietet in diesem Monat** gezählt; sie erscheinen im Kasten **Buchungsstatus**. Die Karte „Gesamtumsatz“ heißt jetzt **Buchungswert**, und die nicht funktionierende Auswahl „Letzte 30 Tage“ oben rechts wurde entfernt.
:::

---

## 📈 Diagramme und Listen

- **Wert neuer Buchungen (letzte 7 Tage):** ein Balkendiagramm des gebuchten Betrags pro Tag für die letzten sieben Tage, mit der Summe unter **Diese Woche**. Die Tage werden nach dem Erstellungsdatum der Buchung gezählt, nicht nach dem Mietdatum. Die Zahlen an der Achse des Diagramms folgen der Sprache des Admin-Bereichs.
- **Neueste Buchungen:** die letzten Buchungen, die zuletzt erstellten zuerst, mit den Spalten Fahrzeug, Kunde, Datum, Betrag und Status sowie Seitenblättern über **← Zurück / Weiter →**.
- **Anstehende Vorgänge:** Mieten (Fahrzeug, Kennzeichen, Abholung → Rückgabe-Datum, Kunde und Status) und Transfers (Pro), die in den nächsten 7 Tagen beginnen („Keine anstehenden Vorgänge in den nächsten 7 Tagen.“, wenn es keine gibt).
- **Buchungsstatus:** die Anzahl der Buchungen in jedem Status, einschließlich stornierter und erstatteter.
- **Zahlungen:** zwei Werte.
  - **Zahlung ausstehend:** was Buchungen noch schulden, so berechnet, wie es die Spalte **Zahlung** der Buchungsliste anzeigt: der Restbetrag nach einer Anzahlung, Buchungen, die überhaupt noch nicht bezahlt wurden (einschließlich Offline-Buchungen), und Buchungen, die auf Zahlung warten. Stornierte, erstattete und vollständig bezahlte Buchungen schulden nichts.
  - **Anzahlung (erhalten):** Anzahlungen bestätigter und laufender Buchungen, die als Anzahlung bezahlt wurden.

---

## ⚡ Schnellaktionen

Verknüpfungen zu **Neue Buchung hinzufügen**, **Alle Buchungen**, **Neues Fahrzeug hinzufügen**, **Alle Fahrzeuge**, **Einstellungen**, **Kunden** und **Zusatzleistungen** (seit 6.6.0 öffnet die letzte den Bildschirm für Zusatzleistungen). MHM Rentiva Pro fügt Verknüpfungen zu seinen eigenen Bildschirmen hinzu (Berichte, Anbieter, Nachrichten, Export); jede erscheint nur, wenn deine Lizenz die entsprechende Funktion enthält.

---

## Lite und Pro

Jeder Dashboard-Kasten funktioniert in Lite. Kein Kasten ist Pro vorbehalten.

---

### Zusammenfassung des Abschnitts
- Die Karten und Kästen zählen, was **gebucht** wurde; **Zahlung ausstehend** zeigt, was noch offen ist.
- Stornierte und erstattete Buchungen werden bei den Summen nicht berücksichtigt und unter **Buchungsstatus** angezeigt.
- Das Dashboard ist der erste Bildschirm, den du nach der Installation des Plugins siehst.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Update-, Wartungs- und PHP-Hinweise von WordPress erscheinen auf den Plugin-Bildschirmen; die Verknüpfung zu den Zusatzleistungen öffnet deren Bildschirm. |
| 02.12.2026 | 6.5.1 | Die Zahlenachse des Diagramms folgt der Admin-Sprache. |
| 01.12.2026 | 6.5.0 | Hinweise unter dem Titel, Hinweise zur Restzahlung, Smartphone-Layout. |
| 18.11.2026 | 6.4.0 | Dashboard für den aktuellen Bildschirm neu geschrieben: Karte „Buchungswert“, stornierte Buchungen werden nicht mehr gezählt, „Zahlung ausstehend“ umfasst Restbeträge nach Anzahlung und unbezahlte Offline-Buchungen, zuletzt erstellte Buchungen zuerst, Auswahl „Letzte 30 Tage“ entfernt. |
| 09.11.2026 | 6.3.1 | Korrektur: Das Umsatzdiagramm und die anstehenden Vorgänge sind nicht nur in Pro verfügbar; jedes Dashboard-Widget funktioniert in Lite. Die Schnellaktions-Verknüpfungen von Pro werden erwähnt. |
| 10.05.2026 | 4.36.0 | Vollständige Migration zur React-SPA. Alte PHP-Widgets entfernt. |
| 19.03.2026 | 4.6.3 | Dashboard-Anleitung mit echten Kennzahlen der Oberfläche aktualisiert. |
