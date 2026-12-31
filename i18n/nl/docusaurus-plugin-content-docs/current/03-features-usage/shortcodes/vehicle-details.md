---
title: "Voertuigdetails"
description: "Gebruikshandleiding en technische referentie voor de module Voertuigdetails."
sidebar_position: 20
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Voertuigdetails als standaardreferentie en behandelt zowel technische als operationele aspecten.
:::

# 🚗 Voertuigdetails

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Voertuigdetails is bedoeld om detailinformatie over **voertuigen** te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-vehicle-details.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Vehicle Details"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Bepaalt het **functie**filtergedrag van de module. |
| `show_gallery` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_features` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_pricing` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_calendar` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_price` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_favorite_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_compare_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** lay-out met één kolom.
- **Tablet (onder 782px):** geoptimaliseerde weergave.
- **Desktop:** volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** databasequery's worden door het systeem geoptimaliseerd en in de cache opgeslagen.
- **Voorwaardelijk laden:** statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

## Goed om te weten

- **Galerij:** de foto's staan in een raster van twee rijen. Bij vijf of meer foto's is de eerste groot en staan er vier kleine naast; zijn er meer dan vijf, dan staat in het laatste vakje "Alle foto's (N)". Bij één tot vier foto's houdt het raster dezelfde twee rijen (één foto vult de breedte; bij vier komt er een grote foto, twee vakjes ernaast en een brede foto eronder), zodat het boekingsvak niet omlaag wordt geduwd. Een klik opent de schermvullende viewer. Op een telefoon scrollen de foto's zijwaarts met een teller zoals "1 / 4".
- **Browsertitel:** het browsertabblad, een zoekresultaat en een gedeelde link tonen de naam van het voertuig, gevolgd door de sitenaam. Als het adres geen voertuig noemt, houdt de pagina haar eigen titel, en een SEO-plugin die de titel zelf instelt, houdt daar de controle over.
- **Bezette data:** als de pagina wordt geopend met data die al geboekt zijn (bijvoorbeeld vanuit een zoekopdracht), toont de boekingskaart de dagprijs in plaats van een totaal of aanbetaling, en stelt ze onder "Alternatieve voertuigen" maximaal twee vergelijkbare voertuigen voor die op die data vrij zijn. Elk heeft een knop **Dit voertuig selecteren** die de pagina van dat voertuig opent met dezelfde data. Wanneer de klant de data wijzigt, worden beschikbaarheid en prijs direct vernieuwd.
- **Vastgehouden dagen in de kalenders:** de ophaal- en inleverkalenders van de kaart markeren de dagen die door een andere boeking worden vastgehouden en de handmatig gesloten dagen zoals het [boekingsformulier](./booking-form.md) dat doet: rood, doorgestreept, niet selecteerbaar; het inleverbereik kan geen vastgehouden dag overschrijden; de dag waarop een andere huur begint, is de laatst mogelijke inleverdag, tot de starttijd van die huur; een dag met slechts een korte blokkering blijft open vóór en na die blokkering.
- **Huurdagen:** de boekingskaart volgt **Standaard aantal huurdagen** uit de boekingsinstellingen (nooit minder dan de minimale huurduur), net als de zoekbalk.
- **Verstreken of ongeldige data:** voor een ophaaltijd die al voorbij is of een inleverdatum vóór de ophaaldatum wordt geen prijs berekend; de kaart toont de reden ("The pickup time has already passed. Please choose a later date or time." / "Return date must be after pickup date.").
- **Telefoon:** de beschikbaarheidslegenda (Geselecteerd, Gedeeltelijk beschikbaar, Geboekt, Gesloten) loopt door op een tweede regel in plaats van buiten het scherm te vallen.
- **Getalnotatie:** kilometerstand en motorinhoud volgen de taal van de pagina ("18,500 km" en "1.6 L" in het Engels, "18.500 km" en "1,6 L" in het Turks).
- **Vraag stellen over dit voertuig (Pro):** onder het boekingsvak staat een regel die aangeeft wie antwoordt: de aanbieder (naam, beoordeling en "Antwoordt meestal binnen 2 uur" zodra de aanbieder minstens drie keer heeft geantwoord) of "Heb je een vraag? Het sitebeheer antwoordt." De knop **Vraag stellen over dit voertuig** opent het vraagformulier in Mijn account > Berichten; een bezoeker die niet is ingelogd, logt eerst in en komt dan terug bij het formulier. De regel wordt niet getoond bij je eigen aanbod of bij een aanbieder naar wie niet geschreven kan worden. Zie [Berichtensysteem](../messages.md).
- **Meerdere talen:** op een Polylang- of WPML-site verschijnt de beschikbaarheidsmelding in de eigen taal van elke bezoeker.
- **Geopend zonder data:** de boekingskaart begint op data waarop het voertuig vrij is.
- **Onbekend voertuig:** het adres van een voertuig dat niet bestaat of niet is gepubliceerd, toont de pagina "niet gevonden" (404) van je site.
- **Voorbeeldvoertuig:** bezoekers zien **Dit is een voorbeeldvoertuig en kan niet worden gehuurd.** in plaats van de boekingskaart. Zie [Voorbeeldvoertuigen](../setup-wizard.md#sample-vehicles).

## Notities voor ontwikkelaars

- **HTML-structuur:** alle containers beginnen met de class `.mhm-rentiva-vehicle-details-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Voertuigdetails is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslogboek
| Datum | Versie | Notitie |
|---|---|---|
| 27.12.2026 | 6.8.0 | Opent op vrije data; onbekend voertuig geeft 404; melding voor voorbeeldvoertuig. |
| 15.12.2026 | 6.6.2 | De kalenders van de kaart markeren dagen die door een andere boeking worden vastgehouden en handmatig gesloten dagen. |
| 02.12.2026 | 6.5.1 | Boekingskaart volgt Standaard aantal huurdagen. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galerij met één tot vier foto's, voertuignaam in de browsertitel, "Vraag stellen over dit voertuig" onder het boekingsvak. |
| 18.11.2026 | 6.4.0 | Suggesties bij bezette data, datummeldingen, getalnotatie en meertalige beschikbaarheidsmelding. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
