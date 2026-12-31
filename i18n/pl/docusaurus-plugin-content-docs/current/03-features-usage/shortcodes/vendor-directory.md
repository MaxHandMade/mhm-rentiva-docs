---
title: "Katalog sprzedawców"
description: "Instrukcja obsługi i dokumentacja techniczna modułu Katalog sprzedawców — publicznego katalogu aktywnych sprzedawców z filtrami miasta, odznaki i oceny."
sidebar_position: 27
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł Katalog sprzedawców — dostępny tylko w Pro publiczny katalog pod adresem `/vendors/` (EN) / `/bayiler/` (TR), który wyświetla wszystkich aktywnych sprzedawców z filtrami miasta, odznaki i minimalnej oceny. Obejmuje użytkowanie, opis atrybutów, schema/SEO oraz punkty rozszerzeń dla deweloperów.

Wprowadzony w [v4.38.0](/blog/rentiva-v4.38.0-release); zgodność licznika pojazdów z cyklem życia, poprawka ścisłego typowania w paginacji oraz zabezpieczenia zgodności SEO/pamięci podręcznej pojawiły się w [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 🗂️ Katalog sprzedawców

## Spis treści
- Czym jest ten moduł
- Struktura adresów URL (`/vendors/` EN, `/bayiler/` TR)
- Użycie na stronie (krótki kod / blok Gutenberg / widżet Elementor)
- Interfejs filtrów (miasto, odznaka, minimalna ocena, sortowanie)
- Paginacja
- Opis atrybutów (8 atrybutów)
- Schema.org `ItemList` + `BreadcrumbList` JSON-LD
- Strategia pamięci podręcznej (30-minutowy transient + unieważnianie według prefiksu z symbolem wieloznacznym)
- Punkty rozszerzeń dla deweloperów (5 hooków filtrów + wyłącznik awaryjny `seo_disable`)
- Dwuwarstwowa blokada Pro
- Stany puste

Katalog sprzedawców domyka ścieżkę odkrywania na platformie. Strony profili istnieją (wprowadzone w [v4.37.0](/blog/rentiva-v4.37.0-release)), ale bez listy nie da się do nich dotrzeć. Katalog jest właśnie tą listą — renderowaną po stronie serwera, działającą bez JS, nastawioną na SEO, w stylu Dokan.

## Czym jest ten moduł

To **miejsce odkrywania sprzedawców**, analogicznie do tego, jak `[rentiva_vehicles_grid]` jest miejscem odkrywania pojazdów. Klienci zwykle nie znają nazw sprzedawców z góry; chcą przejrzeć listę, przefiltrować ją według lokalizacji i przejść do profilu. Katalog sprzedawców jest taką listą do przeglądania, o strukturze zrozumiałej także dla robotów wyszukiwarek i czytników ekranu.

Trzy sposoby renderowania korzystają z jednego, kanonicznego renderera (kontrakt Render Parity):

| Sposób | Identyfikator |
| :--- | :--- |
| Krótki kod | `[rentiva_vendor_directory]` |
| Blok Gutenberg | `mhm-rentiva/vendor-directory` (o nazwie „MHM Vendor Directory”) |
| Widżet Elementor | `mhmrentiva_vendor_directory` (o nazwie „MHM Vendor Directory”) |

Blok i widżet przekazują renderowanie do krótkiego kodu przez `do_shortcode()`. Cokolwiek wyrenderuje krótki kod, blok i widżet wyrenderują identycznie — bez podwójnej ścieżki kodu.

Oprócz ręcznego umieszczenia moduł rejestruje **regułę przepisywania**, która automatycznie udostępnia pełnostronicowy wrapper pod adresem `/{base}/` — nie potrzebujesz strony WordPress.

## Struktura adresów URL

Segment bazowy można tłumaczyć:

| Język | URL |
| :--- | :--- |
| EN (domyślny) | `/vendors/` |
| TR | `/bayiler/` (`.po` to tłumaczenie `_x('vendors', 'URL slug', ...)`) |
| Własny | Nadpisz za pomocą filtra `mhmrentiva_vendor_directory_url_base` |

Baza jest pokrewna (ale odrębna) od bazy Profilu sprzedawcy — Profil dotyczy jednego sprzedawcy i ma grupę przechwytującą slug (`/vendor/{slug}/`), a Katalog ma tylko bazę (`/vendors/`).

Stan filtrów, sortowania i paginacji jest przekazywany w ciągu zapytania:

```
/vendors/?city=Istanbul&badge=verified&min_rating=4&sort=rating&paged=2
```

Każda kombinacja to unikalny, indeksowalny adres URL — wyszukiwarki indeksują pełną macierz filtrów.

## Użycie na stronie

### Ręczne umieszczenie (strona lub wpis)

Wstaw krótki kod na dowolnej stronie:

```shortcode
[rentiva_vendor_directory]
```

Spowoduje to wyrenderowanie wersji domyślnej — 12 sprzedawców na stronę, sortowanie malejąco według oceny, wszystkie sekcje interfejsu widoczne.

Przykład z konfiguracją:

```shortcode
[rentiva_vendor_directory
    per_page="12"
    default_sort="rating"
    show_filter_bar="yes"
    show_breadcrumb="yes"
    show_pagination="yes"
    empty_message="Şu an aktif bayi bulunmuyor."]
```

### Blok Gutenberg

Dodaj blok **MHM Vendor Directory** z wstawiania bloków (kategoria: Widżety). Kontrolki Inspektora udostępniają każdy atrybut krótkiego kodu w panelach Inspektora.

### Widżet Elementor

Dodaj widżet **MHM Vendor Directory** z panelu Elementor (kategoria: MHM Rentiva). Automatycznie zgodne kontrolki odpowiadają atrybutom krótkiego kodu.

## Interfejs filtrów

Domyślny pasek filtrów to poziomy rząd czterech list rozwijanych `<select>` i przycisku wysyłania „Zastosuj” (`<form method="get">`). Każda kontrolka jest natywnym elementem HTML — formularz działa bez JavaScriptu. Warstwa JS (gdy jest włączona) dodaje opcjonalne automatyczne wysyłanie przy zdarzeniu `change` jako stopniowe ulepszenie.

| Kontrolka | Parametr zapytania | Opcje |
| :--- | :--- | :--- |
| Miasto | `city` | Wszystkie miasta (siedziby sprzedawców ∪ miejsca odbioru pojazdów, bez powtórzeń) |
| Odznaka | `badge` | Wszyscy sprzedawcy / Tylko zweryfikowani / Tylko nowi |
| Minimalna ocena | `min_rating` | Wszystkie oceny / 3+ gwiazdki / 4+ gwiazdki / 5 gwiazdek |
| Sortowanie | `sort` | Najwyżej oceniani (domyślnie) / Najnowsi / A → Z |

Na urządzeniach mobilnych (≤600px) pasek filtrów zwija się do dwóch przycisków („Filtruj (N)” + „Sortuj”), które otwierają pełnoekranowy panel za pomocą natywnego elementu `<details>` — nadal bez potrzeby JS.

### Domyślne sortowanie: ocena malejąco, przy remisie najnowsi

Sortowanie malejąco według oceny jest domyślne, ponieważ wyświetla najlepszych sprzedawców jako pierwszych. Sprzedawcy bez ocen (lub z identycznymi ocenami) są rozstrzygani według `user_registered` malejąco — nowsze konta pojawiają się nad starszymi przy tej samej ocenie, dzięki czemu świeża platforma nie sprawia wrażenia zastoju.

## Co pokazuje katalog

Każda karta pokazuje zdjęcie sprzedawcy, nazwę, miasto i liczbę pojazdów, oznaczenie **Zweryfikowany sprzedawca** lub **Nowy sprzedawca**, ocenę z liczbą opinii oraz **Zobacz profil →**. Pod siatką znajduje się notka wyjaśniająca odznakę: *odznaka „Zweryfikowany sprzedawca” jest przyznawana firmom, które są sprzedawcą od co najmniej N dni, mają wskaźnik zaufania co najmniej N i co najmniej N zakończonych wynajmów; pozostałe są wyświetlane jako „Nowy sprzedawca”* (domyślnie 180 dni, 80 i 10; ustawisz je w **Ustawienia > Platforma sprzedawców**). Aby karta zawierała link, sprzedawca musi mieć publiczny adres profilu; sprzedawca bez niego jest wyświetlany jako zwykła karta. Sprzedawca otrzymuje ten adres, gdy zatwierdzisz jego wniosek.

## Paginacja

Klasyczna paginacja z numerami stron (przyciski poprzednia i następna oraz *Strona 1 / 3*) — parametr zapytania `?paged=N`, bez AJAX. Domyślnie 12 na stronę (4 kolumny × 3 rzędy na komputerze, 2 × 6 na tablecie, 1 × 12 na telefonie). Selektor `.current` jest zawężony do `.mhm-vendor-directory-pagination`, aby reguły `.current` motywu nie przejmowały stylów (weryfikowane w testach regresji od [v4.38.1](/blog/rentiva-v4.38.1-release)).

## Opis atrybutów

Wszystkie 9 atrybutów akceptuje kanoniczną formę snake_case (używaną przez krótki kod) oraz alias camelCase (używany przez blok / widżet).

| Atrybut | Domyślnie | Typ | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| `per_page` | `12` | int (1-50) | Liczba kart na stronę. Ograniczana do zakresu. |
| `default_sort` | `rating` | enum | Domyślne sortowanie, gdy brak `?sort=`. Opcje: `rating`, `newest`, `alpha`. |
| `show_filter_bar` | `yes` | bool | Renderuje pasek filtrów nad siatką. |
| `show_breadcrumb` | `yes` | bool | Renderuje okruszki `Anasayfa › Bayiler` wtyczki (automatycznie wyłączane, gdy aktywna jest wtyczka SEO — zobacz Schema/SEO poniżej). |
| `show_pagination` | `yes` | bool | Renderuje nawigację z numerami stron pod siatką. |
| `show_heading` | `no` | bool | Renderuje własny nagłówek strony **Sprzedawcy** z przyciskiem **Zostań sprzedawcą** obok (przycisk prowadzi do formularza zgłoszeniowego i jest widoczny tylko dla odwiedzających, którzy mogą się zgłosić). Automatyczna strona `/vendors/` go włącza. |
| `empty_message` | pusty | string | Nadpisuje tekst „No vendors matched these criteria.” (gałąź pustego wyniku filtrowania). |
| `class` | pusty | string | Dodatkowe klasy CSS wrappera. Akceptuje wiele wartości; każda jest oczyszczana osobno. |
| `id` | pusty | string | Identyfikator DOM elementu wrappera. Oczyszczany przez `sanitize_html_class()`. |

## Schema.org `ItemList` + `BreadcrumbList` JSON-LD

Moduł wstawia dwa bloki `<script type="application/ld+json">` w `<head>` strony katalogu:

- **`ItemList`** — uporządkowana lista adresów URL profili sprzedawców (tylko z wyrenderowanej strony, nie z całego zestawu wyników, aby ograniczyć rozmiar danych).
- **`BreadcrumbList`** — ścieżka `Home › Vendors`, odzwierciedlająca widoczne okruszki.

Kodowanie JSON używa `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — znaki tureckie (Türkçe) są zachowywane, a złośliwe wstrzyknięcia `</script>` są kodowane szesnastkowo.

### Wykrywanie wtyczek SEO — automatyczne ustępowanie

Zarówno wstawianie JSON-LD, jak i wizualne okruszki są **nieaktywne, gdy działa jakakolwiek popularna wtyczka SEO**. Wykrywane są:

- Yoast SEO (stała `WPSEO_VERSION` lub klasa `WPSEO_Frontend`)
- Rank Math (stała `RANK_MATH_VERSION` lub klasa `RankMath`)
- All in One SEO (stała `AIOSEO_VERSION` lub klasa `AIOSEO\Plugin\AIOSEO`)
- SEOPress (stała `SEOPRESS_VERSION`)
- The SEO Framework (stała `THE_SEO_FRAMEWORK_VERSION`)
- SmartCrawl (stała `SMARTCRAWL_VERSION` lub klasa `Smartcrawl_Init`)

Google karze za zduplikowane schema, a te wtyczki mają bogatsze interfejsy ustawień niż nasz, więc ustępujemy im pierwszeństwa. Wykrywanie odbywa się zarówno przy wczesnym powrocie `register()` (od [v4.38.1](/blog/rentiva-v4.38.1-release)), jak i w każdym callbacku jako druga, obronna warstwa (na wypadek, gdyby wtyczka SEO załadowała się po naszym podpięciu).

Tytuł strony (domyślnie: `Vendors — {site name}`) i opis meta (domyślnie: `Discover all our vendors. {N} vendors · {M} vehicles`) podlegają temu samemu wykrywaniu — są wstawiane tylko wtedy, gdy nie jest aktywna żadna wtyczka SEO. Każdą z wartości domyślnych możesz nadpisać filtrem (zobacz Punkty rozszerzeń dla deweloperów).

## Strategia pamięci podręcznej

Każda unikalna kombinacja filtrów + sortowania + strony jest zapisywana w transiencie z czasem życia 30 minut:

```
mhmrentiva_vendor_dir_{md5(query_args)}
```

Unieważnianie jest **podzbiorem mechanizmu unieważniania Profilu sprzedawcy** — opróżnienie wywołują tylko pola wpływające na listę w katalogu:

- zmiana user_meta `_mhmrentiva_vendor_status` (aktywny ↔ zawieszony)
- zmiana user_meta `_mhmrentiva_vendor_city` (lista rozwijana filtra + zestaw wyników dla miasta)
- zmiana user_meta `_mhmrentiva_vendor_reliability_score` (grupy filtra odznak)
- `save_post_mhmrentiva_vehicle` (dodanie/usunięcie pojazdu zmienia vehicle_count + pulę miast)
- `mhmrentiva_vehicle_lifecycle_changed` (status aktywny/wycofany/wstrzymany wpływa na uwzględnienie)
- `transition_comment_status` (zatwierdzenie opinii zmienia zagregowaną ocenę)
- `profile_update` (zmiana wyświetlanej nazwy wpływa na etykietę karty + sortowanie alfabetyczne)

Zmiany biogramu i przesłanie awatara **celowo nie unieważniają** pamięci podręcznej — karty katalogu nie renderują tych pól, więc opróżnienie byłoby zbędną pracą. Pamięć podręczna opiera się na zapytaniu SQL `DELETE` z prefiksem i symbolem wieloznacznym (jedno zapytanie usuwa wszystkie zapisane warianty naraz).

Gdy status cyklu życia faktycznie się nie zmienia, mechanizm unieważniania nic nie robi (zgodnie z brakiem działania przy statusie komentarza od [v4.38.1](/blog/rentiva-v4.38.1-release)) — ponowne zapisanie pojazdów bez zmiany cyklu życia nie niweczy pamięci podręcznej.

## Punkty rozszerzeń dla deweloperów

### `mhmrentiva_vendor_directory_url_base`

Nadpisuje segment bazowy adresu URL. Przydatne przy własnych slugach platformy.

```php
add_filter('mhmrentiva_vendor_directory_url_base', function ($base) {
    return 'firmalar';
});
```

Mechanizm śledzący zmianę języka wykrywa nową wartość i automatycznie odświeża reguły przepisywania.

### `mhmrentiva_vendor_directory_per_page`

Nadpisuje limit na stronę spoza krótkiego kodu. Pozwala ustawić regułę dla całej witryny bez edytowania każdej instancji bloku/widżetu.

```php
add_filter('mhmrentiva_vendor_directory_per_page', function () {
    return 24;
});
```

### `mhmrentiva_vendor_directory_empty_message`

Filtruje tekst „nie znaleziono sprzedawców”. Dwa konteksty:

- Pusty wynik filtrowania (użytkownik zawęził wyniki do zera)
- Zero w całej witrynie (nigdzie nie ma aktywnych sprzedawców)

Nadpisz w zależności od kontekstu:

```php
add_filter('mhmrentiva_vendor_directory_empty_message', function ($message, $context) {
    if ($context === 'site_wide_zero') {
        return 'Henüz kayıtlı bayimiz yok. Yakında!';
    }
    return $message;
}, 10, 2);
```

### `mhmrentiva_vendor_directory_page_title`

Nadpisuje tytuł strony (domyślnie: `Vendors — {site name}`). Zwracany przez `VendorDirectorySeo::build_title()`. Nieaktywny, gdy działa wtyczka SEO.

### `mhmrentiva_vendor_directory_meta_description`

Nadpisuje opis meta. Filtr otrzymuje trzy argumenty — domyślny tekst, liczbę sprzedawców i liczbę pojazdów — dzięki czemu możesz zbudować tekst zależny od kontekstu.

```php
add_filter('mhmrentiva_vendor_directory_meta_description',
    function (string $default, int $vendor_count, int $vehicle_count): string {
        return sprintf(
            'Antalya rent-a-car marketplace — %d aktif bayi, %d araç.',
            $vendor_count,
            $vehicle_count
        );
    },
    10,
    3
);
```

### `mhmrentiva_vendor_directory_seo_disable`

Globalny wyłącznik awaryjny zarówno dla JSON-LD schema, jak i wstawiania tytułu/opisu. Domyślnie zwraca `false`; ustaw `true`, aby całkowicie z tego zrezygnować (zwykle dlatego, że motyw obsługuje metadane katalogu po swojemu).

```php
add_filter('mhmrentiva_vendor_directory_seo_disable', '__return_true');
```

## Dwuwarstwowa blokada Pro

Katalog sprzedawców to **funkcja dostępna tylko w Pro** — wymaga flagi `vendor_marketplace`. Użytkownicy Lite napotykają dwie blokady:

1. **Blokada na etapie obsługi żądania** — handler `template_redirect` zwraca błąd 404 WordPress dla żądań `/{base}/`, gdy `Mode::canUseVendorMarketplace()` ma wartość false. Użytkownik widzi stronę 404 motywu.
2. **Blokada na etapie renderowania** — ręczne użycie krótkiego kodu przez użytkowników Lite (blok / widżet / krótki kod na stronie) zwraca pusty ciąg. Bez okna z ofertą, bez wpisu w logu błędów, bez częściowo wyrenderowanego HTML.

Zachęty do aktualizacji znajdują się w `/pricing` i w istniejącym krótkim kodzie `[mhmrentiva_pricing_table]`.

## Stany puste

| Stan | Wyświetlana treść |
| :--- | :--- |
| Pusty wynik filtrowania (aktywni sprzedawcy istnieją, ale filtry wykluczają wszystkich) | „Bu kriterlere uyan bayi bulunamadı.” + link „Filtreleri Temizle” prowadzący do `/{base}/` |
| Zero w całej witrynie (nigdzie nie ma aktywnych sprzedawców) | „Henüz kayıtlı bayimiz yok. Yakında!” — można nadpisać filtrem |
| Użytkownik Lite | 404 WordPress (blokada obsługi żądania) lub pusty ciąg (ręczne umieszczenie) |

## Zobacz także

- [Informacje o wydaniu v4.38.0](/blog/rentiva-v4.38.0-release) — pierwotne wprowadzenie funkcji
- [Informacje o wydaniu v4.38.1](/blog/rentiva-v4.38.1-release) — zgodność licznika pojazdów z cyklem życia, poprawka ścisłego typowania w paginacji, zabezpieczenia zgodności SEO/pamięci podręcznej
- [Krótki kod publicznego profilu sprzedawcy](./vendor-profile) — strona docelowa, do której prowadzi każda karta katalogu
- [Krótki kod formularza zgłoszeniowego sprzedawcy](./vendor-apply) — formularz rejestracji
- [Wdrażanie sprzedawców](/docs/vendor/onboarding) — jak sprzedawcy w ogóle trafiają do katalogu
