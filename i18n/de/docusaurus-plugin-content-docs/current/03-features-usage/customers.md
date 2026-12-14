---
id: customers
title: "Kundenverwaltung"
sidebar_label: "Kunden"
sidebar_position: 10
slug: /features-usage/customers
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info React SPA (seit v4.39.0)
Die Seite „Kunden“ wurde in v4.39.0 vollständig auf eine **React SPA** mit REST-API-Anbindung umgestellt. Die bisherigen Dateien `CustomersListTable.php`, `CustomersListPage.php`, `customers.js` und die zugehörigen CSS-Dateien wurden gelöscht. Die Seite lädt jetzt sofort und bietet Live-Suche, sortierbare Spalten, ein einschiebbares Detail-Panel und Massenlöschung – alles ohne Neuladen der Seite.
:::

Die Kundenverwaltung ist der zentrale Bereich, um einen treuen Kundenstamm aufzubauen und den Buchungsverlauf zu verfolgen. Auf die vollständige Kundendatenbank greifst du über **MHM Rentiva > Kunden** zu.

---

## 📊 Kundenanalyse (Kennzahlen oben)

Oben auf der Seite zeigen vier Karten das Wachstum und die Aktivität deines Kundenstamms:

:::info Keine Kundenobergrenze
Lite hat keine Begrenzung der Kundenanzahl, daher gibt es auf diesem Bildschirm keinen Limit-Hinweis.
:::

- **Kunden gesamt:** Die Anzahl aller Kunden im System.
- **Neu diesen Monat:** Die Anzahl der Kunden, die sich in den letzten 30 Tagen registriert haben.
- **Aktive Kunden:** Kunden mit einer Buchung in den letzten 90 Tagen.
- **Ø Ausgaben:** Der durchschnittliche Betrag, den ein Kunde ausgegeben hat.

---

![Kundenliste mit Übersichtskarten](/img/docs/screens/customers.webp)

---

## 👥 Kundenliste und Finanzübersicht

Mit der Kundentabelle kannst du den Wert (LTV – Lifetime Value) messen, den jeder Nutzer für dein Unternehmen bringt:

Die Spalten sind **Kunde** (Name und E-Mail-Adresse), **Telefon**, **Buchungen**, **Gesamtausgaben** und **Status** (VIP, Neu oder Aktiv). Mit dem Filter **Alle / Aktiv / Neu / VIP** über der Tabelle kannst du die Liste eingrenzen.

Auf dem Smartphone passt sich die Seite an den Bildschirm an und die Tabelle scrollt seitlich in ihrem eigenen Bereich, sodass jede Spalte erreichbar ist.

- **Buchungen:** Gesamtzahl der vom Kunden abgeschlossenen Miet- bzw. Transfer-Vorgänge.
- **Gesamtausgaben:** Gesamtumsatz aus allen Vorgängen des Kunden (mit Währungssymbol).

---

## ➕ Neuen Kunden hinzufügen

Der Bildschirm für die manuelle Kundenregistrierung ist auf schnelles Arbeiten ausgelegt. Klicke auf **„Kunde hinzufügen“**, um den Bildschirm **Neuen Kunden hinzufügen** zu öffnen (ein Link **Alle Kunden** oben bringt dich zurück zur Liste), und gib die folgenden Daten ein:

- **Kundenname:** (Pflichtfeld)
- **E-Mail-Adresse:** (Pflichtfeld) – die eindeutige Kennung im System.
- **Telefon:** Für die Kommunikation.
- **Adresse:** Grundlegende Adressdaten zur Rechnungsstellung oder zur Bestimmung des Lieferorts.

---

## 🖱️ Einschiebbares Kunden-Detail-Panel (v4.39.0+)

Klicke auf eine beliebige Zeile in der Kundentabelle, um ohne Neuladen der Seite ein **einschiebbares Detail-Panel** zu öffnen:

- **Name, E-Mail-Adresse, Telefon, Adresse**
- **Registrierungsdatum**
- **Buchungen gesamt** und **Gesamtausgaben**
- Datum der **ersten / letzten Buchung**
- Schnelllinks: **Kunde bearbeiten**, **Buchungen anzeigen**

Die vollständigen Kundenbildschirme (**Kundendetails**, **Kunde bearbeiten** und **Neuen Kunden hinzufügen**) beginnen mit einem Zurück-Link: **Alle Kunden** auf dem Detail- und dem Hinzufügen-Bildschirm, **Zurück zu den Kundendetails** auf dem Bearbeiten-Bildschirm.

Drücke **Escape** oder klicke außerhalb des Panels, um es zu schließen.

Der Kundenname in einer Zeile öffnet dasselbe Panel auch per Tastatur: Fokussiere ihn mit **Tab** und drücke **Enter** (seit 6.6.1).

---

## 🔍 Live-Suche und Spaltensortierung (v4.39.0+)

- **Live-Suche:** 300 ms Debounce – kein Neuladen der Seite.
- **Sortierbare Spalten:** **Kunde**, **Buchungen** und **Gesamtausgaben**. Verwende die Schaltfläche im Spaltenkopf: Der erste Klick sortiert die größten Werte zuerst (absteigend), ein zweiter Klick auf dieselbe Spalte kehrt die Reihenfolge um. Die sortierte Spalte wird Screenreadern angesagt.
- **Alle auswählen:** Das Kontrollkästchen „Alle auswählen“ zeigt eine gestrichelte (gemischte) Markierung, wenn nur einige Zeilen ausgewählt sind, und ausgewählte Zeilen werden hellblau hinterlegt. Eine Änderung der Sortierung hebt die Auswahl auf.
- **Massenlöschung:** Wähle Zeilen über das Kontrollkästchen aus und klicke auf „Ausgewählte löschen“. Eine Bestätigungsabfrage des Browsers verhindert versehentliches Löschen.
- **CSV-Export:** Lädt alle Kunden (seitenweise) oder nur die ausgewählten IDs herunter. Die Aktion wird serverseitig über admin-post.php verarbeitet. **Buchungen** und **Gesamtausgaben** werden als Zahlen geschrieben, damit eine Tabellenkalkulation sie addieren kann. Jeder Text, den eine Tabellenkalkulation als Formel ausführen könnte (er beginnt mit =, +, - oder @, auch nach unsichtbaren Zeichen, vollbreiten Zeichen oder nach einem ;, ,, Tabulator, | oder Zeilenumbruch innerhalb der Zelle), erhält ein vorangestelltes ', damit er als reiner Text geöffnet wird. Deshalb kann ein Anführungszeichen in einer Zelle erscheinen, zum Beispiel in einer Liste von Telefonnummern.


---

## React-Komponenten (v4.39.0+)

| Komponente | Zweck |
| :--- | :--- |
| `StatsCards` | Vier KPI-Karten mit Farbverlauf oben auf der Seite |
| `SearchBar` | Eingabefeld für die Live-Suche mit Debounce |
| `FilterBar` | Filtersteuerung für Status / Segment |
| `CustomerTable` | Sortierbare Tabelle mit Seitennummerierung |
| `CustomerPanel` | Einschiebbares Detail-Panel |
| `Pagination` | Steuerelemente für die Seitennavigation |

**REST-Endpunkte:**
- `GET /wp-json/mhm-rentiva/v1/customers` – Seitennummerierung, Suche, Sortierung
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` – Details
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` – Massenlöschung

Alle Endpunkte erfordern die Berechtigung `manage_options`.

---

### Zusammenfassung des Abschnitts
- Verfolge das Kundenwachstum mit den **Analysekarten**.
- Erkenne deine VIP-Kunden anhand der Spalte **Gesamtausgaben**.
- Sieh dir Kundendetails sofort im **Detail-Panel** an (ohne Neuladen der Seite).
- Ordne über die **zentrale Datenbank** alle Buchungen den Kunden zu.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Kundenzeilen öffnen das Detailpanel per Tastatur. |
| 01.12.2026 | 6.5.0 | Der Kunden-CSV-Export maskiert Formeln nach Trennzeichen und Zeilenumbrüchen, mit unsichtbaren führenden Zeichen und vollbreiten Zeichen; Buchungen und Gesamtausgaben bleiben Zahlen. Die Detail-, Bearbeiten- und Hinzufügen-Bildschirme haben einen Zurück-Link. Auf dem Smartphone scrollt die Kundentabelle in ihrem Bereich. |
| 18.11.2026 | 6.4.0 | Sortierung der Kundentabelle über den Spaltenkopf mit Screenreader-Ansage, gemischte Markierung bei „Alle auswählen“ und hinterlegte ausgewählte Zeilen dokumentiert; Karten, Spalten und Filter an den aktuellen Bildschirm angepasst. |
| 09.11.2026 | 6.3.1 | Korrektur: Der Kasten „Lite-Limit-Hinweis“ wurde entfernt. Lite hat keine Kundenobergrenze und zeigt keinen Limit-Hinweis. |
| 11.05.2026 | 4.39.0 | Vollständige Umstellung auf React SPA. Live-Suche, sortierbare Spalten, Detail-Panel, Massenlöschung, CSV-Export. Alte PHP-Listentabelle + jQuery entfernt. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 27.03.2026 | 4.23.0 | Position des Lite-Hinweises (unter den KPI-Karten) dokumentiert. |
| 19.03.2026 | 4.21.2 | Kundenliste, Analysekarten und Registrierungsformular anhand der tatsächlichen Oberfläche aktualisiert. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |
