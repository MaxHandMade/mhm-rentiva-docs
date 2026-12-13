---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Anbieterfahrzeuge in Mietdokumenten und Aufzeichnungen, die für die Aufbewahrungsfrist behalten werden"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

6.8.0 arbeitet mit den Mietdokumenten und der Aufbewahrungsfrist von MHM Rentiva 6.6.0 zusammen. Dokumente für das Fahrzeug eines Anbieters nennen deine Website als Vermittlungsplattform und führen den Anbieter als Fahrzeugeigentümer, und die Löschung personenbezogener Daten, das Leeren des Papierkorbs und die automatische Kontenbereinigung behalten, was zu einer Buchung gehört, für die von dir festgelegte Aufbewahrungsfrist. **Aktualisiere zuerst MHM Rentiva (Lite) auf 6.6.0, dann Pro:** Neben einer älteren Lite schaltet sich Pro 6.8.0 mit einem Hinweis ab. Pro führt bei diesem Update keinen Datenbankschritt aus. Lizenzierte Websites sehen unter MHM Rentiva Pro auf dem Plugins-Bildschirm die Zeile „6.8.0 ist verfügbar“; lade das ZIP aus deinem Konto bei wpalemi.com herunter und lade es hoch.

<!--truncate-->

## Anbieterfahrzeuge in Mietdokumenten

Gehört ein gebuchtes Fahrzeug einem Anbieter, tragen seine Dokumente (der Mietvertrag sowie die Übergabe- und Rückgabeprotokolle) weiterhin die Unternehmensangaben deiner Website, jetzt unter der Überschrift **Vermittlungsplattform**, und ergänzen eine Zeile **Fahrzeugeigentümer** mit den Angaben des Anbieters: der Name des Kontoinhabers (oder der Anzeigename), die Stadt sowie das Finanzamt mit einer 10-stelligen Steuernummer. Eine 11-stellige Nummer ist eine persönliche Identifikationsnummer und gelangt nie in das Dokument des Mieters. Jeder Eintrag ist eine einfache Zeile mit höchstens 120 Zeichen, die beim Versiegeln des Dokuments festgeschrieben wird. Die Angaben sind die eigene Erklärung des Anbieters und werden nicht überprüft.

Das Team sieht im Feld **Dokumente** der Buchung einen Hinweis: „Dieses Fahrzeug gehört einem Anbieter. Die Unternehmensangaben auf seinen Dokumenten sind die der Website.“ Websites ohne Anbieter sehen keine Änderung, und es funktioniert auch nach Ablauf einer Lizenz weiter. Siehe [Anbieterverwaltung](/docs/vendor/vendor-management) und [Mietdokumente](/docs/features-usage/rental-documents).

## Für die von dir festgelegte Aufbewahrungsfrist behalten

- **Die Löschung personenbezogener Daten** behält die Nachrichtenverläufe einer Buchung unter der Aufbewahrungsfrist und meldet sie als aufbewahrt: „N Nachrichtenverläufe werden bis zum Ende der Aufbewahrungsfrist ihrer Buchung aufbewahrt.“ Eine neue Anfrage nach Ablauf der Frist löscht sie. Ein Verlauf, dessen Buchung nicht geprüft werden kann, wird ebenfalls nicht gelöscht und als solcher gemeldet.
- **Das automatische Leeren des WordPress-Papierkorbs** behält eine Unterhaltung im Papierkorb, deren Buchung unter der Aufbewahrungsfrist steht; sie wird entfernt, sobald die Frist endet. Das manuelle endgültige Löschen funktioniert weiterhin.
- **Die automatische Kontenbereinigung** löscht oder anonymisiert kein Konto, dessen Buchung unter der Aufbewahrungsfrist steht oder dessen Buchungen nicht gelesen werden können.

Siehe [Nachrichten](/docs/features-usage/messages) und [Datenschutz und personenbezogene Daten](/docs/features-usage/privacy-personal-data).

## Name

Für Nutzer sichtbare Texte nennen das Produkt mit vollem Namen, MHM Rentiva: Lizenzhinweise, Anbieterbildschirme und die Anbieterrolle. Eine als „Rentiva Vendor“ angelegte Anbieterrolle wird einmalig umbenannt.

---

**Wo du es bekommst.** MHM Rentiva Pro gibt es in deinem Konto bei [wpalemi.com](https://wpalemi.com). Das vorherige Update steht in den [Versionshinweisen zu Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).
