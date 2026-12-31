---
id: availability-rest
title: "Sprawdzanie dostępności (Availability REST)"
sidebar_label: "Availability REST"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten endpoint sprawdza, czy określony pojazd jest dostępny do wynajmu w wybranym zakresie dat i godzin, oraz oblicza aktualną cenę.
:::

# 🚗 Endpoint sprawdzania dostępności

Sprawdzenie dostępności to pierwszy i najważniejszy krok procesu rezerwacji. Zwraca wyniki w czasie rzeczywistym przy użyciu klas `Util::has_overlap()` i `PricingEngine`.

---

## 📍 Szczegóły endpointu
- **URL:** `/wp-json/mhm-rentiva/v1/availability`
- **Metoda:** `POST`
- **Uprawnienia:** publiczny (jeśli nie jest to interfejs administratora/sprzedawcy)

---

## 📥 Parametry żądania (treść JSON)

| Parametr | Typ | Wymagany | Opis |
|---|---|---|---|
| `vehicle_id` | `int` | Tak | ID sprawdzanego pojazdu. |
| `pickup_date` | `string` | Tak | Data odbioru (`YYYY-MM-DD`). |
| `pickup_time` | `string` | Tak | Godzina odbioru (`HH:MM`). |
| `return_date` | `string` | Tak | Data zwrotu (`YYYY-MM-DD`). |
| `return_time` | `string` | Tak | Godzina zwrotu (`HH:MM`). |
| `location_id` | `int` | Nie | Miejsce dostawy (może wpływać na cenę). |

---

## 📤 Przykład poprawnej odpowiedzi

```json
{
  "success": true,
  "data": {
    "available": true,
    "pricing": {
      "base_price": 1200.00,
      "service_fee": 150.00,
      "total_price": 1350.00,
      "currency": "TRY"
    },
    "duration": {
      "days": 3,
      "hours": 0
    }
  }
}
```

---

## 🛡️ Bezpieczeństwo i walidacja
1. **Kolejność dat:** data zwrotu nie może być wcześniejsza niż data odbioru.
2. **Kontrola godziny:** godzina odbioru musi być zgodna z regułami minimalnego czasu trwania rezerwacji.
3. **`RateLimiter`:** wiele zapytań z tego samego adresu IP w ciągu sekundy jest automatycznie ograniczanych.
4. **Oczyszczanie:** wszystkie dane wejściowe są oczyszczane za pomocą `Sanitizer::absint()` i `sanitize_text_field()`.

---

## ❌ Stany błędów

| Kod | Komunikat | Przyczyna |
|---|---|---|
| **400** | `INVALID_DATE_RANGE` | Daty odbioru/zwrotu są nielogiczne. |
| **404** | `VEHICLE_NOT_FOUND` | Nie znaleziono pojazdu o podanym ID. |
| **409** | `VEHICLE_NOT_AVAILABLE` | Pojazd jest już zarezerwowany w podanych datach. |
| **429** | `TOO_MANY_REQUESTS` | Przekroczono limit zapytań. |

## 📅 Reguły dat (od wersji 6.8.0)

`/availability` i `/availability/with-alternatives` stosują ustawienia rezerwacji na ten sam dzień i rezerwacji z wyprzedzeniem. Odrzucone żądanie zwraca HTTP **400**, `"ok": false`, `message` dla klienta oraz jedną z poniższych wartości w `code`:

| `code` | Przyczyna |
|---|---|
| `past_pickup` | Godzina odbioru już minęła. Od wersji 6.8.0 `/availability` również to odrzuca. |
| `pickup_date_refused` | Data odbioru nie jest dostępna: ten sam dzień, gdy ta opcja jest wyłączona, lub data wykraczająca poza liczbę dni rezerwacji z wyprzedzeniem. |

## Podsumowanie sekcji
- Endpoint `availability` dostarcza zarówno informacji o dostępności, jak i o cenie.
- `Util::has_overlap()` wykrywa konflikty w ciągu kilku sekund.
- Używany do reaktywnych aktualizacji w kalendarzach i formularzach rezerwacji na froncie.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 27.12.2026 | 6.8.0 | Nowa odmowa `pickup_date_refused`; `/availability` również odrzuca odbiór w przeszłości (`past_pickup`). |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Szczegółowo opisano schemat żądania/odpowiedzi JSON oraz kody błędów. |
