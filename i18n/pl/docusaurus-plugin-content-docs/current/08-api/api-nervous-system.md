---
id: api-nervous-system
title: "Układ nerwowy (komunikacja wewnętrzna)"
sidebar_label: "Układ nerwowy"
sidebar_position: 10
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
MHM Rentiva korzysta z trzywarstwowej architektury komunikacji („Układ nerwowy”), aby obsługiwać interakcje użytkowników i synchronizować dane między modułami: **AJAX**, **REST API (v1)** oraz **Interactivity API**.
:::

# 🧠 Układ nerwowy: kanały komunikacji

Wewnętrzna architektura komunikacji wtyczki jest zoptymalizowana pod kątem wysokiej wydajności i niskich opóźnień.

---

## ⚡ 1. Warstwa AJAX (admin-ajax.php)

Główny kanał używany w kokpicie sprzedawcy i do interakcji z formularzami na stronie.

| Hook (akcja) | Odpowiedzialny kontroler | Funkcja |
| :--- | :--- | :--- |
| `mhmrentiva_fetch_vendor_stats` | `AnalyticsController` | Pobiera dane KPI i wykresów Sparkline do kokpitu. |
| `mhmrentiva_request_payout` | `PayoutAjaxController` | Inicjuje żądania wypłat w sposób atomowy. |
| `mhmrentiva_filter_results` | `SearchResults` | Filtruje listę pojazdów bez przeładowania strony. |
| `mhmrentiva_approve_iban` | `VendorOnboardingController` | Zatwierdza zmiany numeru IBAN z panelu administracyjnego. |

---

## 🌐 2. REST API v1 (mhm-rentiva/v1)

Architektura, która komunikuje się z usługami zewnętrznymi (dostawcami płatności, aplikacjami mobilnymi) i obsługuje złożone konfiguracje.

### Główne endpointy:
- **`/locations`:** Dostarcza dane o lokalizacjach geograficznych dla modułów transferu i rezerwacji.
- **`/health`:** Sprawdza tabele bazy danych, status licencji i środowisko PHP.
- **`/payouts/{id}/callback`:** Używa weryfikacji HMAC, aby odrzucać niepodpisane żądania z systemów płatności.
- **`/availability`:** Sprawdza w czasie rzeczywistym dostępność w kalendarzu i oblicza cenę za pomocą silnika cenowego (Pricing Engine).

---

## 🧪 3. Interactivity API (WP 6.5+)

Używane w interfejsach opartych na blokach i interfejsach reaktywnych, zgodnie z nowymi standardami WordPressa.

- **`mhmLive.endpoint`:** Służy do odzwierciedlania w czasie rzeczywistym zmiany stanu po stronie serwera na frontendzie (np. licznik ulubionych).
- **Filtrowanie:** Zapewnia asynchroniczne ładowanie danych za pomocą `data-wp-context`.
- **Mikrointerakcje:** Animacje przycisków i komunikaty walidacji formularzy korzystają z tej warstwy.

---

## 🛡️ 4. Bezpieczeństwo i weryfikacja

We wszystkich kanałach komunikacji wymagane są następujące warstwy zabezpieczeń:
- **Nonce (CSRF):** Weryfikacja pola `_wpnonce` przy każdym żądaniu AJAX.
- **Uprawnienia (Capability):** Kontrola dostępu oparta na rolach za pomocą `current_user_can`.
- **AuthHelper:** Weryfikacja oparta na kluczu API dla dostępu z zewnątrz.

## Podsumowanie sekcji
- AJAX jest zoptymalizowany pod kątem interakcji w kokpicie użytkownika.
- REST API v1 to brama do integralności systemu i świata zewnętrznego.
- Interactivity API oferuje reaktywne metody zapewniające nowoczesne, płynne doświadczenie użytkownika.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły audytu Interactivity API i AJAX. |
