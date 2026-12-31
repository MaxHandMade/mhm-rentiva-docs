---
id: development
title: "Przewodnik techniczny i potok CI/CD"
sidebar_label: "Technika i rozwój"
slug: /theme/development
---
![Wersja](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square) ![CI](https://img.shields.io/badge/CI-GitHub_Actions-success?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten przewodnik opisuje proces programistyczny, kompilację zasobów oraz infrastrukturę testową i potok CI/CD motywu.
:::

## Proces programistyczny

`mhm-rentiva-theme` został zaprojektowany z myślą o wydajności i ścisłym przestrzeganiu standardów kodowania WordPress (WPCS).

### Zarządzanie zasobami — 6 plików CSS

Pliki statyczne są przechowywane w katalogu `/assets`. Od wersji v0.3.0 zestaw CSS składa się z 6 plików:

| # | Plik | Przeznaczenie |
|---|-------|------|
| 1 | `header.css` | Górna nawigacja, nakładka nawigacji mobilnej (ciemny motyw `#101922`). |
| 2 | `3-layout.css` | Układ strony, tryb `content-wide`, max-width: `var(--wp--style--global--content-size, 1280px)`. `@layer layout` **USUNIĘTO**. |
| 3 | `components.css` | Komponenty interfejsu wielokrotnego użytku, takie jak karty, przyciski i odznaki. |
| 4 | `utilities.css` | Klasy pomocnicze (odstępy, widoczność, typografia). |
| 5 | `plugin-pages.css` | Nadpisania stylów specyficzne dla stron wtyczki. |
| 6 | `elementor-compat.css` | Warstwa zgodności z Elementor. |

- `/assets/js`: Lekki czysty JS (np. `header.js` dla menu mobilnego).

:::caution Uwaga dotycząca architektury CSS
`@layer layout` używany wcześniej w `3-layout.css` **został usunięty w v0.3.0**. Dodatkowo do klasy `rv-trust-value` dodano `white-space: nowrap` (poprawka karty statystyk dla wartości 10 000+).
:::

#### Logika ładowania

Wszystkie zasoby są ładowane przez `mhmrentiva_theme_enqueue_header_assets()` wewnątrz `functions.php`:

```php
wp_enqueue_style( 'mhm-theme-plugin-pages', $css_uri . 'plugin-pages.css', array(), $ver );
wp_enqueue_script( 'mhm-theme-header', $js_uri . 'header.js', array(), $ver, true );
```

### Zarządzanie zależnościami

Motyw używa **Composer** do zależności programistycznych (PHPUnit, PHPCS) oraz **npm/npx** do minifikacji zasobów (tam, gdzie ma to zastosowanie).

- **Instalacja zależności**: `composer install`

---

## Infrastruktura testowa

Motyw zawiera kompleksowy zestaw testów PHPUnit znajdujący się w `/tests`.

### Główne zestawy testów

| Zestaw testów | Plik | Zakres odpowiedzialności |
|------------|------|----------------|
| **Struktura motywu** | `ThemeStructureTest.php` | Sprawdza, czy istnieją `templates/`, `parts/` i `theme.json`. |
| **Kontrola zasobów** | `AssetEnqueueTest.php` | Weryfikuje poprawne kolejkowanie CSS i JS. |
| **Wzorce** | `PatternRegistrationTest.php` | Sprawdza kategorię `rentiva` i niezbędne wzorce. |
| **Szablony** | `ThemeTemplatesSemanticTest.php`| Sprawdza, czy kluczowe szablony, takie jak `single-vehicle.html`, są poprawne. |

### Lokalne uruchamianie testów

Użyj dołączonej konfiguracji `phpunit.xml.dist`:

```bash
vendor/bin/phpunit
```

---

## Potok CI/CD

Motyw używa GitHub Actions (`.github/workflows/ci.yml`) do automatycznych kontroli jakości.

### Etapy procesu

1. **PHP Lint**: Sprawdza błędy składni we wszystkich wersjach.
2. **Standardy kodowania PHP (PHPCS)**: Weryfikuje zgodność z `WordPress-Core` i `WordPress-Extra`.
3. **Testy jednostkowe**: Uruchamia pełny zestaw PHPUnit w bezgłowym środowisku WordPress.
4. **Kontrola builda**: Weryfikuje poprawność schematu `theme.json`.

### Konfiguracja procesu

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

## Standardy kodowania

Motyw przestrzega następujących ścisłych zasad (zdefiniowanych w `phpcs.xml.dist`):
- `declare(strict_types=1);` obowiązkowe we wszystkich plikach PHP.
- Brak bezpośredniego użycia `extract()`.
- Stosowanie tagów `@since` i `@return` w blokach dokumentacji.
- Poprzedzanie nazw wszystkich funkcji prefiksem `mhmrentiva_theme_`.

---

## DemoSeeder i WP-CLI

### Poprawki błędów DemoSeeder (v0.3.0)
W wersji v0.3.0 naprawiono 7 błędów w DemoSeeder. Najważniejsze: metoda `add_booking_review()` działa teraz w pełni zgodnie z shortcode'em opinii. Shortcode opinii odczytuje dane z metadanych wpisu `mhmrentiva_booking` (`_mhmrentiva_customer_review`), **a nie** z komentarzy WP.

### Tworzenie stron przez WP-CLI
Aby uniknąć problemów z escapowaniem `!` w bashu podczas tworzenia stron WordPress przez WP-CLI, stosowana jest metoda heredoc `wp eval-file -`:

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

## Dziennik zmian
| Data | Wersja | Uwagi |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Zastosowano tłumaczenie na angielski w sekcjach mieszanych językowo. |
| 27.03.2026 | v0.3.0 | Dodano szczegóły zestawu CSS (6 plików), poprawki DemoSeeder i metodę WP-CLI. |
| 09.03.2026 | 4.21.0-docs | Utworzono przewodnik programistyczny i dokumentację CI/CD. |
