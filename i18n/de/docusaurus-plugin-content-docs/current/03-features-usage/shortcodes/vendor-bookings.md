---
title: "Buchungsliste für Anbieter"
description: "Nutzungsanleitung und technische Referenz für den Shortcode des Buchungseingangs auf Anbieterseite – listet jede Reservierung für die Fahrzeuge des aktuellen Anbieters auf."
sidebar_position: 28
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist, sowie eine gültige Lizenz.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite dokumentiert den Shortcode `[rentiva_vendor_bookings]` – den Eingang auf Anbieterseite, der jede Reservierung auflistet, die Kunden für die Fahrzeuge des aktuellen Anbieters vorgenommen haben. Nicht für die öffentliche Platzierung gedacht; das Anbieter-Panel hat einen eigenen Buchungs-Tab.
:::

# 📥 Anbieter-Buchungen (Eingang im Anbieter-Panel)

## Inhalt
- Was dieser Shortcode ist
- Authentifizierung & Rollenprüfung
- Verwendung im Frontend
- Attribut-Referenz
- Leere Zustände
- Einordnung im Anbieter-Panel

## Was dieser Shortcode ist

`[rentiva_vendor_bookings]` ist ein **Panel-Widget nur für Anbieter**. Der aktuell angemeldete Benutzer muss die Rolle `rentiva_vendor` haben; andernfalls gibt der Shortcode einen leeren String zurück. Die Ausgabe ist eine Liste von `mhmrentiva_booking`-Beiträgen, deren `post_author` des zugrunde liegenden Fahrzeugs mit dem aktuellen Benutzer übereinstimmt – mit anderen Worten: jede Reservierung, die ein Kunde für ein Auto dieses Anbieters vorgenommen hat.

Dies ist **nicht** die kundenseitige Liste „Meine Buchungen“ (dafür ist `[rentiva_my_bookings]` da). „Meine Buchungen“ für Kunden liest Buchungen, die der **aktuelle Benutzer vorgenommen hat**; die Anbieter-Buchungen lesen Buchungen, für deren Bestand der **aktuelle Benutzer Eigentümer ist**. Die beiden sind absichtlich getrennte Shortcodes, weil Abfragen auf Anbieterseite zusätzlich die Identität des Kunden anzeigen müssen, während Abfragen auf Kundenseite das Fahrzeug und den Anbieter anzeigen.

Das Anbieter-Panel verwendet ihn nicht mehr (siehe unten). Wer eine eigene Anbieterseite erstellt, kann diesen Shortcode bei Bedarf in eine Pro-geschützte Seite einfügen.

## Authentifizierung & Rollenprüfung

Zwei Ebenen schützen die Ausgabe:

1. **Anmeldung erforderlich.** `requires_auth = true` in der Registry – nicht angemeldete Besucher sehen über den Filter `mhmrentiva_shortcode_auth_error` einen Hinweis „Auth error“ (Standard: „Bitte melde dich an, um diesen Inhalt anzuzeigen.“).
2. **Rolle erforderlich.** Der Handler bricht mit `error => 'not_vendor'` ab, wenn dem aktuellen Benutzer die Rolle `rentiva_vendor` fehlt. Das Template gibt in diesem Fall nichts aus.

Die Pro-Prüfung wird **von der Seite übernommen** – typischerweise wird der Shortcode auf einer Seite für Anbieter platziert, die die Pro-Funktion `vendor_marketplace` erfordert. Lite-Anbieter haben ohnehin keinen Zugriff auf die Panel-Seite.

## Verwendung im Frontend

```shortcode
[rentiva_vendor_bookings]
```

Der Shortcode liest nur ein Attribut, `limit`:

```shortcode
[rentiva_vendor_bookings limit="10"]
```

Der Abfrageablauf:

1. Alle `mhmrentiva_vehicle`-IDs abrufen, die dem aktuellen Anbieter gehören (`post_author = $user_id`, `post_status` in `[publish, pending]`).
2. Eine `mhmrentiva_booking`-Abfrage ausführen, die über das Meta-Feld `_mhmrentiva_vehicle_id` mit diesen Fahrzeug-IDs verknüpft wird.
3. Die resultierende Liste mit Kundenidentität, Fahrzeug, Daten und Status ausgeben.

Die Paginierung erfolgt serverseitig und liest `?paged=N` aus der Anfrage.

## Attribut-Referenz

| Attribut | Standard | Typ | Zweck |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Anzahl der Buchungen, die pro Seite ausgegeben werden. |

## Leere Zustände

| Zustand | Ausgabe |
| :--- | :--- |
| Anbieter ohne eigene Fahrzeuge | Leere Liste mit dem Hinweis „noch kein Bestand“ |
| Anbieter mit Fahrzeugen, aber ohne Buchungen | Leere Liste mit dem Hinweis „noch keine Buchungen“ |
| Benutzer ohne Anbieterrolle | Leerer String (ohne Meldung) |
| Abgemeldeter Benutzer | Hinweis „Auth error“ (gefiltert über `mhmrentiva_shortcode_auth_error`) |

## Einordnung im Anbieter-Panel

Das Anbieter-Panel erstellt seinen Tab **Buchungen** nicht mehr aus diesem Shortcode: Das Panel hat einen eigenen Buchungs-Tab (Alle, Bevorstehend, Vergangen, Storniert sowie eine Seite **Details** pro Buchung), beschrieben unter [Anbieterverwaltung](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` bleibt als einfache Liste für eine eigene Seite für angemeldete Anbieter verfügbar.

Das kundenseitige Gegenstück ist `[rentiva_my_bookings]` ([Referenz](./my-bookings)) – dieser arbeitet mit dem Meta-Feld `_mhmrentiva_customer_user_id`, dieser hier mit dem Autor des Fahrzeugs.

## Siehe auch

- [Shortcode für das Anbieter-Kontobuch](./vendor-ledger) – Liste der Finanztransaktionen des Anbieters
- [Bewerbungsformular für Anbieter](./vendor-apply) – Onboarding
- [Öffentliches Anbieterprofil](./vendor-profile) – die öffentliche Vertrauensseite
- [Shortcode „Meine Buchungen“ für Kunden](./my-bookings) – das kundenseitige Gegenstück (anderer Abfrageablauf)
- [Anbieter-Onboarding](/docs/vendor/onboarding) – Leitfaden für den Betrieb
