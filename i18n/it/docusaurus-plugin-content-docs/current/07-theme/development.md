---
id: development
title: "Guida tecnica e pipeline CI/CD"
sidebar_label: "Tecnica e sviluppo"
slug: /theme/development
---
![Versione](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square) ![CI](https://img.shields.io/badge/CI-GitHub_Actions-success?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa guida illustra il flusso di lavoro di sviluppo, la compilazione degli asset, l'infrastruttura di test del tema e la pipeline CI/CD.
:::

## Flusso di lavoro di sviluppo

Il `mhm-rentiva-theme` è progettato per offrire prestazioni elevate e un rigoroso rispetto dei WordPress Coding Standards (WPCS).

### Gestione degli asset — 6 file CSS

I file statici sono memorizzati nella directory `/assets`. Dalla v0.3.0 lo stack CSS è composto da 6 file:

| # | File | Scopo |
|---|-------|------|
| 1 | `header.css` | Navigazione superiore, overlay di navigazione mobile (tema scuro `#101922`). |
| 2 | `3-layout.css` | Layout della pagina, modalità `content-wide`, max-width: `var(--wp--style--global--content-size, 1280px)`. `@layer layout` **RIMOSSO**. |
| 3 | `components.css` | Componenti UI riutilizzabili come card, pulsanti e badge. |
| 4 | `utilities.css` | Classi di supporto (spaziatura, visibilità, tipografia). |
| 5 | `plugin-pages.css` | Override di stile specifici per le pagine del plugin. |
| 6 | `elementor-compat.css` | Livello di compatibilità con Elementor. |

- `/assets/js`: JS vanilla leggero (ad es. `header.js` per il menu mobile).

:::caution Nota sull'architettura CSS
Il `@layer layout` usato in precedenza in `3-layout.css` **è stato rimosso nella v0.3.0**. Inoltre, `white-space: nowrap` è stato aggiunto alla classe `rv-trust-value` (correzione per le card statistiche con valori oltre 10.000).
:::

#### Logica di caricamento

Tutti gli asset vengono caricati tramite `mhmrentiva_theme_enqueue_header_assets()` all'interno di `functions.php`:

```php
wp_enqueue_style( 'mhm-theme-plugin-pages', $css_uri . 'plugin-pages.css', array(), $ver );
wp_enqueue_script( 'mhm-theme-header', $js_uri . 'header.js', array(), $ver, true );
```

### Gestione delle dipendenze

Il tema utilizza **Composer** per le dipendenze di sviluppo (PHPUnit, PHPCS) e **npm/npx** per la minificazione degli asset (ove applicabile).

- **Installare le dipendenze**: `composer install`

---

## Infrastruttura di test

Il tema include una suite di test PHPUnit completa, che si trova in `/tests`.

### Suite di test principali

| Suite di test | File | Responsabilità |
|------------|------|----------------|
| **Struttura del tema** | `ThemeStructureTest.php` | Verifica che `templates/`, `parts/` e `theme.json` esistano. |
| **Controllo degli asset** | `AssetEnqueueTest.php` | Convalida il corretto accodamento di CSS e JS. |
| **Pattern** | `PatternRegistrationTest.php` | Verifica la categoria `rentiva` e i pattern essenziali. |
| **Template** | `ThemeTemplatesSemanticTest.php`| Verifica che i template principali come `single-vehicle.html` siano corretti. |

### Eseguire i test in locale

Usa la configurazione `phpunit.xml.dist` inclusa:

```bash
vendor/bin/phpunit
```

---

## Pipeline CI/CD

Il tema utilizza GitHub Actions (`.github/workflows/ci.yml`) per i controlli di qualità automatizzati.

### Fasi del flusso di lavoro

1. **PHP Lint**: controlla la presenza di errori di sintassi in tutte le versioni.
2. **PHP Coding Standards (PHPCS)**: convalida il rispetto di `WordPress-Core` e `WordPress-Extra`.
3. **Unit test**: esegue l'intera suite PHPUnit in un ambiente WordPress headless.
4. **Controllo della build**: verifica la validità dello schema di `theme.json`.

### Configurazione del flusso di lavoro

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

## Standard di codifica

Il tema segue queste regole rigorose (come definito in `phpcs.xml.dist`):
- `declare(strict_types=1);` obbligatorio per tutti i file PHP.
- Nessun utilizzo diretto di `extract()`.
- Uso dei tag `@since` e `@return` nei docblock.
- Prefisso `mhmrentiva_theme_` per tutte le funzioni.

---

## DemoSeeder e WP-CLI

### Correzioni di bug di DemoSeeder (v0.3.0)
Nella v0.3.0 sono stati corretti 7 bug in DemoSeeder. Il più importante: il metodo `add_booking_review()` ora è pienamente compatibile con lo shortcode delle testimonianze. Lo shortcode delle testimonianze legge dai post meta di `mhmrentiva_booking` (`_mhmrentiva_customer_review`), **non** dai commenti di WP.

### Creazione di pagine con WP-CLI
Per evitare problemi di escaping di `!` in bash durante la creazione di pagine WordPress tramite WP-CLI, si utilizza il metodo heredoc `wp eval-file -`:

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

## Registro delle modifiche
| Data | Versione | Nota |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Traduzione in inglese applicata alle sezioni in lingua mista. |
| 27.03.2026 | v0.3.0 | Aggiunti i dettagli sullo stack CSS (6 file), le correzioni di DemoSeeder e il metodo WP-CLI. |
| 09.03.2026 | 4.21.0-docs | Creata la guida allo sviluppo e la documentazione CI/CD. |
