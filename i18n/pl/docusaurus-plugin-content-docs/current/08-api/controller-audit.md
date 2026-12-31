---
id: controller-audit
title: "Architektura kontrolerów i logika biznesowa"
sidebar_label: "Audyt kontrolerów"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
MHM Rentiva dąży do przenoszenia logiki biznesowej do klas usług, aby uniknąć antywzorca „Fat Controller”. Ta strona jest technicznym raportem z audytu obecnych kontrolerów.
:::

# 🧬 Architektura warstwy kontrolerów i usług

Architektura wtyczki opiera się na tym, że kontrolery jedynie odbierają żądania, sprawdzają uprawnienia i przekazują pracę do odpowiednich klas usług.

---

## 🏗️ 1. Wzorce projektowe kontrolerów

Wszystkie klasy `*Controller.php` muszą przestrzegać następujących zasad:
- **Tylko prezentacja:** Nie mogą wykonywać obliczeń na danych.
- **Walidacja:** Muszą walidować dane wejściowe żądania.
- **Autoryzacja:** Muszą sprawdzać uprawnienia za pomocą `current_user_can` lub `SecurityHelper`.

---

## 📊 2. Raport kontrolerów AJAX

### A. AnalyticsController (cienki kontroler)
- **Plik:** `src/Core/Dashboard/AnalyticsController.php`
- **Rola:** Obsługuje żądania statystyk.
- **Logika biznesowa:** Dane o przychodach, obłożeniu i wykresach znajdują się w całości w `AnalyticsService`.
- **Wynik:** ✅ **Zgodny ze standardami.**

### B. PayoutAjaxController (cienki kontroler)
- **Plik:** `src/Core/Financial/PayoutAjaxController.php`
- **Rola:** Inicjuje żądania wypłat.
- **Logika biznesowa:** Operację wykonują klasy `PayoutService` i `AtomicPayoutService` (transakcja).
- **Wynik:** ✅ **Zgodny ze standardami.**

---

## 🌐 3. Raport kontrolerów REST

### A. HealthController (status audytu)
- **Plik:** `src/Api/REST/HealthController.php`
- **Obserwacja:** Niektóre zapytania dotyczące kondycji bazy danych znajdują się bezpośrednio w kontrolerze.
- **Zalecenie:** Planowane jest przeniesienie tej logiki do klasy `SystemHealthService`.
- **Wynik:** ⚠️ **Oczekuje na poprawę.**

### B. PayoutCallbackController (kontroler transakcji)
- **Plik:** `src/Api/REST/PayoutCallbackController.php`
- **Rola:** Przetwarza wywołania zwrotne płatności wraz z ich dowodami.
- **Bezpieczeństwo:** Weryfikacja podpisu HMAC jest obsługiwana centralnie przez `AuthHelper`.
- **Wynik:** ✅ **Zgodny ze standardami.**

---

## 🛠️ 4. Standardy i zalecenia architektoniczne

Do standaryzacji obsługi błędów stosowane są następujące metody:
1. **`ErrorHandler::format_error()`:** Wszystkie odpowiedzi z błędami są standaryzowane za pomocą tej metody.
2. **Klasy DTO:** Przy zwracaniu dużych ładunków JSON zamiast tablic używane są klasy DTO, aby zagwarantować kontrakt danych.
3. **`Sanitizer::*`:** Wszystkie przychodzące zmienne są przetwarzane przez warstwę sanityzacji, a nie jako surowe dane.

## Podsumowanie sekcji
- Kontrolery są utrzymywane jako „cienkie”.
- Logika biznesowa jest scentralizowana w klasach „Usługa” (Service).
- Bezpieczeństwo API zapewniają `AuthHelper` i `SecurityHelper`.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano raport z audytu kontrolerów i wzorce projektowe. |
