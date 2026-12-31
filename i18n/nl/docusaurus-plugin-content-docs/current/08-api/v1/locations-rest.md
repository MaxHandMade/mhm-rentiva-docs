---
id: locations-rest
title: "Locatieservices (Locations REST)"
sidebar_label: "Locations REST"
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de endpoints die de in het systeem gedefinieerde verhuur- en transferlocaties weergeven (luchthavens, hotels, stadscentra, enz.), en de beheer-endpoints die het scherm Locaties gebruikt om locaties en routes te beheren.
:::

:::note Pro
Beide groepen endpoints horen bij MHM Rentiva Pro. Het lijst-endpoint vereist een actieve Pro-licentie.
:::

# 📍 Endpoint voor locatieservices

Locatiegegevens worden vanuit één centrale bron aangeleverd voor zowel de module "Rent-a-Car" (verhuur) als de module "Transfer". De klasse `LocationProvider` verwerkt de gegevens die dit endpoint teruggeeft om UI-componenten te vullen.

---

## 📍 Details van het endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Methode:** `GET`
- **Toegang:** Een geldige REST-nonce (header `X-WP-Nonce`, zoals de eigen pagina's van de plugin die meesturen) of een ingelogde beheerder (`manage_options`). Verzoeken worden per IP-adres beperkt (rate limiting).

---

## 🔍 1. Queryparameters

| Parameter | Type | Waarden | Beschrijving |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Welke locaties teruggegeven worden: locaties die open zijn voor verhuur, locaties die open zijn voor transfers, of alle actieve locaties (standaard: `both`). |

Alleen actieve locaties worden teruggegeven, gesorteerd op volgnummer en daarna op naam.

---

## 📤 2. Voorbeeld van de responsstructuur

De respons is een eenvoudige JSON-array:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Waarden komen rechtstreeks uit de database, dus getallen komen binnen als strings. `type` is de typesleutel (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` of een aangepaste sleutel).

---

## ⚡ 3. Prestaties en caching

Omdat de gegevens van de locatielijst zelden veranderen, slaat `LocationProvider` de lijst één uur in de cache op, per `service_type`. Een locatie opslaan of verwijderen in het scherm Locaties leegt de cache.

---

## 🛠️ 4. Beheer-endpoints (scherm Locaties)

Het scherm Locaties leest en schrijft via deze routes. Ze vereisen allemaal de capability `manage_options` en een REST-nonce. Ze vervangen de oude formulierhandlers, die nog één release blijven bestaan.

| Methode en pad | Doel |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Alle locaties met wat ze gebruikt, de kaarttellingen, de typelijst en de stadslijst. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Een locatie toevoegen (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Een locatie bijwerken. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Een locatie verwijderen (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Alle routes met hun voertuigen en de kaarttellingen. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Een route toevoegen (201). Als `with_reverse` is ingesteld, wordt de terugweg ook toegevoegd en bevat de respons `item` en `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Een route bijwerken. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Een route verwijderen (204). |

**Body van een locatie:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Body van een route:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` of `calculated`), `base_price`, `min_price`, `max_price`, `is_featured`, en `with_reverse` bij een nieuwe route.

### Fouten

- **422:** Er is een regel overtreden. De foutgegevens bevatten het `field` waar de fout bij hoort, bijvoorbeeld een route met hetzelfde vertrek- en aankomstpunt, een tweede route voor hetzelfde paar, een leeg `base_price`, of een `max_price` lager dan de prijs. Als de terugweg van een nieuwe route geweigerd zou worden, wordt geen van beide routes opgeslagen.
- **409 `in_use`:** De locatie of route wordt nog gebruikt (routes, voertuigen, aanbieders, transferboekingen of de instelling voor de standaard verhuurlocatie bij een locatie; voertuigen bij een route). Het bericht noemt wat het gebruikt, en de foutgegevens bevatten de aantallen.
- **404:** De locatie of route bestaat niet.

---

## 🚀 5. Operationele opmerkingen
- **Transfer-integratie:** Berekeningen van transferafstand en -prijs werken met de ID's die dit endpoint teruggeeft.
- **Zoekformulieren:** De velden `name` en `city` vullen de locatielijsten in de zoekformulieren.

## Samenvatting van de sectie
- Het endpoint Locaties vormt de basis van alle locatiegebaseerde modules.
- Het filtert op diensttype (`rental`, `transfer`, `both`) en wordt een uur in de cache opgeslagen.
- Met de beheerroutes voor plaatsen kan het scherm Locaties locaties en routes toevoegen, wijzigen en verwijderen, en een verwijdering weigeren zolang iets het record nog gebruikt.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parameters, toegang en respons in overeenstemming gebracht met de code; beheerroutes voor plaatsen toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Ondersteuning voor coördinaten, filters op diensttype en details over caching toegevoegd. |
