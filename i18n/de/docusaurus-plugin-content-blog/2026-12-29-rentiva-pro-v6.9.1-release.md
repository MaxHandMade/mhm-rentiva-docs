---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Berichte für die Zahlung bei Abholung und Texte, die ihre Zeilen behalten"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


6.9.1 bereitet Pro auf die Zahlungsart **Zahlung bei Abholung** von [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release) vor. **Aktualisiere Pro, bevor du diese Zahlungsart einschaltest.** Pro 6.9.1 braucht MHM Rentiva 6.7.0 oder neuer; die Reihenfolge der beiden Updates ist frei. Es läuft kein Datenbankschritt. Websites mit Lizenz sehen auf der Plugin-Seite unter MHM Rentiva Pro, dass 6.9.1 verfügbar ist; lade das ZIP aus deinem wpalemi.com-Konto herunter und lade es hoch.

<!--truncate-->

## Umsatz zählt, wenn das Geld da ist

Die Berichte, die Kundenbeträge und die Aktivität eines Anbieters zählen eine bei Abholung bezahlte Buchung, **sobald ihre Zahlung markiert ist**, nicht schon bei der Freigabe der Anfrage. Andere Buchungen zählen wie bisher.

Die Einstellung **Zahlung bei Abholung** weist jetzt auch darauf hin, dass Fahrzeuge von Anbietern und Transfers wie gewohnt bezahlt werden. Siehe [Zahlung bei Abholung](/docs/core-configuration/payments#pay-at-pickup).

## Deine Texte behalten ihre Zeilen

Die Anbietervereinbarung, die Firmenadresse auf Abrechnungen und die Fußzeile der Abrechnung verlieren ihre Zeilenumbrüche nicht mehr, wenn alle Einstellungen zusammen gespeichert werden, zum Beispiel durch den Einrichtungsassistenten. Ist ein Text bereits zu einer langen Zeile geworden, füge die Umbrüche wieder ein und speichere.

## PHP 8.2

Pro verlangt jetzt PHP 8.2 oder neuer, wie MHM Rentiva selbst seit 6.7.1.

---

**Wo du es bekommst.** MHM Rentiva Pro erhältst du über dein Konto auf [wpalemi.com](https://wpalemi.com). Die vorherige Aktualisierung steht in den [Versionshinweisen zu Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).
