---
id: messages-rest-endpoints
title: "Messaging- und Kommunikations-API (Nachrichten-REST)"
sidebar_label: "Messaging-REST"
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Die Messaging-API beschreibt die REST-Routen hinter dem Nachrichten-Bildschirm des Administrators. Kunden und Anbieter verwenden kein REST: Ihre Bildschirme (Mein Konto und das Anbieter-Panel) werden auf dem Server gerendert.
:::

# 💬 Messaging- und Kommunikations-API

Die Routen benötigen **MHM Rentiva Pro** mit einer Lizenz, die Messaging umfasst; ohne sie werden sie nicht registriert. Sie liegen im Namespace `mhm-rentiva/v1`, und jede Route erfordert die Capability `manage_options` (ein angemeldeter Administrator mit einer REST-Nonce).

---

## 🏗️ 1. Unterhaltungen und IDs

Eine Unterhaltung ist eine Stammnachricht mit darunterliegenden Antworten. Jede Route nimmt die ID einer Unterhaltung entgegen und arbeitet mit deren Stammnachricht: Übergibst du die ID einer Antwort, wirkt die Route auf die zugehörige Unterhaltung, und bei der ID eines anderen Beitrags (zum Beispiel einer Buchung) lautet die Antwort 404.

Registrierungsstelle: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Administrator-Routen

| Endpunkt | Methode | Funktion |
|---|---|---|
| `/messages` | `GET` | Listet Unterhaltungen auf, standardmäßig 20 pro Seite. |
| `/messages/{id}` | `GET` | Gibt eine Unterhaltung mit all ihren Nachrichten zurück. |
| `/messages/{id}` | `DELETE` | Verschiebt die Unterhaltung in den Papierkorb. Antwortet mit `200` und `trashed: false`, wenn sie nicht verschoben werden konnte. |
| `/messages/{id}/reply` | `POST` | Sendet die Antwort des Administrators; `close_thread` schließt die Unterhaltung gleichzeitig. |
| `/messages/{id}/status` | `POST` | Setzt den Status (`pending`, `answered`, `closed`) oder öffnet mit `reopen: true` eine geschlossene Unterhaltung erneut. |
| `/messages/{id}/meta` | `POST` | Setzt `priority` und/oder `category`. Ein unbekannter Wert wird mit `400` beantwortet. |
| `/messages/{id}/read` | `POST` | Markiert die Unterhaltung für die Website als gelesen. |
| `/messages/{id}/report/close` | `POST` | Schließt eine offene Meldung des Kunden oder des Anbieters; die Unterhaltung selbst bleibt unverändert. |
| `/messages/bulk` | `POST` | Wendet eine Aktion auf bis zu 100 Unterhaltungen an: `status:pending`, `status:answered`, `status:closed` oder `trash`. |

### Listenfilter

`GET /messages` akzeptiert diese Parameter:

| Parameter | Werte |
|---|---|
| `status` | leer, `pending`, `answered` oder `closed` |
| `box` | leer (alle), `own`, `general`, `vendor`, `reported`, `waiting` (24 Stunden unbeantwortet) |
| `category`, `priority` | ein Schlüssel aus den Nachrichten-Einstellungen |
| `search` | reiner Text |
| `page`, `per_page` | `per_page` von 1 bis 100 |

Die Antwort enthält `items`, `total`, `pages`, `page`, `counts` (pro Status), `box_counts` (pro Postfach) und `stats` (`pending`, `unread`, `answered`, `total`).

### Antwort bei Massenaktionen

Jede ID erhält ein eigenes Ergebnis: `{ "id": 45, "ok": true }` oder `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Eine Unterhaltung, die über zwei IDs erreicht wird, wird nur einmal geändert. Massenaktionen senden keine E-Mails.

---

## 👤 3. Kunden- und Anbieter-Routen – entfernt

Frühere Versionen führten `/customer/messages*`- und `/customer/bookings`-Routen für die Kundenbildschirme auf. Diese gibt es nicht mehr. Eine Anfrage an sie wird mit 404 beantwortet; die Bildschirme lesen die Daten auf dem Server. Falls eine Integration sie verwendet hat, lies die Unterhaltungen stattdessen über die oben genannten Administrator-Routen aus oder setze auf der PHP-Action `mhmrentiva_message_created` und `mhmrentiva_message_reported` (die ID der Unterhaltung und die meldende Partei) auf.

---

## 🛡️ 4. Berechtigungen und Sicherheit

1. **Rollenprüfung:** Jede Route ist nur für Benutzer mit `manage_options` zugänglich.
2. **Reiner Text:** Eine Nachricht wird als reiner Text gespeichert und zurückgegeben; Markup wird beim Eingang entfernt.
3. **Kontaktmaskierung:** Aus dem, was sich Kunde und Anbieter gegenseitig schreiben, werden Telefonnummern, E-Mail-Adressen und Links entfernt, bis eine Buchung bestätigt ist. Die Administrator-Routen geben zusätzlich zurück, was ausgeblendet wurde, damit du beides lesen kannst.

---

## 📤 5. Antwortbeispiel (eine Unterhaltung)

```json
{
  "id": 45,
  "subject": "Regarding Vehicle Booking",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Is a child seat available in the vehicle?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

Die tatsächliche Antwort enthält außerdem Priorität und Kategorie, die Kundenkarte, die zugehörige Buchung, das Fahrzeug, den Anbieter (bei einer Anbieter-Unterhaltung mit der Anzahl aktiver Verwarnungen) und den Meldungsstatus.

## Zusammenfassung des Abschnitts
- Messaging-REST ist ausschließlich für den Nachrichten-Bildschirm des Administrators gedacht.
- Die Kunden- und Anbieter-Routen wurden entfernt; ihre Bildschirme laufen auf dem Server.
- Jede Route benötigt `manage_options` und Pro.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Seite auf die tatsächlichen Routen umgeschrieben (`/messages…`); `/customer/messages*` und `/customer/bookings` entfernt; `box`-Filter und Meldungs-Routen hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Thread-Architektur, Eigentümerprüfung und formatierte Antwortstruktur hinzugefügt. |
