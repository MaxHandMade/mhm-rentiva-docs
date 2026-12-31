---
id: settings-test
title: "Test ustawień (testy diagnostyczne)"
sidebar_label: "Test ustawień"
sidebar_position: 16
slug: /core-configuration/settings-test
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Karta Test ustawień to narzędzie diagnostyczne, które automatycznie sprawdza, czy wszystkie elementy wtyczki (baza danych, e-mail, system plików, integracja z WooCommerce itd.) są poprawnie skonfigurowane. Otworzysz ją, przechodząc do **MHM Rentiva > Ustawienia > Test ustawień**.

Dzięki niemu upewnisz się, że twój system spełnia wszystkie wymagania po instalacji wtyczki lub po zmianach na serwerze.

---

## 🩺 Kompleksowe kategorie testów

System przeprowadza szczegółowe skanowanie w ramach następujących głównych obszarów:

- **Infrastruktura e-mail:** połączenie SMTP, nazwa nadawcy wiadomości e-mail, dostępność szablonów oraz dostarczalność wiadomości testowej.
- **Uprawnienia systemu plików:** sprawdza, czy pliki CSS, JS i pliki dziennika można zapisywać w wyznaczonych katalogach (np. `/uploads/mhm-rentiva/`).
- **Konfiguracja zabezpieczeń:** poprawność kluczy uwierzytelniających oraz to, czy mechanizmy ograniczania adresów IP i ochrona przed atakami brute-force są aktywne.
- **Integracja z WooCommerce:** sprawdza, czy metody płatności, reguły podatkowe i synchronizacja produktów są w pełni zgodne z wtyczką.
- **Kondycja systemu wewnętrznego:** przydatność trybu SQL pod kątem wydajności, wersja PHP oraz poprawność podstawowych ustawień WordPressa (strefa czasowa itd.).

---

### 🛡️ Wyniki raportu diagnostycznego

Znaczenie poszczególnych wierszy na ekranie raportu:

| Ikona | Status | Opis |
| :---: | :--- | :--- |
| ✅ | **ZALICZONY** | Dany komponent systemu spełnia wszystkie wymagania i działa bez problemów. |
| ❌ | **NIEZALICZONY** | Krytyczny błąd konfiguracji (np. brak uprawnień do zapisu plików). Musi zostać naprawiony. |
| ⚠️ | **OSTRZEŻENIE** | System działa, ale zalecana jest poprawa wydajności lub konfiguracji. |

---

### 🖼️ OBRAZ: RAPORT TESTU USTAWIEŃ
*(Ustawienia > karta Test ustawień — lista wyników diagnostyki i ekran podsumowania raportu)*

---

### Podsumowanie sekcji
- Uruchamiaj ten test po każdej zmianie konfiguracji, aby umożliwić **szybkie rozwiązywanie problemów**.
- Przed wysłaniem **zgłoszenia do pomocy technicznej** udostępnij naszemu zespołowi wyniki z tej strony, aby przyspieszyć diagnozę.
- Przeprowadź **bezpieczną instalację**, aby twoi klienci nie napotykali błędów podczas procesu rezerwacji.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Testu ustawień (diagnostyki) jako osobną stronę. |
