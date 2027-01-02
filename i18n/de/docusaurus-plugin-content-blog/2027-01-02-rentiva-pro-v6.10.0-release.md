---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Transfers mit Zahlung im Fahrzeug und Anbieterseiten in jeder Sprache"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Mit 6.10.0 kann ein Transfer im Fahrzeug bezahlt werden, und er fragt, wo der Fahrgast abgeholt wird. Anbieterseiten antworten in jeder Sprache einer mehrsprachigen Website. **Aktualisiere zuerst Pro und danach [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 braucht MHM Rentiva 6.7.0 oder neuer; der Sprachteil, die Zahlung im Fahrzeug und die Erstattungen bei gemeinsamen Bestellungen brauchen MHM Rentiva 6.10.0. Zwei Datenbankschritte laufen von selbst und behalten deine Daten. Websites mit Lizenz sehen auf der Plugin-Seite unter MHM Rentiva Pro, dass 6.10.0 verfügbar ist; lade das ZIP aus deinem wpalemi.com-Konto herunter und lade es hoch.

<!--truncate-->

## Transfers

- **Zahlung im Fahrzeug:** eine neue Zahlungsart für Transfers mit deinen eigenen Fahrzeugen. Der Besucher sendet eine Anfrage, du gibst sie frei, und der Fahrgast bezahlt im Fahrzeug. Sie ist ausgeschaltet, bis du sie wählst; Fahrzeuge von Anbietern werden wie bisher bezahlt.
- **Die Adresse des Fahrgasts:** Ein Transfer fragt an jedem Ende, das kein Flughafen ist, nach der Adresse. Du siehst sie im Buchungsbildschirm und in der Transferliste.
- **Adressvorschläge:** Mit deinem eigenen Geoapify-Schlüssel werden Adressen vorgeschlagen, während der Fahrgast tippt. Der Browser des Besuchers erhält den Schlüssel nie, und Geoapify erhält nie die IP-Adresse des Besuchers.
- **Eine Suche, die anbietet, was es gibt:** keine vergangenen Uhrzeiten, keine Fahrzeuge in Wartung und nur Orte, die durch eine Route verbunden sind. Auf einer Website mit vielen Fahrzeugen antwortet sie in einem Bruchteil einer Sekunde.
- **Gepäck in klaren Worten:** Die Karten sagen, wie viele große und kleine Koffer hineinpassen. Fahrgäste, Gepäck und die Flugnummer stehen im Warenkorb, in der Bestellung und in ihren E-Mails.

Siehe [Transfer-Einstellungen](/docs/core-configuration/transfer-settings).

## Anbieter und Sprachen

- Das Anbieterverzeichnis und die Anbieterseiten haben in jeder Sprache eine Adresse, und das Sprachmenü führt zum selben Anbieter.
- Im Menü eines Sprach-Plugins wirkte Pro ausgeschaltet, weil die Lizenz die Sprache in der Adresse für eine andere Website hielt. Das ist behoben, und heute lizenzierte Websites behalten ihre Lizenz.
- Pro wird jetzt neben Englisch in neun Sprachen ausgeliefert: Niederländisch, Polnisch und Russisch sind neu.

## Buchungen

- Ein Fahrzeugwechsel, eine Flugverspätung oder ein im selben Moment gespeicherter Verkauf können nicht mehr zwei Buchungen auf ein Fahrzeug legen.
- Teilt eine stornierte Buchung ihre Bestellung mit der Buchung eines anderen Anbieters, wird ihr Anteil nicht von selbst erstattet; du entscheidest.
- Ein Standort kann eine Adresse, eine Telefonnummer, Öffnungszeiten und eine Kartenposition für Besucher haben. Siehe [Standorte](/docs/features-usage/locations).

---

**Wo du es bekommst.** MHM Rentiva Pro erhältst du über dein Konto auf [wpalemi.com](https://wpalemi.com). Die vorherige Aktualisierung steht in den [Versionshinweisen zu Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).
