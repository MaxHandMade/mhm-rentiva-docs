---
id: transfer-admin-panels
title: "Panele administracyjne transferów (UI i pulpity)"
sidebar_label: "Panele admin. transferów"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje architekturę techniczną i zasady wprowadzania danych w interfejsach administracyjnych, które zarządzają transferami pojazdów w MHM Rentiva (lotniskowe VIP, międzymiastowe itp.).
:::

# 🛣️ Panele administracyjne transferów

Moduł transferów działa w oparciu o sieć lokalizacji, odmienną od standardowego wynajmu pojazdów. Klasa `TransferAdmin` steruje jedynym ekranem, na którym zarządza się tą siecią: **MHM Rentiva > Lokalizacje**, z kartą **Lokalizacje** i kartą **Trasy**. Widok z perspektywy właściciela witryny opisują strony [Zarządzanie lokalizacjami](../../03-features-usage/locations.md) i [Trasy transferów](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Komponenty architektury

- **Strona:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). Strona PHP wyświetla tylko tytuł, znacznik powiadomień i element główny React. Ekranem jest punkt wejścia React `transfer-places` (`src-react/admin/transfer-places`).
- **Karty:** Karta (`tab=routes`) i filtr lokalizacji tras (`location=<id>`) są zapisane w adresie URL, więc po przeładowaniu, z zakładki przeglądarki oraz po użyciu Wstecz/Dalej wracasz w to samo miejsce. Adres buduje `TransferAdmin::screen_url( $tab )`.
- **Dane:** Ekran odczytuje i zapisuje dane przez kontroler REST `Places\PlacesRestController`, zobacz [REST lokalizacji](../../08-api/v1/locations-rest.md). Te same zasady i ten sam magazyn danych obsługują trasy REST oraz stare procedury obsługi formularzy: `Places\PlaceRules` (zasady danych wejściowych), `Places\PlaceStore` (zapisywanie i usuwanie), `Places\PlaceUsage` (co korzysta z rekordu), `Places\PlaceView` (co odczytuje ekran).
- **Stary adres:** Strony `mhm-rentiva-transfer-routes` nie ma już w menu. Pozostaje zarejestrowana, a `TransferAdmin::redirect_old_routes_page()` przekierowuje ją do karty Trasy. Przenoszona jest tylko karta; stary link `action=edit&id=` otwiera samą kartę.

---

## 📊 Kafelki

Każda karta wyświetla trzy kafelki nad swoją listą.

- **Karta Lokalizacje:** liczba lokalizacji (z liczbą dostępnych dla wynajmu i dla transferów), liczba tras oraz najnowsza rezerwacja transferu.
- **Karta Trasy:** liczba tras (z liczbą wyróżnionych), trasy, które mają przypisane pojazdy (z liczbą pojazdów), oraz trasy wyceniane za kilometr (z liczbą tras o stałej cenie).

---

## Typy lokalizacji

`TransferAdmin::get_location_types()` zwraca wbudowane typy oraz typy niestandardowe z **Ustawienia transferów** i przepuszcza je przez filtr `mhmrentiva_location_types`:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Pola formularza lokalizacji

| Pole | Typ | Opis |
|---|---|---|
| `name` | VARCHAR(255) | Nazwa lokalizacji |
| `city` | VARCHAR(100) | Miasto wybrane z listy miast; sprzedawcy widzą tylko lokalizacje ze swojego miasta |
| `type` | VARCHAR(50) | Jeden z powyższych kluczy typu |
| `priority` | INT | Kolejność na listach, niższe wartości najpierw |
| `allow_rental` | TINYINT | Dostępna w wyszukiwaniu wynajmu samochodów |
| `allow_transfer` | TINYINT | Dostępna w wyszukiwaniu transferów |

---

## Pola formularza trasy i cen

| Pole | Typ | Opis |
|---|---|---|
| `origin_id` | BIGINT | Lokalizacja wyjazdu (musi dopuszczać transfery) |
| `destination_id` | BIGINT | Lokalizacja przyjazdu (musi dopuszczać transfery) |
| `distance_km` | FLOAT | Odległość (km), większa od zera |
| `duration_min` | INT | Szacowany czas przejazdu (min), większy od zera |
| `pricing_method` | ENUM | `fixed` lub `calculated` (za kilometr) |
| `base_price` | DECIMAL(10,2) | Cena lub cena za km. Wymagane: pusta wartość jest odrzucana |
| `min_price` | DECIMAL(10,2) | Najniższa cena sprzedawcy (na trasie wycenianej za km — najniższa cena w ogóle) |
| `max_price` | DECIMAL(10,2) | Najwyższa cena sprzedawcy, 0 oznacza brak limitu |
| `is_featured` | TINYINT | Wyświetlana jako pierwsza w sekcji popularnych tras |

Na marketplace sprzedawców sprzedawcy ustalają własne ceny w przedziale `min_price`/`max_price`.

### Zasady w `PlaceRules`

- Miejsce wyjazdu i przyjazdu muszą się różnić; druga trasa z tym samym miejscem wyjazdu i przyjazdu jest odrzucana (droga powrotna to osobna trasa).
- `max_price` nie może być niższa niż `min_price`, a na trasie o stałej cenie — niższa niż `base_price`.
- Nowa trasa może zawierać `with_reverse`: tworzony jest wtedy przeciwny kierunek z tą samą odległością, czasem przejazdu i cenami. Obie trasy są najpierw weryfikowane; jeśli którakolwiek zostałaby odrzucona, żadna nie zostanie zapisana.

### Ochrona przed usunięciem

`PlaceStore::delete_location()` i `delete_route()` odmawiają z błędem 409 `in_use`, dopóki coś korzysta z rekordu. Z lokalizacji korzysta koniec trasy, lokalizacja wynajmu pojazdu (`_mhmrentiva_location_id`), lokalizacje transferów pojazdu (`_mhmrentiva_transfer_locations`), lokalizacja sprzedawcy (`_mhmrentiva_vendor_location_id`), rezerwacja transferu w dowolnym wieku (`_mhmrentiva_transfer_origin_id` / `_destination_id`) lub ustawienie `mhmrentiva_default_rental_location`. Z trasy korzysta każdy pojazd, który ją wymienia (`_mhmrentiva_transfer_routes`) lub ją wycenia (`_mhmrentiva_transfer_route_prices`). Ekran wyłącza przycisk **Usuń** na podstawie tych samych liczników.

---

## Meta box pojazdu sprzedawcy (`VehicleTransferMetaBox.php`)

Podczas edycji pojazdu sprzedawcy w panelu administracyjnym `VehicleTransferMetaBox` wyświetla informacje o mieście sprzedawcy. Dzięki temu administrator widzi, do tras którego miasta sprzedawca ma dostęp.

---

## Zapisywanie danych i bezpieczeństwo

Trasy REST ekranu wymagają `manage_options` i nonce REST. Stare procedury obsługi `admin_post` pozostają zarejestrowane jeszcze przez jedno wydanie, na potrzeby zapisanych w zakładkach i zewnętrznych formularzy; zachowują sprawdzanie uprawnień i nonce oraz wywołują ten sam `PlaceStore`:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Zapisanie lub usunięcie lokalizacji czyści pamięć podręczną `LocationProvider`, a zmiana trasy czyści pamięć podręczną `TransferRouteProvider`.

---

## 📦 Zgodność wsteczna bazy danych (DB Fallback)

Tabele transferów działają z nowoczesnym prefiksem `rentiva_`. `PlaceTables` wykrywa także starsze tabele `mhm_rentiva_transfer_*` ze starszych witryn i używa bieżącej nazwy, gdy istnieją obie.

## Podsumowanie sekcji
- Administracja transferami to jeden ekran React z kartą **Lokalizacje** i kartą **Trasy**.
- Ekran komunikuje się z `Places\PlacesRestController`; zasady znajdują się w `PlaceRules` i `PlaceStore`.
- Rekordu, który jest w użyciu, nie można usunąć — ani na ekranie, ani na serwerze.
- Pola **min_price/max_price** określają przedział cen sprzedawcy.
- `VehicleTransferMetaBox` wyświetla informacje o mieście podczas edycji pojazdu sprzedawcy.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Lokalizacje i Trasy transferów stały się jednym ekranem React z dwiema kartami opartym na trasach REST; dodano ochronę przed usunięciem i zasady tras; stara strona Trasy transferów przekierowuje do karty Trasy. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.23.0 | Dodano pole miasta do formularza lokalizacji, pole max_price do formularza trasy oraz informacje o mieście sprzedawcy w VehicleTransferMetaBox. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała kafelki statystyk TransferAdmin i nowoczesną strukturę lokalizacji. |
