---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Zeitraumpreise für ein Fahrzeug und Mindesttage pro Zeitraum"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

6.9.0 baut auf dem Preiskalender von MHM Rentiva 6.7.0 auf: Ein einzelnes Fahrzeug kann in einer Saison oder einem Sonderzeitraum einen eigenen Preis haben, und ein Zeitraum kann eine Mindestzahl an Miettagen verlangen. **Aktualisiere zuerst MHM Rentiva (Lite) auf 6.7.0, dann Pro:** Neben einem älteren Lite schaltet sich Pro 6.9.0 mit einem Hinweis selbst ab. Pro führt bei dieser Aktualisierung keinen Datenbankschritt aus. Websites mit Lizenz sehen auf der Plugin-Seite unter MHM Rentiva Pro, dass 6.9.0 verfügbar ist; lade das ZIP aus deinem wpalemi.com-Konto herunter und lade es hoch.

<!--truncate-->

## Zeitraumpreise für ein Fahrzeug

Die Bearbeitungsansicht des Fahrzeugs hat ein neues Feld **Zeitraumpreise**. In jeder Saison und jedem kommenden Sonderzeitraum folgt das Fahrzeug der allgemeinen Regel, hat einen eigenen Multiplikator (0,1 bis 100) oder einen festen Tagespreis. Das Ergebnis für einen Tag siehst du schon beim Tippen.

![Box Zeitraumpreise eines Fahrzeugs: fester Tagespreis im Sommer und eigener Multiplikator an Weihnachten](/img/docs/screens/pricing-calendar-vehicle-periods-de.webp)

Beispiel: Ein Fahrzeug kostet 1.950 pro Tag und hat für den Sommer einen festen Preis von 2.800. Fünf Tage im Juli kosten 14.000. Auf einen festen Preis wird der Wochentagsmultiplikator nicht angewendet, und das Fahrzeug braucht einen eigenen Tagespreis.

## Mindesttage eines Zeitraums

Die Formulare für Saisons und Sonderzeiträume haben das Feld **Mindesttage**. Eine Miete mit mindestens einem berechneten Tag im Zeitraum braucht so viele Tage; berührt sie mehrere Zeiträume, gilt der höchste Wert. Bei 3 Tagen für den Sommer wird eine zweitägige Miete im Juli abgelehnt.

Beides gilt nur, solange die Saisonpreise im Kalender eingeschaltet sind. Siehe [Pro: Mindesttage und Zeitraumpreise je Fahrzeug](/docs/features-usage/pricing-calendar#pro).

## Fahrzeugtausch

Ein Tausch wird abgelehnt, wenn das neue Fahrzeug die Mindest- oder Höchstmietdauer verletzt, die das alte eingehalten hat. Die Meldung verweist auf die Bearbeitungsansicht der Buchung, in der Mitarbeitende außerhalb der Regeln speichern können. Transfers sind ausgenommen.

---

**Wo du es bekommst.** MHM Rentiva Pro erhältst du über dein Konto auf [wpalemi.com](https://wpalemi.com). Die vorherige Aktualisierung steht in den [Versionshinweisen zu Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).
