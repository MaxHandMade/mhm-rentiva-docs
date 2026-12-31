---
id: rate-limits-and-errors
title: "Obsługa błędów API i limitowanie żądań"
sidebar_label: "Limity żądań i kody błędów"
sidebar_position: 90
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Zestaw reguł służących do zapewnienia ciągłości działania usług API MHM Rentiva oraz do raportowania stanów błędów w ustandaryzowanym języku.
:::

# 🚦 Obsługa błędów API i limitowanie żądań

System wykorzystuje klasy `RateLimiter` i `ErrorHandler` zarówno do blokowania złośliwych ataków (brute-force, DoS), jak i do zwracania klientom spójnych komunikatów o błędach.

---

## 🛑 1. Limitowanie żądań

Limity żądań są stosowane dla każdego klucza API (v1) lub adresu IP (Public).

| Warstwa | Limit (żądania/minutę) | Skutek przekroczenia |
|---|---|---|
| **Publiczne API** | 30 | HTTP 429 |
| **Uwierzytelnione (klucz API)** | 60 | HTTP 429 |
| **Administracyjne/wewnętrzne** | 120 | HTTP 429 |

**Zabezpieczenia:**
- **`RateLimiter::check()`:** Egzekwuje limit żądań w zdefiniowanych oknach czasowych (okno przesuwne, Sliding Window).
- **Logowanie:** Przekroczenia limitu są rejestrowane za pomocą `AdvancedLogger` na poziomie `SECURITY_WARNING`.

---

## ❌ 2. Standardowe kody błędów

Wszystkie odpowiedzi API używają standardowych kodów statusu HTTP oraz niestandardowych kodów błędów aplikacji.

| Kod HTTP | Kod aplikacji | Opis |
|---|---|---|
| **400** | `INVALID_PARAMS` | Brakujący lub nieprawidłowo sformatowany parametr. |
| **401** | `AUTH_REQUIRED` | Brak nagłówka uwierzytelniania lub jest on nieprawidłowy. |
| **403** | `PERMISSION_DENIED` | Użytkownik lub klucz nie ma uprawnień do tej operacji. |
| **404** | `RESOURCE_NOT_FOUND` | Nie znaleziono rekordu o podanym ID. |
| **409** | `STATE_CONFLICT` | Operacja jest niezgodna z bieżącym stanem zasobu (np. rezerwacja niedostępnego pojazdu). |
| **429** | `RATE_LIMIT_EXCEEDED` | Przekroczono limit żądań na minutę. |
| **500** | `INTERNAL_ERROR` | Wystąpił nieoczekiwany błąd serwera. |

---

## 🛠️ 3. Logowanie i Correlation ID

System generuje **Correlation ID** (np. `req_abc123`) wraz z każdą odpowiedzią o błędzie:
- **Wskazówka dla deweloperów:** Szczegóły techniczne błędu (stack trace itp.) nigdy nie są zwracane w treści błędu. Zamiast tego zwracany jest identyfikator, który pomaga odnaleźć odpowiedni wpis w logach.
- **`ErrorHandler::format_error()`:** Centralnie przechwytuje i loguje wszystkie błędy oraz przekazuje je klientom w bezpiecznym formacie JSON.

---

## 📤 4. Przykładowa odpowiedź o błędzie

```json
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Bu işlem için 'rentiva_vendor' yetkisi gereklidir.",
    "correlation_id": "err_1773849524"
  }
}
```

## Podsumowanie sekcji
- `RateLimiter` chroni system; `ErrorHandler` standaryzuje komunikację.
- Błędy nigdy nie są zwracane jako surowe błędy PHP, lecz jako sformatowany JSON.
- Correlation ID ułatwia śledzenie błędów w środowisku produkcyjnym.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły dotyczące warstw limitów żądań, kodów błędów aplikacji i Correlation ID. |
