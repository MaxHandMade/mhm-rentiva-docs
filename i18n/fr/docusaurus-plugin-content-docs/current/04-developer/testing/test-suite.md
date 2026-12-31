---
id: test-suite
title: "Suite de tests et infrastructure"
sidebar_label: "Outils de test"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page présente aux développeurs l’écosystème de tests de MHM Rentiva : configuration PHPUnit, matrice CI, wrappers Docker et structure du Listener personnalisé.
:::

# Architecture de la suite de tests

MHM Rentiva utilise une infrastructure **PHPUnit 9.6** adaptée à WordPress. Cette infrastructure est renforcée par des outils personnalisés qui garantissent à la fois la rapidité des tests et la qualité du nettoyage de la base de données.

---

## Référence de tests actuelle

| Version | Tests | Assertions | Ignorés | Date |
|---|---|---|---|---|
| **v4.63.0** (actuelle) | **1 366** | **4 060** | 26 | 02.07.2026 |
| v4.60.0 | 1 350 | — | — | 23.06.2026 |
| v4.58.2 | 1 237 | 3 736 | 15 | 22.05.2026 |
| v4.58.1 | 1 231 | 3 726 | 15 | 21.05.2026 |
| v4.58.0 | 1 215 | — | — | 15.05.2026 |
| v4.39.0 | 1 115 | 3 425 | — | 10.05.2026 |
| v4.38.2 | 1 070 | 3 332 | 7 | 09.05.2026 |
| v4.37.0 | 982 | 3 162 | — | 05.05.2026 |
| v4.27.0 | 728 | — | 6 | 23.04.2026 |
| v4.26.5 | 720 | 2 601 | 6 | 15.04.2026 |
| v4.23.0 | 567 | 2 036 | 4 | 26.03.2026 |
| v4.20.0 (référence initiale verrouillée) | 268 | 1 379 | — | — |

> **Remarque sur les tests ignorés :** les 26 tests ignorés sont des tests d’intégration dépendant de WooCommerce (`WP_Ajax_UnitTestCase`) qui sont ignorés dans les environnements où WooCommerce n’est pas initialisé dans la base de données de test PHPUnit — une lacune connue de l’environnement, et non un défaut. Le bon fonctionnement de ces chemins de code est vérifié séparément par une reproduction en direct via `wp eval` et des tests de fumée dans le navigateur. Les échecs de référence liés aux quotas d’environnement `saas_block` précédemment documentés ne s’appliquent plus — cette couche d’orchestration a été supprimée dans la v4.60.0.

---

## Catégories de tests

### Tests de rendu des codes courts
13 fichiers de tests de rendu valident la sortie de tous les codes courts. Ces tests couvrent le pipeline CAM de bout en bout : `AllowlistRegistry` -> `CanonicalAttributeMapper` -> `render()` du code court.

### Tests SettingsSanitizer
4 fichiers de tests SettingsSanitizer testent l’assainissement et la validation des valeurs de réglages.

### Tests AllowlistRegistry
199 clés d’attributs uniques, 19 entrées TAG_MAPPING et la cohérence des valeurs d’énumération sont vérifiées.

### Tests KeyNormalizer
27 tests, 32 assertions — conversion camelCase/snake_case, résolution des alias et cas limites.

---

## Matrice CI

Le pipeline CI s’exécute sur la matrice suivante :

| | PHP 8.2 | PHP 8.3 | PHP 8.4 | PHP 8.5 |
|---|---|---|---|---|
| **WP 7.0 + WooCommerce 11.1** | PHPUnit | | | |
| **WP dernière version + WooCommerce 11.4** | PHPUnit | PHPUnit + PHPCS | PHPUnit | PHPUnit |

- **Total :** 10 jobs PHPUnit parallèles ; chaque cellule s’exécute une fois en site unique et une fois en multisite
- **Contrôle PHPCS :** s’exécute via `composer phpcs` sur PHP 8.3 et constitue un contrôle obligatoire
- La fusion n’est pas autorisée tant que tous les jobs n’ont pas réussi
- Deux jobs hebdomadaires hors matrice testent la version de développement de WordPress et avertissent lorsque WooCommerce ou Elementor dispose d’une version plus récente que celle épinglée

---

## Composants principaux

### 1. Configuration PHPUnit (`phpunit.xml`)
Le processus de test initialise l’environnement de test WordPress via `tests/bootstrap.php`.
- **Couverture :** suit le répertoire `./src/` avec un objectif de couverture de 100 %.
- **Multisite :** défini sur `0` (false) par défaut.

### 2. MHM Test Listener (`MHM_Test_Listener`)
Un listener personnalisé qui applique la stratégie de « Réinitialisation hybride » (Hybrid Reset).
- **Objectif :** nettoie automatiquement les tables temporaires (avec le préfixe `wptests_`) créées lors des exécutions de tests isolées (`MHM_TEST_IS_ISOLATED`).
- **Sécurité :** supprime uniquement les tables correspondant à un modèle contrôlé (`DROP TABLE IF EXISTS`).

---

## Utilisation de Docker et de la CLI

Les tests s’exécutent dans un conteneur **Docker** isolé, quel que soit le système d’exploitation hôte (Windows/macOS/Linux).

```bash
# Run all tests
npm run test

# Run only a specific group
docker exec -it mhm-container vendor/bin/phpunit --group financial

# PHPCS check (CI gate)
composer phpcs
```

---

## Rapport de couverture de code

Le système applique des règles de couverture strictes aux modules financiers et principaux critiques.
- **Rapport HTML :** généré dans le répertoire `build/coverage`.
- **Modules critiques :** les modules `src/Core/Financial` et `src/Core/Security` sont toujours audités.

---

## Jeux de données de test (fixtures)

Les données de test sont conservées dans le répertoire `tests/fixtures`.
- **Idempotence :** la base de données étant nettoyée avant chaque suite de tests, les tests sont indépendants les uns des autres.
- **Isolation :** grâce à `MHM_Test_Listener`, les données n’entrent pas en collision lors des exécutions de tests en parallèle.

## Résumé de la section
- L’infrastructure de test repose sur **PHPUnit 9.6**.
- **1 366 tests, 4 060 assertions, 26 ignorés** (référence v4.63.0 ; les tests ignorés relèvent d’une lacune connue de l’environnement WooCommerce dans PHPUnit, et non de défauts).
- Matrice CI : **10 jobs PHPUnit** (PHP 8.2/8.3/8.4/8.5 sur la dernière version de WordPress, PHP 8.2 sur les plus anciennes versions prises en charge ; site unique et multisite) + contrôle PHPCS.
- La pollution de la base de données est évitée grâce à la stratégie de **Réinitialisation hybride** (Hybrid Reset).
- Pendant le développement, `npm run test` est la principale commande de validation.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 24.12.2026 | 6.7.1 | Matrice CI mise à jour : PHP 8.2 à 8.5, plus anciennes versions prises en charge de WordPress et WooCommerce. |
| 02.07.2026 | 4.63.0 | Tableau de référence actualisé (ligne actuelle v4.63.0 — 1 366 / 4 060 / 26). Remarque obsolète sur `saas_block` supprimée (cette couche d’orchestration a été supprimée dans la v4.60.0) ; remplacée par une remarque exacte expliquant la présence des 26 tests ignorés (lacune de l’environnement WooCommerce dans PHPUnit). Ligne de jalon v4.60.0 ajoutée. |
| 22.05.2026 | 4.58.2 | Tableau de référence actualisé (ligne actuelle v4.58.2 — 1 237 / 3 736 / 15). 7 échecs de référence documentés liés aux quotas d’environnement `saas_block` signalés (hors périmètre). Jalons récents ajoutés entre v4.23.0 et v4.58.2. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.23.0 | Référence de tests v4.23.0 (567/2036/4), matrice CI (6 jobs + PHPCS), catégories de tests (rendu des codes courts, sanitizer, allowlist, key normalizer) ajoutées. |
| 19.03.2026 | 4.21.2 | Documentation de PHPUnit 9.6 et de MHM_Test_Listener ajoutée. |
