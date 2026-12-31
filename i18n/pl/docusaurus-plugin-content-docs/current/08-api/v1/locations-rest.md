---
id: locations-rest
title: "Usługi lokalizacji (Locations REST)"
sidebar_label: "Locations REST"
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje punkty końcowe, które zwracają listę lokalizacji wynajmu i transferu zdefiniowanych w systemie (lotniska, hotele, centra miast itp.), a także administracyjne punkty końcowe, których ekran Lokalizacje używa do zarządzania lokalizacjami i trasami.
:::

:::note Pro
Obie grupy punktów końcowych należą do MHM Rentiva Pro. Punkt końcowy listy wymaga aktywnej licencji Pro.
:::

# 📍 Punkt końcowy usług lokalizacji

Dane lokalizacji pochodzą z jednego centralnego źródła zarówno dla modułu „Rent-a-Car” (Wynajem), jak i modułu „Transfer”. Klasa `LocationProvider` przetwarza dane zwracane przez ten punkt końcowy, aby wypełnić komponenty interfejsu.

---

## 📍 Szczegóły punktu końcowego
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Metoda:** `GET`
- **Uprawnienia:** Prawidłowy nonce REST (nagłówek `X-WP-Nonce`, tak jak wysyłają go własne strony wtyczki) lub zalogowany administrator (`manage_options`). Liczba żądań jest ograniczana dla każdego adresu IP.

---

## 🔍 1. Parametry zapytania

| Parametr | Typ | Wartości | Opis |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Które lokalizacje zwrócić: dostępne dla wynajmu, dostępne dla transferów lub wszystkie aktywne (domyślnie: `both`). |

Zwracane są tylko aktywne lokalizacje, posortowane według numeru kolejności, a następnie według nazwy.

---

## 📤 2. Przykład struktury odpowiedzi

Odpowiedź to zwykła tablica JSON:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Wartości pochodzą bezpośrednio z bazy danych, więc liczby są zwracane jako ciągi znaków. `type` to klucz typu (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` lub klucz niestandardowy).

---

## ⚡ 3. Wydajność i pamięć podręczna

Ponieważ dane listy lokalizacji zmieniają się rzadko, `LocationProvider` przechowuje listę w pamięci podręcznej przez godzinę, osobno dla każdej wartości `service_type`. Zapisanie lub usunięcie lokalizacji na ekranie Lokalizacje czyści pamięć podręczną.

---

## 🛠️ 4. Administracyjne punkty końcowe (ekran Lokalizacje)

Ekran Lokalizacje odczytuje i zapisuje dane za pomocą tych tras. Wszystkie wymagają uprawnienia `manage_options` oraz nonce REST. Zastępują one stare procedury obsługi formularzy, które pozostaną jeszcze przez jedno wydanie.

| Metoda i ścieżka | Cel |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Wszystkie lokalizacje wraz z informacją, co z nich korzysta, liczniki kart, lista typów i lista miast. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Dodaje lokalizację (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Aktualizuje lokalizację. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Usuwa lokalizację (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Wszystkie trasy wraz z ich pojazdami i liczniki kart. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Dodaje trasę (201). Gdy ustawiono `with_reverse`, dodawana jest również trasa powrotna, a odpowiedź zawiera `item` i `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Aktualizuje trasę. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Usuwa trasę (204). |

**Treść żądania lokalizacji:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Treść żądania trasy:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` lub `calculated`), `base_price`, `min_price`, `max_price`, `is_featured` oraz `with_reverse` w przypadku nowej trasy.

### Błędy

- **422:** Naruszono regułę. Dane błędu zawierają `field`, którego dotyczy błąd, na przykład trasa z tym samym miejscem wyjazdu i przyjazdu, druga trasa dla tej samej pary, puste `base_price` lub `max_price` niższe od ceny. Jeśli trasa powrotna nowej trasy zostałaby odrzucona, żadna z tras nie jest zapisywana.
- **409 `in_use`:** Lokalizacja lub trasa jest nadal używana (w przypadku lokalizacji: przez trasy, pojazdy, sprzedawców, rezerwacje transferów lub ustawienie domyślnej lokalizacji wynajmu; w przypadku trasy: przez pojazdy). Komunikat wskazuje, co jej używa, a dane błędu zawierają liczniki.
- **404:** Lokalizacja lub trasa nie istnieje.

---

## 🚀 5. Uwagi operacyjne
- **Integracja z modułem Transfer:** Obliczenia odległości i ceny transferu opierają się na identyfikatorach zwracanych przez ten punkt końcowy.
- **Formularze wyszukiwania:** Pola `name` i `city` zasilają listy lokalizacji w formularzach wyszukiwania.

## Podsumowanie sekcji
- Punkt końcowy Lokalizacje stanowi podstawę wszystkich modułów opartych na lokalizacji.
- Filtruje według typu usługi (`rental`, `transfer`, `both`) i jest przechowywany w pamięci podręcznej przez godzinę.
- Administracyjne trasy miejsc pozwalają ekranowi Lokalizacje dodawać, zmieniać i usuwać lokalizacje oraz trasy, a także odmawiać usunięcia, dopóki coś nadal korzysta z danego rekordu.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parametry, uprawnienia i odpowiedź poprawione zgodnie z kodem; dodano administracyjne trasy miejsc. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano obsługę współrzędnych, filtry typu usługi i szczegóły dotyczące pamięci podręcznej. |
