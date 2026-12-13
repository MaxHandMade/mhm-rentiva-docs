---
title: "Anbieter-Bewerbungsformular"
description: "Anleitung und technische Referenz für das Modul „Anbieter-Bewerbungsformular“."
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aktualisiert](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Die vollständige Aufteilung findest du unter [Editionen — Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt das Modul „Anbieter-Bewerbungsformular“ als Standardreferenz und behandelt sowohl technische als auch betriebliche Aspekte.
:::

# 🚗 Anbieter-Bewerbungsformular

## Inhalt
- Verwendung
- Funktionen
- Hinweise für Entwickler

Das Modul „Anbieter-Bewerbungsformular“ dient dazu, das Onboarding von **Anbietern** auf der MHM Rentiva-Plattform zu verwalten und den Besuchern zu präsentieren.

## Verwendung

:::tip BILD FOLGT IN KÜRZE
Hier wird ein Screenshot ergänzt, der die Frontend-Ansicht (für Besucher) dieses Moduls zeigt.
:::

Um dieses Modul in eine beliebige Seite oder einen Beitrag einzufügen, verwende den folgenden Shortcode:

```shortcode
[rentiva_vendor_apply]
```

Du kannst es auch visuell im Gutenberg-Blockeditor einfügen, indem du **„MHM Rentiva → Anbieter-Bewerbungsformular“** auswählst.

### Parameter

Folgende Parameter stehen im Shortcode zur Verfügung:

| Parameter | Standard | Beschreibung |
| :--- | :--- | :--- |
| - | - | Dieser Shortcode akzeptiert keine Parameter. |


## Funktionen

### 📱 Responsives Design
- **Mobil:** Einspaltiges Layout.
- **Tablet (unter 782px):** Optimierte Ansicht.
- **Desktop:** Vollständige Ansicht mit der konfigurierten Spaltenanzahl bzw. Breite.

### 🚀 Auf Performance ausgelegt
- **Intelligentes Caching:** Datenbankabfragen werden vom System optimiert und zwischengespeichert.
- **Bedingtes Laden:** Statische Assets werden nur auf Seiten eingebunden, auf denen das Modul verwendet wird.

### 📜 Anbietervereinbarung

Wenn **Anbietervertrag erforderlich** aktiviert ist (**Einstellungen → Anbieter-Marktplatz → Anbietervereinbarung**), zeigt das Formular den Vereinbarungstext und ein Pflicht-Kontrollkästchen zur Zustimmung an; ohne Zustimmung kann die Bewerbung nicht abgeschickt werden. Ist der Text leer, wird stattdessen eine integrierte Vorlage angezeigt. Sie ist ein Ausgangspunkt und keine Rechtsberatung: Prüfe sie und passe sie an dein Unternehmen und das geltende Recht vor Ort an. Der Text akzeptiert `# Heading`, `**bold**`, `- list item` und `---`. Siehe [Anbieter-Onboarding](/docs/vendor/onboarding).

### 📝 Formularabschnitte und Zustände

Das Formular hat die Abschnitte **Persönliche Informationen** (Name und E-Mail-Adresse stammen aus dem Konto; Telefonnummer und Stadt werden abgefragt), **Finanzinformationen** (**Name des Kontoinhabers**, **IBAN**, optional **Finanzamt** und **Steuernummer**), **Über dich** (**Kurzbiografie**), **Erforderliche Dokumente** und, wenn die Vereinbarung aktiviert ist, **Anbietervereinbarung**. Die IBAN wird beim Absenden des Formulars geprüft. Dasselbe Formular öffnet sich im Tab **Anbieter werden** unter „Mein Konto“.

Was ein Besucher anstelle des Formulars sieht: eine Aufforderung zur Anmeldung (nicht angemeldet); *Deine Bewerbung wird geprüft.* nach dem Absenden; *Du bist auf dieser Website bereits Anbieter.* mit **Zum Anbieterbereich**; *Dein Anbieterkonto ist gesperrt.*; einen Hinweis, dass keine neuen Bewerbungen angenommen werden; und bei einem Konto, das du gekündigt und gesperrt hast, *Dieses Konto kann sich nicht als Anbieter bewerben.* mit **Fahrzeuge durchsuchen** und **Der Website-Verwaltung schreiben**. Siehe [Anbieter-Onboarding](/docs/vendor/onboarding).

## Hinweise für Entwickler

- **HTML-Struktur:** Alle Container beginnen mit der Klasse `.mhm-rentiva-vendor-apply-wrapper`.
- **Anpassung:** CSS-Variablen (`--mhm-color-primary` usw.) werden aus der globalen Datei `css-variables.css` übernommen.

## Zusammenfassung des Abschnitts
- Die Seite „Anbieter-Bewerbungsformular“ wurde an die Standardstruktur der Dokumentation mit einheitlichen Referenzüberschriften angepasst.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Formularabschnitte und die für Besucher sichtbaren Zustände dokumentiert. |
| 18.11.2026 | Pro 6.5.0 | Anzeige der Anbietervereinbarung im Formular, einschließlich der integrierten Vorlage bei leerem Text, dokumentiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.0-docs | Seite alphabetisch sortiert und Bildplatzhalter hinzugefügt. |
