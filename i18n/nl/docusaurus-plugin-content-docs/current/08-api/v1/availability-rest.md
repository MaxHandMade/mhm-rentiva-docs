---
id: availability-rest
title: "Beschikbaarheidscontrole (Availability REST)"
sidebar_label: "Availability REST"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Dit endpoint controleert of een specifiek voertuig beschikbaar is voor verhuur binnen een geselecteerd datum- en tijdsbereik, en berekent de actuele prijs.
:::

# 🚗 Endpoint voor beschikbaarheidscontrole

De beschikbaarheidscontrole is de eerste en meest cruciale stap in het boekingsproces. Ze geeft realtime resultaten terug met behulp van de klassen `Util::has_overlap()` en `PricingEngine`.

---

## 📍 Details van het endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/availability`
- **Methode:** `POST`
- **Toestemming:** Openbaar (indien geen beheerders-/aanbiedersinterface)

---

## 📥 Aanvraagparameters (JSON-body)

| Parameter | Type | Verplicht | Beschrijving |
|---|---|---|---|
| `vehicle_id` | `int` | Ja | De ID van het te controleren voertuig. |
| `pickup_date` | `string` | Ja | Ophaaldatum (`YYYY-MM-DD`). |
| `pickup_time` | `string` | Ja | Ophaaltijd (`HH:MM`). |
| `return_date` | `string` | Ja | Inleverdatum (`YYYY-MM-DD`). |
| `return_time` | `string` | Ja | Inlevertijd (`HH:MM`). |
| `location_id` | `int` | Nee | Afleverlocatie (kan de prijs beïnvloeden). |

---

## 📤 Voorbeeld van een succesvol antwoord

```json
{
  "success": true,
  "data": {
    "available": true,
    "pricing": {
      "base_price": 1200.00,
      "service_fee": 150.00,
      "total_price": 1350.00,
      "currency": "TRY"
    },
    "duration": {
      "days": 3,
      "hours": 0
    }
  }
}
```

---

## 🛡️ Beveiliging en validatie
1. **Datumvolgorde:** De inleverdatum mag niet vóór de ophaaldatum liggen.
2. **Tijdcontrole:** De ophaaltijd moet voldoen aan de regels voor de minimale boekingsduur.
3. **`RateLimiter`:** Meerdere aanvragen vanaf hetzelfde IP-adres binnen een seconde worden automatisch afgeremd.
4. **Opschoning:** Alle invoergegevens worden opgeschoond via `Sanitizer::absint()` en `sanitize_text_field()`.

---

## ❌ Foutstatussen

| Code | Bericht | Reden |
|---|---|---|
| **400** | `INVALID_DATE_RANGE` | Ophaal-/inleverdata zijn onlogisch. |
| **404** | `VEHICLE_NOT_FOUND` | Geen voertuig gevonden met de opgegeven ID. |
| **409** | `VEHICLE_NOT_AVAILABLE` | Het voertuig is al geboekt voor de opgegeven data. |
| **429** | `TOO_MANY_REQUESTS` | Aanvraaglimiet overschreden. |

## 📅 Datumregels (sinds 6.8.0)

`/availability` en `/availability/with-alternatives` passen de instellingen voor boekingen op dezelfde dag en vooraf toe. Een geweigerde aanvraag antwoordt met HTTP **400**, `"ok": false`, een `message` voor de klant en een van deze waarden in `code`:

| `code` | Reden |
|---|---|
| `past_pickup` | De ophaaltijd is verstreken. Ook `/availability` weigert dit sinds 6.8.0. |
| `pickup_date_refused` | De ophaaldatum wordt niet aangeboden: dezelfde dag terwijl dat is uitgeschakeld, of verder dan het aantal dagen dat vooraf geboekt mag worden. |

## Samenvatting van de sectie
- Het endpoint `availability` levert zowel beschikbaarheids- als prijsinformatie.
- `Util::has_overlap()` detecteert conflicten binnen enkele seconden.
- Wordt gebruikt voor reactieve updates in front-end kalenders en boekingsformulieren.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 27.12.2026 | 6.8.0 | Nieuwe weigering `pickup_date_refused`; `/availability` weigert ook een ophaalmoment in het verleden (`past_pickup`). |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | JSON-schema voor aanvraag/antwoord en foutcodes gedetailleerd beschreven. |
