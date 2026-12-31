---
id: development
title: "Guide technique et pipeline CI/CD"
sidebar_label: "Technique et développement"
slug: /theme/development
---
![Version](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square) ![CI](https://img.shields.io/badge/CI-GitHub_Actions-success?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce guide couvre le flux de développement, la compilation des ressources ainsi que l'infrastructure de tests et le pipeline CI/CD du thème.
:::

## Flux de développement

Le `mhm-rentiva-theme` est conçu pour la performance et le strict respect des normes de codage WordPress (WPCS).

### Gestion des ressources — 6 fichiers CSS

Les fichiers statiques sont stockés dans le répertoire `/assets`. Depuis la v0.3.0, la pile CSS se compose de 6 fichiers :

| # | Fichier | Rôle |
|---|-------|------|
| 1 | `header.css` | Navigation supérieure, superposition de navigation mobile (thème sombre `#101922`). |
| 2 | `3-layout.css` | Mise en page, mode `content-wide`, largeur maximale : `var(--wp--style--global--content-size, 1280px)`. `@layer layout` **SUPPRIMÉ**. |
| 3 | `components.css` | Composants d'interface réutilisables tels que les cartes, les boutons et les badges. |
| 4 | `utilities.css` | Classes utilitaires (espacement, visibilité, typographie). |
| 5 | `plugin-pages.css` | Surcharges de style propres aux pages de l'extension. |
| 6 | `elementor-compat.css` | Couche de compatibilité Elementor. |

- `/assets/js` : JavaScript natif léger (par ex. `header.js` pour le menu mobile).

:::caution Remarque sur l'architecture CSS
Le `@layer layout` utilisé auparavant dans `3-layout.css` **a été supprimé dans la v0.3.0**. De plus, `white-space: nowrap` a été ajouté à la classe `rv-trust-value` (correctif des cartes de statistiques à 10 000+).
:::

#### Logique de chargement

Toutes les ressources sont chargées via `mhmrentiva_theme_enqueue_header_assets()` dans `functions.php` :

```php
wp_enqueue_style( 'mhm-theme-plugin-pages', $css_uri . 'plugin-pages.css', array(), $ver );
wp_enqueue_script( 'mhm-theme-header', $js_uri . 'header.js', array(), $ver, true );
```

### Gestion des dépendances

Le thème utilise **Composer** pour les dépendances de développement (PHPUnit, PHPCS) et **npm/npx** pour la minification des ressources (le cas échéant).

- **Installer les dépendances** : `composer install`

---

## Infrastructure de tests

Le thème comprend une suite de tests PHPUnit complète située dans `/tests`.

### Principales suites de tests

| Suite de tests | Fichier | Responsabilité |
|------------|------|----------------|
| **Structure du thème** | `ThemeStructureTest.php` | Vérifie que `templates/`, `parts/` et `theme.json` existent. |
| **Vérification des ressources** | `AssetEnqueueTest.php` | Valide la bonne mise en file d'attente des CSS et JS. |
| **Compositions** | `PatternRegistrationTest.php` | Vérifie la catégorie `rentiva` et les compositions essentielles. |
| **Modèles** | `ThemeTemplatesSemanticTest.php`| Vérifie que les modèles clés comme `single-vehicle.html` sont corrects. |

### Exécuter les tests en local

Utilisez la configuration `phpunit.xml.dist` fournie :

```bash
vendor/bin/phpunit
```

---

## Pipeline CI/CD

Le thème utilise GitHub Actions (`.github/workflows/ci.yml`) pour les contrôles qualité automatisés.

### Étapes du workflow

1. **Lint PHP** : recherche les erreurs de syntaxe sur toutes les versions.
2. **Normes de codage PHP (PHPCS)** : valide le respect de `WordPress-Core` et `WordPress-Extra`.
3. **Tests unitaires** : exécute la suite PHPUnit complète dans un environnement WordPress sans interface (headless).
4. **Vérification du build** : vérifie la validité du schéma `theme.json`.

### Configuration du workflow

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

## Normes de codage

Le thème suit ces règles strictes (telles que définies dans `phpcs.xml.dist`) :
- `declare(strict_types=1);` obligatoire pour tous les fichiers PHP.
- Aucune utilisation directe de `extract()`.
- Utilisation des balises `@since` et `@return` dans les docblocks.
- Préfixe `mhmrentiva_theme_` pour toutes les fonctions.

---

## DemoSeeder et WP-CLI

### Corrections de bugs de DemoSeeder (v0.3.0)
7 bugs ont été corrigés dans DemoSeeder dans la v0.3.0. Le plus important : la méthode `add_booking_review()` est désormais pleinement compatible avec le code court des témoignages. Le code court des témoignages lit les métadonnées de publication `mhmrentiva_booking` (`_mhmrentiva_customer_review`), **et non** les commentaires WP.

### Création de pages avec WP-CLI
Pour éviter les problèmes d'échappement bash `!` lors de la création de pages WordPress via WP-CLI, la méthode heredoc `wp eval-file -` est utilisée :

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

## Journal des modifications
| Date | Version | Remarque |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Traduction anglaise appliquée aux sections en langue mixte. |
| 27.03.2026 | v0.3.0 | Ajout des détails de la pile CSS (6 fichiers), des correctifs de DemoSeeder et de la méthode WP-CLI. |
| 09.03.2026 | 4.21.0-docs | Création du guide de développement et de la documentation CI/CD. |
