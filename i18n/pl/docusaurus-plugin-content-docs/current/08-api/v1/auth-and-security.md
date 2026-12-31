---
id: auth-and-security
title: "Uwierzytelnianie i bezpieczeństwo API"
sidebar_label: "Uwierzytelnianie i bezpieczeństwo"
sidebar_position: 20
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Opisuje protokoły bezpieczeństwa stosowane w celu zapewnienia integralności i poufności wymiany danych w warstwie API MHM Rentiva.
:::

# 🔐 Architektura bezpieczeństwa API

System stosuje wielowarstwową strategię weryfikacji zarówno dla żądań wewnętrznych, jak i zewnętrznych.

---

## 🛡️ 1. Metody uwierzytelniania

### A. Ochrona Nonce (CSRF) (wewnętrzna)
Używana dla wewnętrznych żądań AJAX i Interactivity API.
- **Nagłówek:** `X-WP-Nonce`
- **Weryfikacja:** `check_ajax_referer()` lub `rest_cookie_check_errors()`.

### B. Klucz API (zewnętrzny)
Zarządzany przez `AuthHelper` na potrzeby integracji zewnętrznych.
- **Nagłówek:** `X-Rentiva-API-Key`
- **Funkcja:** Klucz API określa poziom uprawnień (odczyt/zapis) przypisany do tego klucza.

### C. Weryfikacja podpisu HMAC (webhook)
Kluczowy krok bezpieczeństwa dla wywołań zwrotnych płatności.
- **Nagłówek:** `X-Rentiva-Signature`
- **Logika:** Skrót wygenerowany na podstawie przychodzącej treści JSON i klucza tajnego jest porównywany z wartością w nagłówku.

---

## 🚦 2. Autoryzacja

Po uwierzytelnieniu sprawdzane jest, czy użytkownik ma uprawnienia do wykonania operacji:
- **`current_user_can('manage_options')`:** Operacje na poziomie administratora.
- **`current_user_can('rentiva_vendor')`:** Operacje na poziomie sprzedawcy.
- **`Mode::featureEnabled()`:** Ograniczenie funkcji w zależności od poziomu licencji.

---

## 🚀 3. Bezpieczeństwo i sanityzacja żądań

### Walidacja parametrów
Wszystkie punkty końcowe walidują dane za pomocą tablicy `args`:
```php
'id' => [
    'validate_callback' => function($param) {
        return is_numeric($param);
    },
    'sanitize_callback' => 'absint',
]
```

### Ograniczanie liczby żądań
Nadmierna liczba żądań z tego samego adresu IP lub klucza API jest blokowana za pomocą metody `RateLimiter::check()`. Domyślny limit: 60 żądań na minutę.

---

## 📦 4. Bezpieczeństwo przesyłania danych
- **HTTPS:** HTTPS jest wymagany dla wszystkich punktów końcowych API.
- **Sekrety:** Klucze API są przechowywane w bazie danych w postaci zaszyfrowanej.
- **Preflight (CORS):** Akceptowane są tylko żądania z dozwolonych źródeł.

## Lista kontrolna
1. Czy wszystkie żądania POST mają sprawdzanie Nonce?
2. Czy weryfikacja klucza API odbywa się przez `AuthHelper`?
3. Czy wrażliwe wartości są maskowane w odpowiedziach JSON?
4. Czy `RateLimiter` jest aktywne?

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły dotyczące Nonce, klucza API, HMAC i ograniczania liczby żądań. |
