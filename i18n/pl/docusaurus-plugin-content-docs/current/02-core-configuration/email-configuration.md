---
id: email-configuration
title: "Konfiguracja e-maili"
sidebar_label: "Konfiguracja e-maili"
sidebar_position: 8
slug: /core-configuration/email-configuration
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Karta Konfiguracja e-maili to miejsce, w którym określasz tożsamość nadawcy, szczegóły wyglądu oraz tryby dostarczania automatycznych powiadomień wysyłanych przez system. Przejdziesz do niej przez **MHM Rentiva > Ustawienia > Konfiguracja e-maili**.

:::info Integracja z WooCommerce
Gdy WooCommerce jest zainstalowany, podstawowe e-maile transakcyjne (potwierdzenia zamówień itp.) są obsługiwane przez WooCommerce. Ustawienia w tym miejscu dotyczą wewnętrznych powiadomień specyficznych dla wtyczki (alertów dla administratora, niestandardowych wiadomości do klientów itp.).
:::

---

## 📧 Ustawienia nadawcy i wyglądu

Określ, jak e-maile będą wyglądać dla klientów:

- **Nazwa nadawcy:** Nazwa wyświetlana w polu „Od” e-maili (np. City Car Rental).
- **E-mail nadawcy:** Adres, z którego wysyłane są e-maile (np. info@site.com).
- **Adres do odpowiedzi:** Adres, na który trafiają odpowiedzi, gdy klient odpowie na e-mail.
- **Kolor podstawowy:** Ustawia kolory przycisków, nagłówków i akcentów w szablonach e-maili.
- **Obrazek nagłówka (adres URL logo):** Logo wyświetlane na górze e-maili.
- **Tekst stopki:** Informacja o prawach autorskich i kontakcie, która pojawia się na dole wszystkich e-maili.

---

## 🛠️ Narzędzia dostarczania i testowania

- **Wyślij testowy e-mail:** Natychmiast wysyła do ciebie wiadomość testową, aby sprawdzić, czy konfiguracja działa poprawnie.
- **Włącz wysyłanie e-maili:** Włącza lub wyłącza uprawnienie systemu do wysyłania automatycznych e-maili.
- **Piaskownica produkcyjna (tryb testowy):** Gdy jest aktywna, żadne e-maile nie są dostarczane do klientów — wszystkie wiadomości są przekierowywane na wskazany „Testowy adres e-mail”.

---

## ⚙️ Zaawansowane ustawienia techniczne

- **Ścieżka nadpisywania szablonów:** Ścieżka folderu używana, gdy chcesz dostosować wygląd e-maili za pomocą motywu (domyślnie: `mhm-rentiva/emails/`).
- **Automatyczne wysyłanie w tle:** Wysyła automatyczne e-maile w tle, aby nie wpływać na szybkość ładowania stron.
- **Włącz dziennik komunikacji:** Przechowuje kopię wszystkich wysłanych e-maili w bazie danych.
- **Przechowywanie dziennika (dni):** Określa, po ilu dniach wpisy są automatycznie usuwane (np. 30 dni).
  - Codzienne czyszczenie nie usuwa wpisów e-maili rezerwacji, która jest przechowywana do końca ustawionego przez ciebie okresu przechowywania (zobacz [Ustawienia rezerwacji](./booking-settings.md)). Sprawdza je ponownie co 30 dni i usuwa, gdy rezerwacja nie jest już przechowywana. Od wersji 6.6.0.

---

![Ustawienia > karta Konfiguracja e-maili](/img/docs/screens/settings-email.webp)

*Ustawienia > karta Konfiguracja e-maili, obszar ustawień nadawcy i logów*

---

### Podsumowanie sekcji
- Ustaw nazwę nadawcy i kolory zgodnie z **identyfikacją wizualną marki**.
- Używaj **Trybu testowego**, aby bezpiecznie sprawdzić powiadomienia przed uruchomieniem.
- Używaj **wysyłania w tle**, aby utrzymać wydajność witryny.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Czyszczenie logów zachowuje wpisy rezerwacji przechowywanej w ramach ustawionego przez ciebie okresu przechowywania. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Konfiguracji e-maili na podstawie zrzutu ekranu panelu i analizy kodu. |
