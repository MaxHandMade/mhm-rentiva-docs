---
title: "Aanbiedersoverzicht"
description: "Gebruikershandleiding en technische referentie voor de module Aanbiedersoverzicht: een openbare catalogus van actieve aanbieders met filters op stad, badge en beoordeling."
sidebar_position: 27
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Aanbiedersoverzicht: de openbare catalogus (alleen in Pro) op `/vendors/` (EN) / `/bayiler/` (TR) die elke actieve aanbieder toont, met filters op stad, badge en minimale beoordeling. Behandelt het dagelijks gebruik, de attribuutreferentie, schema/SEO en uitbreidingspunten voor ontwikkelaars.

Geïntroduceerd in [v4.38.0](/blog/rentiva-v4.38.0-release); pariteit in de levenscyclus van het aantal voertuigen, een strict-type-fix voor de paginering en pariteitscontroles voor SEO/cache zijn toegevoegd in [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 🗂️ Aanbiedersoverzicht

## Inhoud
- Wat deze module is
- URL-structuur (`/vendors/` EN, `/bayiler/` TR)
- Gebruik op de frontend (shortcode / Gutenberg-blok / Elementor-widget)
- Filter-UI (stad, badge, minimale beoordeling, sortering)
- Paginering
- Attribuutreferentie (8 attributen)
- Schema.org `ItemList` + `BreadcrumbList` JSON-LD
- Cachestrategie (transient van 30 minuten + invalidatie met prefix-wildcard)
- Uitbreidingspunten voor ontwikkelaars (5 filterhooks + `seo_disable` als noodschakelaar)
- Pro-afscherming in twee lagen
- Lege toestanden

Het Aanbiedersoverzicht maakt de ontdekkingscyclus van de marktplaats compleet. Profielpagina's bestaan al (geïntroduceerd in [v4.37.0](/blog/rentiva-v4.37.0-release)), maar zonder lijst zijn ze niet te bereiken. Het overzicht is die lijst: server-side gerenderd, werkt zonder JS, SEO-first, in Dokan-stijl.

## Wat deze module is

Een **ontdekkingspagina voor aanbieders**, vergelijkbaar met hoe `[rentiva_vehicles_grid]` een ontdekkingspagina voor voertuigen is. Klanten kennen de namen van aanbieders meestal niet vooraf; ze willen een lijst doorlopen, filteren op locatie en doorklikken naar een profiel. Het Aanbiedersoverzicht is die lijst, in een vorm die ook crawlers en schermlezers begrijpen.

Drie weergavemethoden delen één canonieke renderer (Render Parity-contract):

| Weergave | Identifier |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_directory]` |
| Gutenberg-blok | `mhm-rentiva/vendor-directory` (met de titel "MHM Vendor Directory") |
| Elementor-widget | `mhmrentiva_vendor_directory` (met de titel "MHM Vendor Directory") |

Het blok en de widget delegeren naar de shortcode via `do_shortcode()`. Wat de shortcode rendert, renderen het blok en de widget identiek — geen dubbel codepad.

Naast handmatige plaatsing registreert de module een **rewrite-regel** die automatisch een volledige pagina op `/{base}/` serveert — er is geen WordPress-pagina nodig.

## URL-structuur

Het basissegment is vertaalbaar:

| Taal | URL |
| :--- | :--- |
| EN (standaard) | `/vendors/` |
| TR | `/bayiler/` (`.po`-vertaling van `_x('vendors', 'URL slug', ...)`) |
| Aangepast | Overschrijven met de filter `mhmrentiva_vendor_directory_url_base` |

De basis staat naast (maar los van) de basis van het aanbiedersprofiel — het profiel betreft één aanbieder met een slug-capturegroep (`/vendor/{slug}/`), het overzicht gebruikt alleen de basis (`/vendors/`).

De status van filters, sortering en paginering wordt meegegeven in de querystring:

```
/vendors/?city=Istanbul&badge=verified&min_rating=4&sort=rating&paged=2
```

Elke combinatie is een unieke, indexeerbare URL — zoekmachines crawlen de volledige filtermatrix.

## Gebruik op de frontend

### Handmatige plaatsing (pagina of bericht)

Plaats de shortcode op een willekeurige pagina:

```shortcode
[rentiva_vendor_directory]
```

Dit rendert de standaardweergave: 12 aanbieders per pagina, sortering op beoordeling aflopend, alle UI-onderdelen zichtbaar.

Geconfigureerd voorbeeld:

```shortcode
[rentiva_vendor_directory
    per_page="12"
    default_sort="rating"
    show_filter_bar="yes"
    show_breadcrumb="yes"
    show_pagination="yes"
    empty_message="Şu an aktif bayi bulunmuyor."]
```

### Gutenberg-blok

Voeg het blok **MHM Vendor Directory** toe via de inserter (categorie: Widgets). De Inspector-instellingen bieden elk shortcode-attribuut aan via Inspector-panelen.

### Elementor-widget

Voeg de widget **MHM Vendor Directory** toe vanuit het Elementor-paneel (categorie: MHM Rentiva). Automatisch gelijkgetrokken instellingen komen overeen met de shortcode-attributen.

## Filter-UI

De standaard filterbalk is een horizontale rij van vier `<select>`-dropdowns + een verzendknop "Toepassen" (`<form method="get">`). Elk element is een native HTML-element — het formulier werkt zonder JavaScript. De JS-laag (indien ingeschakeld) voegt als progressive enhancement een optionele automatische verzending bij het `change`-event toe.

| Element | Queryparameter | Opties |
| :--- | :--- | :--- |
| Stad | `city` | Alle steden (hoofdvestigingen van aanbieders ∪ ophaallocaties van voertuigen, uniek) |
| Badge | `badge` | Alle aanbieders / Alleen geverifieerd / Alleen nieuw |
| Minimale beoordeling | `min_rating` | Alle beoordelingen / 3+ sterren / 4+ sterren / 5 sterren |
| Sorteren | `sort` | Hoogst beoordeeld (standaard) / Nieuwste / A → Z |

Op mobiel (≤600px) klapt de filterbalk in tot twee knoppen ("Filter (N)" + "Sorteren") die een schermvullend paneel openen via een native `<details>`-element — nog steeds zonder JS.

### Standaardsortering: beoordeling aflopend, bij gelijke stand de nieuwste eerst

Aflopend op beoordeling is de standaard omdat de sterkste aanbieders zo bovenaan komen. Bij aanbieders zonder beoordelingen (of met identieke beoordelingen) beslist `user_registered` aflopend — nieuwere accounts verschijnen bij dezelfde beoordeling boven oudere, zodat een nieuwe marktplaats niet stilstaand aanvoelt.

## Wat het overzicht toont

Elke kaart toont de foto van de aanbieder, de naam, de stad en het aantal voertuigen, het label **Geverifieerde aanbieder** of **Nieuwe aanbieder**, de beoordeling met het aantal reviews, en **Profiel bekijken →**. Onder het raster legt een notitie de badge uit: *de badge "Geverifieerde aanbieder" wordt toegekend aan bedrijven die minstens N dagen aanbieder zijn, een vertrouwensscore van minstens N hebben en minstens N afgeronde huurperiodes; de overige worden getoond als "Nieuwe aanbieder"* (standaard 180 dagen, 80 en 10; stel ze in onder **Instellingen > Marktplaats voor aanbieders**). Een aanbieder heeft een openbaar profieladres nodig om gelinkt te worden; zonder dat adres wordt een gewone kaart getoond. Een aanbieder krijgt dat adres wanneer je zijn aanvraag goedkeurt.

## Paginering

Klassieke paginering met paginanummers (knoppen voor vorige en volgende en *Pagina 1 / 3*) — queryparameter `?paged=N`, geen AJAX. De standaard is 12 per pagina (4 kolommen × 3 rijen op desktop, 2 × 6 op tablet, 1 × 12 op mobiel). De selector `.current` is afgebakend onder `.mhm-vendor-directory-pagination` om te voorkomen dat `.current`-regels van het thema de opmaak overnemen (gecontroleerd in regressietests sinds [v4.38.1](/blog/rentiva-v4.38.1-release)).

## Attribuutreferentie

Alle 9 attributen accepteren de canonieke snake_case-vorm (gebruikt door de shortcode) en een camelCase-alias (gebruikt door het blok / de widget).

| Attribuut | Standaard | Type | Doel |
| :--- | :--- | :--- | :--- |
| `per_page` | `12` | int (1-50) | Kaarten per pagina. Wordt binnen het bereik begrensd. |
| `default_sort` | `rating` | enum | Standaardsortering als `?sort=` ontbreekt. Opties: `rating`, `newest`, `alpha`. |
| `show_filter_bar` | `yes` | bool | Toon de filterbalk boven het raster. |
| `show_breadcrumb` | `yes` | bool | Toon de `Anasayfa › Bayiler`-breadcrumb van de plugin (automatisch uitgeschakeld als een SEO-plugin actief is — zie Schema/SEO hieronder). |
| `show_pagination` | `yes` | bool | Toon de paginanummernavigatie onder het raster. |
| `show_heading` | `no` | bool | Toon de eigen kop **Aanbieders** van de pagina met daarnaast een knop **Word aanbieder** (de knop leidt naar het aanvraagformulier en wordt alleen getoond aan bezoekers die mogen aanvragen). De automatische `/vendors/`-pagina schakelt dit in. |
| `empty_message` | leeg | string | Overschrijf de tekst "No vendors matched these criteria." (lege filterresultaat-tak). |
| `class` | leeg | string | Extra CSS-klasse(n) op de wrapper. Meerdere tokens toegestaan; elk wordt afzonderlijk opgeschoond. |
| `id` | leeg | string | DOM-id op het wrapper-element. Opgeschoond via `sanitize_html_class()`. |

## Schema.org `ItemList` + `BreadcrumbList` JSON-LD

De module geeft voor de overzichtspagina twee `<script type="application/ld+json">`-blokken uit in `<head>`:

- **`ItemList`** — geordende lijst van profiel-URL's van aanbieders (alleen de gerenderde pagina, niet de volledige resultatenset, om de payload beperkt te houden).
- **`BreadcrumbList`** — het `Home › Vendors`-pad, gelijk aan de zichtbare breadcrumb.

De JSON-codering gebruikt `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — Turkse tekens blijven behouden, kwaadaardige `</script>`-injecties worden hex-gecodeerd.

### Detectie van SEO-plugins — wijkt automatisch

Zowel de JSON-LD-uitvoer als de zichtbare breadcrumb zijn **inactief zodra een grote SEO-plugin actief is**. De gedetecteerde plugins:

- Yoast SEO (constante `WPSEO_VERSION` of klasse `WPSEO_Frontend`)
- Rank Math (constante `RANK_MATH_VERSION` of klasse `RankMath`)
- All in One SEO (constante `AIOSEO_VERSION` of klasse `AIOSEO\Plugin\AIOSEO`)
- SEOPress (constante `SEOPRESS_VERSION`)
- The SEO Framework (constante `THE_SEO_FRAMEWORK_VERSION`)
- SmartCrawl (constante `SMARTCRAWL_VERSION` of klasse `Smartcrawl_Init`)

Google bestraft dubbele schema's, en deze plugins hebben uitgebreidere instellingenschermen dan de onze, dus we laten het aan hen over. De detectie draait zowel bij de vroege return in `register()` (sinds [v4.38.1](/blog/rentiva-v4.38.1-release)) als in elke callback als defensieve tweede laag (voor het geval een SEO-plugin pas laadt nadat onze koppelingen zijn uitgevoerd).

De paginatitel (standaard: `Vendors — {site name}`) en de metabeschrijving (standaard: `Discover all our vendors. {N} vendors · {M} vehicles`) volgen dezelfde detectie — ze worden alleen uitgegeven als er geen SEO-plugin actief is. Je kunt beide standaardwaarden via een filter overschrijven (zie Uitbreidingspunten voor ontwikkelaars).

## Cachestrategie

Elke unieke combinatie van filter + sortering + pagina wordt gecachet in een transient met een TTL van 30 minuten:

```
mhmrentiva_vendor_dir_{md5(query_args)}
```

De invalidatie is een **deelverzameling van de invalidator van het aanbiedersprofiel** — alleen velden die de lijst in het overzicht beïnvloeden leiden tot leegmaken:

- wijziging van user_meta `_mhmrentiva_vendor_status` (actief ↔ geschorst)
- wijziging van user_meta `_mhmrentiva_vendor_city` (filterdropdown + resultatenset per stad)
- wijziging van user_meta `_mhmrentiva_vendor_reliability_score` (groepen van het badgefilter)
- `save_post_mhmrentiva_vehicle` (voertuig toevoegen/verwijderen wijzigt vehicle_count + verzameling steden)
- `mhmrentiva_vehicle_lifecycle_changed` (actief/ingetrokken/gepauzeerd beïnvloedt opname)
- `transition_comment_status` (goedkeuring van een review wijzigt de geaggregeerde beoordeling)
- `profile_update` (wijziging van de weergavenaam beïnvloedt het kaartlabel + alfabetische sortering)

Wijzigingen in de bio en het uploaden van avatars worden **bewust niet geïnvalideerd** — de kaarten in het overzicht tonen die velden niet, dus leegmaken zou daar verspild werk zijn. De cache staat voor een SQL-`DELETE` met prefix-wildcard (één query verwijdert in één keer elke gecachete variant).

Als de levenscyclusstatus niet echt verandert, doet de invalidator niets (gelijk aan de no-op bij de reactiestatus sinds [v4.38.1](/blog/rentiva-v4.38.1-release)) — het opnieuw opslaan van voertuigen zonder levenscyclusovergangen maakt de cache dus niet ongedaan.

## Uitbreidingspunten voor ontwikkelaars

### `mhmrentiva_vendor_directory_url_base`

Overschrijf het basissegment van de URL. Handig voor aangepaste marktplaats-slugs.

```php
add_filter('mhmrentiva_vendor_directory_url_base', function ($base) {
    return 'firmalar';
});
```

De watcher voor taalwijzigingen detecteert de nieuwe waarde en ververst de rewrite-regels automatisch.

### `mhmrentiva_vendor_directory_per_page`

Overschrijf het maximum per pagina van buiten de shortcode. Zo kun je een sitebreed beleid instellen zonder elke blok-/widgetinstantie te bewerken.

```php
add_filter('mhmrentiva_vendor_directory_per_page', function () {
    return 24;
});
```

### `mhmrentiva_vendor_directory_empty_message`

Filter de tekst "geen aanbieders gevonden". Twee contexten:

- Leeg filterresultaat (de gebruiker heeft gefilterd tot nul resultaten)
- Sitebreed nul (nergens actieve aanbieders)

Overschrijf op basis van de context:

```php
add_filter('mhmrentiva_vendor_directory_empty_message', function ($message, $context) {
    if ($context === 'site_wide_zero') {
        return 'Henüz kayıtlı bayimiz yok. Yakında!';
    }
    return $message;
}, 10, 2);
```

### `mhmrentiva_vendor_directory_page_title`

Overschrijf de paginatitel (standaard: `Vendors — {site name}`). Geretourneerd door `VendorDirectorySeo::build_title()`. Inactief als een SEO-plugin actief is.

### `mhmrentiva_vendor_directory_meta_description`

Overschrijf de metabeschrijving. De filter ontvangt drie argumenten — standaardtekst, aantal aanbieders, aantal voertuigen — zodat je contextafhankelijke tekst kunt opbouwen.

```php
add_filter('mhmrentiva_vendor_directory_meta_description',
    function (string $default, int $vendor_count, int $vehicle_count): string {
        return sprintf(
            'Antalya rent-a-car marketplace — %d aktif bayi, %d araç.',
            $vendor_count,
            $vehicle_count
        );
    },
    10,
    3
);
```

### `mhmrentiva_vendor_directory_seo_disable`

Globale noodschakelaar voor zowel de schema-JSON-LD als de uitvoer van titel/beschrijving. Retourneert standaard `false`; stel in op `true` om je volledig af te melden (meestal omdat je thema de metadata van het overzicht op zijn eigen manier afhandelt).

```php
add_filter('mhmrentiva_vendor_directory_seo_disable', '__return_true');
```

## Pro-afscherming in twee lagen

Het Aanbiedersoverzicht is een **functie die alleen in Pro beschikbaar is** — het vereist de vlag `vendor_marketplace`. Lite-gebruikers stuiten op twee afschermingen:

1. **Afscherming bij dispatch** — de handler `template_redirect` retourneert een WordPress-404 voor `/{base}/`-verzoeken als `Mode::canUseVendorMarketplace()` false is. De gebruiker ziet de 404-pagina van het thema.
2. **Afscherming bij rendering** — handmatig gebruik van de shortcode door Lite-gebruikers (blok / widget / shortcode op een pagina) retourneert een lege string. Geen upsell-venster, geen foutlog, geen half gerenderde HTML.

Upgrade-meldingen staan op `/pricing` en in de bestaande shortcode `[mhmrentiva_pricing_table]`.

## Lege toestanden

| Toestand | Weergave |
| :--- | :--- |
| Leeg filterresultaat (er zijn actieve aanbieders, maar de filters sluiten ze allemaal uit) | "Bu kriterlere uyan bayi bulunamadı." + link "Filtreleri Temizle" die terugleidt naar `/{base}/` |
| Sitebreed nul (nergens actieve aanbieders) | "Henüz kayıtlı bayimiz yok. Yakında!" — te overschrijven via een filter |
| Lite-gebruiker | WordPress-404 (afscherming bij dispatch) of lege string (handmatige plaatsing) |

## Zie ook

- [Release notes v4.38.0](/blog/rentiva-v4.38.0-release) — oorspronkelijke introductie van de functie
- [Release notes v4.38.1](/blog/rentiva-v4.38.1-release) — pariteit in de levenscyclus van het aantal voertuigen, strict-type-fix voor de paginering, pariteitscontroles voor SEO/cache
- [Shortcode voor het openbare aanbiedersprofiel](./vendor-profile) — de bestemmingspagina waarnaar elke kaart in het overzicht linkt
- [Shortcode voor het aanvraagformulier voor aanbieders](./vendor-apply) — het onboardingformulier
- [Onboarding van aanbieders](/docs/vendor/onboarding) — hoe aanbieders überhaupt in het overzicht terechtkomen
