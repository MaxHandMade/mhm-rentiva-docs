---
id: license-server-protocols
title: "Serwer licencji i protokoły bezpieczeństwa"
sidebar_label: "Protokoły licencji"
sidebar_position: 105
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-security_hardened-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
MHM Rentiva obsługuje procesy weryfikacji i aktywacji licencji z zewnętrznym serwerem licencji (`https://api.maxhandmade.com/v1`) za pomocą asynchronicznego protokołu o wysokim poziomie bezpieczeństwa.
:::

# 🛡️ Serwer licencji i protokoły bezpieczeństwa

System wymaga podpisywania **HMAC-SHA256** i szyfrowania danych, aby zapobiec manipulacji kluczem licencyjnym oraz atakom typu Man-in-the-Middle.

---

## 🏗️ 1. Architektura komunikacji

Wtyczka zarządza wszystkimi operacjami licencyjnymi za pośrednictwem usługi `LicenseManager`.

| Kryterium | Szczegóły techniczne |
| :--- | :--- |
| **Metoda podpisywania** | HMAC-SHA256 (Hash-based Message Authentication Code) |
| **Szyfrowanie** | Strumień danych jest szyfrowany przez `TLS 1.2/1.3` (HTTPS). |
| **Weryfikacja** | Dwustronne sprawdzanie podpisu przy użyciu współdzielonego sekretu HMAC. |
| **Klucz API** | `MHMRENTIVA_LICENSE_API_KEY` służy do identyfikacji serwera. |

---

## ✍️ 2. Generowanie podpisu

Podpis jest generowany dynamicznie dla każdego żądania i wysyłany w nagłówku `X-MHM-SIGNATURE`.

### A. Struktura kanonicznej wiadomości
Przed podpisaniem następujące dane są łączone w surową wiadomość:
1. **Metoda HTTP:** (np. `POST`)
2. **Ścieżka kanoniczna:** (np. `/v1/licenses/validate`)
3. **Znacznik czasu:** (np. `1709825400`)
4. **Surowa treść:** Zestaw danych wysyłany w formacie JSON.

### B. Przykład kodu podpisu w PHP
```php
$message   = "POST" . "/v1/licenses/validate" . "1709825400" . $raw_body;
$signature = hash_hmac('sha256', $message, $hmac_secret);
```

---

## 📡 3. Nagłówki bezpieczeństwa HTTP

Niestandardowe nagłówki używane do zapewnienia bezpieczeństwa żądań:

- **`X-MHM-API-KEY`:** Identyfikujący klucz API licencji.
- **`X-MHM-TIMESTAMP`:** Znacznik czasu żądania (tolerancja +/- 300 sekund).
- **`X-MHM-SIGNATURE`:** Podpis cyfrowy wygenerowany za pomocą `HMAC-SHA256`.
- **`X-MHM-SITE-HASH`:** Unikalna, jednokierunkowo zaszyfrowana tożsamość witryny.
- **`X-Environment`:** Tryb (`production`, `staging`, `development`).

---

## ⏳ 4. Obsługa błędów i okres karencji

Gdy połączenie z serwerem zostanie utracone, wtyczka nie dezaktywuje się od razu:

1. **7-dniowy okres karencji:** Jeśli witryna była wcześniej aktywna i od ostatniego udanego sprawdzenia minęło mniej niż 7 dni, wtyczka zachowuje status „Aktywna” nawet w przypadku błędu połączenia.
2. **Audyt trybu offline:** Krytyczne funkcje (np. przyjmowanie płatności) nie są w tym czasie ograniczane, ale jeśli do końca 7. dnia nie uda się przeprowadzić prawidłowej weryfikacji, funkcje Pro zostaną dezaktywowane.
3. **Weryfikacja SSL:** Weryfikacja certyfikatu SSL jest obowiązkowa w środowiskach produkcyjnych.

## Podsumowanie sekcji
- Protokół licencyjny chroni własność intelektualną wtyczki i integralność danych użytkowników.
- HMAC-SHA256 gwarantuje, że żądania nie zostały zmodyfikowane (integralność).
- Mechanizm okresu karencji sprawia, że awarie serwera nie wpływają na doświadczenia użytkownika.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Szczegółowo opisano architekturę podpisu HMAC, okres karencji i zasady trybu offline. |
