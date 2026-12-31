---
id: financial-rest-callbacks
title: "API wywołania zwrotnego płatności (Payout Callback)"
sidebar_label: "API Payout Callback"
sidebar_position: 50
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten punkt końcowy służy do bezpiecznego odbierania wyników wypłat od zewnętrznych operatorów płatności (banków, instytucji płatniczych) i odpowiedniej aktualizacji rekordów w Ledgerze.
:::

# 🧾 API wywołania zwrotnego płatności

API Payout Callback to ostatni krok cyklu finansowego. Aktualizuje stan finansowy systemu na podstawie sygnałów „Powodzenie” lub „Niepowodzenie” otrzymywanych ze świata zewnętrznego.

---

## 📍 Szczegóły punktu końcowego
- **URL:** `/wp-json/mhm-rentiva/v1/payouts/{id}/callback`
- **Metoda:** `POST`
- **Weryfikacja:** HMAC SHA-256 (wymagana)

---

## 🛡️ 1. Bezpieczeństwo i weryfikacja (HMAC)

Aby zapobiec fałszywym powiadomieniom, każde żądanie musi zawierać następujące nagłówki:
- **`X-MHM-Timestamp`:** znacznik czasu UTC wysłania żądania. Jeśli różnica w stosunku do czasu serwera przekracza 300 sekund, żądanie zostaje odrzucone.
- **`X-MHM-Signature`:** wartość skrótu `HMAC SHA-256` wygenerowana na podstawie treści żądania i klucza tajnego (Secret Key).

---

## 📥 Treść żądania (Payload)

```json
{
  "status": "confirmed",
  "external_reference": "TRX_998877",
  "reason": "" 
}
```

- **`status`:** `confirmed` (Powodzenie) lub `failed` (Niepowodzenie).
- **`external_reference`:** numer referencyjny transakcji nadany przez instytucję płatniczą.
- **`reason`:** powód odrzucenia w przypadku niepowodzenia.

---

## ⚙️ 2. Reguły biznesowe i aktualizacja Ledgera

System wykonuje atomowe operacje na Ledgerze w zależności od otrzymanego statusu:

| Status | Operacja | Opis |
|---|---|---|
| **potwierdzona** | Aktualizacja statusu | Rekord wypłaty zostaje oznaczony jako `completed`. Do Ledgera nie jest dodawany nowy wiersz (saldo zostało już wcześniej pomniejszone). |
| **nieudana** | `payout_reversal` | Ponieważ płatność się nie powiodła, wcześniej potrącone saldo zostaje zwrócone sprzedawcy. Do Ledgera dodawany jest zapis odwrotny. |
| **Zduplikowane żądanie** | Idempotentność | Jeśli dany `payout_id` ma już status końcowy, nie jest podejmowane żadne działanie i zwracany jest `200 OK`. |

---

## 🚦 3. Obsługa błędów
- **401 Unauthorized:** weryfikacja podpisu nie powiodła się.
- **404 Not Found:** nieprawidłowy identyfikator wypłaty (Payout ID).
- **429 Too Many Requests:** przekroczono limit żądań (20 żądań/minutę).

## Podsumowanie sekcji
- API wywołania zwrotnego wykorzystuje weryfikację HMAC, aby zapewnić integralność danych finansowych.
- Przy statusie `failed` uruchamiany jest mechanizm automatycznego zwrotu środków na saldo (`reversal`).
- Wszystkie operacje są rejestrowane jako ścieżka audytu za pomocą `AdvancedLogger`.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły weryfikacji HMAC i logikę odwracania (Reversal). |
