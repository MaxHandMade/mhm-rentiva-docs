---
id: test-suite
title: "Zestaw testów i infrastruktura"
sidebar_label: "Narzędzia testowe"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona objaśnia programistom ekosystem testów MHM Rentiva — konfigurację PHPUnit, macierz CI, wrappery Docker oraz niestandardową strukturę Listenera.
:::

# Architektura zestawu testów

MHM Rentiva korzysta z infrastruktury **PHPUnit 9.6** dostosowanej do WordPressa. Infrastrukturę tę wzmacniają niestandardowe narzędzia, które gwarantują zarówno szybkość testów, jak i jakość czyszczenia bazy danych.

---

## Aktualny punkt odniesienia testów

| Wersja | Testy | Asercje | Pominięte | Data |
|---|---|---|---|---|
| **v4.63.0** (aktualna) | **1366** | **4060** | 26 | 02.07.2026 |
| v4.60.0 | 1350 | — | — | 23.06.2026 |
| v4.58.2 | 1237 | 3736 | 15 | 22.05.2026 |
| v4.58.1 | 1231 | 3726 | 15 | 21.05.2026 |
| v4.58.0 | 1215 | — | — | 15.05.2026 |
| v4.39.0 | 1115 | 3425 | — | 10.05.2026 |
| v4.38.2 | 1070 | 3332 | 7 | 09.05.2026 |
| v4.37.0 | 982 | 3162 | — | 05.05.2026 |
| v4.27.0 | 728 | — | 6 | 23.04.2026 |
| v4.26.5 | 720 | 2601 | 6 | 15.04.2026 |
| v4.23.0 | 567 | 2036 | 4 | 26.03.2026 |
| v4.20.0 (początkowy zablokowany punkt odniesienia) | 268 | 1379 | — | — |

> **Uwaga dotycząca pominiętych testów:** 26 pominiętych testów to testy integracyjne zależne od WooCommerce (`WP_Ajax_UnitTestCase`), które są pomijane w środowiskach, w których WooCommerce nie jest załadowany w testowej bazie danych PHPUnit — to znana luka środowiskowa, a nie błąd. Poprawność tych ścieżek kodu jest weryfikowana osobno poprzez odtworzenie na żywo za pomocą `wp eval` oraz testy dymne w przeglądarce. Wcześniej udokumentowane błędy punktu odniesienia `saas_block` związane z limitami środowiska już nie występują — ta warstwa orkiestracji została usunięta w wersji v4.60.0.

---

## Kategorie testów

### Testy renderowania shortcode'ów
13 plików testów renderowania shortcode'ów sprawdza wynik działania wszystkich shortcode'ów. Testy te obejmują cały potok CAM od początku do końca: `AllowlistRegistry` -> `CanonicalAttributeMapper` -> shortcode `render()`.

### Testy SettingsSanitizer
4 pliki testów SettingsSanitizer testują oczyszczanie i walidację wartości ustawień.

### Testy AllowlistRegistry
Weryfikowanych jest 199 unikalnych kluczy atrybutów, 19 wpisów TAG_MAPPING oraz spójność wartości enum.

### Testy KeyNormalizer
27 testów, 32 asercje — konwersja camelCase/snake_case, rozwiązywanie aliasów i przypadki brzegowe.

---

## Macierz CI

Potok CI działa na następującej macierzy:

| | PHP 8.2 | PHP 8.3 | PHP 8.4 | PHP 8.5 |
|---|---|---|---|---|
| **WP 7.0 + WooCommerce 11.1** | PHPUnit | | | |
| **WP najnowszy + WooCommerce 11.4** | PHPUnit | PHPUnit + PHPCS | PHPUnit | PHPUnit |

- **Razem:** 10 równoległych zadań PHPUnit; każda komórka jest uruchamiana raz jako pojedyncza witryna i raz jako sieć witryn (multisite)
- **Bramka PHPCS:** Uruchamiana przez `composer phpcs` na PHP 8.3 i jest obowiązkową bramką
- Scalanie nie jest dozwolone, dopóki wszystkie zadania nie zakończą się powodzeniem
- Dwa cotygodniowe zadania poza macierzą testują wersję rozwojową WordPressa i ostrzegają, gdy WooCommerce lub Elementor ma nowsze wydanie niż przypięte

---

## Główne komponenty

### 1. Konfiguracja PHPUnit (`phpunit.xml`)
Proces testowy inicjalizuje środowisko testowe WordPressa za pomocą `tests/bootstrap.php`.
- **Pokrycie:** Śledzi katalog `./src/` z docelowym pokryciem 100%.
- **Sieć witryn:** Domyślnie ustawione na `0` (false).

### 2. MHM Test Listener (`MHM_Test_Listener`)
Niestandardowy listener stosujący strategię „Hybrid Reset”.
- **Cel:** Automatycznie usuwa tabele tymczasowe (z prefiksem `wptests_`) tworzone podczas izolowanych przebiegów testów (`MHM_TEST_IS_ISOLATED`).
- **Bezpieczeństwo:** Usuwa wyłącznie tabele pasujące do kontrolowanego wzorca (`DROP TABLE IF EXISTS`).

---

## Użycie Dockera i CLI

Testy działają w izolowanym kontenerze **Docker** niezależnie od systemu operacyjnego hosta (Windows/macOS/Linux).

```bash
# Run all tests
npm run test

# Run only a specific group
docker exec -it mhm-container vendor/bin/phpunit --group financial

# PHPCS check (CI gate)
composer phpcs
```

---

## Raport pokrycia kodu

System egzekwuje rygorystyczne zasady pokrycia dla krytycznych modułów finansowych i podstawowych.
- **Raport HTML:** Generowany w katalogu `build/coverage`.
- **Moduły krytyczne:** Moduły `src/Core/Financial` i `src/Core/Security` są zawsze audytowane.

---

## Dane testowe (fixtures)

Dane testowe są przechowywane w katalogu `tests/fixtures`.
- **Idempotentność:** Ponieważ baza danych jest czyszczona przed każdym zestawem testów, testy są od siebie niezależne.
- **Izolacja:** Dzięki `MHM_Test_Listener` dane nie kolidują ze sobą podczas równoległych przebiegów testów.

## Podsumowanie sekcji
- Infrastruktura testowa opiera się na **PHPUnit 9.6**.
- **1366 testów, 4060 asercji, 26 pominiętych** (punkt odniesienia v4.63.0; pominięcia wynikają ze znanej luki środowiskowej WooCommerce w PHPUnit, a nie z błędów).
- Macierz CI: **10 zadań PHPUnit** (PHP 8.2/8.3/8.4/8.5 na najnowszym WordPressie, PHP 8.2 na najstarszych obsługiwanych wersjach; pojedyncza witryna i sieć witryn) + bramka PHPCS.
- Zanieczyszczeniu bazy danych zapobiega strategia **Hybrid Reset**.
- Podczas prac rozwojowych podstawowym poleceniem walidacyjnym jest `npm run test`.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 24.12.2026 | 6.7.1 | Zaktualizowano macierz CI: PHP od 8.2 do 8.5, najstarsze obsługiwane wersje WordPressa i WooCommerce. |
| 02.07.2026 | 4.63.0 | Odświeżono tabelę punktu odniesienia (aktualny wiersz v4.63.0 — 1366 / 4060 / 26). Usunięto nieaktualną uwagę dotyczącą `saas_block` (ta warstwa orkiestracji została usunięta w wersji v4.60.0); zastąpiono ją dokładnym wyjaśnieniem, dlaczego występuje 26 pominięć (luka środowiskowa WooCommerce w PHPUnit). Dodano wiersz kamienia milowego v4.60.0. |
| 22.05.2026 | 4.58.2 | Odświeżono tabelę punktu odniesienia (aktualny wiersz v4.58.2 — 1237 / 3736 / 15). Odnotowano 7 udokumentowanych błędów punktu odniesienia `saas_block` związanych z limitami środowiska (poza zakresem). Dodano ostatnie kamienie milowe między v4.23.0 a v4.58.2. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 27.03.2026 | 4.23.0 | Dodano punkt odniesienia testów v4.23.0 (567/2036/4), macierz CI (6 zadań + PHPCS) oraz kategorie testów (renderowanie shortcode'ów, sanitizer, allowlist, key normalizer). |
| 19.03.2026 | 4.21.2 | Dodano dokumentację PHPUnit 9.6 i MHM_Test_Listener. |
