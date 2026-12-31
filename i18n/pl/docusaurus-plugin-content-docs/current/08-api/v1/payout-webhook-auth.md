---
id: payout-webhook-auth
title: "Uwierzytelnianie webhooków płatności"
sidebar_label: "Uwierzytelnianie webhooków wypłat"
sidebar_position: 80
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
`PayoutWebhookAuth` to wyspecjalizowana warstwa zabezpieczeń służąca do weryfikacji autentyczności powiadomień (webhooków) przychodzących z zewnętrznych serwisów płatniczych.
:::

# 🔒 Uwierzytelnianie webhooków płatności

MHM Rentiva poddaje każde powiadomienie o płatności otrzymane z zewnątrz rygorystycznemu procesowi weryfikacji, aby zachować integralność danych finansowych.

---

## 🛡️ 1. Model uwierzytelniania

Ten komponent działa jako rozszerzenie klasy `AuthHelper` i używa wyłącznie dedykowanych kluczy zdefiniowanych dla dostawców usług płatniczych (PSP).

- **Weryfikacja źródła:** sprawdza, czy żądania pochodzą wyłącznie ze znanych adresów IP lub mają prawidłową tożsamość aplikacji.
- **Klucz tajny:** dla każdej integracji z PSP definiowany jest unikalny `Webhook Secret`.

---

## ✍️ 2. Weryfikacja podpisu

Najczęściej stosowaną metodą zabezpieczenia jest `HMAC-SHA256`. Proces składa się z następujących kroków:

1. **Odczyt nagłówka:** pobierana jest wartość `X-Rentiva-Signature` z nagłówka żądania.
2. **Generowanie skrótu:** po stronie serwera obliczany jest nowy skrót na podstawie przychodzącej surowej treści żądania i systemowego `Webhook Secret`.
3. **Porównanie:** obliczony skrót jest porównywany z podpisem w nagłówku przy użyciu `hash_equals()` (odpornego na ataki czasowe).

---

## ⏳ 3. Ochrona przed powtórzeniami i nadmierną liczbą żądań

### Sprawdzanie znacznika czasu
Znacznik czasu w żądaniu jest porównywany z czasem serwera. Jeśli różnica przekracza 5 minut (300 s), żądanie jest traktowane jako „atak powtórzeniowy” (Replay Attack) i odrzucane.

### Ogranicznik częstotliwości webhooków
- Jeśli w ciągu jednej sekundy nadejdzie więcej niż jedno powiadomienie dla tego samego identyfikatora transakcji, system przetwarza tylko pierwsze.
- Klasa `WebhookRateLimiter` obsługuje zduplikowane wywołania (ponowienia) pochodzące od dostawcy płatności.

---

## ⚙️ 4. Strategia operacji idempotentnych

Jeśli dostawca usług płatniczych ponownie wyśle to samo powiadomienie o powodzeniu (`confirmed`):
- System sprawdza w bazie danych status tej operacji.
- Jeśli operacja ma już status „Zrealizowano”, żadna operacja w rejestrze (Ledger) nie jest wykonywana, ale do dostawcy usługi zwracane jest `200 OK`, aby zasygnalizować, że proces został zakończony.

## Podsumowanie sekcji
- `PayoutWebhookAuth` to najważniejsza warstwa zabezpieczeń zapobiegająca manipulacjom finansowym.
- Użycie `hash_equals` chroni przed atakami czasowymi.
- Ochrona przed powtórzeniami zapobiega ponownemu wykonaniu starych lub przechwyconych żądań.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły dotyczące HMAC-SHA256, hash_equals i ochrony przed atakami powtórzeniowymi (Replay Attack). |
