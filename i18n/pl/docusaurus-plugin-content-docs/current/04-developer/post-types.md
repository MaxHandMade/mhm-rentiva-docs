---
id: post-types
title: "Niestandardowe typy treści"
sidebar_label: "Niestandardowe typy treści"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
MHM Rentiva rozszerza standardowe tabele WordPressa o architekturę niestandardowych typów treści (Custom Post Type, CPT), aby obsłużyć złożoną logikę biznesową.
:::

# 🗄️ Niestandardowe typy treści

Wtyczka przechowuje dane w dwóch głównych grupach: „Operacyjne” (pojazdy/rezerwacje) i „System” (wypłaty/logi).

---

## 💰 1. Finansowe typy treści

### `mhmrentiva_payout` (Wnioski o wypłatę)
Zarządza wnioskami sprzedawców o płatność w ramach przepływu pracy Model B.
- **Zastosowanie:** Przechowuje statusy przepływu pracy spoza księgi (Oczekujący, Zatwierdzony, W trakcie przetwarzania).
- **Bezpieczeństwo:** Tylko użytkownicy z uprawnieniem `manage_options` lub `rentiva_financial_manager` mogą wyświetlać te rekordy.
- **Powiązanie:** Każdy rekord wypłaty jest mapowany na wiersze `mhmrentiva_ledger` w bazie danych za pomocą identyfikatora transakcji (Transaction ID).

---

## 💬 2. Komunikacyjne typy treści

### `mhmrentiva_message` (Wiadomości)
Zarządza ruchem wiadomości między klientami, sprzedawcami i administratorami.
- **Zarządzanie wątkami:** Grupuje wiadomości za pomocą klucza meta `_mhmrentiva_thread_id`.
- **Obsługa UUID:** Identyfikatory wątków obsługują zarówno format liczby całkowitej, jak i UUID (ciąg znaków).
- **Widoczność:** Ukryte w standardowym menu administracyjnym; zarządzane przez dedykowany interfejs wiadomości.

---

## 🪵 3. Systemowe i audytowe typy treści

### `mhmrentiva_app_log` (Logi aplikacji)
Przechowuje błędy systemowe, krytyczne wywołania API i ścieżki audytu.
- **Automatyczne czyszczenie (retencja):** Procedura `LogRetention::purge()`, uruchamiana codziennie, domyślnie usuwa rekordy starsze niż 30 dni.
- **Kategorie:** Rejestruje zdarzenia na poziomach ważności Error, Info i Critical.

---

## 4. Operacyjne typy treści

Wtyczka korzysta z następujących CPT:
- **`mhmrentiva_vehicle`:** Portfolio pojazdów na wynajem.
- **`mhmrentiva_booking`:** Rekordy rezerwacji i kalendarz.
- **`mhmrentiva_addon`:** Usługi dodatkowe do pojazdów (fotelik dziecięcy, GPS, ubezpieczenie itp.).

---

### Meta rekordu rezerwacji od wersji 6.6.0

Dokumenty rezerwacji, blokada retencji i okno płatności przechowują te klucze meta we wpisie `mhmrentiva_booking`. Odczytuj dokumenty za pomocą własnych klas wtyczki, a nie bezpośrednio z wierszy: dokument jest zapieczętowaną, kanoniczną kopertą JSON z hashem sha256.

| Klucz meta | Zawartość |
| :--- | :--- |
| `_mhmrentiva_legal_doc` | Jeden zapieczętowany dokument na wiersz (umowa wynajmu, aneks, protokół wydania lub protokół zwrotu pojazdu): koperta JSON i hash sha256. Korekta to nowy wiersz; poprawiony dokument pozostaje. Nie można edytować. |
| `_mhmrentiva_legal_delivery` | Jeden wiersz na każde dostarczenie dokumentu najemcy (e-mail, kopia drukowana, nieudane, tryb testowy). |
| `_mhmrentiva_handover_pickup_delivered_at` | Kiedy najemca po raz pierwszy otrzymał protokół wydania. |
| `_mhmrentiva_handover_return_delivered_at` | Kiedy najemca po raz pierwszy otrzymał protokół zwrotu pojazdu. |
| `_mhmrentiva_agreement_seal_failed` | Nieudane zapieczętowanie zaakceptowanej umowy wynajmu: kiedy i kod błędu. Czyszczone po udanym zapieczętowaniu. |
| `_mhmrentiva_prepayment_notice` | Jeden wiersz na każde wyświetlenie informacji o przedpłacie (gdzie, wersja tekstu, kwota, waluta, tryb, potwierdzenie, czy strona faktycznie ją wyświetliła). |
| `_mhmrentiva_legal_lock_started_at` | Kiedy rozpoczęła się blokada retencji rezerwacji. |
| `_mhmrentiva_legal_retain_until` | Data, do której rezerwacja jest przechowywana (ustawiony przez ciebie okres retencji liczony od ostatniego dokumentu). |
| `_mhmrentiva_legal_unlock` | Jeden wiersz na każde zdjęcie blokady: administrator, czas i powód. |
| `_mhmrentiva_privacy_retained_at` | Kiedy usuwanie danych osobowych ostatnio zachowało rezerwację, aby przebieg przez wiele zachowanych rezerwacji mógł przejść dalej. |
| `_mhmrentiva_payment_window_minutes` | Okno płatności, w ramach którego dokonano rezerwacji, aby późniejsza zmiana ustawienia go nie zmieniła. |

Użyj `LegalLock::is_locked( $booking_id )`, aby sprawdzić, czy rezerwacja jest przechowywana; filtr `mhmrentiva_legal_lock_allows_delete` może ją zwolnić. Zobacz [Hooki i filtry](./core/hooks-and-filters.md).

---

## 5. Typy treści marketplace sprzedawców (Pro)

### `mhmrentiva_vendor_app` (Wnioski sprzedawców)
Zarządza wnioskami sprzedawców w marketplace sprzedawców.
- **Slug CPT:** `mhmrentiva_vendor_app` (14 znaków — zgodny z limitem 20 znaków WordPressa). **UWAGA:** NIE `mhmrentiva_vendor_application`.
- **Zastosowanie:** Proces wdrażania sprzedawcy (wniosek, zatwierdzenie, odrzucenie, zawieszenie) przebiega przez ten CPT.
- **Zarządzanie:** Operacje CRUD przez `VendorApplicationManager`; zmiany statusu (zatwierdzenie/odrzucenie/zawieszenie) przez `VendorOnboardingController`.
- **Bezpieczeństwo:** Dane IBAN są szyfrowane algorytmem AES-256-CBC (flaga `OPENSSL_RAW_DATA`). Jeśli OpenSSL jest niedostępny, zwracany jest pusty ciąg — zwykły tekst NIGDY nie jest przechowywany.
- **Plik:** `src/Admin/Vendor/PostType/VendorApplication.php`

## Podsumowanie sekcji
- CPT są zoptymalizowane za pomocą `no_found_rows` i ograniczonych zapytań meta, aby zmniejszyć obciążenie bazy danych.
- Rekordy finansowe (`mhmrentiva_payout`) nigdy nie są usuwane bezpośrednio z bazy danych; są archiwizowane przez zmianę statusu.
- Logi (`mhmrentiva_app_log`) są regularnie czyszczone ze względu na wydajność.
- Wnioski sprzedawców są przechowywane w CPT `mhmrentiva_vendor_app` (14 znaków, w granicach limitu 20 znaków WP).

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 14.12.2026 | 6.6.0 | Dodano meta rekordu rezerwacji dla dokumentów, blokady retencji i okna płatności. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 27.03.2026 | 4.23.0 | Dodano CPT `mhmrentiva_addon` i `mhmrentiva_vendor_app` oraz szczegóły marketplace sprzedawców. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły `mhmrentiva_payout`, `mhmrentiva_message` i `LogRetention`. |
