---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Eine Profiladresse für freigegebene Anbieter, der Anbieter auf den Fahrzeugkarten und Auszahlungsabrechnungen mit Erstattungen in einer eigenen Zeile"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1 ist ein kleines Update für den Anbieter-Marktplatz. Ein Anbieter, den du freigibst, erhält jetzt seine Profiladresse, sodass seine Karte im Verzeichnis auf seine Seite verlinkt, und ein freigegebener Anbieter behält die Anbieterrolle, wenn du sein Benutzerprofil speicherst. Mietfahrzeugkarten zeigen den Anbieter, und die Auszahlungsabrechnung führt Erstattungen an Kunden in einer eigenen Zeile auf. **Aktualisiere zuerst MHM Rentiva (Lite) auf 6.5.1 und danach Pro:** Neben einer älteren Lite-Version schaltet sich Pro 6.7.1 mit einem Hinweis selbst ab. Pro führt bei diesem Update keinen Datenbankschritt aus. Lizenzierte Websites sehen unter MHM Rentiva Pro auf dem Plugins-Bildschirm die Zeile „6.7.1 ist verfügbar“; lade das ZIP aus deinem Konto bei wpalemi.com herunter und lade es hoch.

<!--truncate-->

## Anbieter

- **Die Freigabe eines Anbieters gibt ihm seine Profiladresse,** sodass die Karte des Anbieters im Verzeichnis auf seine Seite verlinkt.
- **Ein freigegebener oder wieder aktivierter Anbieter behält die Anbieterrolle,** wenn ein Administrator sein Benutzerprofil speichert.
- **Mietfahrzeugkarten zeigen den Anbieter:** das Etikett **Händler**, den Namen des Anbieters als Link und seine Bewertung.
- **Anbieter-Hauptbuch:** Die Spalte **Status** ist übersetzt.
- **Bildschirm der Anbieterbewerbung:** **Vereinbarung akzeptiert** zeigt die Zeit in der Zeitzone der Website.
- **Die Warnung „Anbieterprovisionen werden nicht erfasst“** wird auf einer Website ohne Anbieter ausgeblendet.

## Auszahlungsabrechnungen

- **Erstattungen an Kunden stehen in einer eigenen Zeile „Erstattungen im Zeitraum“** und zählen nicht mehr als Strafen. Frühere Abrechnungen zeigen jede Erstattung nur einmal. Die Summen bleiben unverändert.

## Standorte

- **Standorte > Letzter Transfer** zeigt das Datum der letzten Transferbuchung.

## Lizenz

- **Die Websiteprüfung bei der Aktivierung** antwortet nur mit dem Site-Hash. Die Konstante `MHM_RENTIVA_LICENSE_PING_SECRET` wird nicht mehr gelesen; du kannst sie aus der `wp-config.php` entfernen.

## Editoren

- **Nachrichten:** Die Option **Navigation ausblenden** wurde aus den Editoren entfernt. Sie hatte keine Wirkung, und bestehende Seiten bleiben unverändert.
