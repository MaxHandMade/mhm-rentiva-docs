---
id: reports
title: "Berichte"
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aktualisiert](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen – Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

„Berichte“ verwandelt deine Buchungen in Kennzahlen und Diagramme. Du öffnest die Seite über **MHM Rentiva > Berichte**. Sie hat fünf Tabs (Übersicht, Umsatz, Buchungen, Fahrzeuge, Kunden) und ein einziges Steuerelement **Zeitraum**, das für alle Tabs gilt.

:::caution Unterschied Lite / Pro
Der Bildschirm **Berichte** gehört zu MHM Rentiva Pro und öffnet sich, wenn deine Lizenz die Funktion für erweiterte Berichte umfasst. Lite hat keinen Bildschirm „Berichte“; das Lite-Dashboard hat eigene Statistikkarten, ein Umsatzdiagramm und anstehende Vorgänge.
:::

:::info Werte können von 6.6.0 abweichen
Mehrere Werte werden jetzt anders berechnet (siehe [Wie jeder Wert berechnet wird](#how-figures-are-computed)). Für denselben Zeitraum können der Tagesdurchschnitt, die durchschnittliche Auslastung, die gemieteten Tage, der Fahrzeugumsatz und die Neukunden von den Werten in 6.6.0 abweichen. Die neuen Werte sind die korrekten.
:::

---

## Der Zeitraum

Das Steuerelement **Zeitraum** befindet sich neben den Tabs. Wähle **Letzte 7 Tage**, **Letzte 30 Tage**, **Letzte 90 Tage**, **Aktuelles Jahr** oder **Individueller Zeitraum…** (wähle **Von** und **Bis** und klicke dann auf **Anwenden**). Der Bildschirm öffnet sich mit den letzten 90 Tagen.

- Ein Zeitraum ist eine Folge von Kalendertagen deiner Website, **wobei sowohl der erste als auch der letzte Tag einbezogen werden**.
- Der gewählte Tab und Zeitraum werden in der Seitenadresse gespeichert, sodass du eine Ansicht als Lesezeichen speichern oder ihren Link teilen kannst.
- Die erste Karte der meisten Tabs zeigt die Veränderung gegenüber dem **vorherigen Zeitraum**: dem gleich langen Zeitraum direkt davor. Wenn in diesem früheren Zeitraum nichts als Umsatz gezählt wurde, zeigt die Karte statt eines Prozentsatzes an, dass es keinen Vergleichswert gibt.
- Wenn im Zeitraum keine Buchung getätigt wurde, weist die Übersicht darauf hin, nennt dir den Zeitpunkt der ersten Buchung und bietet **Zurück zu den letzten 90 Tagen** an.

## Die Tabs

- **Übersicht:** Karten Umsatz, Buchungen (mit der Anzahl abgeschlossener und stornierter Buchungen), Durchschnittliche Auslastung und Kunden; monatlicher Umsatz, Buchungsstatus, die fünf umsatzstärksten Fahrzeuge und Umsatz nach Zahlungsmethode. Links führen zum vollständigen Bericht des jeweiligen Bereichs.
- **Umsatz:** Karten Gesamtumsatz, Tagesdurchschnitt, Pro Buchung und Storniert. Ein Umsatzdiagramm, das du nach **Tag**, **Woche** oder **Monat** gruppieren kannst, Umsatz nach Zahlungsmethode (mit dem Anteil jeder Methode) und eine Tabelle des stornierten Umsatzes nach Tag.
- **Buchungen:** Karten Buchungen, Stornierungsquote, Durchschnittliche Mietdauer und Wartet auf Freigabe; Buchungen nach Status (jede Anzahl öffnet die Buchungen mit diesem Status), nach Wochentag und nach Tageszeit.
- **Fahrzeuge:** Karten Fahrzeuge, Durchschnittliche Auslastung, Umsatz pro umsatzbringendem Fahrzeug und Umsatzstärkstes Fahrzeug; eine sortier- und durchsuchbare Fahrzeugtabelle (Filter nach Kategorie; Buchungen, gemietete Tage, Auslastung, Umsatz) und eine Tabelle nach Kategorie.
- **Kunden:** Karten Kunden, Erneut gemietet, Durchschnittliche Ausgaben und Neukunden; die Kunden mit den höchsten Ausgaben, zwei Gruppen nach Ausgaben und eine Zusammenfassung Neu / Erneut gemietet. Der Bildschirm zeigt nur Kundennamen: E-Mail-Adressen werden nicht mehr an den Browser gesendet, und die REST-Route der Berichte gibt sie nicht zurück.

![Berichte, Tab „Übersicht“](/img/docs/screens/reports-overview.webp)

*Berichte > Übersicht: Zeitraum, Übersichtskarten und Diagramme*

![Berichte, Tab „Umsatz“](/img/docs/screens/reports-revenue.webp)

*Berichte > Umsatz: Tagesdurchschnitt, Umsatz pro Buchung, stornierter Umsatz und Tabelle nach Zahlungsart*

### Diagramme und Tabellen

Jedes Diagramm hat eine Textzusammenfassung für Screenreader, und **Als Tabelle anzeigen** darunter öffnet dieselben Werte als Tabelle.

![Berichte, Tab „Fahrzeuge“](/img/docs/screens/reports-vehicles-table.webp)

*Berichte > Fahrzeuge: Fahrzeugtabelle mit Buchungen, Miettagen, Auslastung und Umsatz*

---

## Wie jeder Wert berechnet wird {#how-figures-are-computed}

Kurze Definitionen, so wie das Plugin sie jetzt berechnet.

**Was als Umsatz zählt:** der Gesamtpreis von Buchungen mit dem Status **Bestätigt** oder **Abgeschlossen**. Stornierte, erstattete, ausstehende und unbezahlte Buchungen sind kein Umsatz. Der Umsatz wird dem Tag zugeordnet, an dem die **Buchung getätigt wurde**, nicht dem Tag der Abholung.

| Wert | Definition |
| :--- | :--- |
| **Gesamtumsatz** | Die Summe der im Zeitraum getätigten Umsatzbuchungen. |
| **Tagesdurchschnitt** | Gesamtumsatz geteilt durch **alle Tage des Zeitraums**, einschließlich der Tage ohne Umsatz. (6.6.0 teilte nur durch die Tage mit Umsatz.) |
| **Pro Buchung** | Gesamtumsatz geteilt durch die Anzahl der Umsatzbuchungen. |
| **Storniert** | Der Preis der im Zeitraum getätigten stornierten Buchungen. Er wird nicht als Umsatz gezählt. |
| **Zahlungsmethode** | Die bei der Buchung erfasste Methode. Eine Buchung, die ohne erfassten Zahlungsweg bestätigt wurde, wird als **Nicht erfasst** angezeigt. |
| **Buchungen** | Im Zeitraum **getätigte** Buchungen, unabhängig von ihrem Status. |
| **Stornierungsquote** | Stornierte Buchungen geteilt durch alle im Zeitraum getätigten Buchungen. |
| **Durchschnittliche Mietdauer** | Die durchschnittliche Dauer in Tagen von der Abholung bis zur Rückgabe. |
| **Wartet auf Freigabe** | Ausstehende Buchungen: Sie warten auf deine Bestätigung. |
| **Gemietete Tage** (pro Fahrzeug) | Die Tage des Zeitraums, an denen eine ausstehende, bestätigte, laufende oder abgeschlossene Buchung das Fahrzeug belegt. Eine Miete wird auf den Zeitraum zugeschnitten und jeder angefangene Tag zählt, daher wird der **letzte Tag des Zeitraums mitgezählt**. Stornierte und erstattete Buchungen belegen kein Fahrzeug. |
| **Auslastung** (pro Fahrzeug) | Gemietete Tage geteilt durch die Tage des Zeitraums. |
| **Durchschnittliche Auslastung** | Die durchschnittliche Auslastung **aller veröffentlichten Fahrzeuge**, einschließlich derjenigen, die im Zeitraum nie gemietet wurden. (6.6.0 ließ diese weg.) |
| **Fahrzeugumsatz** | Umsatz der im Zeitraum getätigten Buchungen für dieses Fahrzeug. Die Summe umfasst jedes Fahrzeug; sie endet nicht mehr bei 20. |
| **Umsatz pro umsatzbringendem Fahrzeug** | Fahrzeugumsatz geteilt durch die Anzahl der Fahrzeuge, die im Zeitraum Umsatz erzielt haben. |
| **Umsatzstärkstes Fahrzeug** | Das Fahrzeug mit dem höchsten Umsatz im Zeitraum. |
| **Kunden** | Kunden, gezählt nach E-Mail-Adresse, mit einer im Zeitraum getätigten Umsatzbuchung. |
| **Erneut gemietet** | Der Anteil dieser Kunden, die im Zeitraum **mehr als eine** Umsatzbuchung getätigt haben. |
| **Durchschnittliche Ausgaben** | Gesamtausgaben geteilt durch die Anzahl der Kunden. Stornierte Buchungen zählen nicht als Ausgaben. |
| **Neukunden** | Kunden, deren **allererste** Umsatzbuchung in den Zeitraum fällt. (6.6.0 zählte auch wiederkehrende Kunden mit.) Ein Kunde kann sowohl neu als auch erneut mietend sein. |
| **Gruppen nach Ausgaben** | **Hohe Ausgaben**: 5.000 oder mehr im Zeitraum ausgegeben; **Normal**: von 1.000 bis 5.000 ausgegeben. Die Beträge sind in deiner Währung angegeben und vorerst fest. |

:::note Tab „Kunden“
Summen, Gruppen und die Zahlen zu neuen / wiederkehrenden Kunden umfassen alle Kunden des Zeitraums (vor Pro 6.7.2 nur die 100 mit den höchsten Ausgaben). Die Liste zeigt die ersten 50.
:::

:::info Entfernt
Der Wert „Regionale Verteilung“ war immer leer. Er wird nicht mehr angezeigt und in 7.0 aus den Berichtsdaten entfernt.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>BILD: BERICHTS- UND ANALYSEBEREICHE</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Zusammenfassung des Abschnitts
- Ein einziges Steuerelement **Zeitraum** steuert alle Tabs; die erste Karte der meisten Tabs vergleicht mit dem vorherigen Zeitraum.
- Umsatz bedeutet bestätigte und abgeschlossene Buchungen, zugeordnet dem Tag, an dem sie getätigt wurden.
- Diagramme haben eine Zusammenfassung für Screenreader und eine Tabellenform.

## Für Entwickler

Der Bildschirm ist eine React-Seite. Seine Daten stammen von `GET /wp-json/mhm-rentiva/v1/reports` (Parameter `tab`, `start_date`, `end_date`; `manage_options` erforderlich). Der `kpis`-Block jedes Tabs enthält den Wert jeder Karte und denselben Wert für den `previous`-Zeitraum (`null`, wenn es keinen Vergleichswert gibt). Die Route gibt keine E-Mail-Adressen von Kunden zurück.

---

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Zahlen vor einem Substantiv (Tage, Buchungen, Fahrzeuge) und die Meldung zur Mindestlänge nutzen in allen mitgelieferten Sprachen Singular und Plural. |
| 03.12.2026 | Pro 6.7.2 | Die Werte im Tab „Kunden“ umfassen alle Kunden des Zeitraums. |
| 01.12.2026 | Pro 6.7.0 | Berichte neu aufgebaut: ein einziges Zeitraum-Steuerelement, Vergleich mit dem vorherigen Zeitraum, Diagramme mit Tabellenform. Die Definition jedes Werts dokumentiert; Tagesdurchschnitt, durchschnittliche Auslastung, letzter Tag, Summe des Fahrzeugumsatzes und Neukunden korrigiert. |
| 09.11.2026 | 6.3.1 | Korrektur: Der Hinweis zu Lite / Pro gibt jetzt den tatsächlichen Stand wieder: Der Bildschirm „Berichte“ ist ein Pro-Modul; das Umsatzdiagramm und die anstehenden Vorgänge des Dashboards sind in Lite enthalten. |
| 12.05.2026 | 4.49.0 | Mobile Korrektur für die vertikale Stapelung des Datumsfilters (Breakpoint 782px). |
| 11.05.2026 | 4.48.0 | Zweispaltiges mobiles Layout für das Statistikraster. |
| 06.05.2026 | 4.37.x | Vollständige Migration zu einer React-SPA mit Chart.js. 9 veraltete PHP/JS-Dateien entfernt. ReportsRestController + 5 Tab-Komponenten. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 27.03.2026 | 4.23.0 | Lite/Pro-Beschränkung (Umsatzdiagramm + anstehende Vorgänge), 2x2-Rasterdesign des Statistik-Widgets, Zeitzonenkorrekturen (`wp_date`), Stornierungsdatensatz und Korrektur des Cache-Schlüssel-Präfixes dokumentiert. |
| 19.03.2026 | 4.21.2 | Berichtsseite anhand der tatsächlichen Oberfläche mit 5 Tabs und allen Diagrammdetails aktualisiert. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |