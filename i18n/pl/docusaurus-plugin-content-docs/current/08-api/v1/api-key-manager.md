---
id: api-key-manager
title: "Zarządzanie kluczami API (API Key Manager)"
sidebar_label: "API Key Manager"
sidebar_position: 30
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
`APIKeyManager` to centralny moduł zarządzania kluczami, który umożliwia MHM Rentiva bezpieczną komunikację ze światem zewnętrznym. Ta strona wyjaśnia cykl życia kluczy oraz standardy bezpieczeństwa, które ich dotyczą.
:::

# 🔑 Zarządzanie kluczami API

Klucze API to cyfrowe tożsamości, które pozwalają oprogramowaniu zewnętrznemu (aplikacjom mobilnym, systemom ERP, oprogramowaniu księgowemu itp.) uzyskiwać dostęp do danych MHM Rentiva.

---

## 🏗️ 1. Rola i architektura komponentu

Klasa `APIKeyManager` współpracuje z `AuthHelper`, aby realizować następujące zadania:
- **Unikalność:** Gwarantuje, że każdy klucz jest unikalny w całym systemie.
- **Przydzielanie uprawnień:** Przypisuje kluczom uprawnienia `read_only` lub `read_write`.
- **Monitorowanie:** Za pomocą `AdvancedLogger` rejestruje, który klucz został użyty, kiedy i z jakiego adresu IP.

---

## 🔄 2. Cykl życia klucza

### Generowanie
- Klucze są generowane z kryptograficznie bezpiecznych losowych ciągów znaków (`wp_generate_password`).
- W bazie danych przechowywana jest zahaszowana wersja wygenerowanego klucza.

### Aktywacja i użycie
- Klucz staje się aktywny w chwili wygenerowania.
- Jest przesyłany w nagłówku `X-Rentiva-API-Key` podczas żądań.

### Rotacja
- **Polityka bezpieczeństwa:** Zaleca się rotację kluczy co 90 dni.
- **Okres przejściowy:** Po wygenerowaniu nowego klucza stary może działać jeszcze przez 24 godziny „do momentu unieważnienia” (w zależności od konfiguracji).

---

## 🛡️ 3. Zasady bezpieczeństwa i prywatności

- **Zakaz logowania:** Wartość kluczy API w postaci jawnego tekstu nigdy nie może być zapisywana w plikach logów (`debug.log`).
- **Bezpieczeństwo bazy danych:** Klucze są przechowywane w bazie danych w postaci zahaszowanej za pomocą `MD5` lub `SHA-256` (zgodnie ze standardami WP).
- **Ograniczenie IP:** Wybrane klucze API można ograniczyć tak, aby akceptowały żądania wyłącznie ze zdefiniowanych adresów IP.

---

## 🛠️ 4. Zalecenia operacyjne

1. **Rozdzielenie środowisk:** Zawsze używaj różnych kluczy dla środowiska testowego (staging) i produkcyjnego.
2. **Minimalne uprawnienia:** Jeśli integracja tylko odczytuje dane, nigdy nie przypisuj jej uprawnienia `read_write`.
3. **Natychmiastowe unieważnienie:** W przypadku podejrzenia wycieku należy unieważnić dany klucz jednym kliknięciem w panelu administracyjnym.

## Podsumowanie sekcji
- `APIKeyManager` to serce całego bezpieczeństwa REST.
- Klucze nigdy nie są przechowywane ani udostępniane w postaci jawnego tekstu.
- Okresowa rotacja i ograniczenie IP są uznawane za najlepsze praktyki.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły dotyczące cyklu życia klucza, okresu przejściowego i ograniczenia IP. |
