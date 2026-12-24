---
id: tr-rental-regulation-2027
title: Türkische Fahrzeugvermietungs-Verordnung (2027) und MHM Rentiva
sidebar_label: Türkische Verordnung 2027
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Hinweis
MHM Rentiva ist eine Software. Diese Werkzeuge stellen Felder, Einstellungen und Dokumente für Ihre Pflichten nach der türkischen "Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik" (Verordnung über die Vermietung von Kraftfahrzeugen, Amtsblatt 33341, in Kraft ab 1.1.2027) bereit. Die Pflichten bleiben bei Ihnen. MHM Rentiva garantiert keine rechtliche Konformität und erteilt keine Rechtsberatung. Vorlagen und Beispieltexte sind ein Ausgangspunkt; lassen Sie sie von Ihrem Anwalt prüfen.
:::

Was MHM Rentiva 6.6.0 für türkische Vermietungsbetriebe erfasst. Alles ist standardmäßig aus oder leer; ein Update ändert nichts, bis Sie es einschalten.

- **Unternehmensangaben** (Einstellungen > Buchungsverwaltung): Firmenname, Adresse, Steuer- und Handelsregisternummer, Kontakte; Buchungsdokumente nennen das Unternehmen damit.
- **Hinweis zur Anzahlung (Kapora):** optionaler Text oder Kontrollkästchen vor der Bestätigung; jede Anzeige wird bei der Buchung gespeichert.
- **Vertragssiegel:** der vom Kunden akzeptierte Vertragstext wird mit Fingerabdruck versiegelt; die Kopie geht per E-Mail oder gedruckt an den Mieter; spätere Änderungen kommen als Nachtrag hinzu.
- **Übergabe- und Rückgabeprotokolle:** werden in der Buchung ausgestellt, per E-Mail oder gedruckt; Korrekturen eröffnen eine neue Version.
- **Aufbewahrungssperre:** bei einer Aufbewahrungsdauer über 0 Jahren bleiben Buchungen mit Dokumenten oder bezahlte Buchungen bis zum Ende der von Ihnen eingestellten Dauer vollständig erhalten. Ein Administrator kann die Sperre mit einer protokollierten Begründung aufheben.
- **Pro, Fahrzeuge von Anbietern:** Dokumente nennen die Website "Aracı platform" und den Anbieter "Araç sahibi" (Eigenangabe des Anbieters, nicht geprüft).
- **Länderprofil Türkiye (separates kostenloses Add-on, MHM Türkiye Rental Pack):** ergänzt einen Tab „Türkiye“ mit Zulassungs- und Registerangaben für die Dokumente, vergleicht sechs Einstellungen mit vorgeschlagenen Werten und übernimmt nur die, die Sie ankreuzen, und listet fehlende Angaben in Übergabe- und Rückgabeprotokollen auf, ohne sie zu sperren. Benötigt MHM Rentiva 6.6.0 oder neuer. Download auf der [GitHub-Release-Seite](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest).
- Nicht enthalten: die Option der handschriftlichen Unterschrift und Führerscheinnummern.

Die vollständige Anleitung gibt es auf Türkisch: [Türkische Anleitung](https://maxhandmade.github.io/mhm-rentiva-docs/tr/docs/core-configuration/tr-rental-regulation-2027).
