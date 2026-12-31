---
title: "Openbaar profiel van aanbieder"
description: "Gebruikershandleiding en technische referentie voor de module Openbaar aanbiedersprofiel — shortcode, Gutenberg-blok en Elementor-widget."
sidebar_position: 26
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Die maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Openbaar aanbiedersprofiel — de openbare vertrouwenspagina waarop klanten terechtkomen voordat ze bij een aanbieder boeken. Behandelt het operationele gebruik, de volledige attribuutreferentie, het schema-/SEO-gedrag en uitbreidingspunten voor ontwikkelaars.

Geïntroduceerd in [v4.37.0](/blog/rentiva-v4.37.0-release); koppeling van de badgefilter + fallback voor beoordelingsmeta toegevoegd in [v4.37.1](/blog/rentiva-v4.37.1-release); UX-verbeteringen (avatar, voertuigminiaturen, SEO-detectie, mobiel breekpunt) in [v4.37.2](/blog/rentiva-v4.37.2-release); oplossing voor slugconflicten bij bewerken in de beheeromgeving in [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 👤 Openbaar aanbiedersprofiel

## Inhoud
- Wat deze module is
- URL-structuur (`/vendor/{slug}/` EN, `/bayi/{slug}/` TR)
- Beheerworkflow — slug, avatar, badge-geschiktheid
- Gebruik aan de voorkant (shortcode / Gutenberg-blok / Elementor-widget)
- Attribuutreferentie (12 attributen)
- Schema.org `LocalBusiness` JSON-LD + detectie van SEO-plugins
- Uitbreidingspunten voor ontwikkelaars (6 filterhooks)
- Gedrag in Lite vs Pro
- Lege toestanden

De module Openbaar aanbiedersprofiel geeft elke goedgekeurde aanbieder een eigen vertrouwenspagina op een nette, deelbare URL. Bezoekers kunnen vóór het boeken de identiteit van de aanbieder, de badgestatus, een overzicht van het wagenpark, recente beoordelingen en de locatie bekijken — zo wordt de vertrouwenskloof gedicht tussen "Ik zie een voertuig dat me bevalt" en "Ik ben bereid mijn gegevens naar deze persoon te sturen."

## Wat deze module is

Een **conversiepagina voor de marktplaats**, geen beheerpaneel. Het aanmeldformulier voor aanbieders (`[rentiva_vendor_apply]`) regelt de onboarding; de pagina Aanbiederspaneel (MHM Rentiva Pro 6.2.0+) regelt de dagelijkse gang van zaken. Openbaar aanbiedersprofiel is de openbare, alleen-lezen weergave die een klant ziet wanneer hij op "aanbieder bekijken" klikt op een voertuigkaart of er via zoeken/delen terechtkomt.

Drie weergavevormen delen één canonieke renderer (Render Parity-contract):

| Weergave | Identificatie |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_profile]` |
| Gutenberg-blok | `mhm-rentiva/vendor-profile` (met de titel "MHM Vendor Profile") |
| Elementor-widget | `mhmrentiva_vendor_profile` (met de titel "MHM Vendor Profile") |

Het blok en de widget delegeren naar de shortcode via `do_shortcode()`. Wat de shortcode weergeeft, geven het blok en de widget identiek weer — geen dubbel codepad.

Naast handmatige plaatsing registreert de module een **rewrite-regel** die automatisch een volledige pagina op `/{base}/{slug}/` serveert. Zodra een aanbieder een slug heeft (handmatig of automatisch gegenereerd), is de pagina bereikbaar zonder dat je er een WordPress-pagina voor hoeft aan te maken.

## URL-structuur

Het basissegment is vertaalbaar:

| Taal | URL |
| :--- | :--- |
| EN (standaard) | `/vendor/{slug}/` |
| TR | `/bayi/{slug}/` (`.po` vertaling van `_x('vendor', 'URL slug', ...)`) |
| Aangepast | Overschrijven met de filter `mhmrentiva_vendor_profile_url_base` |

De slug is altijd ASCII (Latijns) — `sanitize_title(remove_accents($display_name))`. Turkse diakritische tekens in de weergavenaam (bijv. "Akif Ötömötiv Şirketi") worden omgezet naar ASCII (`akif-otomotiv-sirketi`), zodat de URL veilig is in elke browser, e-mailclient en oudere deeldoelen.

Bij een slugwijziging wordt een permanente **301-doorverwijzing** vanaf de oude URL aangemaakt — de vorige slug wordt toegevoegd aan een geschiedenismeta met een maximum van 10 items, en `VendorProfileRewrite::handle_request()` herkent oude slugs en verwijst door naar de huidige.

## Beheerworkflow

### 1. Slug & avatar — gebruikersprofiel van de aanbieder

Ga naar **Gebruikers → Gebruiker bewerken** voor de aanbieder. Onder "MHM Rentiva-aanbiedersinstellingen" verschijnen drie nieuwe velden:

- **Standaard vestiging/locatie** — operationeel, staat los van het openbare profiel.
- **Avatar aanbieder** — eigen upload via de WP-mediabibliotheek. Als dit leeg is, valt het openbare profiel terug op Gravatar (op basis van het e-mailadres) en uiteindelijk op een deterministische SVG-avatar met initialen, afgeleid van de weergavenaam (opgeslagen als bestand onder `uploads/mhm-rentiva-avatars/`; als er niet naar uploads kan worden geschreven, wordt de standaardavatar van WordPress gebruikt) (zodat elke aanbieder een eigen, thema-onafhankelijke identiteitsafbeelding krijgt zonder 'mystery man').
- **URL-slug openbaar profiel** — handmatig instellen of leeg laten voor automatische generatie op basis van de weergavenaam. Bij wijziging wordt automatisch een 301-doorverwijzing vanaf de oude URL aangemaakt.

Het opslaan verloopt via `VendorSlugManager::change_slug()` (sinds [v4.38.1](/blog/rentiva-v4.38.1-release)), zodat conflictachtervoegsels (`-2`, `-3`, ...) automatisch worden toegepast wanneer twee aanbieders dezelfde ruwe slug indienen.

### 2. Badge-geschiktheid — geautomatiseerd

De badge "✓ Geverifieerde aanbieder" wordt volledig door drempels bepaald. Een aanbieder is geverifieerd wanneer aan **alle drie** de voorwaarden is voldaan:

| Drempel | Standaard | Instellingssleutel |
| :--- | :--- | :--- |
| Accountleeftijd (dagen sinds goedkeuring) | 180 | `vendor_badge_min_age_days` |
| Betrouwbaarheidsscore (0-100) | 80 | `vendor_badge_min_score` |
| Voltooide boekingen (totaal) | 10 | `vendor_badge_min_completed_bookings` |

Stel ze in onder **MHM Rentiva → Instellingen → Marktplaats voor aanbieders** (of overschrijf ze per aanbieder met de filter `mhmrentiva_vendor_badge_eligibility`, zie Uitbreidingspunten voor ontwikkelaars).

Aanbieders die nog niet alle drie de drempels hebben bereikt, krijgen in plaats daarvan het label "Yeni Bayi" — een positieve benadering voor nieuwe accounts, zonder negatief signaal in welke richting dan ook.

### 3. Bio, stad — overgenomen uit de onboarding

De sectie "Over" leest uit `_mhmrentiva_vendor_bio` (verzameld tijdens de onboarding). De hero-regel "📍 Stad · Lid JJJJ" leest uit `_mhmrentiva_vendor_city` en `_mhmrentiva_vendor_approved_at`. Aanbieders kunnen beide op elk moment bijwerken via hun dashboard — wijzigingen maken de transient-cache van 1 uur automatisch ongeldig.

## Gebruik aan de voorkant

### Handmatige plaatsing (pagina of bericht)

Bij de meeste installaties doet de rewrite-regel het werk: de slug van een aanbieder is genoeg, er hoeft geen pagina te worden aangemaakt. Maar je kunt de shortcode ook overal plaatsen:

```shortcode
[rentiva_vendor_profile slug="akif-otomotiv"]
```

Geconfigureerd voorbeeld:

```shortcode
[rentiva_vendor_profile
    slug="akif-otomotiv"
    show_badge="yes"
    show_about="yes"
    show_vehicles="yes"
    max_vehicles="6"
    vehicle_sort="rating-newest"
    show_reviews="yes"
    max_reviews="10"
    show_location="no"]
```

Als `slug` leeg is EN de pagina via de rewrite-regel wordt gerouteerd, wordt de slug automatisch uit de queryvariabele `mhmrentiva_vendor_slug` gelezen.

### Gutenberg-blok

Voeg het blok **MHM Vendor Profile** toe vanuit de inserter (categorie: Widgets). De Inspector-bedieningselementen maken elk shortcode-attribuut beschikbaar via Inspector-panelen.

### Elementor-widget

Voeg de widget **MHM Vendor Profile** toe vanuit het Elementor-paneel (categorie: MHM Rentiva). Automatisch gelijklopende bedieningselementen komen overeen met de shortcode-attributen; de standaard Elementor-stijlelementen voor de wrapper (marge, padding, kleur, typografie) omsluiten de weergegeven HTML.

## Attribuutreferentie

Alle 12 attributen accepteren de canonieke snake_case-vorm (gebruikt door de shortcode) en een camelCase-alias (gebruikt door het blok / de widget). De CAM (Canonical Attribute Mapper) van de plugin normaliseert beide naar dezelfde interne vorm.

| Attribuut | Standaard | Type | Doel |
| :--- | :--- | :--- | :--- |
| `slug` | leeg | string | Slug van de aanbieder. Leeg + via rewrite gerouteerde pagina leest uit de queryvariabele. |
| `show_badge` | `yes` | bool | Toont het label "✓ Geverifieerde aanbieder" / "Yeni Bayi" in de hero. |
| `show_rating` | `yes` | bool | Toont de gemiddelde beoordelingsbalk (★★★★½ 4.6) en het aantal beoordelingen in de hero. |
| `show_about` | `yes` | bool | Geeft de sectie Over weer (verborgen als `_mhmrentiva_vendor_bio` leeg is). |
| `show_vehicles` | `yes` | bool | Geeft de sectie met het raster van actieve voertuigen weer. |
| `max_vehicles` | `6` | int (1-50) | Maximaal aantal weergegeven voertuigkaarten. Wordt binnen het bereik begrensd. |
| `vehicle_sort` | `rating-newest` | enum | Sorteervolgorde voor het voertuigraster. Momenteel één modus (beoordeling DESC, daarna `post_date` DESC). |
| `show_reviews` | `yes` | bool | Geeft de sectie met recente beoordelingen weer. |
| `max_reviews` | `10` | int (1-50) | Maximaal aantal weergegeven beoordelingen. Elke beoordeling linkt terug naar het betreffende voertuig. |
| `show_location` | `yes` | bool | Geeft de aparte sectie Locatie weer (de stad). |
| `empty_vehicles_message` | leeg | string | Overschrijft de tekst "Deze aanbieder biedt momenteel geen voertuigen aan." |
| `empty_reviews_message` | leeg | string | Overschrijft de tekst "Nog geen beoordelingen." |
| `class` | leeg | string | Extra CSS-klasse(n) op de wrapper. Meerdere tokens toegestaan; elk wordt afzonderlijk opgeschoond. |

### Privacycontract

De volgende user_meta-sleutels worden **nooit** op het openbare profiel weergegeven, zelfs niet met extreme attribuutcombinaties:

- `_mhmrentiva_vendor_phone` — verzameld voor de onboarding van aanbieders, alleen zichtbaar voor beheerders (tegen spam-scraping).
- `_mhmrentiva_vendor_iban` — financieel.
- `_mhmrentiva_vendor_account_holder` — financieel.
- `_mhmrentiva_vendor_tax_number` — financieel.

De klasse `VendorProfileProvider` laat via een allowlist precies de velden toe die de render-array voeden; gevoelige velden worden niet gelezen. De docblock van de filter `mhmrentiva_vendor_profile_data` waarschuwt dat het injecteren van gevoelige waarden via deze filter ze in de transient van 1 uur zou laten lekken — houd filtercallbacks alleen-lezen.

## Schema.org `LocalBusiness` JSON-LD + detectie van SEO-plugins

De module voegt voor elke actieve profielpagina van een aanbieder een `<script type="application/ld+json">`-blok met een `LocalBusiness`-schema toe in `<head>`. Ingevulde velden:

- `@type: LocalBusiness`
- `name` (weergavenaam, hex-gecodeerd tegen `</script>`-injectie — JSON_HEX_TAG-vlag)
- `url` (canonieke profiel-URL)
- `address.addressLocality` (stad van de aanbieder, indien ingesteld)
- `aggregateRating` (gewogen gemiddelde op aanbiedersniveau + aantal beoordelingen, wanneer er ≥1 beoordeling is)
- `image` (de avatar van de aanbieder, indien ingesteld, als bestandsadres; nooit een `data:`-adres)

De JSON-codering gebruikt `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — Turkse tekens blijven behouden (`Ö` letterlijk), kwaadaardige `</script>`-injecties worden hex-gecodeerd.

De paginatitel (`{vendor name} — {site name}`) en metabeschrijving (bio van de aanbieder, ingekort tot 155 tekens op een woordgrens) worden **alleen toegevoegd als er geen SEO-plugin actief is**. De detectie omvat Yoast SEO, Rank Math, AIOSEO, SEOPress, The SEO Framework en SmartCrawl; als een van deze actief is, voegen wij geen titel/beschrijving toe (Google staat geen dubbele metadata toe, en deze plugins hebben uitgebreidere instellingsschermen).

De Schema.org JSON-LD-uitvoer volgt ook de canonical-tagfilter van de SEO-plugin via `wpseo_canonical` (Yoast) en `rank_math/frontend/canonical` (Rank Math) met prioriteit `PHP_INT_MAX - 10`, zodat de canonieke URL consistent blijft.

## Wat het profiel toont (6.7.0)

- **Hero:** foto, naam, label (**Geverifieerde aanbieder** / **Nieuwe aanbieder**), beoordeling, stad, *Lid sinds (jaar)*, **Voertuigen bekijken** en, met een licentie voor berichten, **Stel een vraag**. De vraag gaat naar de aanbieder en blijft op deze site (of gaat naar het siteteam, met de naam van de aanbieder erbij, wanneer klantvragen onder **Instellingen > Berichten** naar de site zijn ingesteld). Lees meer in [Berichten](../messages.md).
- **Voertuigen (N):** elk actief voertuig van de aanbieder, ook voertuigen die nog niemand heeft beoordeeld. De eerste `max_vehicles` worden getoond; **Meer voertuigen tonen (N)** voegt er telkens 24 toe.
- **Recente beoordelingen:** de naam van de beoordelaar wordt ingekort tot de voornaam en een initiaal, net als op de voertuigpagina.
- **Locatie:** de stad (de sectie staat standaard aan).
- Telefoonnummer, IBAN en belastinggegevens worden nooit getoond. De aanbieder wijzigt de foto, het openbare adres, de stad en de tekst Over in **Mijn profiel** in het aanbiederspaneel; zie [Aanbiedersbeheer](/docs/vendor/vendor-management#vendor-panel).

## Uitbreidingspunten voor ontwikkelaars

### `mhmrentiva_vendor_profile_url_base`

Overschrijf het basissegment van de URL. Handig als je een aangepaste slug zoals `/dealers/` of `/firmalar/` wilt, ongeacht de taal.

```php
add_filter('mhmrentiva_vendor_profile_url_base', function ($base) {
    return 'firmalar';
});
```

De taalwijzigingsbewaker detecteert de nieuwe waarde en spoelt de rewrite-regels automatisch door.

### `mhmrentiva_vendor_profile_data`

Filter de volledige render-data-array (identiteit, badgestatus, lijst met voertuigen, samenvatting van beoordelingen, schemagegevens) voordat de template wordt uitgevoerd. Gebruik dit om extra velden te injecteren die een aangepast templatedeel leest, of om velden per pagina weg te laten.

```php
add_filter('mhmrentiva_vendor_profile_data', function (array $data) {
    $data['custom_extra_text'] = 'Member of Antalya Tourism Association';
    return $data;
});
```

**Volgens afspraak alleen-lezen.** Het injecteren van gevoelige waarden hier zou ze in de transient-cache van 1 uur laten lekken.

### `mhmrentiva_vendor_badge_eligibility`

Overschrijf het badgeresultaat per aanbieder. Typisch gebruik: drempels omzeilen voor "uitgelichte" aanbieders, of de badge tijdelijk intrekken voor een aanbieder die wordt beoordeeld.

```php
add_filter('mhmrentiva_vendor_badge_eligibility', function (bool $eligible, int $vendor_id, array $context) {
    if (in_array($vendor_id, get_option('featured_vendor_ids', []), true)) {
        return true;
    }
    return $eligible;
}, 10, 3);
```

`$context` bevat `age_days`, `score`, `completed_bookings`.

### `mhmrentiva_vendor_completed_bookings_count`

Overschrijf het totale aantal voltooide boekingen dat door `VendorBadgeEligibility` wordt gebruikt. De standaardcallback delegeert naar `ReliabilityScoreCalculator::count_completed_bookings()`. Vervang deze voor een eigen telstrategie (bijv. alleen bepaalde productcategorieën tellen).

### `mhmrentiva_vendor_profile_view_all_url`

Filter het doel van de link "Alle voertuigen bekijken →" in de voertuigsectie. Als deze leeg is, wordt de link verborgen — handig voor installaties die nog geen pagina met zoekresultaten hebben.

### `mhmrentiva_vendor_profile_seo_disable`

Globale uitschakelaar voor het toevoegen van titel + metabeschrijving. Geeft standaard `false` terug; stel in op `true` om je volledig af te melden (meestal omdat je thema de metadata van aanbieders op zijn eigen manier afhandelt).

```php
add_filter('mhmrentiva_vendor_profile_seo_disable', '__return_true');
```

## Gedrag in Lite vs Pro

Openbaar aanbiedersprofiel is een **functie die alleen in Pro zit** — hiervoor is de vlag `vendor_marketplace` vereist. Lite-gebruikers zien:

- De rewrite-regel wordt geregistreerd, maar `template_redirect` geeft een 404 voor Lite (`Mode::canUseVendorMarketplace()` geeft false terug).
- Handmatig gebruik van de shortcode op een pagina geeft een lege string terug.
- Het blok en de Elementor-widget geven niets weer (ze delegeren naar de shortcode).

Upgrade-meldingen staan op `/pricing` en de bestaande shortcode `[mhmrentiva_pricing_table]`.

## Lege toestanden

| Toestand | Weergave |
| :--- | :--- |
| Aanbieder niet gevonden / geschorst / slug ontbreekt | WordPress 404 (statusheader 404, 404-template van het thema) |
| 0 actieve voertuigen | "Deze aanbieder biedt momenteel geen voertuigen aan." (te overschrijven via `empty_vehicles_message`) |
| 0 beoordelingen | "Nog geen beoordelingen." (te overschrijven via `empty_reviews_message`) |
| 0 voertuigen + 0 beoordelingen (nieuwe aanbieder) | Beide lege toestanden worden weergegeven. De hero wordt nog steeds getoond. Het label "Yeni Bayi" geeft context. |

## Zie ook

- [Release notes v4.37.0](/blog/rentiva-v4.37.0-release) — oorspronkelijke introductie van de functie
- [Release notes v4.37.1](/blog/rentiva-v4.37.1-release) — hotfix voor badgekoppeling + fallback voor beoordelingsmeta
- [Release notes v4.37.2](/blog/rentiva-v4.37.2-release) — UX-verbeteringen (avatar, voertuigminiaturen, SEO-detectie, mobiel breekpunt)
- [Release notes v4.38.1](/blog/rentiva-v4.38.1-release) — oplossing voor slugconflicten bij bewerken in de beheeromgeving
- [Shortcode aanbiedersoverzicht](./vendor-directory) — de cataloguspagina met alle actieve aanbieders
- [Shortcode aanmeldformulier voor aanbieders](./vendor-apply) — het onboardingformulier
- [Onboarding van aanbieders](/docs/vendor/onboarding) — operationele handleiding voor het goedkeuren van aanbieders
