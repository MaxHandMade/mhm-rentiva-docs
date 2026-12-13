---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Anbieterprovisionen auch bei abgelaufener Lizenz verbucht, bezahlte Buchungen bleiben bei ihrem Anbieter, Korrekturen an E-Mails und Berichten"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

6.7.2 hält das Konto eines Anbieters vollständig. Provisionen werden verbucht, während die Lizenz abgelaufen ist oder verlängert wird, eine bezahlte Buchung bleibt bei ihrem Anbieter, und eine auf In Bearbeitung zurückgesetzte Nachnahme-Bestellung hält ihre Provision zurück. Die gespeicherten E-Mails von Pro geben Tag-Werte als Text aus, und der Kundenbericht zählt alle Kunden. **Aktualisiere zuerst MHM Rentiva (Lite) auf 6.5.2, dann Pro:** Neben einer älteren Lite schaltet sich Pro 6.7.2 mit einem Hinweis ab. Pro führt bei diesem Update keinen Datenbankschritt aus. Lizenzierte Websites sehen unter MHM Rentiva Pro auf dem Plugins-Bildschirm die Zeile „6.7.2 ist verfügbar“; lade das ZIP aus deinem Konto bei wpalemi.com herunter und lade es hoch.

<!--truncate-->

## Anbieterprovisionen

- **Auch bei abgelaufener Lizenz verbucht.** Solange Pro aktiv ist, werden Gutschriften, Erstattungen und Zurückhaltungen auch dann geschrieben, wenn die Lizenz abgelaufen ist oder verlängert wird; so sind die Einnahmen des Anbieters bei der Verlängerung vollständig. Auszahlungen (Auszahlungsanträge, Abrechnungen, Freigabe des Guthabens, das Anbieter-Panel) benötigen weiterhin die Lizenz. Bestellungen, die bezahlt werden, während Pro deaktiviert ist, werden nicht erfasst.
- **Der Restbetrag bleibt online** beim Fahrzeug eines Anbieters, auch während die Lizenz abgelaufen ist, wie mit Lizenz.
- **Eine bezahlte Buchung bleibt bei ihrem Anbieter.** Eine Buchung mit gebundenem Geld lässt sich auf die übrigen Fahrzeuge desselben Anbieters verschieben, nicht auf das Fahrzeug eines anderen Anbieters: „Eine bezahlte Buchung kann nicht auf das Fahrzeug eines anderen Anbieters verschoben werden. Storniere sie und lege eine neue Buchung an.“ Erfordert MHM Rentiva 6.5.2.
- **Nachnahme zurück auf In Bearbeitung.** Eine Bestellung, die von Abgeschlossen auf In Bearbeitung zurückgesetzt wird, hält die Anbieterprovision zurück, mit einer Bestellnotiz, sie erst nach Zahlungseingang freizugeben. Wird die Bestellung erneut abgeschlossen, wird sie freigegeben.
- **Anbieter-Panel:** Eine ausstehende Provision wird 7 Tage nach der Zahlung freigegeben; das Panel sagte bisher, sie werde am Ende der Miete freigegeben.

## Sicherheit

- **Die gespeicherten E-Mail-Texte von Pro** (Anbieter-, Nachrichten-, Auszahlungs- und Fahrzeug-E-Mails) geben Tag-Werte wie den Namen eines Kunden oder eine Nachricht als Text aus. Erfordert MHM Rentiva 6.5.2.

## Anbieter, Berichte und die Lizenzseite

- **Anbieter-Avatare:** Der Initialen-Avatar ist eine echte Datei unter `uploads/mhm-rentiva-avatars/`. Der Header-Avatar eines angemeldeten Anbieters wird nicht mehr als defektes Bild angezeigt, und die strukturierten Daten des Anbieter-Schaufensters tragen keine `data:`-Adresse mehr als Bild.
- **Kundenbericht:** Auf einer Website mit mehr als 100 Kunden umfassen Summen, Gruppen und die Zahlen zu neuen / wiederkehrenden Kunden alle Kunden des Zeitraums. Die Liste zeigt die ersten 50.
- **Lizenzseite:** Beim Öffnen von **Auf dieser Website deaktivieren** wird der Text der Übertragungskarte nicht mehr zusammengedrückt; die Bestätigung öffnet sich darunter.

## Für Entwickler

- **Filter** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: Zahlungsarten, bei denen **In Bearbeitung** bedeutet, dass das Geld noch nicht eingegangen ist (Standard `cod`). Sie folgen den oben beschriebenen Nachnahme-Regeln.
- **Entfernt:** das ungenutzte Attribut `hide_nav` von `[rentiva_vendor_bookings]`. Seiten, die es setzen, werden wie bisher dargestellt.

---

**Wo du es bekommst.** MHM Rentiva Pro gibt es in deinem Konto bei [wpalemi.com](https://wpalemi.com). Das vorherige Update steht in den [Versionshinweisen zu Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).
