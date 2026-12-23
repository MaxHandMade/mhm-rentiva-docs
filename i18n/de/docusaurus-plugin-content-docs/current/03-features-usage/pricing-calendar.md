---
id: pricing-calendar
title: "Preiskalender"
sidebar_label: "Preiskalender"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Der Preiskalender legt fest, was ein Fahrzeug an jedem Tag kostet. Saisons, einmalige Termine und Aufschläge für Wochentage stellst du auf einer Seite ein, und eine Vorschau zeigt das Ergebnis vor dem Speichern. Du öffnest ihn unter **MHM Rentiva > Preiskalender**.

Er gehört ab Version 6.7.0 zu MHM Rentiva. Zwei seiner Optionen, Mindesttage je Zeitraum und Zeitraumpreise je Fahrzeug, brauchen [MHM Rentiva Pro](#pro).

Die Seite mit vier Saisons und zwei Sonderzeiträumen. Die Vorschau zeigt, welche Regel den Preis jedes Tages bestimmt (zum Vergrößern auf das Bild klicken):

[![Preiskalender: Vorschau über zwölf Monate, Tag nachschlagen, Saisons, Sonderzeiträume und Multiplikatoren für Wochentage](/img/docs/screens/pricing-calendar-de.webp)](/img/docs/screens/pricing-calendar-de.webp)

---

## So wird der Preis eines Tages berechnet

Jeder Miettag wird einzeln berechnet, danach werden die Tage addiert:

1. Tagespreis des Fahrzeugs × **Grundpreis-Multiplikator**.
2. × Multiplikator des **Sonderzeitraums**, in den der Tag fällt; sonst der seiner **Saison**; ohne beides 1,00.
3. × Multiplikator des **Wochentags**.

**Beispiel.** Ein Fahrzeug kostet 100 € pro Tag, der Sommer hat 1,30 und der Samstag 1,20. Ein Samstag im Juli kostet 100 × 1,30 × 1,20 = **156 €**. Liegt dieser Samstag zusätzlich in einem Sonderzeitraum mit 1,50, ersetzt der Sonderzeitraum die Saison: 100 × 1,50 × 1,20 = 180 €.

Reicht eine Miete von einer Saison in die nächste, gilt für jeden Tag die eigene Regel. Anzahlung und Restbetrag werden aus dieser Summe berechnet.

---

## Saisons

Saisons wiederholen sich jedes Jahr und beginnen und enden an einem beliebigen Tag. Klicke auf **Saison hinzufügen**, gib Name, Beginn, Ende (der letzte Tag zählt mit) und Multiplikator ein und klicke auf **Änderungen übernehmen**.

- Eine Saison darf über den Jahreswechsel gehen, zum Beispiel vom 1. Dezember bis zum 28. Februar.
- Saisons dürfen sich nicht überschneiden.
- An Tagen ohne Saison gilt der Tagespreis des Fahrzeugs.

Die Liste der Saisons:

![Tabelle der Saisons: Frühling, Sommer, Herbst und Winter mit Daten, Multiplikator, Wirkung und Mindesttagen](/img/docs/screens/pricing-calendar-seasons-de.webp)

Das Formular einer Saison. **Mindesttage** braucht Pro:

![Formular der Saison Sommer: Name, Beginn, Ende, Multiplikator und Mindesttage](/img/docs/screens/pricing-calendar-season-form-de.webp)

## Sonderzeiträume

Ein Sonderzeitraum hat einmalige Termine: ein Feiertag, eine Messe, Silvester. An diesen Tagen ersetzt er die Saison; der Multiplikator des Wochentags kommt weiterhin dazu. Sonderzeiträume dürfen sich nicht untereinander überschneiden. Ein abgelaufener Zeitraum bleibt als **Vergangen** in der Liste und wirkt auf keinen Preis mehr.

## Wochentage und Grundpreis-Multiplikator

- **Wochentage:** ein Multiplikator für jeden Wochentag. 1,00 bedeutet keine Änderung. Der frühere Wochenend-Multiplikator steht jetzt bei Samstag und Sonntag.
- **Grundpreis-Multiplikator:** wird zuerst und auf alle Fahrzeuge angewendet. 1,00 lässt die Preise unverändert, 1,10 erhöht alle um 10 %.

## Saisonpreise ein- und ausschalten

**Preise für Saisons und Sonderzeiträume anwenden** schaltet Saisons und Sonderzeiträume ein oder aus, ohne sie zu löschen. Der Grundpreis-Multiplikator und die Multiplikatoren der Wochentage gelten immer.

---

## Vor dem Speichern prüfen

- Die **Vorschau** zeigt zwölf Monate und welche Regel den Preis jedes Tages bestimmt, auch mit noch nicht gespeicherten Änderungen.
- **Tag nachschlagen** zeigt die Berechnung für ein Datum mit einem Beispiel-Tagespreis.
- Deine Kunden sehen nichts davon, bis du auf **Änderungen speichern** klickst. Ist noch ein Formular für einen Zeitraum offen, übernimm es zuerst oder brich es ab.
- Hat jemand anderes den Kalender inzwischen gespeichert, wird dein Speichern abgelehnt. So überschreibt niemand die Änderungen des anderen. **Verwerfen und neu laden** öffnet die andere Fassung.

Hier wird Samstag, der 17. Juli 2027, nachgeschlagen: 1.000 × Sommer 1,30 × Samstag 1,20 = 1.560.

![Vorschau über zwölf Monate mit einer Farbe je Saison und Tag nachschlagen: Der 17. Juli 2027 kostet 1.560](/img/docs/screens/pricing-calendar-preview-de.webp)

---

## Was Kunden sehen

- Fahrzeugkarten ohne Datum zeigen den Grundpreis. Eine Suche mit Datum, das Buchungsformular und der Warenkorb zeigen den tatsächlichen Preis dieser Tage.
- Ein Fahrzeug im Warenkorb folgt dem aktuellen Kalender. Hat sich die Summe geändert, zeigt die Zahlungsseite die neue Summe und bittet den Kunden, sie noch einmal zu bestätigen.
- Wegen des Plugin-Caches können Seiten nach dem Speichern bis zu fünf Minuten lang einen alten Preis zeigen. Ein eigener Seiten-Cache kann ihn länger behalten; leere ihn nach einer Preisänderung.
- **Bestehende Buchungen behalten ihren Preis.** Eine Buchung wird nur neu berechnet, wenn du Fahrzeug, Zeitraum oder Leistungen änderst.

Beispiel: Ein Fahrzeug für 1.950 ₺ pro Tag wird von Donnerstag, 15. Juli, bis Montag, 19. Juli, gemietet. Vier Tage zum Sommerpreis (× 1,30) ergeben 10.140 ₺; für Samstag und Sonntag (× 1,20) kommen in der Zeile **Tagesdifferenz** 1.014 ₺ dazu. Das Bild verwendet türkische Lira; deine Website zeigt deine eigene Währung:

![Zusammenfassung im Buchungsformular: Miete für 4 Tage, Tagesdifferenz, Gesamtsumme und Anzahlung](/img/docs/screens/pricing-calendar-customer-price-de.webp)

---

## Pro: Mindesttage und Zeitraumpreise je Fahrzeug {#pro}

Beides braucht MHM Rentiva Pro 6.9.0 mit MHM Rentiva 6.7.0.

**Mindesttage eines Zeitraums.** Die Formulare für Saisons und Sonderzeiträume haben das Feld **Mindesttage**. Es gilt, sobald auch nur ein berechneter Miettag in den Zeitraum fällt. Berührt eine Miete mehrere Zeiträume, gilt der höchste Wert. Lass das Feld leer, um die allgemeine Mindestmietdauer aus den Einstellungen zu verwenden. Beispiel: Bei 3 Tagen für den Sommer wird eine zweitägige Miete im Juli abgelehnt.

Das sieht der Kunde, wenn der Sommer mindestens 3 Tage verlangt und er zwei wählt:

![Das Buchungsformular lehnt eine zweitägige Miete im Juli ab: Die Mindestmietdauer beträgt 3 Tage](/img/docs/screens/pricing-calendar-min-days-de.webp)

**Zeitraumpreise eines Fahrzeugs.** Bearbeite ein Fahrzeug und öffne die Box **Zeitraumpreise**. Wähle für jeden Zeitraum:

| Auswahl | Wirkung |
| --- | --- |
| **Allgemeine Regel verwenden** | Der Multiplikator aus dem Preiskalender. |
| **Anderer Multiplikator** | Ein Multiplikator nur für dieses Fahrzeug, von 0,1 bis 100. |
| **Fester Tagespreis** | Dieser Preis pro Tag. Der Multiplikator des Wochentags gilt dann nicht. Das Fahrzeug braucht einen eigenen Tagespreis. |

Beispiel: Ein Fahrzeug kostet 95 € pro Tag und hat einen festen Sommerpreis von 140 €. Fünf Tage im Juli kosten 700 €.

Die Box mit einem festen Preis für den Sommer und einem anderen Multiplikator für Weihnachten. **Ein Tag** zeigt das Ergebnis, während du tippst:

![Box Zeitraumpreise eines Fahrzeugs: fester Tagespreis im Sommer und eigener Multiplikator an Weihnachten](/img/docs/screens/pricing-calendar-vehicle-periods-de.webp)

Löschst du einen Zeitraum, verschwinden auch seine Zeilen bei den Fahrzeugen. Solange die Saisonpreise ausgeschaltet sind, gilt keine der beiden Optionen.

---

## Nach dem Update von 6.6

Deine bisherigen Saison- und Wochenendeinstellungen werden automatisch in den Kalender übernommen, die Preise bleiben gleich. Zwei Fälle solltest du kennen:

- Nutzen Server und Website verschiedene Zeitzonen, konnten die ersten oder letzten Tage eines Monats bisher mit dem falschen Monat berechnet werden. Der Kalender verwendet das Buchungsdatum selbst, deshalb können diese Tage jetzt einen anderen, richtigen Preis haben. Ein Hinweis sagt dir, ob das deine Website betrifft.
- Hatte ein Entwickler einen Grundpreis-Multiplikator außerhalb von 0,1 bis 100 gespeichert, wird er auf die nächste Grenze gesetzt.

Gehst du auf 6.6 zurück, änderst dort die Saisoneinstellungen und aktualisierst erneut, bleibt der Kalender aus dem ersten Update erhalten.

---

## Wenn Preise nicht berechnet werden können

| Meldung | Was zu tun ist |
| --- | --- |
| „Der Preiskalender kann nicht gelesen werden, daher können keine Preise berechnet werden und Buchungen sind angehalten.“ | Öffne den Preiskalender, prüfe die Werte, gib deine Saisons erneut ein und speichere. Das Speichern repariert den Kalender. |
| „Der Preiskalender wurde nicht gefunden, daher gelten die Standardpreise.“ | Öffne den Preiskalender und speichere ihn einmal. |
| „Die Preise können gerade nicht berechnet werden. Bitte versuche es erneut.“ (sehen Kunden) | Meist ein kurzes Datenbankproblem. Bleibt es bestehen, suche in der Verwaltung nach den beiden Meldungen oben. |

---

## Für Entwickler

- Filter `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): ändert die Regel eines Tages für ein Fahrzeug.
- Filter `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): ändert die Mindestzahl an Tagen.
- REST, nur Administratoren: `GET` und `PUT mhm-rentiva/v1/pricing-calendar` sowie `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Seite erstellt. |
