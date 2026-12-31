---
id: frontend-display
title: "Ustawienia front-endu i wyświetlania"
sidebar_label: "Front-end i wyświetlanie"
sidebar_position: 12
slug: /core-configuration/frontend-display
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Karta **Front-end i wyświetlanie** to rozbudowany obszar administracyjny, w którym dostosujesz wygląd wtyczki widoczny dla użytkowników, etykiety przycisków, komunikaty i adresy URL stron. Otworzysz ją, przechodząc do **MHM Rentiva > Ustawienia > Front-end i wyświetlanie**.

---

## 🎨 Kolory

Sekcja **Kolory** znajduje się na początku karty. Określa jeden kolor akcentu (główny), którego wtyczka używa w twojej witrynie: na przyciskach głównych, w odnośnikach, w zaznaczonych dniach kalendarza oraz w delikatnie zabarwionym tle stron rezerwacji. Front-end MHM Rentiva używa też czcionki Plus Jakarta Sans, wczytywanej z własnych plików wtyczki (bez żądań do Google), oraz zaokrągleń narożników 4 px na kartach, przyciskach i polach rezerwacji.

W opcji **Kolor akcentu** wybierasz tryb:

- **Automatycznie — użyj koloru witryny:** MHM Rentiva odczytuje kolor z twojej witryny. Sprawdza po kolei poniższe źródła i używa pierwszego rzeczywistego koloru, jaki znajdzie:
  1. **Ustawienie motywu:** główny kolor obsługiwanego motywu (motywy Thembay, Avanam, listeo, politic, upstudy i Astra). Jeśli nigdy go nie zmieniono, używany jest domyślny kolor motywu, a wiersz źródła pokazuje „domyślny motywu”.
  2. **Kolor globalny Elementor:** kolor globalny **Akcent**, a następnie **Podstawowy**. Fabryczne kolory Elementor są pomijane, więc liczy się tylko kolor ustawiony przez ciebie.
  3. **Paleta kolorów motywu (theme.json):** kolor przycisku motywu blokowego, a następnie kolory palety `primary` i `accent`.
  4. **Domyślny kolor MHM Rentiva:** niebieski (`#2271b1`), gdy żadne z powyższych źródeł nie zwraca koloru.
- **Własny kolor:** wybierz własny kolor za pomocą próbnika kolorów. Zastępuje on wynik automatyczny.

Pod próbnikiem zobaczysz:

- **Źródło:** z jakiego źródła pochodzi bieżący kolor, wraz z próbką i kodem szesnastkowym, na przykład „Źródło: ustawienie motywu (Astra)”.
- **Podgląd:** małą próbkę (przycisk, odnośnik, trzy dni kalendarza, etykieta „Potwierdzone”), która odświeża się, gdy zmieniasz kolor.
- **Dwa komunikaty o czytelności**, wyświetlane tylko w razie potrzeby:
  - „Ten kolor jest zbyt jasny dla tekstu na stronie...” Akcent pozostaje wypełnieniem przycisków, ale odnośniki i tekst używają ciemniejszego odcienia, aby pozostały czytelne. Odcień po najechaniu kursorem jest wyznaczany automatycznie; przy bardzo ciemnym akcencie staje się jaśniejszy zamiast ciemniejszy.
  - „Ten jasny kolor trudno odróżnić od białego tła.”

:::tip Wyczyść pamięć podręczną stron
Kolory są zapisywane bezpośrednio w kodzie strony. Jeśli używasz wtyczki do buforowania stron lub twój hosting buforuje strony, po zmianie koloru wyczyść tę pamięć podręczną — sekcja sama ci o tym przypomina.
:::

:::info Zmienione w 6.4.0
Kolory automatycznie dopasowują się teraz do twojej witryny. We wcześniejszych wersjach front-end zawsze używał stałego niebieskiego.
:::

### Dla programistów
Trzy filtry pozwalają motywowi lub własnej wtyczce wpływać na kolor. `mhmrentiva_accent_color` otrzymuje kolor szesnastkowy i identyfikator źródła, a zwraca kolor ostateczny (ma decydujący głos, nawet w trybie własnego koloru, a wtedy wiersz źródła pokazuje „filtr programisty”). `mhmrentiva_accent_sources` zmienia uporządkowaną listę źródeł automatycznych, a `mhmrentiva_theme_adapters` dodaje obsługę kolejnego motywu. Na stronie płatności, gdy koszyk zawiera wynajem i inne produkty, tokeny akcentu `--rvs-*` są deklarowane na `#payment`; motyw odczytuje je na `#payment` lub niżej.

---

## 🖼️ Podstawowe ustawienia wyświetlania pojazdów

Steruj hierarchią wizualną na stronach z listą pojazdów:

- **Pojazdy na stronę:** maksymalna liczba pojazdów wyświetlanych na jednej stronie (np. 12).
- **Domyślna kolejność sortowania:** kryterium, według którego strona z listą jest sortowana przy pierwszym wczytaniu (rosnąco według ceny, malejąco według roku itp.).

:::note Usunięte ustawienia (v4.22.1)
Ustawienia **Pokaż zdjęcia pojazdów** (`mhmrentiva_vehicle_show_images`), **Pokaż wyposażenie** (`mhmrentiva_vehicle_show_features`) i **Pokaż dostępność** (`mhmrentiva_vehicle_show_availability`), obecne we wcześniejszych wersjach, zostały usunięte w v4.22.1, ponieważ nie były używane w kodzie. Tymi elementami wyświetlania steruje się teraz bezpośrednio za pomocą parametrów shortcode'ów (`show_features`, `show_badges` itd.).
:::

---

## ✍️ Własne etykiety i teksty

W kilka sekund zmień dowolny tekst przycisku lub formularza we wtyczce, aby pasował do twojego języka lub stylu marki. Ta sekcja ma układ akordeonu:

- **Przyciski ogólne:** etykiety przycisków, takie jak „Wynajmij teraz”, „Zobacz szczegóły”, „Zarezerwuj”.
- **Komunikaty powiadomień:** natychmiastowe komunikaty, takie jak „Dodano do ulubionych”, „Musisz być zalogowany”, „Przetwarzanie...”.
- **Etykiety formularzy:** nazwy pól w formularzu rezerwacji, takie jak „Imię”, „Nazwisko”, „Numer telefonu”.
- **Płatności i walidacja:** kluczowe komunikaty systemowe, takie jak „Obliczanie…”, „Płatność zakończona powodzeniem”, „Nieprawidłowy wybór daty”.

---

![Ustawienia > karta Front-end i wyświetlanie](/img/docs/screens/settings-frontend.webp)

*Ustawienia > karta Front-end i wyświetlanie, grupy etykiet i ustawienia wyświetlania*

---

## 🔗 Bezpośrednie odnośniki i struktura adresów URL stron

Ręcznie określ ścieżki stron, które są kluczowe dla prawidłowego działania wtyczki:

- **Adres URL formularza rezerwacji:** pełny adres strony zawierającej shortcode `[rentiva_booking_form]`.
- **Strona logowania i rejestracji:** własne strony logowania i rejestracji, na które przekierowywani są klienci.

:::tip Automatyczne wykrywanie
Jeśli pozostawisz te pola puste, system automatycznie przeszuka bazę danych, aby znaleźć strony zawierające odpowiednie shortcode'y. Jeśli jednak masz niestandardową strukturę stron, zalecamy wpisanie tutaj pełnego adresu URL.
:::

---

### Podsumowanie sekcji
- **Dostosuj wszystkie przyciski** do języka twoich odbiorców, aby zapewnić lepsze wrażenia użytkownika.
- **Dopasuj układ wizualny** stron z listami do wyglądu twojej witryny.
- **Ustaw adresy URL stron**, aby proces rezerwacji działał bez przerw.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 02.12.2026 | 6.5.1 | Tokeny akcentu na #payment dla koszyka mieszanego. |
| 18.11.2026 | 6.4.0 | Dodano sekcję Kolory (automatyczny kolor witryny, kolor własny, komunikaty, filtry). |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.22.1 | Dodano uwagę o usunięciu nieużywanych ustawień wyświetlania (`show_images`, `show_features`, `show_availability`). |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację karty Front-end i wyświetlanie ze wszystkimi grupami etykiet i konfiguracją adresów URL. |
