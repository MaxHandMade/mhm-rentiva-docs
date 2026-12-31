---
id: transfer-api-and-webhooks
title: "Usługi transferu i przepływy webhooków"
sidebar_label: "API transferu i webhooki"
sidebar_position: 100
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona wyjaśnia asynchroniczną strukturę działania modułu transferu, proces dodawania do koszyka oraz komunikację przez webhooki z usługami zewnętrznymi.
:::

# 🛣️ Usługi transferu i przepływy webhooków

W przeciwieństwie do modułu wynajmu moduł transferu obejmuje wycenę od punktu do punktu oraz niestandardowe obliczenia tras. Te procesy są obsługiwane hybrydowo przez AJAX i REST API.

---

## 🛒 1. Przepływ rezerwacji transferu (frontend)

Interakcje po stronie klienta są wykonywane przez AJAX, co zapewnia wysoką wydajność:

- **Akcja:** `rentiva_transfer_add_to_cart`
- **Bezpieczeństwo:** wymagana jest weryfikacja `rentiva_transfer_nonce`.
- **Model danych:** dodawany do koszyka WooCommerce z tagiem `booking_type=transfer`.
- **Przebieg:** wybrany typ pojazdu, liczba pasażerów i informacje o trasie są weryfikowane przez `TransferPricingEngine`, zanim trafią do koszyka.
- **Usługi dodatkowe:** `selected_addons` zawiera listę identyfikatorów wybranych usług dodatkowych, a `addon_qty` przypisuje identyfikatorowi usługi dodatkowej jej ilość. Ilość jest ograniczana do wartości **Maksymalna ilość** danej usługi dodatkowej; opcjonalna usługa dodatkowa zamówiona 0 razy jest pomijana, a żądanie bez ilości otrzymuje po jednej sztuce każdej. Gdy wybrano więcej niż jedną sztukę, w koszyku i pozycji zamówienia widnieje „Nazwa × 2”.
- **Numer lotu:** `flight_number` jest odczytywany tylko wtedy, gdy miejsce odbioru jest lotniskiem, a opcja **Pytaj o numer lotu** jest włączona. Jest zapisywany w rezerwacji wielkimi literami, z pojedynczymi spacjami, maksymalnie 16 znaków.

---

## 📡 2. Mechanizm webhooków i wywołań zwrotnych

Komunikacja z zewnętrznymi dostawcami płatności i partnerami transferowymi odbywa się przez punkty końcowe REST.

### Wywołanie zwrotne wypłaty i rezerwacji
- **Trasa:** `/mhm-rentiva/v1/payouts/{id}/callback`
- **Weryfikacja:** sprawdzanie podpisu oparte na `HMAC-SHA256`.
- **Przebieg:** po otrzymaniu z usługi płatniczej sygnału „Powodzenie” `TransferService` potwierdza rezerwację i wysyła powiadomienia do właściwych stron (klient/sprzedawca).

---

## 🏥 3. Kontrola stanu systemu (punkt końcowy Health)

Zapewnia zewnętrzną obserwowalność (monitorowanie) systemu.

- **URL:** `/wp-json/mhm-rentiva/v1/health`
- **Zastosowania:** monitorowanie dostępności, testy dymne i sprawdzanie działania po wdrożeniu CI/CD.
- **Zwracane dane:** stan tabel bazy danych, uprawnienia zapisu w katalogu `/tmp` oraz zgodność wersji PHP.

---

## 🛡️ 4. Bezpieczeństwo i ograniczanie liczby żądań

- **Limit ogólny:** 30 żądań na minutę dla punktów końcowych wyszukiwania transferów.
- **Limit wywołań zwrotnych:** niestandardowe limity są stosowane dla każdej tożsamości PSP, a nie dla każdego adresu IP.
- **Idempotentność:** powtórne żądania z tym samym identyfikatorem powiadomienia nie są przetwarzane, ale zwracany jest `200 OK`.

## Podsumowanie sekcji
- Moduł transferu korzysta jednocześnie z warstwy AJAX (frontend) i REST (backend/usługi zewnętrzne).
- Wszystkie interakcje finansowe podlegają weryfikacji opartej na podpisie (`HMAC`).
- Punkt końcowy `Health` umożliwia monitorowanie stanu działania systemu w czasie rzeczywistym.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Do żądania dodania do koszyka dodano ilości usług dodatkowych (`addon_qty`) i numer lotu. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano integrację TransferPricingEngine, szczegóły punktu końcowego Health oraz przepływ weryfikacji HMAC. |
