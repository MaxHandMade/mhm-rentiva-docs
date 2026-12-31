---
title: "Publiczny profil sprzedawcy"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu publicznego profilu sprzedawcy — shortcode, blok Gutenberg i widżet Elementor."
sidebar_position: 26
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł publicznego profilu sprzedawcy — publiczną stronę budującą zaufanie, na którą trafiają klienci przed dokonaniem rezerwacji u sprzedawcy. Obejmuje użytkowanie operacyjne, pełną dokumentację atrybutów, działanie schema/SEO oraz punkty rozszerzeń dla programistów.

Wprowadzony w [v4.37.0](/blog/rentiva-v4.37.0-release); podłączenie filtra odznaki i zapasowe odczytywanie metadanych opinii dodano w [v4.37.1](/blog/rentiva-v4.37.1-release); dopracowanie UX (awatar, miniatury pojazdów, wykrywanie wtyczek SEO, punkt przełamania dla urządzeń mobilnych) w [v4.37.2](/blog/rentiva-v4.37.2-release); poprawka kolizji przy edycji uproszczonej nazwy w panelu administracyjnym w [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 👤 Publiczny profil sprzedawcy

## Spis treści
- Czym jest ten moduł
- Struktura adresów URL (`/vendor/{slug}/` EN, `/bayi/{slug}/` TR)
- Obsługa w panelu administracyjnym — uproszczona nazwa, awatar, kwalifikacja do odznaki
- Użycie na stronie (shortcode / blok Gutenberg / widżet Elementor)
- Dokumentacja atrybutów (12 atrybutów)
- Schema.org `LocalBusiness` JSON-LD + wykrywanie wtyczek SEO
- Punkty rozszerzeń dla programistów (6 hooków filtrów)
- Działanie w Lite i Pro
- Stany puste

Moduł publicznego profilu sprzedawcy zapewnia każdemu zatwierdzonemu sprzedawcy dedykowaną stronę budującą zaufanie pod czytelnym adresem URL, którym łatwo się podzielić. Odwiedzający mogą przed rezerwacją zapoznać się z tożsamością sprzedawcy, statusem odznaki, przeglądem floty, ostatnimi opiniami i lokalizacją — co wypełnia lukę zaufania między „widzę pojazd, który mi się podoba” a „jestem gotów przekazać swoje dane tej osobie”.

## Czym jest ten moduł

To **element platformy służący konwersji**, a nie panel administracyjny. Formularz zgłoszeniowy sprzedawcy (`[rentiva_vendor_apply]`) obsługuje rejestrację; strona Panelu sprzedawcy (MHM Rentiva Pro 6.2.0+) obsługuje bieżące działania. Publiczny profil sprzedawcy to publiczny widok tylko do odczytu, który klient widzi po kliknięciu „zobacz sprzedawcę” na karcie pojazdu lub po wejściu z wyszukiwarki albo udostępnionego linku.

Trzy sposoby wyświetlania korzystają z jednego, kanonicznego mechanizmu renderowania (kontrakt Render Parity):

| Sposób wyświetlania | Identyfikator |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_profile]` |
| Blok Gutenberg | `mhm-rentiva/vendor-profile` (o nazwie „MHM Vendor Profile”) |
| Widżet Elementor | `mhmrentiva_vendor_profile` (o nazwie „MHM Vendor Profile”) |

Blok i widżet przekazują renderowanie do shortcode'u przez `do_shortcode()`. Cokolwiek wyrenderuje shortcode, blok i widżet wyrenderują identycznie — bez podwójnej ścieżki kodu.

Oprócz ręcznego umieszczania moduł rejestruje **regułę przepisywania (rewrite rule)**, która automatycznie udostępnia pełnostronicowy widok pod adresem `/{base}/{slug}/`. Gdy sprzedawca ma przypisaną uproszczoną nazwę (ręcznie lub automatycznie), strona jest dostępna bez konieczności tworzenia dla niej strony WordPress.

## Struktura adresów URL

Segment bazowy można przetłumaczyć:

| Język | URL |
| :--- | :--- |
| EN (domyślny) | `/vendor/{slug}/` |
| TR | `/bayi/{slug}/` (`.po` to tłumaczenie `_x('vendor', 'URL slug', ...)`) |
| Własny | Nadpisz za pomocą filtra `mhmrentiva_vendor_profile_url_base` |

Uproszczona nazwa jest zawsze w ASCII (alfabet łaciński) — `sanitize_title(remove_accents($display_name))`. Tureckie znaki diakrytyczne w wyświetlanej nazwie (np. „Akif Ötömötiv Şirketi”) są zamieniane na ASCII (`akif-otomotiv-sirketi`), dzięki czemu adres URL działa bezpiecznie w każdej przeglądarce, kliencie poczty i starszych miejscach udostępniania.

Zmiana uproszczonej nazwy generuje stałe **przekierowanie 301** ze starego adresu URL — poprzednia nazwa jest dopisywana do historii w metadanych (maksymalnie 10 wpisów), a `VendorProfileRewrite::handle_request()` dopasowuje stare nazwy i przekierowuje do aktualnej.

## Obsługa w panelu administracyjnym

### 1. Uproszczona nazwa i awatar — profil użytkownika sprzedawcy

Przejdź do **Użytkownicy → Edytuj użytkownika** dla danego sprzedawcy. W sekcji „Ustawienia sprzedawcy MHM Rentiva” pojawią się trzy nowe pola:

- **Domyślny oddział/lokalizacja** — pole operacyjne, niezwiązane z profilem publicznym.
- **Awatar sprzedawcy** — własny obraz przesłany przez bibliotekę mediów WP. Gdy pole jest puste, profil publiczny używa Gravatara (dopasowanego po adresie e-mail), a w ostateczności deterministycznego awatara SVG z inicjałami utworzonymi z wyświetlanej nazwy (zapisywanego jako plik w `uploads/mhm-rentiva-avatars/`; jeśli nie można zapisać w katalogu uploads, używany jest domyślny awatar WordPressa) (dzięki temu każdy sprzedawca otrzymuje wyróżniającą się, niezależną od motywu grafikę tożsamości, bez anonimowej sylwetki).
- **Uproszczona nazwa w adresie URL profilu publicznego** — ustaw ręcznie lub pozostaw puste, aby wygenerować automatycznie z wyświetlanej nazwy. Zmiana automatycznie tworzy przekierowanie 301 ze starego adresu URL.

Zapis przechodzi przez `VendorSlugManager::change_slug()` (od [v4.38.1](/blog/rentiva-v4.38.1-release)), więc gdy dwóch sprzedawców poda tę samą surową nazwę, automatycznie dodawane są przyrostki rozwiązujące kolizję (`-2`, `-3`, ...).

### 2. Kwalifikacja do odznaki — automatyczna

Odznaka „✓ Zweryfikowany sprzedawca” jest przyznawana wyłącznie na podstawie progów. Sprzedawca jest zweryfikowany, gdy spełnione są **wszystkie trzy** warunki:

| Próg | Domyślnie | Klucz ustawienia |
| :--- | :--- | :--- |
| Wiek konta (dni od zatwierdzenia) | 180 | `vendor_badge_min_age_days` |
| Wskaźnik wiarygodności (0-100) | 80 | `vendor_badge_min_score` |
| Zrealizowane rezerwacje (łącznie) | 10 | `vendor_badge_min_completed_bookings` |

Dostosuj je w **MHM Rentiva → Ustawienia → Platforma sprzedawców** (lub nadpisz dla poszczególnych sprzedawców za pomocą filtra `mhmrentiva_vendor_badge_eligibility`, zobacz Punkty rozszerzeń dla programistów).

Sprzedawcy, którzy nie osiągnęli wszystkich trzech progów, otrzymują zamiast tego oznaczenie „Yeni Bayi” — pozytywne ujęcie nowych kont, bez negatywnego sygnału w żadną stronę.

### 3. Opis, miasto — skopiowane z rejestracji

Sekcja „Informacje” odczytuje dane z `_mhmrentiva_vendor_bio` (zebranych podczas rejestracji). Wiersz „📍 Miasto · Członek od RRRR” w nagłówku odczytuje dane z `_mhmrentiva_vendor_city` i `_mhmrentiva_vendor_approved_at`. Sprzedawcy mogą w każdej chwili zaktualizować oba pola w swoim kokpicie — zmiany automatycznie unieważniają godzinną pamięć podręczną (transient).

## Użycie na stronie

### Ręczne umieszczenie (strona lub wpis)

W większości instalacji wystarczy reguła przepisywania: wystarczy uproszczona nazwa sprzedawcy i nie trzeba tworzyć żadnej strony. Możesz jednak umieścić shortcode w dowolnym miejscu:

```shortcode
[rentiva_vendor_profile slug="akif-otomotiv"]
```

Przykład z konfiguracją:

```shortcode
[rentiva_vendor_profile
    slug="akif-otomotiv"
    show_badge="yes"
    show_about="yes"
    show_vehicles="yes"
    max_vehicles="6"
    vehicle_sort="rating-newest"
    show_reviews="yes"
    max_reviews="10"
    show_location="no"]
```

Gdy `slug` jest puste ORAZ strona jest obsługiwana przez regułę przepisywania, uproszczona nazwa jest automatycznie odczytywana ze zmiennej zapytania `mhmrentiva_vendor_slug`.

### Blok Gutenberg

Dodaj blok **MHM Vendor Profile** z inserteru (kategoria: Widżety). Panele inspektora udostępniają wszystkie atrybuty shortcode'u.

### Widżet Elementor

Dodaj widżet **MHM Vendor Profile** z panelu Elementora (kategoria: MHM Rentiva). Automatycznie zsynchronizowane kontrolki odpowiadają atrybutom shortcode'u; standardowe kontrolki stylu kontenera Elementora (margines, dopełnienie, kolor, typografia) obejmują wyrenderowany HTML.

## Dokumentacja atrybutów

Wszystkie 12 atrybutów akceptuje kanoniczną formę snake_case (używaną przez shortcode) oraz alias camelCase (używany przez blok / widżet). CAM wtyczki (Canonical Attribute Mapper) normalizuje obie formy do tej samej postaci wewnętrznej.

| Atrybut | Domyślnie | Typ | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| `slug` | puste | string | Uproszczona nazwa sprzedawcy. Gdy puste, a strona jest obsługiwana przez regułę przepisywania, wartość jest odczytywana ze zmiennej zapytania. |
| `show_badge` | `yes` | bool | Pokazuje w nagłówku oznaczenie „✓ Zweryfikowany sprzedawca” / „Yeni Bayi”. |
| `show_rating` | `yes` | bool | Pokazuje w nagłówku pasek łącznej oceny (★★★★½ 4.6) i liczbę opinii. |
| `show_about` | `yes` | bool | Renderuje sekcję Informacje (ukrytą, jeśli `_mhmrentiva_vendor_bio` jest puste). |
| `show_vehicles` | `yes` | bool | Renderuje sekcję z siatką aktywnych pojazdów. |
| `max_vehicles` | `6` | int (1-50) | Maksymalna liczba renderowanych kart pojazdów. Wartość jest ograniczana do zakresu. |
| `vehicle_sort` | `rating-newest` | enum | Kolejność sortowania siatki pojazdów. Obecnie jeden tryb (ocena DESC, następnie `post_date` DESC). |
| `show_reviews` | `yes` | bool | Renderuje sekcję ostatnich opinii. |
| `max_reviews` | `10` | int (1-50) | Maksymalna liczba renderowanych opinii. Każda opinia zawiera link do pojazdu, którego dotyczy. |
| `show_location` | `yes` | bool | Renderuje osobną sekcję Lokalizacja (miasto). |
| `empty_vehicles_message` | puste | string | Nadpisuje tekst „Ten sprzedawca nie oferuje obecnie żadnych pojazdów.”. |
| `empty_reviews_message` | puste | string | Nadpisuje tekst „Brak opinii.”. |
| `class` | puste | string | Dodatkowe klasy CSS kontenera. Akceptuje wiele wartości; każda jest oczyszczana osobno. |

### Kontrakt prywatności

Poniższe klucze user_meta **nigdy** nie są wyświetlane w profilu publicznym, nawet przy skrajnych kombinacjach atrybutów:

- `_mhmrentiva_vendor_phone` — zbierany podczas rejestracji sprzedawcy, dostępny tylko dla administratora (ochrona przed pozyskiwaniem danych przez spamerów).
- `_mhmrentiva_vendor_iban` — dane finansowe.
- `_mhmrentiva_vendor_account_holder` — dane finansowe.
- `_mhmrentiva_vendor_tax_number` — dane finansowe.

Klasa `VendorProfileProvider` dopuszcza (allowlist) dokładnie te pola, które trafiają do tablicy renderowania; pola wrażliwe nie są odczytywane. Blok dokumentacji filtra `mhmrentiva_vendor_profile_data` ostrzega, że wstrzyknięcie wrażliwych wartości przez ten filtr spowodowałoby ich wyciek do godzinnej pamięci podręcznej (transient) — callbacki filtra powinny działać tylko w trybie odczytu.

## Schema.org `LocalBusiness` JSON-LD + wykrywanie wtyczek SEO

Moduł wstawia blok `<script type="application/ld+json">` ze schematem `LocalBusiness` w `<head>` na każdej stronie aktywnego profilu sprzedawcy. Wypełniane pola:

- `@type: LocalBusiness`
- `name` (wyświetlana nazwa, zakodowana szesnastkowo w celu ochrony przed wstrzyknięciem `</script>` — flaga JSON_HEX_TAG)
- `url` (kanoniczny adres URL profilu)
- `address.addressLocality` (miasto sprzedawcy, jeśli zostało ustawione)
- `aggregateRating` (średnia ważona na poziomie sprzedawcy i liczba opinii, gdy istnieje co najmniej 1 opinia)
- `image` (awatar sprzedawcy, jeśli został ustawiony, jako adres pliku; nigdy jako adres `data:`)

Kodowanie JSON używa `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — tureckie znaki są zachowywane (`Ö` dosłownie), a złośliwe wstrzyknięcia `</script>` są kodowane szesnastkowo.

Tytuł strony (`{vendor name} — {site name}`) i opis meta (opis sprzedawcy przycięty do 155 znaków na granicy słowa) są generowane **tylko wtedy, gdy nie jest aktywna żadna wtyczka SEO**. Wykrywane są Yoast SEO, Rank Math, AIOSEO, SEOPress, The SEO Framework i SmartCrawl; jeśli którakolwiek z nich jest aktywna, nasze generowanie tytułu/opisu jest wyłączone (Google nie dopuszcza zduplikowanych metadanych, a te wtyczki mają bogatsze interfejsy ustawień).

Dane Schema.org JSON-LD również ustępują filtrowi tagu kanonicznego wtyczki SEO przez `wpseo_canonical` (Yoast) i `rank_math/frontend/canonical` (Rank Math) z priorytetem `PHP_INT_MAX - 10`, dzięki czemu kanoniczny adres URL pozostaje spójny.

## Co pokazuje profil (6.7.0)

- **Nagłówek:** zdjęcie, nazwa, oznaczenie (**Zweryfikowany sprzedawca** / **Nowy sprzedawca**), ocena, miasto, *Członek od (rok)*, **Zobacz pojazdy** oraz — przy licencji obejmującej wiadomości — **Zadaj pytanie**. Pytanie trafia do sprzedawcy i pozostaje w tej witrynie (albo trafia do zespołu witryny z dopisaną nazwą sprzedawcy, gdy w **Ustawienia > Wiadomości** pytania klientów są kierowane do witryny). Więcej informacji znajdziesz w sekcji [Wiadomości](../messages.md).
- **Pojazdy (N):** wszystkie aktywne pojazdy sprzedawcy, także te, których nikt jeszcze nie ocenił. Pokazywanych jest pierwszych `max_vehicles`; **Pokaż więcej pojazdów (N)** dodaje za każdym razem kolejne 24.
- **Ostatnie opinie:** imię i nazwisko autora opinii jest skracane do imienia i inicjału, tak jak na stronie pojazdu.
- **Lokalizacja:** miasto (sekcja jest domyślnie włączona).
- Telefon, IBAN i dane podatkowe nigdy nie są wyświetlane. Sprzedawca zmienia zdjęcie, publiczny adres, miasto i tekst sekcji Informacje w zakładce **Mój profil** w panelu sprzedawcy; zobacz [Zarządzanie sprzedawcami](/docs/vendor/vendor-management#vendor-panel).

## Punkty rozszerzeń dla programistów

### `mhmrentiva_vendor_profile_url_base`

Nadpisuje segment bazowy adresu URL. Przydatne, gdy chcesz używać własnej nazwy, np. `/dealers/` lub `/firmalar/`, niezależnie od języka.

```php
add_filter('mhmrentiva_vendor_profile_url_base', function ($base) {
    return 'firmalar';
});
```

Mechanizm śledzący zmianę języka wykryje nową wartość i automatycznie odświeży reguły przepisywania.

### `mhmrentiva_vendor_profile_data`

Filtruje pełną tablicę danych renderowania (tożsamość, stan odznaki, lista pojazdów, zbiorcze dane opinii, dane schema) przed uruchomieniem szablonu. Użyj go, aby wstawić dodatkowe pola odczytywane przez własny fragment szablonu lub aby ukryć pola na wybranych stronach.

```php
add_filter('mhmrentiva_vendor_profile_data', function (array $data) {
    $data['custom_extra_text'] = 'Member of Antalya Tourism Association';
    return $data;
});
```

**Zgodnie z konwencją tylko do odczytu.** Wstawienie tu wrażliwych wartości spowodowałoby ich wyciek do godzinnej pamięci podręcznej (transient).

### `mhmrentiva_vendor_badge_eligibility`

Nadpisuje wynik odznaki dla danego sprzedawcy. Typowe zastosowanie: pominięcie progów dla „wyróżnionych” sprzedawców lub tymczasowe odebranie odznaki sprzedawcy, który jest weryfikowany.

```php
add_filter('mhmrentiva_vendor_badge_eligibility', function (bool $eligible, int $vendor_id, array $context) {
    if (in_array($vendor_id, get_option('featured_vendor_ids', []), true)) {
        return true;
    }
    return $eligible;
}, 10, 3);
```

`$context` zawiera `age_days`, `score`, `completed_bookings`.

### `mhmrentiva_vendor_completed_bookings_count`

Nadpisuje łączną liczbę zrealizowanych rezerwacji używaną przez `VendorBadgeEligibility`. Domyślny callback przekazuje obliczenie do `ReliabilityScoreCalculator::count_completed_bookings()`. Zastąp go, aby użyć własnej metody liczenia (np. liczenia tylko wybranych kategorii produktów).

### `mhmrentiva_vendor_profile_view_all_url`

Filtruje cel linku „Zobacz wszystkie pojazdy →” w sekcji pojazdów. Gdy jest pusty, link jest ukryty — przydatne w instalacjach, które nie mają jeszcze strony wyników wyszukiwania.

### `mhmrentiva_vendor_profile_seo_disable`

Globalny wyłącznik generowania tytułu i opisu meta. Domyślnie zwraca `false`; ustaw `true`, aby całkowicie z tego zrezygnować (zwykle dlatego, że Twój motyw obsługuje metadane sprzedawców na swój sposób).

```php
add_filter('mhmrentiva_vendor_profile_seo_disable', '__return_true');
```

## Działanie w Lite i Pro

Publiczny profil sprzedawcy to **funkcja dostępna tylko w Pro** — wymaga flagi `vendor_marketplace`. Użytkownicy Lite widzą:

- Reguła przepisywania jest zarejestrowana, ale `template_redirect` zwraca w Lite błąd 404 (`Mode::canUseVendorMarketplace()` zwraca false).
- Ręczne użycie shortcode'u na stronie zwraca pusty ciąg znaków.
- Blok i widżet Elementor nie renderują niczego (przekazują renderowanie do shortcode'u).

Zachęty do przejścia na wyższą wersję znajdują się w `/pricing` oraz w istniejącym shortcodzie `[mhmrentiva_pricing_table]`.

## Stany puste

| Stan | Wyświetlana zawartość |
| :--- | :--- |
| Nie znaleziono sprzedawcy / sprzedawca zawieszony / brak uproszczonej nazwy | Błąd 404 WordPressa (nagłówek statusu 404, szablon 404 motywu) |
| 0 aktywnych pojazdów | „Ten sprzedawca nie oferuje obecnie żadnych pojazdów.” (można nadpisać przez `empty_vehicles_message`) |
| 0 opinii | „Brak opinii.” (można nadpisać przez `empty_reviews_message`) |
| 0 pojazdów + 0 opinii (nowy sprzedawca) | Wyświetlane są oba stany puste. Nagłówek nadal jest widoczny. Oznaczenie „Yeni Bayi” dodaje kontekst. |

## Zobacz także

- [Informacje o wydaniu v4.37.0](/blog/rentiva-v4.37.0-release) — pierwotne wprowadzenie funkcji
- [Informacje o wydaniu v4.37.1](/blog/rentiva-v4.37.1-release) — poprawka podłączenia odznaki + zapasowe odczytywanie metadanych opinii
- [Informacje o wydaniu v4.37.2](/blog/rentiva-v4.37.2-release) — dopracowanie UX (awatar, miniatury pojazdów, wykrywanie wtyczek SEO, punkt przełamania dla urządzeń mobilnych)
- [Informacje o wydaniu v4.38.1](/blog/rentiva-v4.38.1-release) — poprawka kolizji przy edycji uproszczonej nazwy w panelu administracyjnym
- [Shortcode katalogu sprzedawców](./vendor-directory) — strona katalogu z listą wszystkich aktywnych sprzedawców
- [Shortcode formularza zgłoszeniowego sprzedawcy](./vendor-apply) — formularz rejestracyjny
- [Rejestracja sprzedawców](/docs/vendor/onboarding) — przewodnik operacyjny po zatwierdzaniu sprzedawców
