---
id: integration-settings
title: "Ustawienia integracji (REST API)"
sidebar_label: "Ustawienia integracji"
sidebar_position: 13
slug: /core-configuration/integration-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Karta Ustawienia integracji to sekcja, w której zarządzasz infrastrukturą REST API umożliwiającą MHM Rentiva komunikację z zewnętrznymi aplikacjami (aplikacjami mobilnymi, witrynami zewnętrznymi itp.). Przejdź do niej przez **MHM Rentiva > Ustawienia > Ustawienia integracji**.

---

## ⚡ Konfiguracja REST API

Najważniejsze parametry API służące utrzymaniu wydajności i bezpieczeństwa systemu:

### 1. Ograniczanie liczby żądań
- **Ograniczanie liczby żądań API:** Ogranicza częstotliwość żądań, aby zapobiec złośliwemu wykorzystaniu.
- **Limit żądań uwierzytelnionych:** Maksymalna liczba żądań na minutę dla uwierzytelnionych użytkowników (np. 60).
- **Publiczny limit żądań:** Maksymalna liczba żądań na minutę dla anonimowych odwiedzających (np. 10).

### 2. Ustawienia tokenów
- **Ważność tokenu (godziny):** Okres ważności wydanych kluczy API (np. 24 godziny).
- **Odświeżanie tokenu:** Pozwala zastępować stare tokeny nowymi, zachowując ciągłość sesji.

### 3. Ustawienia bezpieczeństwa
- **Wymagaj HTTPS:** Wymusza szyfrowanie SSL dla całej komunikacji z API.
- **Filtr User-Agent:** Blokuje boty i narzędzia do scrapowania, takie jak `curl` i `wget`.
- **Biała lista IP:** Ogranicza dostęp wyłącznie do określonych adresów IP (lista rozdzielona przecinkami).

### 4. Buforowanie API
- Przechowuje odpowiedzi API przez określony czas (w sekundach), aby zmniejszyć obciążenie bazy danych.

---

## 🔑 Bezpieczne tokeny dostępu do API

Utwórz tutaj własne klucze dostępu, aby umożliwić zewnętrznym aplikacjom dostęp do Twoich danych:

- **Identyfikator klienta:** Nazwa określająca, dla której aplikacji jest klucz (np. „Aplikacja Android”).
- **Poziom uprawnień:**
    - **READ:** Może tylko wyświetlać listy danych.
    - **WRITE:** Może tworzyć lub aktualizować rezerwacje.
    - **ADMIN:** Pełny dostęp.

---

### 🖼️ OBRAZ: PANEL ZARZĄDZANIA API
*(Ustawienia > karta Ustawienia integracji, obszar ograniczania liczby żądań i zarządzania kluczami API)*

---

## 📚 Dokumentacja endpointów dla programistów

Ta sekcja zawiera listę wszystkich endpointów API udostępnianych przez wtyczkę. Dla każdego endpointu podane są następujące informacje:

- **Metoda:** GET, POST itp.
- **Endpoint:** Adres API (np. `mhm-rentiva/v1/vehicles`).
- **Przestrzeń nazw:** Domyślnie `mhm-rentiva/v1`.

:::note Zaawansowana diagnostyka
Podczas programowania włącz „Rejestrowanie błędów”, aby szczegółowo śledzić błędy API. Ze względów bezpieczeństwa pozostaw tę opcję wyłączoną na działających witrynach.
:::

---

### Podsumowanie sekcji
- Korzystaj z **Bezpieczeństwa API**, aby chronić swoje dane przed nieautoryzowanym dostępem z zewnątrz.
- Korzystaj z **Tokenów dostępu**, aby połączyć własne aplikacje mobilne z wtyczką.
- Korzystaj z **Listy endpointów** jako gotowej dokumentacji technicznej dla swoich programistów.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Ustawień integracji (REST API) z pełnymi szczegółami dotyczącymi bezpieczeństwa i zarządzania kluczami. |
