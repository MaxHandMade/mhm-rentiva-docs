---
id: test-suite
title: "Suite di test e infrastruttura"
sidebar_label: "Strumenti di test"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina spiega agli sviluppatori l'ecosistema di test di MHM Rentiva: configurazione di PHPUnit, matrice CI, wrapper Docker e struttura del Listener personalizzato.
:::

# Architettura della suite di test

MHM Rentiva utilizza un'infrastruttura **PHPUnit 9.6** personalizzata per WordPress. Questa infrastruttura è rafforzata da strumenti personalizzati che garantiscono sia la velocità dei test sia la qualità della pulizia del database.

---

## Baseline dei test attuale

| Versione | Test | Asserzioni | Saltati | Data |
|---|---|---|---|---|
| **v4.63.0** (attuale) | **1.366** | **4.060** | 26 | 02.07.2026 |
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
| v4.20.0 (baseline iniziale bloccata) | 268 | 1.379 | — | — |

> **Nota sui test saltati:** i 26 test saltati sono test di integrazione dipendenti da WooCommerce (`WP_Ajax_UnitTestCase`) che vengono saltati negli ambienti in cui WooCommerce non è inizializzato nel DB di test di PHPUnit: si tratta di una lacuna nota dell'ambiente, non di un difetto. La correttezza di quei percorsi di codice viene verificata separatamente tramite la riproduzione dal vivo con `wp eval` e smoke test nel browser. I fallimenti di baseline dovuti alla quota d'ambiente `saas_block` documentati in precedenza non sono più applicabili: quel livello di orchestrazione è stato rimosso nella v4.60.0.

---

## Categorie di test

### Test di rendering degli shortcode
13 file di test di rendering degli shortcode convalidano l'output di tutti gli shortcode. Questi test coprono la pipeline CAM end-to-end: `AllowlistRegistry` -> `CanonicalAttributeMapper` -> shortcode `render()`.

### Test di SettingsSanitizer
4 file di test di SettingsSanitizer verificano la sanificazione e la convalida dei valori delle impostazioni.

### Test di AllowlistRegistry
Vengono verificate 199 chiavi di attributo univoche, 19 voci TAG_MAPPING e la coerenza dei valori enum.

### Test di KeyNormalizer
27 test, 32 asserzioni: conversione camelCase/snake_case, risoluzione degli alias e casi limite.

---

## Matrice CI

La pipeline CI viene eseguita sulla seguente matrice:

| | PHP 8.2 | PHP 8.3 | PHP 8.4 | PHP 8.5 |
|---|---|---|---|---|
| **WP 7.0 + WooCommerce 11.1** | PHPUnit | | | |
| **WP più recente + WooCommerce 11.4** | PHPUnit | PHPUnit + PHPCS | PHPUnit | PHPUnit |

- **Totale:** 10 job PHPUnit paralleli; ogni cella viene eseguita una volta come sito singolo e una volta come multisito
- **Gate PHPCS:** viene eseguito tramite `composer phpcs` su PHP 8.3 ed è un gate obbligatorio
- Il merge non è consentito finché tutti i job non vengono superati
- Due job settimanali al di fuori della matrice testano la versione di sviluppo di WordPress e avvisano quando WooCommerce o Elementor hanno una release più recente di quella fissata

---

## Componenti principali

### 1. Configurazione di PHPUnit (`phpunit.xml`)
Il processo di test inizializza l'ambiente di test di WordPress tramite `tests/bootstrap.php`.
- **Copertura:** monitora la directory `./src/` con un obiettivo di copertura del 100%.
- **Multisito:** impostato su `0` (false) per impostazione predefinita.

### 2. MHM Test Listener (`MHM_Test_Listener`)
Un listener personalizzato che applica la strategia "Hybrid Reset".
- **Scopo:** pulisce automaticamente le tabelle temporanee (con prefisso `wptests_`) create durante le esecuzioni di test isolate (`MHM_TEST_IS_ISOLATED`).
- **Sicurezza:** elimina solo le tabelle che corrispondono a un pattern controllato (`DROP TABLE IF EXISTS`).

---

## Uso di Docker e della CLI

I test vengono eseguiti all'interno di un container **Docker** isolato, indipendentemente dal sistema operativo host (Windows/macOS/Linux).

```bash
# Run all tests
npm run test

# Run only a specific group
docker exec -it mhm-container vendor/bin/phpunit --group financial

# PHPCS check (CI gate)
composer phpcs
```

---

## Report di copertura del codice

Il sistema applica regole di copertura rigorose per i moduli finanziari e principali critici.
- **Report HTML:** generato nella directory `build/coverage`.
- **Moduli critici:** i moduli `src/Core/Financial` e `src/Core/Security` vengono sempre verificati.

---

## Fixture di test

I dati di test sono conservati nella directory `tests/fixtures`.
- **Idempotenza:** poiché il database viene pulito prima di ogni suite di test, i test sono indipendenti tra loro.
- **Isolamento:** grazie a `MHM_Test_Listener`, i dati non entrano in conflitto durante le esecuzioni di test parallele.

## Riepilogo della sezione
- L'infrastruttura di test è basata su **PHPUnit 9.6**.
- **1.366 test, 4.060 asserzioni, 26 saltati** (baseline v4.63.0; i test saltati sono una lacuna nota dell'ambiente WooCommerce in PHPUnit, non difetti).
- Matrice CI: **10 job PHPUnit** (PHP 8.2/8.3/8.4/8.5 sull'ultima versione di WordPress, PHP 8.2 sulle versioni supportate più vecchie; sito singolo e multisito) + gate PHPCS.
- L'inquinamento del database viene evitato con la strategia **Hybrid Reset**.
- Durante lo sviluppo, `npm run test` è il comando di convalida principale.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 24.12.2026 | 6.7.1 | Matrice CI aggiornata: da PHP 8.2 a 8.5, versioni di WordPress e WooCommerce supportate più vecchie. |
| 02.07.2026 | 4.63.0 | Tabella della baseline aggiornata (riga attuale v4.63.0 — 1.366 / 4.060 / 26). Rimossa la nota obsoleta su `saas_block` (quel livello di orchestrazione è stato rimosso nella v4.60.0); sostituita con una nota accurata sul motivo dei 26 test saltati (lacuna dell'ambiente WooCommerce in PHPUnit). Aggiunta la riga della milestone v4.60.0. |
| 22.05.2026 | 4.58.2 | Tabella della baseline aggiornata (riga attuale v4.58.2 — 1.237 / 3.736 / 15). Segnalati 7 fallimenti di baseline documentati dovuti alla quota d'ambiente `saas_block` (fuori ambito). Aggiunte le milestone recenti tra v4.23.0 e v4.58.2. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.23.0 | Aggiunti baseline dei test v4.23.0 (567/2036/4), matrice CI (6 job + PHPCS), categorie di test (rendering degli shortcode, sanitizer, allowlist, key normalizer). |
| 19.03.2026 | 4.21.2 | Aggiunta la documentazione di PHPUnit 9.6 e MHM_Test_Listener. |
