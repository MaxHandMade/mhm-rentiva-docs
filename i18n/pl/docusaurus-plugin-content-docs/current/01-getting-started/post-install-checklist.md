---
id: post-install-checklist
title: "Lista kontrolna po instalacji"
sidebar_label: "Lista kontrolna"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Po wykonaniu kroków instalacji i przejściu przez kreator konfiguracji skorzystaj z poniższej listy kontrolnej, aby upewnić się, że twoja witryna w pełni działa. Ta lista kontrolna to ostatni punkt kontroli, zanim zaczniesz przyjmować prawdziwe rezerwacje.

---

### 🛠️ Sprawdzenie konfiguracji
- [ ] **Zapisane ustawienia:** Wszystkie zakładki na stronie `MHM Rentiva > Settings` zostały przejrzane i zapisane.
- [ ] **Waluta:** Waluta i jej symbol są wyświetlane poprawnie na zakładce `General Settings`.
- [ ] **Data i godzina:** Strefa czasowa twojej witryny (`Settings > General`) odpowiada lokalizacji twojej firmy.
- [ ] **Licencja:** Potwierdzono, że twój klucz ma status „Aktywna” na stronie `License`.

### 📄 Strony i shortcode'y
- [ ] **Przypisanie stron:** Każda funkcja (Wyszukiwanie, Lista, Szczegóły, Zamówienie, Moje konto) jest przypisana do właściwej strony w `Settings > Shortcode Pages`.
- [ ] **Test wyświetlania:** Wygenerowane strony otwierają się poprawnie i bez błędów na froncie witryny.
- [ ] **Integracja z menu:** Panel klienta (Moje konto) oraz strona wyszukiwania zostały dodane do menu głównego.

### 💰 Płatności i finanse
- [ ] **Bramki płatności:** Metody płatności WooCommerce (Stripe, PayPal, przelew bankowy itp.) zostały włączone.
- [ ] **Płatność testowa:** Co najmniej jedna płatność za rezerwację została pomyślnie zrealizowana w trybie Sandbox/testowym.
- [ ] **Kalkulacja ceny:** Dzienne ceny pojazdów i usługi dodatkowe są poprawnie uwzględniane w koszyku.

### 📧 System powiadomień
- [ ] **Testowy e-mail:** Testowa wiadomość e-mail została wysłana przez `Settings > Email Templates`.
- [ ] **Weryfikacja SMTP:** Wiadomości e-mail docierają do odbiorców i nie trafiają do folderu Spam (zalecane jest SMTP).
- [ ] **Powiadomienia administratora:** Po otrzymaniu nowej rezerwacji wysyłane jest powiadomienie e-mail do administratora.

### 🚗 Zarządzanie pojazdami i flotą
- [ ] **Przykładowy pojazd:** Do systemu dodano co najmniej jeden pojazd z rzeczywistymi atrybutami.
- [ ] **Kategorie:** Pojazdy zostały pogrupowane według klasy (Ekonomiczna, SUV, VIP itp.).
- [ ] **Sprawdzenie kalendarza:** Kalendarz dostępności pojazdu aktualizuje się poprawnie po dokonaniu rezerwacji.

---

## Weryfikacja techniczna (dla programistów)

Jeśli napotkasz problem techniczny, sprawdź następujące elementy:

1. **Bezpośrednie odnośniki:** Przejdź do `Settings > Permalinks` i kliknij „Zapisz zmiany”, aby odświeżyć reguły przepisywania (`flush_rewrite_rules`).
2. **Synchronizacja z WooCommerce:** Skorzystaj z logów `WooCommerceBridge`, aby sprawdzić, czy MHM Rentiva przesyła dane do koszyka WooCommerce.
3. **Sprawdzenie bazy danych:** Aktywne dane sesji możesz sprawdzić w tabeli `wp_mhmrentiva_sessions` za pomocą phpMyAdmin.

---

### Podsumowanie sekcji
- Lista kontrolna składa się z **5 głównych kategorii**.
- Wykonanie płatności testowej **przed uruchomieniem witryny** jest kluczowe.
- **Odświeżenie bezpośrednich odnośników** rozwiązuje wiele błędów związanych ze stronami.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 18.03.2026 | 4.21.2 | Odświeżono strukturę listy kontrolnej, dodając nowoczesne ikony i kategorie. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
