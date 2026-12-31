---
id: messages-rest-endpoints
title: "Berichten- en communicatie-API (Messages REST)"
sidebar_label: "Berichten REST"
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
De Berichten-API beschrijft de REST-routes achter het scherm Berichten van de beheerder. Klanten en aanbieders gebruiken geen REST: hun schermen (Mijn account en het aanbiederspaneel) worden op de server opgebouwd.
:::

# 💬 Berichten- en communicatie-API

De routes vereisen **MHM Rentiva Pro** met een licentie die berichten omvat; zonder die licentie worden ze niet geregistreerd. Ze staan in de namespace `mhm-rentiva/v1` en elke route vereist de capability `manage_options` (een ingelogde beheerder met een REST-nonce).

---

## 🏗️ 1. Gesprekken en ID's

Een gesprek is een hoofdbericht met de antwoorden daaronder. Elke route neemt de ID van een gesprek en werkt op het hoofdbericht ervan: geef je de ID van een antwoord, dan wordt op het bijbehorende gesprek gewerkt, en de ID van een ander bericht (bijvoorbeeld een boeking) geeft 404 als antwoord.

Registratiepunt: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Beheerdersroutes

| Endpoint | Methode | Functie |
|---|---|---|
| `/messages` | `GET` | Toont een lijst met gesprekken, standaard 20 per pagina. |
| `/messages/{id}` | `GET` | Geeft één gesprek terug met al zijn berichten. |
| `/messages/{id}` | `DELETE` | Verplaatst het gesprek naar de prullenbak. Antwoordt met `200` en `trashed: false` als het niet verplaatst kon worden. |
| `/messages/{id}/reply` | `POST` | Verstuurt het antwoord van de beheerder; `close_thread` sluit het gesprek tegelijkertijd. |
| `/messages/{id}/status` | `POST` | Stelt de status in (`pending`, `answered`, `closed`) of opent, met `reopen: true`, een gesloten gesprek opnieuw. |
| `/messages/{id}/meta` | `POST` | Stelt `priority` en/of `category` in. Een onbekende waarde geeft `400` als antwoord. |
| `/messages/{id}/read` | `POST` | Markeert het gesprek als gelezen voor de site. |
| `/messages/{id}/report/close` | `POST` | Sluit een openstaande melding van de klant of de aanbieder; het gesprek zelf blijft zoals het is. |
| `/messages/bulk` | `POST` | Past één actie toe op maximaal 100 gesprekken: `status:pending`, `status:answered`, `status:closed` of `trash`. |

### Lijstfilters

`GET /messages` accepteert deze parameters:

| Parameter | Waarden |
|---|---|
| `status` | leeg, `pending`, `answered` of `closed` |
| `box` | leeg (alle), `own`, `general`, `vendor`, `reported`, `waiting` (24 uur onbeantwoord) |
| `category`, `priority` | een sleutel uit de instellingen van Berichten |
| `search` | platte tekst |
| `page`, `per_page` | `per_page` van 1 tot 100 |

Het antwoord bevat `items`, `total`, `pages`, `page`, `counts` (per status), `box_counts` (per box) en `stats` (`pending`, `unread`, `answered`, `total`).

### Antwoord bij bulkacties

Elke ID krijgt een eigen resultaat: `{ "id": 45, "ok": true }`, of `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Een gesprek dat via twee ID's wordt bereikt, wordt één keer gewijzigd. Bulkacties versturen geen e-mail.

---

## 👤 3. Routes voor klanten en aanbieders — verwijderd

Eerdere versies vermeldden `/customer/messages*`- en `/customer/bookings`-routes voor de klantschermen. Die bestaan niet meer. Een verzoek daarnaar geeft 404 als antwoord; de schermen lezen de gegevens op de server. Gebruikte een integratie ze, lees de gesprekken dan in plaats daarvan via de beheerdersroutes hierboven, of bouw voort op de PHP-actie `mhmrentiva_message_created` en `mhmrentiva_message_reported` (de gespreks-ID en de partij die de melding deed).

---

## 🛡️ 4. Rechten en beveiliging

1. **Rolcontrole:** elke route is alleen toegankelijk voor gebruikers met `manage_options`.
2. **Platte tekst:** een bericht wordt als platte tekst opgeslagen en teruggegeven; opmaak wordt bij binnenkomst verwijderd.
3. **Maskering van contactgegevens:** uit wat een klant en een aanbieder elkaar schrijven, worden telefoonnummers, e-mailadressen en links verwijderd totdat een boeking is bevestigd. De beheerdersroutes geven ook terug wat verborgen werd, zodat je beide kunt lezen.

---

## 📤 5. Voorbeeld van een antwoord (één gesprek)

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

Het echte antwoord bevat ook de prioriteit en categorie, de klantkaart, de gekoppelde boeking, het voertuig, de aanbieder (bij een gesprek met een aanbieder, met het aantal actieve waarschuwingen) en de status van de melding.

## Samenvatting van de sectie
- Berichten-REST is alleen bedoeld voor het scherm Berichten van de beheerder.
- De routes voor klanten en aanbieders zijn verwijderd; hun schermen draaien op de server.
- Elke route vereist `manage_options` en Pro.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Pagina herschreven naar de echte routes (`/messages…`); `/customer/messages*` en `/customer/bookings` verwijderd; `box`-filter en meldingsroutes toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Thread-architectuur, eigendomscontrole en opgemaakte antwoordstructuur toegevoegd. |
