---
id: development
title: "Technische handleiding & CI/CD-pipeline"
sidebar_label: "Techniek & ontwikkeling"
slug: /theme/development
---
![Versie](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square) ![CI](https://img.shields.io/badge/CI-GitHub_Actions-success?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze handleiding behandelt de ontwikkelworkflow, het compileren van assets en de testinfrastructuur en CI/CD-pipeline van het thema.
:::

## Ontwikkelworkflow

Het `mhm-rentiva-theme` is ontworpen voor prestaties en strikte naleving van de WordPress Coding Standards (WPCS).

### Assetbeheer — 6 CSS-bestanden

Statische bestanden worden opgeslagen in de map `/assets`. Vanaf v0.3.0 bestaat de CSS-stack uit 6 bestanden:

| # | Bestand | Doel |
|---|-------|------|
| 1 | `header.css` | Bovenste navigatie, mobiele navigatie-overlay (donker thema `#101922`). |
| 2 | `3-layout.css` | Paginalay-out, `content-wide`-modus, max-width: `var(--wp--style--global--content-size, 1280px)`. `@layer layout` **VERWIJDERD**. |
| 3 | `components.css` | Herbruikbare UI-componenten zoals kaarten, knoppen en badges. |
| 4 | `utilities.css` | Hulpklassen (spatiëring, zichtbaarheid, typografie). |
| 5 | `plugin-pages.css` | Stijloverschrijvingen specifiek voor pluginpagina's. |
| 6 | `elementor-compat.css` | Elementor-compatibiliteitslaag. |

- `/assets/js`: Lichtgewicht vanilla JS (bijv. `header.js` voor het mobiele menu).

:::caution Opmerking over CSS-architectuur
De `@layer layout` die eerder in `3-layout.css` werd gebruikt, **is verwijderd in v0.3.0**. Daarnaast is `white-space: nowrap` toegevoegd aan de klasse `rv-trust-value` (fix voor statistiekkaarten met 10.000+).
:::

#### Laadlogica

Alle assets worden geladen via `mhmrentiva_theme_enqueue_header_assets()` binnen `functions.php`:

```php
wp_enqueue_style( 'mhm-theme-plugin-pages', $css_uri . 'plugin-pages.css', array(), $ver );
wp_enqueue_script( 'mhm-theme-header', $js_uri . 'header.js', array(), $ver, true );
```

### Afhankelijkheidsbeheer

Het thema gebruikt **Composer** voor ontwikkelafhankelijkheden (PHPUnit, PHPCS) en **npm/npx** voor het minificeren van assets (waar van toepassing).

- **Afhankelijkheden installeren**: `composer install`

---

## Testinfrastructuur

Het thema bevat een uitgebreide PHPUnit-testsuite in `/tests`.

### Belangrijkste testsuites

| Testsuite | Bestand | Verantwoordelijkheid |
|------------|------|----------------|
| **Themastructuur** | `ThemeStructureTest.php` | Controleert of `templates/`, `parts/` en `theme.json` bestaan. |
| **Assetcontrole** | `AssetEnqueueTest.php` | Valideert het correct enqueuen van CSS en JS. |
| **Patronen** | `PatternRegistrationTest.php` | Controleert de categorie `rentiva` en essentiële patronen. |
| **Templates** | `ThemeTemplatesSemanticTest.php`| Controleert of belangrijke templates zoals `single-vehicle.html` correct zijn. |

### Tests lokaal uitvoeren

Gebruik de meegeleverde `phpunit.xml.dist`-configuratie:

```bash
vendor/bin/phpunit
```

---

## CI/CD-pipeline

Het thema gebruikt GitHub Actions (`.github/workflows/ci.yml`) voor geautomatiseerde kwaliteitscontroles.

### Workflowfasen

1. **PHP Lint**: Controleert op syntaxisfouten in alle versies.
2. **PHP Coding Standards (PHPCS)**: Valideert de naleving van `WordPress-Core` en `WordPress-Extra`.
3. **Unit testing**: Voert de volledige PHPUnit-suite uit in een headless WordPress-omgeving.
4. **Buildcontrole**: Controleert de geldigheid van het `theme.json`-schema.

### Workflowconfiguratie

```yaml
# Examples from .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  phpcs:
    runs-on: ubuntu-latest
    steps:
      - name: PHPCS Check
        run: vendor/bin/phpcs --standard=phpcs.xml.dist .
```

---

## Coderingsstandaarden

Het thema volgt deze strikte regels (zoals gedefinieerd in `phpcs.xml.dist`):
- `declare(strict_types=1);` verplicht voor alle PHP-bestanden.
- Geen direct gebruik van `extract()`.
- Gebruik van de tags `@since` en `@return` in docblocks.
- Alle functies voorzien van het prefix `mhmrentiva_theme_`.

---

## DemoSeeder & WP-CLI

### Bugfixes in DemoSeeder (v0.3.0)
In v0.3.0 zijn 7 bugs in DemoSeeder opgelost. De belangrijkste: de methode `add_booking_review()` werkt nu volledig compatibel met de testimonials-shortcode. De testimonials-shortcode leest uit de post-meta `mhmrentiva_booking` (`_mhmrentiva_customer_review`), **niet** uit WP-reacties.

### Pagina's aanmaken met WP-CLI
Om escapingproblemen met `!` in bash te voorkomen bij het aanmaken van WordPress-pagina's via WP-CLI, wordt de heredoc-methode `wp eval-file -` gebruikt:

```bash
wp eval-file - <<'PHPEOF'
<?php
// Page creation code here
wp_insert_post([
    'post_title'   => 'Vehicles',
    'post_name'    => 'vehicles',
    'post_content' => '<!-- wp:shortcode -->[rentiva_vehicles_grid]<!-- /wp:shortcode -->',
    'post_status'  => 'publish',
    'post_type'    => 'page',
]);
PHPEOF
```

## Wijzigingslog
| Datum | Versie | Opmerking |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Engelse vertaling toegepast op secties met gemengde talen. |
| 27.03.2026 | v0.3.0 | Details over de CSS-stack (6 bestanden), DemoSeeder-fixes en WP-CLI-methode toegevoegd. |
| 09.03.2026 | 4.21.0-docs | Ontwikkelhandleiding en CI/CD-documentatie aangemaakt. |
