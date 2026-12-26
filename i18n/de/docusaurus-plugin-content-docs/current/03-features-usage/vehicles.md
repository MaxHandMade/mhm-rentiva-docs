---
id: vehicles
title: "Fahrzeugverwaltung"
sidebar_label: "Fahrzeugliste"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Fahrzeuge sind die grundlegenden Bausteine des MHM Rentiva-Systems. **MHM Rentiva > Fahrzeuge** ist die zentrale Verwaltungsseite, auf der alle Fahrzeuge deiner Flotte aufgelistet, ihre Status verfolgt und neue Fahrzeuge angelegt werden.

---

## Fahrzeugliste und Schnellaktionen

Die Fahrzeugliste bietet dir einen allgemeinen Überblick über deine Flotte. Darüber befinden sich vier Karten: **Fahrzeuge gesamt** (mit der Anzahl der in diesem Monat reservierten Fahrzeuge), **Heute aktiv** (Fahrzeuge, die sich gerade bei Kunden befinden), **Auslastung diesen Monat** und **Buchungswert diesen Monat** (im Vergleich zum Vormonat). Mit dem Umschalter **Liste / Karten / Kalender** änderst du die Darstellung der Flotte.

- **Listenspalten:** Fahrzeug (Foto, Titel, darunter Kennzeichen, Kategorie und der Name des Autors), Standort (nur wenn die Standort-Funktion aktiv ist), Merkmale (Sitze, Getriebe und Kraftstoff), Preis/Tag, Diese Woche (eine 7-Tage-Verfügbarkeitsleiste), Verfügbar, Lebenszyklus und Hervorgehoben. In **Diese Woche** werden leere und gebuchte Tage gleich groß dargestellt. Auf breiten Bildschirmen (ab 1700 px) wird die Spalte **Verfügbar** auf ihren Inhalt verschmälert, wodurch Platz für **Lebenszyklus** entsteht.
- **QuickEdit:** Mit der Zeilenaktion **„QuickEdit“** aktualisierst du Kennzeichen, Preis, Verfügbarkeit und die anderen Schnellfelder, ohne die Seite neu zu laden.
- **Filtern:** Filtere Fahrzeuge nach Kategorie, Verfügbarkeitsstatus, Standort (falls aktiv) oder Lebenszyklus-Status (Aktiv, Pausiert, Abgelaufen, Zurückgezogen oder Archiv).
- **Kalenderansicht:** Die Fahrzeuge sind nach ihrer nächsten bevorstehenden Abholung sortiert (ausstehende oder bestätigte Buchungen, Transfers eingeschlossen), die früheste zuerst, über alle Seiten hinweg; Fahrzeuge ohne anstehende Buchung folgen nach Namen.
- **Buchungswert:** Die Karte „Buchungswert diesen Monat“ addiert die Preise der bestätigten, laufenden und abgeschlossenen Buchungen dieses Monats. Es handelt sich um den gebuchten Betrag, nicht um eingenommenes Geld; stornierte oder erstattete Buchungen werden nicht mitgezählt.

![Fahrzeugliste mit Übersichtskarten und Kategorie-Chips](/img/docs/screens/vehicles-list.webp)

## Status- und Beispiel-Kennzeichen

- **Status:** Ein nicht veröffentlichtes Fahrzeug zeigt in der Liste seinen Status neben dem Namen, zum Beispiel **Entwurf**.
- **Beispiel:** Ein Fahrzeug, das ein Theme-Paket als Beispiel angelegt hat, trägt das Kennzeichen **Beispiel**. Solange Beispiele auf der Website sind, sagt ein Hinweis über der Liste, wie viele es sind und dass Besucher sie nicht mieten können. Sein Link **Beispiele löschen** öffnet die Löschansicht: siehe [Beispielfahrzeuge](./setup-wizard.md#sample-vehicles).

---

## Fahrzeuge hinzufügen und bearbeiten

Die Bearbeitungsseite eines Fahrzeugs hat unter dem Seitentitel einen Link **„← Fahrzeuge“** und den Fahrzeugnamen. Die Hauptspalte enthält von oben nach unten die Boxen **Fahrzeuggalerie**, **Fahrzeugdetails** und **Blockierte Termine**. Die Seitenspalte enthält **Veröffentlichen**, **Hervorgehoben**, **Fahrzeugkategorien** und **Fahrzeugbild**, gefolgt von den (Pro-)Boxen **Lebenszyklus-Status**, **Fahrzeugdokumente** und **Transfer-Einstellungen (VIP-Modul)**. Wenn du die Boxen in eine eigene Reihenfolge ziehst, bleibt diese erhalten.

Beim Hinzufügen eines neuen oder Bearbeiten eines vorhandenen Fahrzeugs wird empfohlen, alle Felder in der Box **„Fahrzeugdetails“** auszufüllen. Welche Felder dort erscheinen, legst du unter **Fahrzeugeinstellungen** fest (siehe [Fahrzeugeinstellungen](./vehicle-settings.md)).

Du kannst Details, Merkmale und Ausstattung in die gewünschte Reihenfolge ziehen; die Reihenfolge wird mit **Aktualisieren** gespeichert, und zwar für jedes Fahrzeug separat.

### 1. Technische Kerndaten
- **Verfügbarkeit:** Ob das Fahrzeug im System aktiv oder passiv ist.
- **Standort:** Zu welcher Filiale oder Anbieterregion das Fahrzeug gehört.
- **Preis und Finanzen:** Tägliche Mietgebühr und Anzahlungsbetrag.
- **Identifikationsdaten:** Kennzeichen, Marke, Modell und Baujahr.
- **Kapazität:** Anzahl der Sitze und Anzahl der Türen.
- **Technik:** Getriebeart (Automatik/Schaltgetriebe), Kraftstoffart (Benzin, Diesel, Hybrid, Elektro, LPG, CNG oder Wasserstoff) und Hubraum.

---

## Merkmale und Ausstattung

Für jedes Fahrzeug stehen zwei Haupt-Checklisten zur Verfügung, die Kunden zum Filtern nutzen können:

### Fahrzeugmerkmale
Klimaanlage, Servolenkung, ABS, Airbags, Zentralverriegelung, elektrische Fensterheber/Spiegel, Nebelscheinwerfer, Tempomat, Bluetooth, Navigation, Schiebedach und Sitzheizung.

### Fahrzeugausstattung
Ersatzreifen, Verbandskasten, Feuerlöscher, Warndreieck, Fahrzeugabdeckung, Kindersitz, GPS-Tracker, Dashcam und Reinigungsset.

---

## Transfer-Einstellungen (VIP-Modul) (Pro)

> Die Box „Transfer-Einstellungen“ ist Teil von **MHM Rentiva Pro**.

MHM Rentiva Pro unterstützt zusätzlich zur Standardvermietung VIP-Transfers. Konfiguriere die folgenden Einstellungen in der Box **Transfer-Einstellungen (VIP-Modul)** in der Seitenspalte des Fahrzeugs:

- **Art der Leistung:** Nur Vermietung, Nur Transfer oder Beides.
- **Passagierkapazität:** Maximale Anzahl an Passagieren.
- **Gepäcklimits:** Maximale Kapazität für großes und kleines Gepäck (für die punktbasierte Berechnung).
- **Preismultiplikator:** Weise bestimmten Fahrzeugen einen eigenen Preismultiplikator zu (z. B. 1,2x für VIP-Fahrzeuge).

---

## Galerie- und Bildverwaltung

- **Fahrzeugbild:** Das Hauptprofilfoto, das in den Suchergebnissen angezeigt wird.
- **Fahrzeuggalerie:** Standardmäßig bis zu 50 Fotos, die Innen- und Außendetails des Fahrzeugs zeigen. Das Galerie-Feld nennt das tatsächliche Limit (seit 6.6.0; vorher stand dort 10).

---

## Fahrzeugdokumente (v4.23.1)

Das Formular zum Einreichen von Fahrzeugen (`[rentiva_vehicle_submit]`) enthält zwei Felder zum Hochladen von Dokumenten:

### Fahrzeugschein
Der Anbieter lädt den Fahrzeugschein über das Formular hoch. Er wird vom Administrator zur Verifizierung geprüft.

### Versicherungsnachweis des Fahrzeugs
Hinzugefügt in v4.23.1. Dieser Abschnitt erscheint direkt nach dem Fahrzeugschein und ermöglicht das Hochladen des Versicherungsnachweises des Fahrzeugs.

- **Meta-Key:** `_mhmrentiva_vehicle_insurance_doc`
- **Verarbeitung:** Wird vom AJAX-Handler `VehicleSubmit.php` verarbeitet und in der WordPress-Mediathek gespeichert.
- **Verlauf:** Dieses Feld befand sich früher im Bewerbungsformular für Anbieter. In v4.23.1 wurde es in das Formular zum Einreichen von Fahrzeugen verschoben, damit pro Fahrzeug ein Versicherungsnachweis hochgeladen werden kann.

---

## Blockierte Termine

Mit der Box **Blockierte Termine** sperrst du ein Fahrzeug an bestimmten Tagen. Klicke auf Tage im Kalender, um sie zu sperren (auf einem Desktop zeigt der Kalender diesen und den nächsten Monat nebeneinander, auf einem schmalen Bildschirm einen Monat); gesperrte Tage werden rot dargestellt, und ein Badge zeigt **„N Tage blockiert“** an. Jeder gesperrte Tag wird unter **Blockierte Tage** mit einer optionalen Notiz (**„Notiz hinzufügen … (optional)“**) aufgeführt, und **Alle entfernen** gibt alle Tage dieses Fahrzeugs wieder frei. Die Änderungen werden mit **Aktualisieren** gespeichert.

- **Auf alle Fahrzeuge anwenden:** ersetzt die gesperrten Tage aller anderen veröffentlichten Fahrzeuge durch die gesperrten Tage dieses Fahrzeugs.
- **Von allen Fahrzeugen entfernen:** entfernt nur die gesperrten Tage dieses Fahrzeugs bei allen anderen veröffentlichten Fahrzeugen; deren übrige gesperrte Tage bleiben erhalten.

(Pro) Tage, die durch die Stornierungsstrafe eines Anbieters gesperrt wurden, werden von diesen Buttons weder kopiert noch entfernt; sie werden nach 30 Tagen automatisch aufgehoben. Von dir manuell gesperrte Tage bleiben erhalten.

Beide Buttons wirken auf die gesamte Flotte und stehen daher nur Benutzern zur Verfügung, die Inhalte anderer bearbeiten dürfen (Administratoren).

Notizen können beliebige Zeichen enthalten, einschließlich türkischer Buchstaben und Anführungszeichen.

### Schnelles Blockieren über den monatlichen Reservierungskalender (v4.61.0)

Du kannst einen einzelnen Tag auch direkt im **monatlichen Reservierungskalender** blockieren oder freigeben, ohne das Fahrzeug zum Bearbeiten zu öffnen:

- **Klicke auf einen leeren Tag**, um ihn für neue Reservierungen zu sperren.
- **Klicke auf einen blockierten Tag**, um ihn wieder freizugeben.

Tage, für die bereits eine Buchung besteht, bleiben unverändert – sie behalten ihr Reservierungs-Popup und können auf diese Weise nicht blockiert werden.

---

## Zeitraumpreise (Pro) {#period-prices}

Mit MHM Rentiva Pro 6.9.0 enthält die Bearbeitungsansicht des Fahrzeugs das Feld **Zeitraumpreise**. Es listet die Saisons und Sonderzeiträume des [Preiskalenders](./pricing-calendar.md) auf. Wähle für jeden Zeitraum **Allgemeine Regel verwenden**, **Anderer Multiplikator** oder **Fester Tagespreis** für dieses Fahrzeug und speichere mit **Aktualisieren**. Auf einen festen Preis wird der Wochentagsmultiplikator nicht angewendet, und das Fahrzeug braucht einen eigenen Tagespreis.

Beispiel: Ein Fahrzeug kostet 1.950 pro Tag und hat für den Sommer einen festen Preis von 2.800. Fünf Tage im Juli kosten 14.000. Siehe [Pro: Mindesttage und Zeitraumpreise je Fahrzeug](./pricing-calendar.md#pro).

---

## Fahrzeug in den Papierkorb verschieben und wiederherstellen

Du kannst ein Fahrzeug über die Zeilenaktion, die Mehrfachaktion oder die Bearbeitungsseite in den Papierkorb verschieben. Ein Fahrzeug mit noch anstehenden Buchungen wird dabei nicht abgelehnt: Die Buchungen behalten das Fahrzeug, aber Kunden können die Seite des Fahrzeugs nicht mehr öffnen. Wenn du ein solches Fahrzeug in den Papierkorb verschiebst, zeigt die Fahrzeugliste daher eine Warnung mit der Anzahl der anstehenden Buchungen, einem Link zu jeder Buchung (die ersten fünf, dann „und N weitere“) und einem Button **Fahrzeug wiederherstellen**.

**Fahrzeug wiederherstellen** (und **Wiederherstellen** im Papierkorb) stellt das Fahrzeug mit dem Status wieder her, den es vor dem Verschieben in den Papierkorb hatte – ein veröffentlichtes Fahrzeug ist also wieder veröffentlicht, und seine Seite lässt sich wieder öffnen.

---

## Admin-Bereich des AssetManagers

Seit v4.22.0 läuft `AssetManager::enqueue_admin_assets()` nur noch auf MHM-Rentiva-Adminseiten (abgesichert durch `is_rentiva_admin_page()`). In v4.22.1 wurden außerdem die Inhaltstypen `mhmrentiva_vehicle`, `mhmrentiva_booking` und `mhmrentiva_addon` in diese Absicherung aufgenommen. So wird sichergestellt, dass CSS-Variablen (`css-variables.css`) korrekt geladen werden und die KPI-Karten nicht fehlerhaft dargestellt werden.

---

### Zusammenfassung des Abschnitts
- Fahrzeuge werden als **CPT** (Custom Post Type) gespeichert, und jedes Fahrzeug hat eigene Meta-Felder.
- Arbeite mit **QuickEdit** schneller im Tagesgeschäft.
- Verwalte Transferkapazitäten und Preismultiplikatoren mit dem **VIP-Modul**.
- **Blockierte Termine** verwendet für die Funktion „Auf alle anwenden“ jetzt eine JSON-Nutzlast.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Status neben dem Fahrzeugnamen; Kennzeichen und Hinweis für Beispiele. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Feld **Zeitraumpreise** (Pro). |
| 14.12.2026 | 6.6.0 | Das Galerie-Feld nennt das tatsächliche Limit von 50 Bildern. |
| 02.12.2026 | 6.5.1 | Die Kalenderansicht sortiert die Fahrzeuge nach ihrer nächsten bevorstehenden Abholung. |
| 01.12.2026 | 6.5.0 | Kalender für blockierte Termine zeigt auf einem Desktop zwei Monate; Hinweise zu den Spalten der Fahrzeugliste. |
| 18.11.2026 | 6.4.0 | Karten und Spalten der Fahrzeugliste, neues Layout der Fahrzeug-Bearbeitungsseite, Box „Blockierte Termine“ und Papierkorb-Warnung mit „Fahrzeug wiederherstellen“ dokumentiert. |
| 29.06.2026 | 4.61.0 | Spalte „Hinzugefügt von“ (Anbieter/Betreiber) in der Fahrzeugliste und schnelles Blockieren von Tagen über den monatlichen Reservierungskalender dokumentiert. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 28.03.2026 | 4.23.1 | Abschnitt zum Hochladen des Versicherungsnachweises hinzugefügt. Städteauswahl auf SelectWoo umgestellt. |
| 27.03.2026 | 4.23.0 | Korrektur von „Auf alle anwenden“ bei blockierten Terminen und Admin-Absicherung des AssetManagers dokumentiert. |
| 19.03.2026 | 4.21.2 | Fahrzeugdetails, Merkmale, Ausstattung und VIP-Modul anhand der tatsächlichen Oberfläche aktualisiert. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |
