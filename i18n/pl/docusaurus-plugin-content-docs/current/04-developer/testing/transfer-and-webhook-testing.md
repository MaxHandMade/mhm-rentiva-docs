---
id: transfer-and-webhook-testing
title: "Strategia testów transferów i webhooków"
sidebar_label: "Testy transferów/webhooków"
sidebar_position: 4
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej w WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w artykule [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na stronie [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje procesy testowania asynchronicznie działającego modułu transferów MHM Rentiva oraz udostępnionych na zewnątrz punktów końcowych webhooków.
:::

# 🛰️ Model testów transferów i webhooków

Warstwy transferów i webhooków to najważniejsze punkty końcowe, przez które system komunikuje się ze światem zewnętrznym. Dlatego scenariusze testowe opierają się na zasadzie „bezpiecznego odrzucenia” (Safe Reject).

---

## 🛣️ Testy transferów i lokalizacji

Testy uruchamiane za pomocą `HybridLocationTest.php` weryfikują logikę wyszukiwania opartego na lokalizacji oraz obliczania tras:
- **Hybrydowa logika danych:** sprawdza, czy lokalizacje są pobierane spójnie zarówno z metadanych, jak i z niestandardowych tabel.
- **Integralność tras:** sprawdza, czy dla niezdefiniowanych tras system zwraca prawidłowe rozwiązanie awaryjne („Fallback”, czyli komunikat o błędzie lub trasę alternatywną).
- **Wyszukiwanie asynchroniczne:** przeprowadza testy wydajności i poprawności zapytań wyszukiwania opartych na lokalizacji, wysyłanych z frontendu.

---

## 🛡️ Bezpieczeństwo webhooków i ograniczanie liczby żądań

Powiadomienia przychodzące ze źródeł zewnętrznych (bank, dostawca płatności itp.) podlegają ścisłej kontroli za pomocą `WebhookRateLimiterTest.php`:
- **Ograniczanie liczby żądań (Rate Limiting):** natychmiastowe blokowanie nietypowych skoków ruchu (ataków DDoS lub prób brute-force) z tego samego adresu IP lub źródła.
- **Walidacja danych (Payload Validation):** weryfikacja podpisu (HMAC) oraz walidacja przychodzących danych względem schematu JSON.
- **Idempotentność:** zapobieganie podwójnemu przetworzeniu tego samego powiadomienia webhooka.

---

## ⚠️ Scenariusze negatywne (przypadki brzegowe)

Aby zmierzyć odporność systemu, zawsze testowane są następujące sytuacje:
- **Konflikt między trasami:** próba jednoczesnej rezerwacji pojazdu na dwóch różnych trasach transferu.
- **Nieprawidłowy podpis webhooka:** żądania z błędnym lub wygasłym podpisem muszą zwracać `401 Unauthorized`.
- **Brakujący parametr:** obsługa żądań, w których podczas obliczania trasy brakuje współrzędnych lub danych miasta.

---

## 📊 Diagram przepływu testów (webhook)

```mermaid
graph LR
    A[External Request] --> B{Rate Limiter?}
    B -- Valid --> C{Signature Check?}
    B -- Blocked --> H[429 Too Many Requests]
    C -- Valid --> D[Message Processing]
    C -- Invalid --> I[401 Unauthorized]
    D --> E[Ledger Update]
```

## Podsumowanie sekcji
- Testy webhooków stawiają bezpieczeństwo w centrum uwagi.
- Testy transferów weryfikują architekturę „hybrydowych lokalizacji”.
- Oba moduły przechodzą testy odporności na błędy asynchroniczne (przekroczenie limitu czasu, wyścig).

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę zgodnie ze standardami HybridLocationTest i WebhookRateLimiterTest. |
