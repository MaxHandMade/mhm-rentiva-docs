---
id: setup-wizard
title: "Kreator konfiguracji"
sidebar_label: "Kreator konfiguracji"
sidebar_position: 3
slug: /getting-started/setup-wizard
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Gdy po raz pierwszy włączysz MHM Rentiva, interaktywny **Kreator konfiguracji** przeprowadzi cię przez najważniejsze kroki konfiguracji. Kreator pozwala w ciągu kilku minut ustawić kluczowe opcje, których wtyczka potrzebuje do bezproblemowej współpracy z twoją witryną. Każdy krok to ponumerowana karta, a lista kroków jest wyświetlana u góry ekranu. Na wąskim ekranie lista kroków jest zastępowana jednym wierszem, na przykład „Krok 2 z 5: Wymagane strony”.

---
![Kreator konfiguracji, krok Sprawdzenie systemu](/img/docs/screens/setup-wizard.webp)

*Szeroki zrzut ekranu z ponumerowanymi krokami i kartą Sprawdzenie systemu*

---

## Kroki kreatora

Kreator konfiguracji składa się z 5 kroków:

### 1. Sprawdzenie systemu
Pierwszy krok sprawdza, czy twój serwer jest gotowy do uruchomienia MHM Rentiva.
- Sprawdzane są: stan WooCommerce, **wersja PHP**, **wersja WordPressa**, wersja bazy danych, limit pamięci PHP, `max_execution_time`, HTTPS, WP-Cron oraz wysyłanie e-maili.
- Wyświetlane minimalne wersje PHP i WordPressa to te, których wymaga sama wtyczka. Dopóki sprawdzenie oznaczone jako **Wymagane** kończy się niepowodzeniem, przycisk Kontynuuj jest zablokowany, a ekran wyjaśnia przyczynę.
- W każdej chwili możesz opuścić kreator, klikając **Pomiń kreator**.

### 2. Wymagane strony
Wtyczka wymaga osobnych stron dla takich funkcji jak wyszukiwanie pojazdów, lista pojazdów, szczegóły pojazdu i rezerwacja.
- **Jednym kliknięciem** (**Utwórz brakujące strony**) możesz automatycznie utworzyć wszystkie wymagane strony wraz z ich shortcode'ami. Sprawdzanych jest łącznie **6 wymaganych stron**: Formularz rezerwacji, Ujednolicone wyszukiwanie, Wyniki wyszukiwania, Szczegóły pojazdu, Lista pojazdów i Formularz kontaktowy.
- Tabela stron pokazuje rzeczywisty adres strony, która już istnieje; w przypadku brakującej strony pokazuje adres, który utworzy przycisk **Utwórz brakujące strony** — jest to nazwa strony w języku witryny (jeśli adres jest zajęty, dodawany jest numer). W witrynie z prostymi bezpośrednimi odnośnikami (Plain) tabela pokazuje zamiast tego odnośniki `?page_id=`. Utworzone strony korzystają z szerokiego układu strony.
- Jeśli te strony już istnieją, kreator je wykrywa i oznacza jako „Istnieje”.
- **Adnotacja:** Strony Siatka pojazdów (`rentiva_vehicles_grid`) i Porównanie pojazdów (`rentiva_vehicle_comparison`) są opcjonalne i kreator ich nie wymaga.

### 3. Ustawienia e-maili
Ustaw dane nadawcy dla potwierdzeń rezerwacji i komunikacji z klientami.
- Tutaj konfigurujesz pola **Nazwa nadawcy**, **E-mail nadawcy** i **Adres do odpowiedzi**.
- **Tryb testowy** wysyła każdy e-mail wyłącznie na **Testowy adres e-mail**, dopóki nie zechcesz uruchomić witryny produkcyjnie.
- **Automatyzacja:** włącz lub wyłącz wysyłanie e-maili, automatyczne wysyłanie i dziennik e-maili.
- **Uwaga dotycząca SMTP:** Zdecydowanie zalecamy korzystanie z zewnętrznej wtyczki SMTP (WP Mail SMTP lub Fluent SMTP), aby uniknąć problemów z dostarczaniem e-maili w twojej witrynie.

### 4. Front-end i wyświetlanie
Określ domyślne wartości dla formularzy rezerwacji i kart pojazdów w swojej witrynie.
- **Waluta i pozycja waluty:** Jeśli WooCommerce jest zainstalowany, te ustawienia są zarządzane przez WooCommerce i wyświetlane tylko informacyjnie; zmień je w ustawieniach WooCommerce. Kreator nie zmienia waluty.
- **Domyślna, minimalna i maksymalna liczba dni wynajmu:** Okresy wynajmu używane w formularzach i limitach.
- **Kolor akcentu:** To samo ustawienie co **Ustawienia > Front-end i wyświetlanie > Kolory** (Automatyczny lub Własny).

### 5. Podsumowanie i testy
Wyświetlana jest końcowa lista kontrolna ze stanem każdego kroku.
- Jeśli bezpośrednie odnośniki WordPressa są ustawione na „Prosty”, ostrzeżenie poprosi cię o przełączenie na strukturę taką jak „Nazwa wpisu”, ponieważ wymagają tego strony front-endu.
- Użyj przycisków **Otwórz ustawienia**, **Przejrzyj strony z shortcode'ami** lub **Wyślij testowy e-mail** do ostatecznego sprawdzenia, a następnie kliknij **Zakończ konfigurację** (lub **Przejdź do kokpitu**).

:::info Licencja
Kreator nie zawiera kroku licencji. Jeśli korzystasz z MHM Rentiva Pro, aktywuj swój klucz na stronie **Licencja**.
:::

:::tip Przykładowe pojazdy
Jeśli twój motyw dodał przykładowe pojazdy, odwiedzający je widzą, ale nie mogą ich wynająć. Zobacz [Przykładowe pojazdy](../03-features-usage/setup-wizard.md#sample-vehicles), aby dowiedzieć się, jak je usunąć.
:::

---

## Ponowne uruchomienie kreatora

Jeśli po zakończeniu kreatora uważasz, że popełniłeś błąd w ustawieniach, lub chcesz ponownie utworzyć brakujące strony:

1. Przejdź do **MHM Rentiva > Kreator konfiguracji** w panelu administracyjnym WordPressa.
2. Wykonaj ponownie kroki od początku, aby zaktualizować konfigurację.

:::important Ostrzeżenie o utracie danych
Ponowne uruchomienie kreatora **nie** usuwa istniejących danych (pojazdów, rezerwacji) — aktualizuje jedynie ustawienia ogólne i przypisania stron.
:::

---

## Uwaga techniczna: automatyczne przekierowanie (dla programistów)

Przy pierwszej instalacji wtyczka ustawia opcję `mhmrentiva_setup_redirect` na `1`. Hook `admin_init` sprawdza tę opcję, przekierowuje użytkownika do kreatora i usuwa opcję. Przekierowanie jest pomijane, gdy kilka wtyczek jest włączanych jednocześnie.

Aby programowo sprawdzić stan kreatora:
```php
$is_completed = get_option('mhmrentiva_setup_completed'); // '1' means completed
```

---

### Podsumowanie sekcji
- Kreator konfiguracji składa się z **5 kroków**.
- Funkcja **automatycznego tworzenia stron** przyspiesza proces konfiguracji.
- Po zakończeniu konfiguracji kreator można zamknąć.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Przycisk Kontynuuj jest zablokowany, gdy wymagane sprawdzenie kończy się niepowodzeniem; wiersz kroku na wąskich ekranach; odnośnik do przykładowych pojazdów. |
| 02.12.2026 | 6.5.1 | Zalecane adresy stron są rzeczywistymi adresami; utworzone strony korzystają z szerokiego układu. |
| 18.11.2026 | 6.4.0 | Nowy wygląd z ponumerowanymi krokami; dodano kolor akcentu do kroku Front-end i wyświetlanie; usunięto przełączniki kart pojazdów; kroki wymienione tak jak we wtyczce (bez kroku licencji). |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na angielski. |
| 27.03.2026 | 4.22.1 | Zaktualizowano listę wymaganych stron: dodano `rentiva_vehicle_details`, usunięto `rentiva_vehicles_grid` i `rentiva_vehicle_comparison` (teraz opcjonalne). 7 → 6 stron. |
| 18.03.2026 | 4.21.2 | Treść zaktualizowana do modelu hybrydowego (użytkownik + technika). |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
