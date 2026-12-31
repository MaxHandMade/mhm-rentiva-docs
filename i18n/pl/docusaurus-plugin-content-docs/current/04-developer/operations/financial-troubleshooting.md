---
id: financial-troubleshooting
title: "Rozwiązywanie problemów finansowych i macierz błędów"
sidebar_label: "Problemy finansowe"
sidebar_position: 2
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona to przewodnik po diagnozowaniu błędów technicznych w modułach finansowych i ich szybkim rozwiązywaniu.
:::

# 🔍 Rozwiązywanie problemów finansowych

Błędy finansowe zwykle wynikają z przerw w połączeniu sieciowym, brakujących uprawnień lub niespójności danych.

---

## 🛠️ Macierz kodów błędów i rozwiązań

| Kod błędu | Znaczenie | Pierwsza reakcja |
|---|---|---|
| `401 Unauthorized` | Błąd HMAC / podpisu | Sprawdź zgodność klucza API Secret oraz czas serwera (NTP). |
| `403 Forbidden` | Blokada nadzorcza | Sprawdź za pomocą `GovernanceService`, czy sprzedawca jest w stanie `Freeze`. |
| `409 Invalid State` | Konflikt statusu | Upewnij się, że wywołanie zwrotne webhooka przychodzi tylko dla wypłat o statusie `Processing` lub `Approved`. |
| `429 Too Many Requests` | Przekroczono limit żądań | Wyczyść rekordy `WebhookRateLimiter` lub złagodź limity. |
| `Atomic Failure` | Wycofanie transakcji w bazie danych | Połączenie mogło zostać przerwane w trakcie transakcji. Upewnij się, że w `Ledger` nie ma zduplikowanych wpisów. |

---

## 🚩 Typowe scenariusze i diagnoza

### 1. Oczekiwane saldo jest nieprawidłowe (niezgodność salda)
Jeśli panel sprzedawcy nie zgadza się z tabelami księgi (Ledger):
- **Diagnoza:** Przeszukaj tabelę `mhmrentiva_ledger` z filtrem `source_type`.
- **Rozwiązanie:** Uruchom asynchronicznie `Ledger::calculate_net_balance()`, aby wymusić ponowne przeliczenie w bazie danych.

### 2. Wypłata pozostaje w statusie „Zatwierdzono” (brak wywołania zwrotnego)
Jeśli zatwierdzona płatność nie przechodzi do statusu „Potwierdzone”:
- **Diagnoza:** Przejrzyj rekordy `WebhookLog`, aby znaleźć błąd powiadomienia z banku.
- **Rozwiązanie:** Ręcznie uruchom ponownie webhook (przez cURL z symulacją podpisu).

### 3. Podwójny wpis
Jeśli utworzono dwa rekordy księgi (Ledger) z tym samym identyfikatorem transakcji:
- **Diagnoza:** Uruchom skrypt `ForensicHardeningTest` dla tego użytkownika.
- **Rozwiązanie:** Zneutralizuj drugi rekord za pomocą `record_reversal()`. **Nigdy nie usuwaj ręcznie.**

---

## 📄 Procedura przeglądania logów

Monitoruj następujące kanały logów, aby zlokalizować źródło problemu:
- **WP Debug Log:** dla błędów PHP i ostrzeżeń `Util`.
- **Logi Stitch / API:** do weryfikacji zawartości ładunku (payload) webhooka.
- **Logi audytu:** dla odmów uprawnień zarejestrowanych przez `GovernanceService`.

## Podsumowanie sekcji
- Większość błędów wynika z problemów z **HMAC** lub **NTP** (synchronizacja czasu).
- W przypadku niespójności księgi (Ledger) punktem odniesienia są zawsze wiersze bazy danych (WPDB).
- Logi są dowodem kryminalistycznym problemu i nie wolno ich usuwać.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano macierz błędów i problemy z saldem asynchronicznym. |
