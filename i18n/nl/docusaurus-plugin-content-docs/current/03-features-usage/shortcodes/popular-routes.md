---
title: "Populaire routes"
description: "Gebruikershandleiding en technische referentie voor de etalagemodule Populaire routes."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Populaire routes — de etalage op de homepage voor VIP-transferroutes — en behandelt het dagelijks gebruik, de volledige attribuutreferentie en de uitbreidingspunten voor ontwikkelaars.

Geïntroduceerd in [v4.34.0](/blog/rentiva-v4.34.0-release); klikbare kaarten + vooraf invullen via deep-link kwamen erbij in [v4.34.1](/blog/rentiva-v4.34.1-release).
:::

# 🌟 Populaire routes

## Inhoud
- Wat deze module is
- Beheerworkflow — routes vastzetten
- Gebruik aan de frontend (shortcode / Gutenberg-blok / Elementor-widget)
- Attribuutreferentie (16 attributen)
- Klikgedrag van kaarten — vooraf invullen via deep-link
- Uitbreidingspunten voor ontwikkelaars (filterhooks)
- Gedrag in Lite vs Pro
- Lege toestand

De module Populaire routes toont je sterkste VIP-transferroutes op de homepage als A → B-kaarten (vertrekpunt → bestemming, gemiddelde duur, afstand, vanafprijs). Elke kaart is een klikbare link die via een deep-link naar het zoekformulier voor transfers leidt, met het gekozen vertrekpunt en de gekozen bestemming al geselecteerd, zodat de bezoeker alleen nog datum/tijd hoeft toe te voegen en te verzenden.

## Wat deze module is

Een **conversie-oppervlak voor de transfermodule**, geen zoekinterface. De transfermodule bevat al het zoekformulier (`[rentiva_transfer_search]`) en de resultatenlijst (`[rentiva_transfer_results]`). Populaire routes is de voorafgaande duw die bezoekers laat weten dat VIP-transfer wordt aangeboden en hun een pad van één klik geeft van "ik zie een route die ik wil" naar "het zoekformulier heeft die al geselecteerd".

Drie weergaveoppervlakken delen één canonieke renderer (Render Parity-contract):

| Oppervlak | Identificatie |
| :--- | :--- |
| Shortcode | `[rentiva_popular_routes]` |
| Gutenberg-blok | `mhm-rentiva/popular-routes` (met de titel "MHM Popular Transfer Routes") |
| Elementor-widget | `mhmrentiva_popular_routes` (met de titel "MHM Popular Routes") |

Het blok en de widget delegeren naar de shortcode via `do_shortcode()`. Wat de shortcode ook weergeeft, het blok en de widget geven het identiek weer — geen dubbel codepad.

## Beheerworkflow — routes vastzetten

De module leest uit je transferroutes — er is geen aparte gegevensbron voor "populaire routes". Je bepaalt welke routes populair zijn door een vakje aan te vinken.

### 1. Definieer je routes

Ga naar **MHM Rentiva → Locaties** en open het tabblad **Routes**. Maak of bewerk routes op de gebruikelijke manier: kies het vertrek- en aankomstpunt, stel afstand en duur in, kies een prijsmethode (vaste prijs of per kilometer) en voer de prijs in. Zie [Transferroutes](../transfer-routes.md).

### 2. Zet de routes vast die je op de homepage wilt

Het routeformulier heeft een selectievakje:

> **Etalage**
>
> Wordt als eerste getoond in de sectie met populaire routes.

Vink het vakje aan en sla op. De route krijgt nu het label "In de etalage" in de routelijst en wordt bovenaan vastgezet in de sectie Populaire routes op elk oppervlak dat de shortcode/het blok/de widget weergeeft. Op de kaart zien bezoekers een label "Uitgelicht".

De transient-cache (TTL van 1 uur) wordt automatisch ongeldig gemaakt bij elke keer opslaan en verwijderen, zodat wijzigingen bij het volgende paginaverzoek live gaan.

## Gebruik aan de frontend

### Shortcode

Plaats de shortcode in een willekeurige pagina of bericht:

```shortcode
[rentiva_popular_routes]
```

Dit geeft de standaardweergave — zes kaarten, drie kolommen op desktop, sorteervolgorde "uitgelicht eerst", alle zichtbaarheidsopties aan, licht thema.

Een uitgebreider geconfigureerd voorbeeld:

```shortcode
[rentiva_popular_routes
    columns="3"
    limit="6"
    order="featured"
    heading="Popüler Transfer Rotaları"
    subheading="En çok tercih edilen güzergahlar"
    filter_origin_city="Istanbul"
    show_view_all="true"]
```

### Gutenberg-blok

Voeg het blok **MHM Popular Transfer Routes** toe via de blok-inserter (categorie: Widgets). De inspector-instellingen zijn gegroepeerd in vier panelen:

| Paneel | Instellingen |
| :--- | :--- |
| Lay-out | Kolommen (2/3/4), maximum aantal kaarten, thema (licht/donker) |
| Kop | Titel, ondertitel, schakelaar "Alles bekijken", overschrijving van de URL voor "Alles bekijken" |
| Sorteren & filters | Sorteervolgorde (5 opties), schakelaar alleen vastgezette routes, filter op stad van vertrek, filter op type vertrekpunt |
| Kaartweergave | Duur tonen, afstand tonen, verkeersopmerking tonen, vanafprijs tonen, valutasymbool |

Het blok gebruikt `ServerSideRender`, zodat de voorvertoning in de editor exact overeenkomt met de live frontend.

### Elementor-widget

Voeg de widget **MHM Popular Routes** toe via het Elementor-paneel (categorie: MHM Rentiva). Dezelfde vier instellingssecties zijn beschikbaar, plus de standaard stijlinstellingen voor de wrapper van Elementor (marge, padding, kleur, typografie).

## Attribuutreferentie

Alle 16 attributen accepteren de canonieke snake_case-vorm (gebruikt door de shortcode) en een camelCase-alias (gebruikt door het blok / de widget). De CAM (Canonical Attribute Mapper) van de plugin normaliseert beide naar dezelfde interne vorm.

| Attribuut | Standaard | Type | Doel |
| :--- | :--- | :--- | :--- |
| `limit` | `6` | int (1-50) | Maximum aantal weergegeven kaarten. |
| `columns` | `3` | enum | Rasterkolommen op desktop: `2`, `3` of `4`. Tablet altijd 2, mobiel altijd 1. |
| `order` | `featured` | enum | `featured` / `price_asc` / `price_desc` / `alphabetical` / `newest` |
| `heading` | "Populaire routes" | string | Titel van de sectie (vertaalbaar). |
| `subheading` | "Meest gekozen VIP-transferroutes" | string | Ondertitel van de sectie (vertaalbaar). |
| `show_view_all` | `true` | bool | Toon de link "Transfers zoeken" in de kop van de sectie. |
| `view_all_url` | leeg | url | Overschrijf het doel van de link. Als dit leeg is, wordt het filter `mhmrentiva_popular_routes_view_all_url` gebruikt; als dat ook leeg is, wordt de link verborgen. |
| `show_duration` | `true` | bool | Toon de regel "Ca. X min" op elke kaart. |
| `show_distance` | `true` | bool | Toon de regel "X km" op elke kaart. |
| `show_traffic_note` | `true` | bool | Toon de disclaimer "Kan variëren door verkeer". |
| `show_price` | `true` | bool | Toon de regel met de vanafprijs op elke kaart. |
| `currency_symbol` | `₺` | string | Voorvoegsel voor de prijs (één teken of korte code). |
| `filter_origin_city` | leeg | string | Toon alleen routes waarvan de vertreklocatie in deze stad ligt (niet hoofdlettergevoelig). |
| `filter_origin_type` | leeg | enum | Toon alleen routes waarvan het vertrekpunt van dit type is — een opgeslagen locatietype: `airport` / `hotel` / `port` / `station` / `city_center` / `hospital`, of een aangepast type dat je hebt toegevoegd. Sinds Pro 6.3.0 tonen de editors deze types; de oude vaste opties `train` en `marina` kwamen met geen enkele locatie overeen en zijn verwijderd. |
| `featured_only` | `false` | bool | Toon alleen routes waarbij **Etalage** is aangevinkt. |
| `theme` | `light` | enum | `light` / `dark` (licht is de in productie geteste standaard). |

### Details van de sorteervolgorde

- **`featured`** — eerst vastgezette routes (in `created_at DESC`-volgorde binnen de vastgezette set), daarna niet-vastgezette routes (ook `created_at DESC`). Dit is de standaard en de bedoelde volgorde voor de etalage.
- **`price_asc`** / **`price_desc`** — sorteert oplopend of aflopend op `min_price` (berekende prijs) of `base_price` (vaste prijs).
- **`alphabetical`** — sorteert op naam van het vertrekpunt en daarna op naam van de bestemming.
- **`newest`** — puur `created_at DESC`, ongeacht of de route is vastgezet.

### Pictogrammen per type vertrekpunt

Bovenaan de kaart, naast de stad, toont een pictogram het type van de vertreklocatie:

| Type | Standaardpictogram |
| :--- | :--- |
| `airport` | ✈️ |
| `station` | 🚆 |
| `hotel` | 🏨 |
| `port` | ⛵ |
| `city_center` | 🏙️ |
| (overig) | ↗ |

Overschrijf de toewijzing met het filter `mhmrentiva_popular_routes_type_icon` (zie Uitbreidingspunten voor ontwikkelaars hieronder).

## Wat een kaart toont

Elke kaart is één link. Van boven naar beneden toont deze:

- het typepictogram van het vertrekpunt en de stad (in hoofdletters), en een label **Uitgelicht** bij etalageroutes;
- de route als "van — naar";
- de geschatte duur en de afstand (als die zijn ingeschakeld);
- **Vanaf** en de prijs (als de prijs is ingeschakeld);
- **Voertuigen bekijken →**.

## Klikgedrag van kaarten — vooraf invullen via deep-link

Elke kaart is omsloten door een `<a>`-element. Als je erop klikt, kom je op de zoekpagina voor transfers (bepaald via filters, zie hieronder) met de gekozen `origin_id` en `destination_id` toegevoegd als queryparameters:

```
.../transfer/?origin_id=73&destination_id=76
```

De shortcode voor het zoeken naar transfers leest deze queryparameters en selecteert vooraf de overeenkomende opties in de lijsten. De bezoeker ziet:

> **Van:** Istanbul Airport (IST)
> **Afzetpunt:** Taksim Office
> **Datum:** _(leeg — bezoeker vult in)_
> **Tijd:** 10:00

…en hoeft alleen nog een datum toe te voegen en te verzenden. Het pad van "klik op een kaart op de homepage" naar "resultaten bekijken" bestaat uit twee handelingen in plaats van vier.

Het vooraf invullen is **achterwaarts compatibel**: een zoekpagina voor transfers die zonder queryparameters wordt geladen, gedraagt zich precies zoals vóór v4.34.1. De wijziging is puur een toevoeging.

## Uitbreidingspunten voor ontwikkelaars

### Kaartopmaak

De kaarten gebruiken de classes `.rvs-transfer-routes`, `.rvs-transfer-routes__grid` en `.rvs-transfer-route` (met `.rvs-transfer-route__line`, `__meta` en `__go`). De oudere classes `mhm-popular-route-card*` en `mhm-popular-route-duration|distance` zijn verdwenen: aangepaste CSS of een thema dat daarop is gericht, moet worden bijgewerkt.

### `mhmrentiva_popular_routes_view_all_url`

Filter voor het doel van de **link in de kop van de sectie** (link "Transfers zoeken"). Geretourneerd door `resolve_view_all_url()`.

```php
add_filter('mhmrentiva_popular_routes_view_all_url', function ($url) {
    return home_url('/transfer/');
});
```

Als dit filter een lege waarde retourneert, wordt de link in de kop van de sectie verborgen — handig voor installaties die nog geen zoekpagina voor transfers hebben.

### `mhmrentiva_popular_routes_search_url`

Filter voor de basis-URL van het **klikdoel van de kaart** (geïntroduceerd in v4.34.1). Onafhankelijk van de link in de kop van de sectie, zodat thema's ze naar verschillende pagina's kunnen leiden.

```php
add_filter('mhmrentiva_popular_routes_search_url', function ($url) {
    return home_url('/transfer-search/');
});
```

Als dit leeg is, wordt teruggevallen op het filter `mhmrentiva_popular_routes_view_all_url`, dat zelf terugvalt op `home_url('/transfer/')`.

### `mhmrentiva_popular_routes_type_icon`

Filter het pictogram voor het type vertrekpunt. Ontvangt het standaardpictogram en de slug van het type.

```php
add_filter('mhmrentiva_popular_routes_type_icon', function ($icon, $type) {
    if ($type === 'airport') {
        return '🛫';
    }
    return $icon;
}, 10, 2);
```

Handig als de huisstijl andere emoji of korte teksttekens wil.

### `TransferRouteProvider::get_popular_routes()`

De repository-class maakt deel uit van de min of meer publieke API. Deze accepteert een opgeschoonde argumentenarray en retourneert route-objecten met gekoppelde gegevens van vertrekpunt/bestemming. Thema's die hun eigen kaartopmaak willen weergeven, kunnen deze direct aanroepen:

```php
$routes = \MHMRentiva\Admin\Transfer\Engine\TransferRouteProvider::get_popular_routes([
    'limit'              => 6,
    'order'              => 'featured',
    'featured_only'      => false,
    'filter_origin_city' => 'Istanbul',
    'filter_origin_type' => 'airport',
]);

foreach ($routes as $route) {
    // $route->origin_name, $route->destination_name, $route->min_price,
    // $route->is_featured, $route->origin_type, etc.
}
```

Het queryresultaat wordt 1 uur in de transient-cache bewaard. Het aanroepen van `TransferRouteProvider::clear_cache()` maakt alle gecachte varianten ongeldig — het opslaan of verwijderen van een route doet dit automatisch.

## Gedrag in Lite vs Pro

VIP-transfer, en daarmee deze shortcode, wordt geleverd met MHM Rentiva Pro en wordt beschikbaar met elke actieve Pro-licentie. Er is geen limiet op routes: de beheerder kan zoveel routes definiëren als nodig, en de sectie toont zoveel kaarten als het attribuut `limit` vraagt (standaard 6, maximaal 50). Zonder actieve Pro-licentie geeft de tag niets weer.

## Lege toestand

Als geen enkele route door het geschiktheidsfilter komt (beide eindpunten `is_active=1` EN `allow_transfer=1`, plus eventuele door de gebruiker opgegeven filters), geeft de sectie **helemaal niets** weer — geen placeholder "Binnenkort beschikbaar...", geen leeg raster, geen ruis in de console. Nieuwe installaties zien er netjes uit; gevulde installaties tonen alleen wat ze hebben.

Dit is bewust zo. Een lege maar aanwezige sectie oogt kapot; een ontbrekende sectie valt niet op.

## Zie ook

- [Release notes v4.34.0](/blog/rentiva-v4.34.0-release) — oorspronkelijke introductie van de functie
- [Release notes v4.34.1](/blog/rentiva-v4.34.1-release) — klikbare kaarten + vooraf invullen via deep-link
- [Release notes v4.34.2](/blog/rentiva-v4.34.2-release) — hotfix voor de styling van pictogrammen op transferkaarten
- [Shortcode voor het zoeken naar transfers](./transfer-search) — het formulier waarnaar Populaire routes via deep-links leidt
- [Shortcode voor transferresultaten](./transfer-results) — de resultatenpagina die na het verzenden van de zoekopdracht wordt weergegeven
- [VIP-transfermodule](../vip-transfer) — handleiding voor de bredere transferfunctie
