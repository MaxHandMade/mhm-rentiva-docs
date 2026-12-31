---
title: "Popularne trasy"
description: "Instrukcja użytkowania i dokumentacja techniczna modułu prezentacji Popularne trasy."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje moduł Popularne trasy — prezentację tras transferów VIP na stronie głównej — i obejmuje codzienne użytkowanie, pełną listę atrybutów oraz punkty rozszerzeń dla deweloperów.

Wprowadzony w [v4.34.0](/blog/rentiva-v4.34.0-release); klikalne karty i wstępne wypełnianie przez deep link pojawiły się w [v4.34.1](/blog/rentiva-v4.34.1-release).
:::

# 🌟 Popularne trasy

## Spis treści
- Czym jest ten moduł
- Praca w panelu administracyjnym — przypinanie tras
- Użycie na stronie (shortcode / blok Gutenberg / widżet Elementor)
- Lista atrybutów (16 atrybutów)
- Zachowanie po kliknięciu karty — wstępne wypełnianie przez deep link
- Punkty rozszerzeń dla deweloperów (hooki filtrów)
- Działanie w Lite a w Pro
- Stan pusty

Moduł Popularne trasy wyświetla Twoje najmocniejsze trasy transferów VIP na stronie głównej jako karty A → B (punkt początkowy → cel, średni czas przejazdu, odległość, cena początkowa). Każda karta jest klikalnym linkiem prowadzącym (deep link) do formularza wyszukiwania transferów z już wybranym punktem początkowym i celem, więc odwiedzający musi tylko dodać datę/godzinę i wysłać formularz.

## Czym jest ten moduł

To **element zwiększający konwersję modułu transferów**, a nie interfejs wyszukiwania. Moduł transferów zawiera już formularz wyszukiwania (`[rentiva_transfer_search]`) i listę wyników (`[rentiva_transfer_results]`). Popularne trasy to wcześniejsza zachęta, która informuje odwiedzających, że transfer VIP jest w ofercie, i daje im ścieżkę jednego kliknięcia od „widzę trasę, której chcę” do „formularz wyszukiwania ma ją już wybraną”.

Trzy sposoby wyświetlania korzystają z jednego wspólnego mechanizmu renderowania (kontrakt Render Parity):

| Sposób wyświetlania | Identyfikator |
| :--- | :--- |
| Shortcode | `[rentiva_popular_routes]` |
| Blok Gutenberg | `mhm-rentiva/popular-routes` (o nazwie „MHM Popular Transfer Routes”) |
| Widżet Elementor | `mhmrentiva_popular_routes` (o nazwie „MHM Popular Routes”) |

Blok i widżet przekazują renderowanie do shortcode’u przez `do_shortcode()`. Cokolwiek wyrenderuje shortcode, blok i widżet wyrenderują identycznie — bez podwójnej ścieżki kodu.

## Praca w panelu administracyjnym — przypinanie tras

Moduł odczytuje dane z Twoich tras transferów — nie ma osobnego źródła danych „popularnych tras”. To Ty decydujesz, które trasy są popularne, zaznaczając pole wyboru.

### 1. Zdefiniuj trasy

Przejdź do **MHM Rentiva → Lokalizacje** i otwórz kartę **Trasy**. Twórz lub edytuj trasy w zwykły sposób: wybierz punkt odjazdu i przyjazdu, ustaw odległość i czas przejazdu, wybierz metodę wyceny (stała cena lub za kilometr) i wpisz cenę. Zobacz [Trasy transferów](../transfer-routes.md).

### 2. Przypnij trasy, które chcesz pokazać na stronie głównej

Formularz trasy zawiera pole wyboru:

> **Wyróżnienie**
>
> Wyświetlana jako pierwsza w sekcji popularnych tras.

Zaznacz pole i zapisz. Trasa ma teraz etykietę „W prezentacji” na liście tras i jest przypięta na górze sekcji Popularne trasy wszędzie tam, gdzie renderowany jest shortcode/blok/widżet. Na karcie odwiedzający widzą znacznik „Wyróżnione”.

Pamięć podręczna transient (TTL 1 godzina) jest automatycznie unieważniana przy każdym zapisie i usunięciu, więc zmiany są widoczne przy następnym żądaniu strony.

## Użycie na stronie

### Shortcode

Wstaw shortcode na dowolną stronę lub do wpisu:

```shortcode
[rentiva_popular_routes]
```

Wyświetla to wariant domyślny — sześć kart, trzy kolumny na komputerze, kolejność „najpierw wyróżnione”, wszystkie opcje widoczności włączone, jasny motyw.

Przykład z większą liczbą ustawień:

```shortcode
[rentiva_popular_routes
    columns="3"
    limit="6"
    order="featured"
    heading="Popüler Transfer Rotaları"
    subheading="En çok tercih edilen güzergahlar"
    filter_origin_city="Istanbul"
    show_view_all="true"]
```

### Blok Gutenberg

Dodaj blok **MHM Popular Transfer Routes** z narzędzia wstawiania bloków (kategoria: Widżety). Ustawienia w inspektorze są pogrupowane w czterech panelach:

| Panel | Ustawienia |
| :--- | :--- |
| Układ | Kolumny (2/3/4), maksymalna liczba kart, motyw (jasny/ciemny) |
| Nagłówek | Tytuł, podtytuł, przełącznik „Zobacz wszystko”, nadpisanie adresu URL „Zobacz wszystko” |
| Sortowanie i filtry | Kolejność sortowania (5 opcji), przełącznik „tylko przypięte”, filtr miasta początkowego, filtr typu punktu początkowego |
| Wyświetlanie karty | Pokaż czas przejazdu, pokaż odległość, pokaż uwagę o ruchu, pokaż cenę początkową, symbol waluty |

Blok korzysta z `ServerSideRender`, więc podgląd w edytorze dokładnie odpowiada stronie na żywo.

### Widżet Elementor

Dodaj widżet **MHM Popular Routes** z panelu Elementora (kategoria: MHM Rentiva). Dostępne są te same cztery sekcje ustawień oraz standardowe ustawienia stylu kontenera w Elementorze (margines, dopełnienie, kolor, typografia).

## Lista atrybutów

Wszystkie 16 atrybutów przyjmuje kanoniczną formę snake_case (używaną przez shortcode) oraz alias camelCase (używany przez blok / widżet). Mechanizm CAM (Canonical Attribute Mapper) wtyczki normalizuje obie formy do tej samej postaci wewnętrznej.

| Atrybut | Domyślnie | Typ | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| `limit` | `6` | int (1-50) | Maksymalna liczba wyświetlanych kart. |
| `columns` | `3` | enum | Kolumny siatki na komputerze: `2`, `3` lub `4`. Na tablecie zawsze 2, na telefonie zawsze 1. |
| `order` | `featured` | enum | `featured` / `price_asc` / `price_desc` / `alphabetical` / `newest` |
| `heading` | „Popularne trasy” | string | Tytuł sekcji (do przetłumaczenia). |
| `subheading` | „Najczęściej wybierane trasy transferów VIP” | string | Podtytuł sekcji (do przetłumaczenia). |
| `show_view_all` | `true` | bool | Pokazuje link „Szukaj transferów” w nagłówku sekcji. |
| `view_all_url` | puste | url | Nadpisuje cel linku. Gdy puste, używany jest filtr `mhmrentiva_popular_routes_view_all_url`; gdy on również jest pusty, link jest ukryty. |
| `show_duration` | `true` | bool | Wyświetla wiersz „Ok. X min” na każdej karcie. |
| `show_distance` | `true` | bool | Wyświetla wiersz „X km” na każdej karcie. |
| `show_traffic_note` | `true` | bool | Wyświetla zastrzeżenie „Może się różnić w zależności od ruchu”. |
| `show_price` | `true` | bool | Wyświetla wiersz z ceną początkową na każdej karcie. |
| `currency_symbol` | `₺` | string | Prefiks ceny (pojedynczy znak lub krótki kod). |
| `filter_origin_city` | puste | string | Pokazuje tylko trasy, których lokalizacja początkowa znajduje się w tym mieście (bez rozróżniania wielkości liter). |
| `filter_origin_type` | puste | enum | Pokazuje tylko trasy, których punkt początkowy jest tego typu — zapisanego typu lokalizacji: `airport` / `hotel` / `port` / `station` / `city_center` / `hospital` lub dodanego przez Ciebie typu niestandardowego. Od Pro 6.3.0 edytory wyświetlają listę tych typów; dawne stałe opcje `train` i `marina` nie pasowały do żadnej lokalizacji i zostały usunięte. |
| `featured_only` | `false` | bool | Wyświetla tylko trasy z zaznaczonym polem **Wyróżnienie**. |
| `theme` | `light` | enum | `light` / `dark` (jasny to domyślny motyw sprawdzony w środowisku produkcyjnym). |

### Szczegóły kolejności sortowania

- **`featured`** — najpierw trasy przypięte (w kolejności `created_at DESC` w obrębie przypiętych), potem nieprzypięte (również `created_at DESC`). To wartość domyślna i zamierzona kolejność prezentacji.
- **`price_asc`** / **`price_desc`** — sortuje według `min_price` (wycena obliczana) lub `base_price` (stała cena) rosnąco lub malejąco.
- **`alphabetical`** — sortuje według nazwy punktu początkowego, a następnie nazwy celu.
- **`newest`** — czyste `created_at DESC` bez względu na przypięcie.

### Ikony typu punktu początkowego

Na górze karty, obok miasta, ikona pokazuje typ lokalizacji początkowej:

| Typ | Domyślna ikona |
| :--- | :--- |
| `airport` | ✈️ |
| `station` | 🚆 |
| `hotel` | 🏨 |
| `port` | ⛵ |
| `city_center` | 🏙️ |
| (inny) | ↗ |

Przypisanie ikon możesz nadpisać filtrem `mhmrentiva_popular_routes_type_icon` (zobacz Punkty rozszerzeń dla deweloperów poniżej).

## Co pokazuje karta

Każda karta jest jednym linkiem. Od góry do dołu pokazuje:

- ikonę typu punktu początkowego i jego miasto (wielkimi literami) oraz znacznik **Wyróżnione** przy trasach wyróżnionych;
- trasę w formie „skąd — dokąd”;
- przybliżony czas przejazdu i odległość (gdy są włączone);
- **Już od** i cenę (gdy cena jest włączona);
- **Zobacz pojazdy →**.

## Zachowanie po kliknięciu karty — wstępne wypełnianie przez deep link

Każda karta jest opakowana w element `<a>`. Kliknięcie prowadzi na stronę wyszukiwania transferów (ustalaną przez filtry, zobacz niżej) z wybranymi `origin_id` i `destination_id` dołączonymi jako parametry zapytania:

```
.../transfer/?origin_id=73&destination_id=76
```

Shortcode wyszukiwania transferów odczytuje te parametry zapytania i wstępnie wybiera pasujące opcje na swoich listach. Odwiedzający widzi:

> **Od:** Istanbul Airport (IST)
> **Miejsce docelowe:** Taksim Office
> **Data:** _(puste — wpisuje odwiedzający)_
> **Godzina:** 10:00

…i musi tylko dodać datę i wysłać formularz. Droga od „kliknięcia karty na stronie głównej” do „zobaczenia wyników” to dwie interakcje zamiast czterech.

Wstępne wypełnianie jest **wstecznie zgodne**: strona wyszukiwania transferów załadowana bez parametrów zapytania działa dokładnie tak jak przed v4.34.1. Zmiana jest wyłącznie dodatkiem.

## Punkty rozszerzeń dla deweloperów

### Znaczniki karty

Karty używają klas `.rvs-transfer-routes`, `.rvs-transfer-routes__grid` i `.rvs-transfer-route` (z `.rvs-transfer-route__line`, `__meta` i `__go`). Starsze klasy `mhm-popular-route-card*` i `mhm-popular-route-duration|distance` zostały usunięte: własny CSS lub motyw, który się do nich odwołuje, trzeba zaktualizować.

### `mhmrentiva_popular_routes_view_all_url`

Filtr celu **linku w nagłówku sekcji** (link „Szukaj transferów”). Zwracany przez `resolve_view_all_url()`.

```php
add_filter('mhmrentiva_popular_routes_view_all_url', function ($url) {
    return home_url('/transfer/');
});
```

Gdy ten filtr zwraca pustą wartość, link w nagłówku sekcji jest ukryty — przydatne w instalacjach, które nie mają jeszcze strony wyszukiwania transferów.

### `mhmrentiva_popular_routes_search_url`

Filtr bazowego adresu URL **celu kliknięcia karty** (wprowadzony w v4.34.1). Niezależny od linku w nagłówku sekcji, więc motywy mogą kierować je na różne strony.

```php
add_filter('mhmrentiva_popular_routes_search_url', function ($url) {
    return home_url('/transfer-search/');
});
```

Gdy jest pusty, używany jest filtr `mhmrentiva_popular_routes_view_all_url`, który z kolei w razie braku wartości korzysta z `home_url('/transfer/')`.

### `mhmrentiva_popular_routes_type_icon`

Filtruje ikonę typu punktu początkowego. Otrzymuje domyślną ikonę i slug typu.

```php
add_filter('mhmrentiva_popular_routes_type_icon', function ($icon, $type) {
    if ($type === 'airport') {
        return '🛫';
    }
    return $icon;
}, 10, 2);
```

Przydatne, gdy styl marki wymaga innych emoji lub krótkich znaków tekstowych.

### `TransferRouteProvider::get_popular_routes()`

Klasa repozytorium jest częścią półpublicznego API. Przyjmuje oczyszczoną tablicę argumentów i zwraca obiekty tras z dołączonymi danymi punktu początkowego/celu. Motywy, które chcą renderować własne znaczniki kart, mogą wywołać ją bezpośrednio:

```php
$routes = \MHMRentiva\Admin\Transfer\Engine\TransferRouteProvider::get_popular_routes([
    'limit'              => 6,
    'order'              => 'featured',
    'featured_only'      => false,
    'filter_origin_city' => 'Istanbul',
    'filter_origin_type' => 'airport',
]);

foreach ($routes as $route) {
    // $route->origin_name, $route->destination_name, $route->min_price,
    // $route->is_featured, $route->origin_type, etc.
}
```

Wynik zapytania jest przechowywany w pamięci podręcznej transient przez 1 godzinę. Wywołanie `TransferRouteProvider::clear_cache()` unieważnia wszystkie zapisane warianty — zapisanie lub usunięcie trasy robi to automatycznie.

## Działanie w Lite a w Pro

Transfer VIP, a wraz z nim ten shortcode, jest częścią MHM Rentiva Pro i działa z każdą aktywną licencją Pro. Nie ma limitu tras: administrator może zdefiniować dowolną liczbę tras, a sekcja wyświetla tyle kart, ile określa atrybut `limit` (domyślnie 6, maksymalnie 50). Bez aktywnej licencji Pro tag nie wyświetla niczego.

## Stan pusty

Jeśli żadna trasa nie przejdzie filtra kwalifikacji (oba punkty końcowe `is_active=1` ORAZ `allow_transfer=1`, plus ewentualne filtry podane przez użytkownika), sekcja **nie wyświetla niczego** — żadnego zastępczego „Już wkrótce...”, żadnej pustej siatki, żadnych komunikatów w konsoli. Nowe instalacje wyglądają czysto; instalacje z danymi pokazują tylko to, co mają.

To zamierzone. Pusta, ale obecna sekcja wygląda na zepsutą; brakująca sekcja jest niewidoczna.

## Zobacz także

- [Informacje o wydaniu v4.34.0](/blog/rentiva-v4.34.0-release) — pierwotne wprowadzenie funkcji
- [Informacje o wydaniu v4.34.1](/blog/rentiva-v4.34.1-release) — klikalne karty i wstępne wypełnianie przez deep link
- [Informacje o wydaniu v4.34.2](/blog/rentiva-v4.34.2-release) — poprawka stylu ikon na kartach transferów
- [Shortcode wyszukiwania transferów](./transfer-search) — formularz, do którego prowadzą linki z Popularnych tras
- [Shortcode wyników transferów](./transfer-results) — strona wyników wyświetlana po wysłaniu wyszukiwania
- [Moduł Transfer VIP](../vip-transfer) — przewodnik po całej funkcji transferów
