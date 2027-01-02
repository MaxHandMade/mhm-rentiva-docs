---
id: transfer-settings
title: "Transfer-Einstellungen"
sidebar_label: "Transfer-Einstellungen"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aktualisiert](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen – Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Im Tab „Transfer-Einstellungen“ konfigurierst du Zahlung, Anzahlungssätze, individuelle Standorttypen und Regeln für die Flughafenabholung bei VIP-Transfer-Services. Du erreichst ihn über den Tab **MHM Rentiva > Einstellungen > Transfer-Einstellungen**.

---

## 🛠️ Schnellzugriffs-Werkzeuge

Oben rechts auf der Seite erscheinen zwei Schnellzugriffs-Buttons:

- **Standorte verwalten:** Öffnet den Tab **Standorte** des Standorte-Bildschirms, auf dem du Flughäfen, Hotels oder individuelle Zonen festlegst.
- **Routen verwalten:** Öffnet den Tab **Routen** desselben Bildschirms, auf dem du Transferpreise und Verbindungen zwischen Standorten festlegst.

---

## 💳 Transfer-Konfiguration

Regeln, die festlegen, wie Kunden für Transfer-Buchungen bezahlen:

- **Zahlungsart:**
    - **Vollständige Zahlung erforderlich:** Der volle Betrag wird zum Zeitpunkt der Buchung eingezogen.
    - **Anzahlung (Prozentsatz):** Online wird nur ein festgelegter Prozentsatz eingezogen; der Rest wird später bezahlt. Hat ein Fahrzeug einen eigenen Anzahlungssatz, wird dieser statt dieser Einstellung verwendet.
    - **Zahlung im Fahrzeug** (seit Pro 6.10.0): Auf der Website wird nichts bezahlt. Der Besucher sendet eine Anfrage, du gibst sie frei, und der Fahrgast bezahlt im Fahrzeug. Das gilt für deine eigenen Fahrzeuge; Transfers mit dem Fahrzeug eines Anbieters werden wie bisher bezahlt. Benötigt MHM Rentiva 6.10.0.
- **Anzahlungssatz (%):** Ist die Zahlungsart eine Anzahlung, ist dies der Prozentsatz, der online eingezogen wird, wenn das Fahrzeug keinen eigenen Anzahlungssatz hat (1 bis 100, Standard 20).
- **Individuelle Standorttypen:** Gib Namen für individuelle Kategorien ein, die über die Standardtypen (Flughafen, Hotel, Hafen / Kreuzfahrt, Bahnhof / Busbahnhof, Stadtzentrum, Krankenhaus / Klinik) hinausgehen, zum Beispiel Stadion oder Messezentrum. Gib einen pro Zeile ein. Sie werden der Liste **Typ** hinzugefügt, wenn du einen Standort unter **MHM Rentiva > Standorte** anlegst.
- **Nach der Adresse fragen** (seit Pro 6.10.0): Zeigt für jedes Ende des Transfers, das kein Flughafen ist, ein optionales Adressfeld, etwa für das Hotel oder die Wohnung, wo der Fahrgast abgeholt oder abgesetzt wird. Standardmäßig eingeschaltet. Die Adresse wird im Buchungsbildschirm und in der Transferliste angezeigt.
- **Adressvorschläge (Geoapify-API-Schlüssel)** (seit Pro 6.10.0): Schlägt Adressen vor, während der Fahrgast tippt. Gib deinen eigenen Schlüssel von Geoapify ein, einem Kartendienst mit kostenlosem Tarif. Der getippte Text geht über deine Website an Geoapify: Der Browser des Besuchers erhält den Schlüssel nie, und Geoapify erhält nie die IP-Adresse des Besuchers. Lass das Feld leer, wenn du keine Vorschläge möchtest.

---

## ✈️ Flughafenabholung

Diese Einstellungen gelten für Transfers, die an einem Standort vom Typ **Flughafen** beginnen. Wie sie funktionieren, erfährst du unter [VIP-Transfer](../03-features-usage/vip-transfer.md#airport-pickup).

- **Kostenlose Wartezeit (Minuten):** Wie lange der Fahrer nach der Landezeit kostenlos wartet. 0 bedeutet keine kostenlose Wartezeit (Standard 60, höchstens 240).
- **Wartegebühr nach der kostenlosen Zeit:** Ein Betrag pro 15 Minuten in der Währung der Website, der nur zur Information angezeigt und an den Fahrer bezahlt wird; die Website zieht ihn nicht ein. Lass das Feld leer, um die Gebührenzeile auszublenden. Ein Komma funktioniert als Dezimaltrennzeichen („12,5“).
- **Nach der Flugnummer fragen:** Zeigt dem Kunden ein optionales Feld für die Flugnummer an (standardmäßig aktiviert).

Änderungen gelten nur für neue Buchungen.

---

### 🖼️ BILD: TRANSFER-EINSTELLUNGEN-PANEL
*(Tab „Einstellungen > Transfer-Einstellungen“: Felder für Zahlung, individuelle Standorttypen und Flughafenabholung)*

---

## 💡 Verwandte Links
Um das Transfer-System vollständig zu nutzen, sieh dir die folgende Dokumentation an:
- [Standortverwaltung](../03-features-usage/locations.md)
- [Transfer-Routen & Preise](../03-features-usage/transfer-routes.md)
- [VIP-Transfer](../03-features-usage/vip-transfer.md)

---

### Zusammenfassung des Abschnitts
- Lege mit **Zahlungsart** deine Inkasso-Strategie fest (vollständig/teilweise).
- Erweitere mit **Individuelle Standorttypen** die Liste der Standorttypen.
- Lege im Abschnitt **Flughafenabholung** das kostenlose Wartezeitfenster und die Abfrage der Flugnummer fest.
- Springe mit den **Schnellzugriffs**-Buttons zu den Tabs „Standorte“ und „Routen“.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Zahlung im Fahrzeug, Nach der Adresse fragen und Adressvorschläge hinzugefügt. |
| 01.12.2026 | Pro 6.7.0 | Abschnitt „Flughafenabholung“ hinzugefügt; Schnellzugriffs-Buttons öffnen die Tabs des Standorte-Bildschirms; Zahlungsarten entsprechen dem Plugin. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Dokumentation der Transfer-Einstellungen auf Basis eines Panel-Screenshots und einer Code-Analyse aktualisiert. |
