---
title: "Zoekresultaten"
description: "Gebruikershandleiding en technische referentie voor de module Zoekresultaten."
sidebar_position: 14
---
![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Zoekresultaten als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Zoekresultaten

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Zoekresultaten is ontworpen om zoekresultaten voor **voertuigen** te beheren en aan bezoekers van het MHM Rentiva-platform te tonen.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-search-results.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_search_results layout="grid"]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Search Results"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `layout` | `grid` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `show_filters` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `results_per_page` | `12` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_pagination` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_sorting` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_view_toggle` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_favorite_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_compare_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_booking_button` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_price` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_title` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_features` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_rating` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `show_badges` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `default_sort` | `price_asc` | De eerste sorteervolgorde: `relevance`, `price_asc`, `price_desc`, `name_asc`, `name_desc` of `year_desc`. Vervangt `order` en `orderby`, die 6.2.0 niet meer leest. |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** lay-out met één kolom.
- **Tablet (onder 782px):** geoptimaliseerde weergave.
- **Desktop:** volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** statische bestanden worden alleen geladen op pagina's waar de module wordt gebruikt.

## Filters in de zijbalk

### Locatiefilter (meervoudige selectie)

Vanaf v4.22.1 gebruikt het locatiefilter **selectievakjes** in plaats van keuzerondjes. Hierdoor kunnen gebruikers meerdere locaties tegelijk selecteren. Geselecteerde locaties worden opgevraagd met een `IN()` SQL-clausule.

- Enkele selectie: als je één locatie selecteert, worden alleen voertuigen op die locatie weergegeven.
- Meervoudige selectie: als je meerdere locaties selecteert, worden voertuigen getoond die op een van de geselecteerde locaties beschikbaar zijn.
- **Gegroepeerd per stad:** als de locaties in meer dan één stad liggen, toont het filter alleen de stadskoppen met een aantal, bijvoorbeeld "Ankara (2)"; als je op een kop drukt, worden de locaties van die stad geopend. De stad van een geselecteerde locatie is open wanneer de pagina laadt, en locaties zonder stad staan als laatste onder **Anders**. Op een site met één stad blijft de lijst plat.
- **Lange namen:** een lange locatienaam loopt door op de volgende regel zonder het selectievakje te verkleinen, de genummerde locaties van een stad staan in natuurlijke volgorde (Filiaal 2 vóór Filiaal 10), en een lange stadsnaam loopt door terwijl het aantal en de pijl zichtbaar blijven.

![Locatiefilter gegroepeerd per stad](/img/docs/screens/sc-search-results-city-filter.webp)

*Zoekresultaten: het filter voor de ophaallocatie gegroepeerd per stad, met één stad geopend*

## Voertuigkaarten en problemen met data

- **Verplichte diensten in het totaal:** wanneer de pagina met data wordt geopend (bijvoorbeeld vanuit een zoekopdracht), toont elke kaart het totaal voor de periode. Als je bepaalde extra diensten als verplicht hebt gemarkeerd, noemt een regel onder het totaal deze diensten, bijvoorbeeld "Verplichte dienst inbegrepen: Volledige verzekering 25" (meerdere diensten worden met komma's en één gezamenlijk bedrag vermeld; een dienst per dag wordt vermenigvuldigd met het aantal dagen). Een kaart zonder data toont de dagprijs en geen dergelijke regel.
- **Dagprijs met data:** wanneer er data zijn gekozen, komt de dagprijs op een kaart uit dezelfde berekening als het totaal, zodat seizoens- en weekendtarieven in beide zichtbaar zijn.
- **Dealerregel (Pro):** onder de titel van een huurvoertuig dat bij een aanbieder hoort, toont de kaart een label **Dealer**, de naam van de aanbieder (een link naar het profiel van de aanbieder) en de beoordeling als die er is. Ontwikkelaars kunnen daar hun eigen regel weergeven met het filter `mhmrentiva_vehicle_card_dealer_line` (zie [Hooks en filters](../../04-developer/core/hooks-and-filters.md)).
- **Voorbeeld in de blokeditor:** het voorbeeld van de zoekresultaten in de blokeditor toont de vergelijkingsbalk niet meer.
- **Lay-out van prijs en knop:** de breedte van de kaart zelf bepaalt de lay-out. In een smalle kaart (bijvoorbeeld uitgelichte voertuigen op de homepage, of een voertuigenpagina met drie kolommen) staat de prijs boven de knop **Boeking maken**; in een brede kaart (bijvoorbeeld zoekresultaten met data) staan ze naast elkaar. Kaarten in dezelfde rij zien er altijd hetzelfde uit.
- **Getalnotatie:** kilometerstand en motorinhoud volgen de taal van de pagina: Engels "18,500 km" en "1.6 L", Turks "18.500 km" en "1,6 L".

- **Problemen met data:** als de data niet geboekt kunnen worden (inleveren vóór ophalen, of een ophaaltijd die al voorbij is), meldt de pagina dit in een melding boven de lijst ("De inleverdatum moet na de ophaaldatum liggen." of "De ophaaltijd is al verstreken. Kies een latere datum of tijd.") met een link **Data wijzigen**. De pagina meldt niet "geen voertuigen beschikbaar"; bij een datum in het verleden worden de voertuigen in plaats daarvan zonder data weergegeven.
- **Meerdere talen:** op een site met Polylang of WPML toont de filterzijbalk de namen van brandstof, transmissie en categorieën in de eigen taal van elke bezoeker. Zie [Veelvoorkomende problemen](../../06-faq/common-issues.md).
- **Data die je instellingen niet toestaan (sinds 6.8.0):** dezelfde melding verschijnt bij een zoekopdracht voor dezelfde dag terwijl boeken op dezelfde dag is uitgeschakeld, en bij een ophaalmoment na **Dagen vooruit boeken**. Voertuigen tonen hun dagprijs, zonder totaal, en hun links bevatten geen data.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** alle containers beginnen met de class `.mhm-rentiva-search-results-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.
- **Beschikbaarheidsquery:** `QueryHelper::get_availability_subquery()` is beschermd tegen lege datumparameters. `strtotime('')` geeft in PHP de tijdstempel van vandaag terug in plaats van `false`; dit is opgelost in v4.22.1. Wanneer een lege datum wordt doorgegeven, wordt het beschikbaarheidsfilter uitgeschakeld.
- **Locatiequery:** `QueryHelper::get_location_subquery()` accepteert zowel enkele (`int`) als meerdere (`array`) locatie-ID's.

## Samenvatting van de sectie
- De pagina Zoekresultaten is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 27.12.2026 | 6.8.0 | Zoekopdrachten op data die niet geboekt kunnen worden, vermelden de reden en tonen dagprijzen. |
| 23.12.2026 | 6.7.0 | Voertuigen die gelijk zijn in de gekozen sortering, behouden één volgorde (nieuwste eerst) over alle resultaatpagina's. |
| 03.12.2026 | 6.5.2 | Locatiefilter gegroepeerd per stad; lange namen lopen door. |
| 02.12.2026 | 6.5.1 | Dagprijs met data gebruikt dezelfde berekening als het totaal; Dealerregel (Pro). |
| 18.11.2026 | 6.4.0 | Regel voor verplichte diensten, kaartlay-out, melding bij problemen met data en meertalige filternamen. |
| 11.10.2026 | 6.2.0 | Waarden van `default_sort` gedocumenteerd; vervangt `order` / `orderby`, die 6.2.0 niet meer leest. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.22.1 | Locatiefilter gewijzigd van keuzerondje naar selectievakje (meervoudige selectie). Beschikbaarheidsquery beschermd tegen lege data. Informatie over QueryHelper toegevoegd aan Opmerkingen voor ontwikkelaars. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
