---
id: test-suite
title: "Testsuite en infrastructuur"
sidebar_label: "Testtools"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt ontwikkelaars het testecosysteem van MHM Rentiva uit: de PHPUnit-configuratie, de CI-matrix, de Docker-wrappers en de aangepaste Listener-structuur.
:::

# Architectuur van de testsuite

MHM Rentiva gebruikt een **PHPUnit 9.6**-infrastructuur die is aangepast voor WordPress. Deze infrastructuur wordt versterkt met eigen tooling die zowel de testsnelheid als een grondige opschoning van de database garandeert.

---

## Huidige testbaseline

| Versie | Tests | Asserties | Overgeslagen | Datum |
|---|---|---|---|---|
| **v4.63.0** (huidig) | **1.366** | **4.060** | 26 | 02.07.2026 |
| v4.60.0 | 1.350 | — | — | 23.06.2026 |
| v4.58.2 | 1.237 | 3.736 | 15 | 22.05.2026 |
| v4.58.1 | 1.231 | 3.726 | 15 | 21.05.2026 |
| v4.58.0 | 1.215 | — | — | 15.05.2026 |
| v4.39.0 | 1.115 | 3.425 | — | 10.05.2026 |
| v4.38.2 | 1.070 | 3.332 | 7 | 09.05.2026 |
| v4.37.0 | 982 | 3.162 | — | 05.05.2026 |
| v4.27.0 | 728 | — | 6 | 23.04.2026 |
| v4.26.5 | 720 | 2.601 | 6 | 15.04.2026 |
| v4.23.0 | 567 | 2.036 | 4 | 26.03.2026 |
| v4.20.0 (eerste vastgezette baseline) | 268 | 1.379 | — | — |

> **Opmerking over overgeslagen tests:** De 26 overgeslagen tests zijn integratietests die afhankelijk zijn van WooCommerce (`WP_Ajax_UnitTestCase`). Ze worden overgeslagen in omgevingen waar WooCommerce niet wordt gebootstrapt in de PHPUnit-testdatabase. Dit is een bekend hiaat in de omgeving, geen defect. De correctheid van die codepaden wordt apart gecontroleerd via live reproductie met `wp eval` en smoketests in de browser. De eerder gedocumenteerde baselinefouten door het omgevingsquotum van `saas_block` zijn niet meer van toepassing: die orkestratielaag is in v4.60.0 verwijderd.

---

## Testcategorieën

### Rendertests voor shortcodes
13 testbestanden voor het renderen van shortcodes valideren de uitvoer van alle shortcodes. Deze tests dekken de CAM-pipeline van begin tot eind: `AllowlistRegistry` -> `CanonicalAttributeMapper` -> shortcode `render()`.

### SettingsSanitizer-tests
4 SettingsSanitizer-testbestanden testen het opschonen en valideren van instellingswaarden.

### AllowlistRegistry-tests
199 unieke attribuutsleutels, 19 TAG_MAPPING-items en de consistentie van enumwaarden worden gecontroleerd.

### KeyNormalizer-tests
27 tests, 32 asserties: conversie tussen camelCase en snake_case, het oplossen van aliassen en randgevallen.

---

## CI-matrix

De CI-pipeline draait op de volgende matrix:

| | PHP 8.2 | PHP 8.3 | PHP 8.4 | PHP 8.5 |
|---|---|---|---|---|
| **WP 7.0 + WooCommerce 11.1** | PHPUnit | | | |
| **WP latest + WooCommerce 11.4** | PHPUnit | PHPUnit + PHPCS | PHPUnit | PHPUnit |

- **Totaal:** 10 parallelle PHPUnit-jobs; elke cel draait één keer als enkele site en één keer als multisite
- **PHPCS-gate:** draait via `composer phpcs` op PHP 8.3 en is een verplichte gate
- Samenvoegen is pas toegestaan als alle jobs slagen
- Twee wekelijkse jobs buiten de matrix testen de ontwikkelversie van WordPress en waarschuwen wanneer er van WooCommerce of Elementor een nieuwere release is dan de vastgezette versie

---

## Kerncomponenten

### 1. PHPUnit-configuratie (`phpunit.xml`)
Het testproces bootstrapt de WordPress-testomgeving via `tests/bootstrap.php`.
- **Dekking:** volgt de map `./src/` met een doel van 100% dekking.
- **Multisite:** standaard ingesteld op `0` (false).

### 2. MHM Test Listener (`MHM_Test_Listener`)
Een aangepaste listener die de strategie "Hybrid Reset" toepast.
- **Doel:** ruimt automatisch tijdelijke tabellen op (met het voorvoegsel `wptests_`) die tijdens geïsoleerde testruns (`MHM_TEST_IS_ISOLATED`) worden aangemaakt.
- **Veiligheid:** verwijdert alleen tabellen die overeenkomen met een gecontroleerd patroon (`DROP TABLE IF EXISTS`).

---

## Gebruik van Docker en CLI

Tests draaien in een geïsoleerde **Docker**-container, ongeacht het besturingssysteem van de host (Windows/macOS/Linux).

```bash
# Run all tests
npm run test

# Run only a specific group
docker exec -it mhm-container vendor/bin/phpunit --group financial

# PHPCS check (CI gate)
composer phpcs
```

---

## Rapport over codedekking

Het systeem hanteert strikte dekkingsregels voor kritieke financiële modules en kernmodules.
- **HTML-rapport:** wordt gegenereerd in de map `build/coverage`.
- **Kritieke modules:** de modules `src/Core/Financial` en `src/Core/Security` worden altijd gecontroleerd.

---

## Testfixtures

Testgegevens worden bewaard in de map `tests/fixtures`.
- **Idempotentie:** omdat de database vóór elke testsuite wordt opgeschoond, zijn tests onafhankelijk van elkaar.
- **Isolatie:** dankzij `MHM_Test_Listener` botsen gegevens niet tijdens parallelle testruns.

## Samenvatting van deze sectie
- De testinfrastructuur is gebouwd op **PHPUnit 9.6**.
- **1.366 tests, 4.060 asserties, 26 overgeslagen** (baseline v4.63.0; de overgeslagen tests zijn een bekend hiaat in de omgeving rond WooCommerce in PHPUnit, geen defecten).
- CI-matrix: **10 PHPUnit-jobs** (PHP 8.2/8.3/8.4/8.5 op de nieuwste WordPress, PHP 8.2 op de oudste ondersteunde versies; enkele site en multisite) + PHPCS-gate.
- Vervuiling van de database wordt voorkomen met de strategie **Hybrid Reset**.
- Tijdens de ontwikkeling is `npm run test` het belangrijkste validatiecommando.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 24.12.2026 | 6.7.1 | CI-matrix bijgewerkt: PHP 8.2 tot 8.5, oudste ondersteunde WordPress en WooCommerce. |
| 02.07.2026 | 4.63.0 | Baselinetabel vernieuwd (huidige rij v4.63.0 — 1.366 / 4.060 / 26). Verouderde opmerking over `saas_block` verwijderd (die orkestratielaag is in v4.60.0 verwijderd); vervangen door een juiste opmerking over waarom de 26 tests worden overgeslagen (hiaat in de omgeving rond WooCommerce in PHPUnit). Mijlpaalrij v4.60.0 toegevoegd. |
| 22.05.2026 | 4.58.2 | Baselinetabel vernieuwd (huidige rij v4.58.2 — 1.237 / 3.736 / 15). 7 gedocumenteerde baselinefouten door het omgevingsquotum van `saas_block` vermeld (buiten scope). Recente mijlpalen tussen v4.23.0 en v4.58.2 toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Testbaseline v4.23.0 (567/2036/4), CI-matrix (6 jobs + PHPCS) en testcategorieën (shortcode-rendering, sanitizer, allowlist, key normalizer) toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie over PHPUnit 9.6 en MHM_Test_Listener toegevoegd. |
