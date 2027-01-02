---
id: locations
title: "Standortverwaltung"
sidebar_label: "Standortverwaltung"
sidebar_position: 7
slug: /features-usage/locations
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Auf dem Bildschirm „Standorte“ legst du die Orte fest (Flughafen, Hotel, Stadtzentrum usw.), von denen aus deine Fahrzeugvermietung und dein Transferservice arbeiten, sowie die Transferrouten zwischen ihnen. Du öffnest ihn über **MHM Rentiva > Standorte**.

Der Bildschirm hat zwei Tabs: **Standorte** und **Routen**. Diese Seite behandelt den Tab „Standorte“. Der Tab „Routen“ wird unter [Transferrouten](./transfer-routes.md) beschrieben.

:::note Aktualisierung
Der separate Menüeintrag **Transferrouten** existiert nicht mehr. Ein altes Lesezeichen oder ein alter Link darauf öffnet den Tab **Routen** dieses Bildschirms.
:::

---

## 📍 Der Tab „Standorte“

Über der Liste befinden sich drei Karten: die Anzahl der Standorte (mit der Angabe, wie viele für die Vermietung und wie viele für Transfers geöffnet sind), die Anzahl der Routen und das Datum der letzten Transferbuchung.

Die Liste kann nach Name durchsucht und nach Typ, Stadt und Leistung (Vermietung oder Transfer) gefiltert werden. Jede Zeile zeigt die Stadt des Standorts, seinen Typ, die Leistungen, für die er geöffnet ist, die Anzahl der Routen, die dort beginnen oder enden, sowie seine Reihenfolge. Wähle die Routenanzahl aus, um den Tab „Routen“ gefiltert nach diesem Standort zu öffnen.

---

## ➕ Einen Standort hinzufügen oder bearbeiten

Verwende das Formular neben der Liste (auf einem Smartphone wird es über der Liste angezeigt). Es enthält diese Felder:

- **Name:** Das, was die Kundin oder der Kunde sieht, zum Beispiel „Flughafen Dalaman“.
- **Stadt:** Wähle die Stadt aus der Liste. Anbieter sehen nur die Standorte und Routen ihrer eigenen Stadt.
- **Typ:** Flughafen, Hotel, Hafen / Kreuzfahrt, Bahnhof / Busbahnhof, Stadtzentrum, Krankenhaus / Klinik oder einer deiner eigenen Typen (siehe [Transfer-Einstellungen](../02-core-configuration/transfer-settings.md)). Ein Transfer, der an einem Standort vom Typ **Flughafen** beginnt, erhält die Funktionen für die [Abholung am Flughafen](./vip-transfer.md#airport-pickup).
- **Reihenfolge:** Niedrigere Zahlen erscheinen in Listen zuerst.
- **Wo es angezeigt wird:** Aktiviere **Autovermietungssuchen**, wenn der Ort ein Abhol- und Rückgabepunkt für Mieten sein kann, und **Transfersuchen**, wenn er Start- oder Zielpunkt einer Transferroute sein kann. Ein Standort, bei dem Transfer deaktiviert ist, kann nicht für eine neue Route verwendet werden. Eine Route, die ihn bereits verwendet, bleibt bestehen, wird als „Standort für Transfers gesperrt“ gekennzeichnet und erscheint nicht mehr in Suchen.
- **Informationen für Besucher (optional)** (seit Pro 6.10.0): **Adresse**, **Telefon**, **Öffnungszeiten** und **Kartenposition**. Für die Position klickst du mit der rechten Maustaste auf den Ort in einer Karte, kopierst die beiden Zahlen und fügst sie ein. Ein Theme, das dies unterstützt, zeigt diese Informationen den Besuchern.

Ein neuer Standort erscheint erst dann in Transfersuchen, wenn du ihn mit einer Route verknüpfst.

---

![Tab „Standorte“](/img/docs/screens/locations-tab.webp)

*Standorte > Tab „Standorte“: Karten, Filter, Standortliste und Formular*

---

## 🗑️ Einen Standort löschen

Ein Standort, der noch verwendet wird, kann nicht gelöscht werden: Sein Button **Löschen** ist deaktiviert, und auch der Server lehnt die Anfrage ab. Ein Standort wird verwendet, wenn einer der folgenden Punkte auf ihn verweist:

- eine Route (als Start- oder Zielpunkt),
- der Mietstandort eines Fahrzeugs,
- die Transferstandorte eines Fahrzeugs,
- der Standort eines Anbieters,
- eine Transferbuchung, auch vergangene,
- die Einstellung für den Standard-Mietstandort.

Wird das Löschen abgelehnt, nennt die Meldung, was den Standort verwendet. Wenn du den Ort nicht mehr benötigst, deaktiviere stattdessen **Autovermietungssuchen** und **Transfersuchen** für ihn.

---

## 🚘 Fahrzeugzuordnung

Ein Fahrzeug ist über seinen Mietstandort mit einem Standort verknüpft. Wenn eine Kundin oder ein Kunde einen Standort auswählt, werden nur die Fahrzeuge aufgelistet, die diesen bedienen.

---

## 🗺️ Transfer-Anbindung

Standorte sind die Start- und Zielpunkte von VIP-Transfer-Routen. Eine Route kann erst erstellt werden, wenn ihre Orte hier angelegt und für Transfers geöffnet sind.

### Hierarchie Stadt → Punkt

Jeder Standort hat eine **Stadt**. Dadurch bleiben Anbieter auf ihr eigenes Gebiet beschränkt:
- **Administrator:** Sieht und bearbeitet alle Standorte und Routen.
- **Anbieter:** Sieht nur die Standorte in der eigenen Stadt. Das Formular zum Einreichen von Fahrzeugen listet nur Standorte und Routen dieser Stadt auf.
- **Suche:** Die routenbasierte Suche zeigt der Kundin oder dem Kunden nur aktive Fahrzeuge der jeweiligen Stadt.

---

### Zusammenfassung des Abschnitts
- **Lege deine Punkte** im Tab „Standorte“ fest und verknüpfe sie dann im Tab „Routen“ mit Routen.
- **Wo es angezeigt wird** entscheidet, ob ein Ort für Vermietungen, Transfers oder beides verwendet wird.
- **Ein verwendeter Standort kann nicht gelöscht werden;** deaktiviere ihn stattdessen.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Adresse, Telefon, Öffnungszeiten und Kartenposition für Besucher. |
| 01.12.2026 | Pro 6.7.0 | Standorte und Routen sind ein Bildschirm mit zwei Tabs; ein verwendeter Standort kann nicht gelöscht werden; Felder, die das Formular nicht enthält, von dieser Seite entfernt. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 26.03.2026 | 4.23.0 | Dokumentation zum Feld „Stadt“ und zur Hierarchie Stadt→Punkt hinzugefügt. |
| 19.03.2026 | 4.21.2 | Anleitung zur Standortverwaltung erstellt. |
