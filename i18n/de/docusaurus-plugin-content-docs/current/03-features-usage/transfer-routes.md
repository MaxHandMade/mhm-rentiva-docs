---
id: transfer-routes
title: "Transfer-Routen und Routenverwaltung"
sidebar_label: "Transfer-Routen"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Die vollständige Aufteilung findest du unter [Editionen – Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Routen sind die Verbindungen zwischen zwei Orten, zusammen mit dem Preis für die Fahrt. Du verwaltest sie im Tab **Routen** des Standorte-Bildschirms: **MHM Rentiva > Standorte**, dann **Routen**.

Einen separaten Menüeintrag „Transfer-Routen“ gibt es nicht mehr. Ein alter Lesezeichen-Link dorthin öffnet den Tab „Routen“. Die Orte, die eine Route verbindet, werden im anderen Tab festgelegt, siehe [Standortverwaltung](./locations.md).

---

## Der Tab „Routen“

Über der Liste befinden sich drei Karten: die Anzahl der Routen (und wie viele davon im Schaufenster sind), wie viele Routen Fahrzeuge haben (und wie viele Fahrzeuge) sowie wie viele Routen pro Kilometer abgerechnet werden (und wie viele einen Festpreis haben).

Du kannst die Liste durchsuchen und nach Standort oder Schaufenster filtern. Ein im Tab „Standorte“ gewählter Standortfilter wird als „Standort: …“ mit einem Link zum Entfernen angezeigt. Jede Zeile zeigt die Route, ihre Entfernung und Dauer, den Preis, die Anbieter-Obergrenze und die Anzahl der Fahrzeuge. Wähle die Fahrzeuganzahl aus, um die Fahrzeuge aufzulisten, die die Route anbieten.

Eine Route, deren Abfahrts- oder Ankunftsstandort später für Transfers gesperrt wurde, bleibt in der Liste, ist mit „Standort für Transfers gesperrt“ gekennzeichnet und erscheint nicht in Suchergebnissen.

---

## Eine Route hinzufügen oder bearbeiten

Verwende das Formular neben der Liste. Eine Route hat diese Felder:

- **Abfahrt** und **Ankunft:** Es werden nur Standorte aufgeführt, die für Transfers geöffnet sind.
- **Entfernung (km)** und **Dauer (min):** Beide müssen größer als null sein.
- **Preisgestaltung:** **Festpreis** oder **Pro Kilometer**.
- **Preis:** Der Festpreis oder der Preis pro km.
- **Anbieter-Minimum** (Festpreis) oder **Mindestpreis** (pro Kilometer): Der niedrigste Preis, den ein Anbieter verlangen darf. Lass das Feld leer, wenn es kein Minimum geben soll. Bei einer Route mit Kilometerpreis ist dies auch der Mindestbetrag, den ein Kunde bezahlt.
- **Anbieter-Obergrenze:** Der höchste Preis, den ein Anbieter auf dieser Route verlangen darf. Lass das Feld leer, wenn es keine Obergrenze geben soll. Sie darf nicht niedriger als der Preis oder das Minimum sein.
- **Schaufenster:** Zeigt die Route im Bereich [beliebte Routen](./shortcodes/popular-routes.md) an erster Stelle.
- **Rückweg ebenfalls hinzufügen** (nur bei neuen Routen): Erstellt zusätzlich die Route von der Ankunft zur Abfahrt mit derselben Entfernung, Dauer und denselben Preisen. Die Option ist nicht verfügbar, wenn bereits eine Rückroute existiert. Wenn der Rückweg nicht hinzugefügt werden kann, wird keine der beiden Routen gespeichert.

Bei einer Route mit Kilometerpreis zeigt das Formular eine Vorschau an, etwa „12 km × 1.50 = 18.00. Der Kunde sieht 18.00.“, und weist dich darauf hin, wenn stattdessen der Mindestpreis gilt.

Eine Route muss einen Preis haben. Ein leerer Preis wird abgelehnt, sodass eine Route nicht mehr versehentlich kostenlos werden kann. Ein Preis von 0, den du selbst eingibst, bleibt erhalten.

### Regeln, die das Formular durchsetzt

- Abfahrt und Ankunft müssen unterschiedliche Orte sein.
- Eine zweite Route zwischen denselben beiden Orten in derselben Richtung wird abgelehnt. Der Rückweg ist eine eigene Route.
- Die Anbieter-Obergrenze darf nicht niedriger als der Preis oder der Mindestpreis sein.

---

![Tab „Routen“](/img/docs/screens/routes-tab.webp)

*Tab „Routen“: Routenformular mit Preis pro Kilometer, Vorschau und „Rückweg ebenfalls hinzufügen“*

![Tab „Routen“ mit geöffneter Fahrzeugliste](/img/docs/screens/routes-vehicle-list.webp)

*Tab „Routen“: Fahrzeugliste einer Route, geöffnet über die Spalte „Fahrzeug“*

---

## Eine Route löschen

Eine Route, die noch von Fahrzeugen angeboten oder bepreist wird, kann nicht gelöscht werden. **Löschen** ist deaktiviert und der Server lehnt die Anfrage ab. Entferne die Route zuerst aus den Transfer-Routen des Fahrzeugs; die Fahrzeuganzahl in der Zeile listet die Fahrzeuge auf.

---

## Preisgestaltung durch Anbieter

In einer Multi-Anbieter-Umgebung legt jeder Anbieter innerhalb des von dir definierten Bereichs seinen eigenen Preis für die Routen fest, die er bedient:

- Du legst beim Erstellen der Route den Preis, das **Anbieter-Minimum** und die **Anbieter-Obergrenze** fest.
- Der Anbieter gibt im Formular zur Fahrzeugeinreichung einen Preis innerhalb dieses Bereichs ein.
- Die Transfersuche verwendet den Preis des Anbieters. Hat der Anbieter keinen festgelegt, wird der Routenpreis verwendet.

---

## Transfersuche

Wenn ein Kunde sucht, werden die Routen gefunden, die zur gewählten Abfahrt und Ankunft passen, und die diesen Routen zugewiesenen Fahrzeuge werden nach Passagier- und Gepäckkapazität gefiltert. Preise verschiedener Anbieter für dieselbe Route lassen sich vergleichen. Die Suche selbst wird unter [VIP-Transfer](./vip-transfer.md) beschrieben.

---

### Zusammenfassung des Abschnitts
- Definiere **Routen** zwischen Orten, die für Transfers geöffnet sind.
- Wähle einen **Festpreis** oder einen **Preis pro Kilometer** sowie einen Preisbereich für Anbieter.
- Verwende **Rückweg ebenfalls hinzufügen**, um beide Richtungen auf einmal zu erstellen.
- Eine Route, die ein Fahrzeug anbietet, kann nicht gelöscht werden.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Routen in den Tab „Routen“ des Standorte-Bildschirms verschoben; Rückweg, Vorschau für Kilometerpreise und Fahrzeugliste hinzugefügt; eine verwendete Route kann nicht gelöscht werden; Routen mit gleichem Ort und doppelte Routen werden abgelehnt; ein leerer Preis wird abgelehnt. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 26.03.2026 | 4.23.0 | Preismodell für Anbieter, max_price, routenbasierte Suchmaschine und Stadt-zu-Punkt-Hierarchie hinzugefügt. |
| 19.03.2026 | 4.21.2 | Anleitung zu Transfer-Routen (Routenverwaltung) erstellt. |
