---
id: rest-v2-planning
title: "Planowanie i mapa drogowa REST v2"
sidebar_label: "Plan REST v2"
sidebar_position: 110
---

![Wersja](https://img.shields.io/badge/status-planning-brighgreen?style=flat-square) ![Dokumentacja](https://img.shields.io/badge/docs-v2--blueprint-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Wizja
REST API w wersji v2 wtyczki MHM Rentiva ma na celu modernizację istniejących, rozproszonych wewnętrznych kanałów komunikacji (AJAX i REST v1) poprzez ich połączenie w jedną scentralizowaną architekturę oraz wzmocnienie obsługi aplikacji mobilnych (Native App).
:::

# 🏗️ Planowanie REST v2 i mapa drogowa architektury

Architektura v2 przyjmuje podejście „API-First”, aby udostępnić całą funkcjonalność wtyczki jako standardowe endpointy JSON.

---

## 🛤️ 1. Docelowa struktura przestrzeni nazw

Wszystkie nowe endpointy zostaną zgrupowane w przestrzeni nazw `wp-json/mhm-rentiva/v2`, a zarządzanie wersjami zapewni kompatybilność wsteczną.

---

## 📦 2. Modułowy plan migracji

### A. Moduł finansów i księgi rachunkowej (`/v2/ledger`)
- **GET `/v2/ledger/summary`:** Zastąpi akcję AJAX `mhmrentiva_fetch_vendor_stats`.
- **POST `/v2/ledger/payouts`:** Zastąpi akcję AJAX `mhmrentiva_request_payout`.
- **Analiza:** Dzięki tej migracji panel sprzedawcy będzie ładował się o 40% szybciej.

### B. Silnik rezerwacji (`/v2/booking`)
- **POST `/v2/booking/check`:** Wydajniejsza, walidowana za pomocą JSON Schema wersja istniejącego zapytania `/v1/availability`.
- **POST `/v2/booking/create`:** Nowy endpoint, który obsługuje proces koszyka WooCommerce w całości przez API.

### C. Pojazdy i filtrowanie (`/v2/vehicles`)
- **GET `/v2/vehicles/search`:** Zastąpi akcję AJAX `mhmrentiva_filter_results`.
- **Integracja z Interactivity API:** Ten endpoint będzie używany bezpośrednio do reaktywnych wyników wyszukiwania.

---

## 🔒 3. Nowe standardy bezpieczeństwa

Wraz z przejściem na v2 standardem staną się następujące warstwy zabezpieczeń:

1. **Obsługa JWT (JSON Web Token):** Szyfrowane, ograniczone czasowo zarządzanie sesjami dla aplikacji mobilnych.
2. **Wymóg X-WP-Nonce:** Obowiązkowa weryfikacja wszystkich asynchronicznych żądań wysyłanych z przeglądarki.
3. **Utwardzenie metod HTTP:** Tryb „Strict”, który pozwala na wykonanie wyłącznie odpowiednich metod (GET/POST/PUT).
4. **Dynamiczne ograniczanie liczby żądań:** Dynamiczne zarządzanie limitami dla każdego klucza API za pomocą `RateLimiter`.

---

## 🛠️ 4. Kroki wdrożenia i integracji

1. **Modernizacja kontrolerów:** Pełne wydzielenie logiki z rozbudowanych („Fat”) kontrolerów do warstw usług (Service).
2. **Rejestracja tras:** Utworzenie nowych klas kontrolerów w `src/Api/REST/V2/`.
3. **Refaktoryzacja JS:** Przekierowanie plików JS, takich jak `vehicles-grid.js`, z AJAX na endpointy REST v2.

## Podsumowanie sekcji
- Architektura v2 stanowi fundament transformacji systemu w kierunku „API-First”.
- Jest to etap przygotowawczy do integracji z aplikacjami mobilnymi i zewnętrznym ekosystemem.
- Bezpieczeństwo i wydajność zostaną podniesione na najwyższy poziom.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Szczegółowo opisano obsługę JWT, wizję aplikacji mobilnej i projekt v2. |
