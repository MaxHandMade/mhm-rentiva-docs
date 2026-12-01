---
id: commission-rates
title: "Konfiguration der Provisionssätze"
sidebar_label: "Provisionssätze"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen – Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Dieses Dokument erklärt, wie MHM Rentiva entscheidet, **welcher Provisionssatz** für eine bestimmte Buchung gilt, und wo sich die einzelnen der vier Konfigurationsbildschirme in wp-admin befinden. Wie der daraus resultierende `commission_credit`-Ledger-Eintrag erstellt, freigegeben und ausgezahlt wird, erfährst du unter [Auszahlungen & Ledger](/docs/vendor/payouts-ledger).
:::

# 💰 Konfiguration der Provisionssätze

Die Provision wird für jede bezahlte Bestellung einer Buchung (Anzahlung, Restbetrag, Preisänderung) verbucht, sobald die Bestellung den Status **In Bearbeitung** hat; bei Nachnahme wird sie verbucht, wenn die Bestellung den Status **Abgeschlossen** hat. Siehe [Anbieterverwaltung](/docs/vendor/vendor-management#commission-and-the-remainder).

Jede bezahlte Buchung eines Fahrzeugs eines Anbieters erzeugt eine Provisionsgutschrift für den Anbieter, dem dieses Fahrzeug gehört – unabhängig davon, wer die Buchung angelegt hat. Fahrzeuge, die der Website selbst und keinem Anbieter gehören, erzeugen keine. Der für diese Berechnung verwendete **Satz** wird über eine Hierarchie aus 4 Ebenen ermittelt – die spezifischste Ebene, die einen Wert hat, gewinnt, und jede leer gelassene Ebene wird einfach an die nächste weitergereicht.

---

## 🏗️ 1. Die Satz-Hierarchie

| Priorität | Ebene | Wo sie festgelegt wird | Gilt für |
|---|---|---|---|
| 1 (höchste) | **Fahrzeug-Überschreibung** | Kein Bildschirm; nur ein zuvor am Fahrzeug gespeicherter Satz | Ein einzelnes Fahrzeug |
| 2 | **Anbieter-Überschreibung** | Anbieterverwaltung → Seite des Anbieters → Karte „Provision“ → Feld **Anbietersatz** | Alle Buchungen eines Anbieters (sofern keine Fahrzeug-Überschreibung greift) |
| 3 | **Mengenrabattstufe** | Anbieterverwaltung → Tab „Provision“ → „Mengenrabattstufen“ | Anbieter, deren freigegebener Umsatz der letzten 30 Tage einen Schwellenwert überschreitet |
| 4 (niedrigste) | **Globaler Satz** | Anbieterverwaltung → Tab „Provision“ → aktueller Satz | Der plattformweite Standard; immer definiert |

:::tip Wie „leer“ funktioniert
Wenn du das Feld für die Fahrzeug- oder Anbieter-Überschreibung leer lässt, bedeutet das **nicht** „0 % Provision“ – es bedeutet „hier keine Überschreibung, prüfe die nächste Ebene darunter“. Ein ausdrückliches `0` ist eine echte, bewusste Überschreibung (0 % Provision für dieses Fahrzeug bzw. diesen Anbieter).

Die Warnung „Anbieterprovisionen werden nicht erfasst: Es ist kein Provisionssatz für die Plattform festgelegt.“ wird auf einer Website ohne Anbieter ausgeblendet.
:::

---

## 🚗 2. Überschreibung auf Fahrzeugebene

In dieser Version gibt es keinen Bildschirm, um einen Satz pro Fahrzeug festzulegen. Ein früher an einem Fahrzeug gespeicherter Satz wird weiterhin berücksichtigt und hat Vorrang vor allen anderen Ebenen; ein Fahrzeug ohne solchen Satz wird an den Satz auf Anbieterebene weitergereicht. Um einen Satz für einen Anbieter auszuhandeln, verwende die unten beschriebene Überschreibung auf Anbieterebene.

---

## 🧑‍💼 3. Überschreibung auf Anbieterebene

**Ort:** Anbieterverwaltung → **Aktive Anbieter** → **Details** → Karte **Provision** → Feld **Anbietersatz**.

Gib einen Prozentsatz ein, um einen festen Provisionssatz auf alle Buchungen dieses Anbieters anzuwenden (jedes Fahrzeug ohne eigene Überschreibung). Lass das Feld leer, um auf die Mengenrabattstufe des Anbieters oder den globalen Satz zurückzufallen.

Verwende dies für individuell ausgehandelte Anbieterverträge, ohne jedes einzelne Fahrzeug anfassen zu müssen, das der Anbieter einstellt.

---

## 📉 4. Mengenrabattstufen

**Ort:** Anbieterverwaltung → Tab **Provision** → Abschnitt **Mengenrabattstufen**.

Anbieter ohne manuelle Überschreibung erhalten automatisch einen Rabatt auf den globalen Satz, sobald ihr **freigegebener Nettoumsatz** der letzten 30 Tage einen Schwellenwert überschreitet. Es gibt immer genau **3 Stufen** – die Schwellenwerte und Rabatthöhen (in Prozentpunkten) sind bearbeitbar, aber Stufen können weder hinzugefügt noch entfernt werden.

| Standardstufe | Umsatzschwelle (30 Tage) | Rabatt |
|---|---|---|
| 1 | 30.000 | −6 Punkte |
| 2 | 15.000 | −4 Punkte |
| 3 | 5.000 | −2 Punkte |

Beispiel: Mit den obigen Standardwerten erhält ein Anbieter, dessen freigegebener Umsatz der letzten 30 Tage 18.000 beträgt, den Rabatt der Stufe 2 (−4 Punkte) auf den globalen Satz.

---

## 🌐 5. Globaler Satz

**Ort:** Anbieterverwaltung → Tab **Provision** → oberer Abschnitt.

Der plattformweite Standardsatz. Dies ist die einzige Ebene, die immer einen Wert hat – sie ist die Untergrenze, auf die jede Buchung zurückfällt, wenn keine Fahrzeug-Überschreibung, Anbieter-Überschreibung oder Stufenrabatt greift. Eine Änderung erzeugt eine neue Version der Satzrichtlinie; bestehende, bereits gutgeschriebene Buchungen behalten den Satz, mit dem sie ursprünglich berechnet wurden (unter [Auszahlungen & Ledger](/docs/vendor/payouts-ledger) erfährst du, wie Satz-Snapshots vergangene Transaktionen vor späteren Satzänderungen schützen).

---

## 📐 6. Durchgerechnetes Beispiel

Eine Buchung wird für ein Fahrzeug erfasst, dessen Anbieter keine Überschreibung auf Anbieterebene hat, für das Fahrzeug selbst ist jedoch eine Überschreibung von `4%` festgelegt:

1. **Fahrzeug-Überschreibung** → `4%` ist vorhanden → **dieser Satz wird verwendet**, keine niedrigere Ebene wird geprüft.

Hätte dasselbe Fahrzeug keine Überschreibung, der Anbieter aber eine Überschreibung von `10%`:

2. **Fahrzeug-Überschreibung** → leer → weiterreichen.
3. **Anbieter-Überschreibung** → `10%` ist vorhanden → **dieser Satz wird verwendet**.

Hätten weder das Fahrzeug noch der Anbieter eine Überschreibung und beträgt der freigegebene Umsatz des Anbieters der letzten 30 Tage 20.000 (Überschreitung der Stufe 15.000):

4. **Fahrzeug-Überschreibung** → leer → weiterreichen.
5. **Anbieter-Überschreibung** → leer → weiterreichen.
6. **Mengenrabattstufe** → entspricht Stufe 2 → globaler Satz minus 4 Punkte wird verwendet.

---

## Zusammenfassung des Abschnitts
- Die Hierarchie ergibt immer einen Wert – ein leeres Feld bedeutet „prüfe die nächste Ebene“, niemals „0 %“.
- **Fahrzeug**- und **Anbieter**-Überschreibungen sind für einmalige, ausgehandelte Vereinbarungen gedacht.
- **Stufen** belohnen umsatzstarke Anbieter automatisch, ohne manuellen Aufwand pro Anbieter.
- Der **globale Satz** ist der dauerhafte Rückfallwert und die einzige Ebene, die niemals leer sein kann.

## Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Die Warnung zu nicht erfassten Anbieterprovisionen wird ohne Anbieter ausgeblendet. |
| 01.12.2026 | Pro 6.7.0 | Die Provision wird pro bezahlter Bestellung verbucht, wenn die Bestellung den Status „In Bearbeitung“ hat (bei Nachnahme: „Abgeschlossen“). Das Feld für den Anbietersatz befindet sich auf der Karte „Provision“ des Anbieters; kein Bildschirm legt einen Satz pro Fahrzeug fest. |
| 18.11.2026 | Pro 6.5.0 | Die Gutschrift geht an den Anbieter, dem das gebuchte Fahrzeug gehört; die eigenen Fahrzeuge der Website erzeugen keine Provision. |
| 07.07.2026 | Unveröffentlicht | Erste Version – dokumentiert die Admin-Bildschirme für Fahrzeug-Überschreibung, Anbieter-Überschreibung und Mengenrabattstufen. |
