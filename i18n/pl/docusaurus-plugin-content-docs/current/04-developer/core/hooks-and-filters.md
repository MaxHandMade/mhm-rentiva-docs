---
id: hooks-and-filters
title: "Hooki i filtry"
sidebar_label: "Hooki i filtry"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona zawiera listę punktów rozszerzeń MHM Rentiva (Lite), z których korzystają twórcy dodatków i motywów na ekranach dla klientów, w e-mailach i w procesie płatności pozostałej kwoty. Są dostępne od wersji 6.5.0; hooki dokumentów rezerwacji, blokady okresu przechowywania i płatności oznaczone poniżej jako „Od 6.6.0” są nowe w MHM Rentiva 6.6.0.
:::

---

## 🧩 Akcje

### `mhmrentiva_vehicle_booking_box_after`

Uruchamiana na końcu pola rezerwacji na stronie pojazdu, pod gwarancjami.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Wyświetl własny blok (na przykład odnośnik „Zapytaj właściciela”). `$vehicle_id` to ID wpisu pojazdu.

### `mhmrentiva_booking_detail_notice`

Uruchamiana nad sekcją pojazdu w szczegółach rezerwacji w Moje konto. Funkcja nasłuchująca wyświetla jeden kompletny blok powiadomienia (z własnym kontenerem i znacznikami) albo nic. Wyjście jest najpierw zbierane, a powiadomienie dostaje własny wiersz tylko wtedy, gdy coś zostało wyświetlone, więc strona, do której nikt nic nie dodaje, zachowuje swój układ.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Wyświetlana treść jest filtrowana przez `wp_kses()` względem listy zwracanej przez poniższy filtr `mhmrentiva_booking_detail_notice_allowed_html`.

### `mhmrentiva_booking_detail_rows`

Uruchamiana po wierszach odbioru i zwrotu pojazdu w szczegółach rezerwacji, wewnątrz listy wierszy. Funkcja nasłuchująca wyświetla kompletne wiersze.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Od 6.6.0. Uruchamiana po zapieczętowaniu w rezerwacji dokumentu prawnego (umowy wynajmu, protokołu wydania lub zwrotu).

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` to zapieczętowana koperta.

### `mhmrentiva_agreement_frozen`

Od 6.6.0. Uruchamiana po zapieczętowaniu w rezerwacji umowy zaakceptowanej przez najemcę.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` to zapieczętowana koperta `rental_agreement`.

### `mhmrentiva_handover_sealed`

Od 6.6.0. Uruchamiana po zapieczętowaniu protokołu wydania lub zwrotu, przed przekazaniem go najemcy.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` to `'handover_pickup'` lub `'handover_return'`; `$doc` to zapieczętowana koperta.

### `mhmrentiva_handover_delivered`

Od 6.6.0. Uruchamiana po zarejestrowaniu doręczenia protokołu wydania lub zwrotu.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` to doręczenie: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` i `handed_by`.

### `mhmrentiva_setup_finished`

Uruchamiana po kliknięciu **Zakończ konfigurację** w kreatorze konfiguracji, zanim przeglądarka zostanie przekierowana do kokpitu. Od 6.8.0. Brak argumentów.

### `mhmrentiva_setup_skipped`

Uruchamiana po kliknięciu **Pomiń kreator**, zanim przeglądarka zostanie przekierowana do kokpitu. Od 6.8.0. Brak argumentów.

---

## 🎚️ Filtry

### Moje konto

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Slug menu => liczba. Liczba 0 nic nie wyświetla. | Podczas rysowania menu Moje konto na froncie witryny. Lite sam zlicza nadchodzące rezerwacje i ulubione; użyj tego filtra, aby dodać licznik do elementu rejestrowanego przez twoje rozszerzenie, na przykład „Wiadomości (3)”. |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Slugi punktów końcowych i tagi shortcode'ów. | Gdy MHM Rentiva decyduje, jakich arkuszy stylów potrzebuje ekran Moje konto. Wymień ekrany, które twoje rozszerzenie rysuje przy użyciu przeprojektowanej warstwy konta MHM Rentiva, aby otrzymały nowe style zamiast starych. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, w formacie `wp_kses()`. | Gdy wyjście `mhmrentiva_booking_detail_notice` jest oczyszczane. Zwróć tagi i atrybuty potrzebne twojemu powiadomieniu. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, domyślnie `5242880` (5 MB). | Gdy klient przesyła potwierdzenie płatności przelewem bankowym. Limit nigdy nie przekracza własnego limitu przesyłania w WordPress. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Znacznik czasu Unix. | Gdy data zwrotu jest wyświetlana klientowi: w Moje konto, w podsumowaniu do druku i w e-mailach dotyczących rezerwacji. Kalendarz i dostępność zachowują własny koniec rezerwacji. |

`mhmrentiva_booking_shown_end` może zastąpić koniec, ale nie może go ukryć: wszystko poza dodatnią liczbą całkowitą zachowuje własny koniec rezerwacji. Szczegóły rezerwacji i e-maile przekazują `_mhmrentiva_end_ts` rezerwacji; oś czasu przekazuje datę i godzinę zwrotu odczytaną z danych zwrotu pojazdu. Jeśli przesuwasz koniec, zwróć własny moment, a nie przesunięcie względem `$end_ts`, aby każdy ekran wyświetlał ten sam moment.

### Odnośniki odpowiedzi

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, domyślnie `false`. | Przy żądaniu zawierającym zmienną zapytania `mhmrentiva_answer` (odnośnik odpowiedzi niewymagający logowania, wysyłany przez dodatek). Zwróć `true`, gdy twój dodatek obsłużył już żądanie. |

Gdy nic nie obsługuje takiego odnośnika (dodatek jest wyłączony, jego licencja wygasła), odwiedzający zamiast strony głównej witryny otrzymuje jedno proste zdanie „Ten odnośnik jest już nieważny.” ze statusem HTTP 410 i `Referrer-Policy: no-referrer`.

### E-maile

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Domyślnie: tagi i atrybuty `wp_kses_allowed_html( 'post' )`. | Gdy treść szablonu e-maila jest oczyszczana przed opakowaniem jej w układ. |

Szablony e-maili są zbudowane z pól (`div`), odnośników w stylu przycisków i drobnego druku, które wymagają `class` i `style`. Domyślna lista je zachowuje; skrypty, procedury obsługi zdarzeń i adresy skryptów są usuwane, a wartości stylów przechodzą przez filtr bezpiecznego CSS z rdzenia. Funkcja zwrotna zwraca znaczniki treści e-maila: nigdy nie dodawaj tagów `script` ani atrybutów obsługi zdarzeń.

### Płatność pozostałej kwoty

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` lub `'online'`), `int $vehicle_id`. | Gdy MHM Rentiva potrzebuje zasady płatności pozostałej kwoty dla pojazdu przy nowej rezerwacji. Domyślnie jest to ustawienie **Płatność pozostałej kwoty**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` lub `'vendor'`, domyślnie `'site'`), `int $vehicle_id`. | Gdy MHM Rentiva musi wiedzieć, kto wynajmuje pojazd. Opłacona rezerwacja pozostaje po swojej stronie, więc nie można jej przenieść na pojazd po drugiej stronie. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (domyślnie `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Gdy administrator przenosi rezerwację z zaangażowanymi środkami (pobranymi lub z zamówieniem w toku) na inny pojazd po tej samej stronie. Zwróć komunikat, aby odmówić przeniesienia: pojazd pozostaje bez zmian, reszta aktualizacji zostaje zapisana, a komunikat jest wyświetlany. MHM Rentiva Pro używa go, aby utrzymać opłaconą rezerwację przy jej sprzedawcy. |

Rezerwacja zapisuje zasadę, zgodnie z którą została utworzona, więc późniejsza zmiana ustawienia (lub tych filtrów) nigdy nie zmienia interpretacji istniejącej rezerwacji. MHM Rentiva Pro używa obu filtrów: pojazd sprzedawcy pobiera pozostałą kwotę online i znajduje się po stronie sprzedawcy.

### Prowizja sprzedawcy (MHM Rentiva Pro)

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (domyślnie `['cod']`), `WC_Order $order`. | Gdy Pro decyduje, czy zamówienie w stanie **Przetwarzanie** jest opłacone. W przypadku tych metod płatności Przetwarzanie oznacza, że pieniądze nie zostały jeszcze pobrane: prowizja jest zapisywana w stanie **Zrealizowano**, a zamówienie cofnięte ze stanu Zrealizowano do Przetwarzanie wstrzymuje swoją prowizję. |

### Blokada rezerwacji

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (domyślnie 10), `int $booking_id`. | Zanim decyzja dotycząca rezerwacji zacznie czekać na blokadę rezerwacji (anulowanie, zwrot środków lub rozliczenie płatności pozostałej kwoty). Wartość jest utrzymywana w zakresie od 1 do 50 sekund. |

Jeśli blokady nie da się uzyskać na czas, rezerwacja jest zgłaszana jako zajęta.

### Ceny i dni wynajmu

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Od 6.7.0. | Gdy z kalendarza cen wybierana jest reguła dla jednego dnia. Zobacz [Kalendarz cen](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Od 6.7.0. | Gdy sprawdzana jest minimalna liczba dni wynajmu, na każdej ścieżce rezerwacji. Nigdy poniżej 1. |

### Karty pojazdów

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Domyślnie puste. | Podczas rysowania karty pojazdu do wynajmu, w obu szablonach kart. Znaczniki są wyświetlane pod tytułem pojazdu po przejściu przez `wp_kses_post()`. |

### Dane firmy i profile krajów

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Od 6.6.0. Klucze: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (tablica), `source`, `warnings` (string[]). | Gdy odczytywane są dane firmy zawarte w dokumentach rezerwacji, przed zapieczętowaniem dokumentu. Jeśli `source` ma wartość inną niż `'site'`, blok otrzymuje nagłówek „Platforma pośrednicząca”; `extra['vendor_note']` (zwykły tekst) jest wyświetlany jako dane właściciela pojazdu. MHM Rentiva Pro używa go dla pojazdu sprzedawcy. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, z kluczami według `id()` profilu. Od 6.6.0. | Gdy zbierane są dostępne profile krajów. Wpis, który nie jest `CountryProfile` lub znajduje się pod kluczem innym niż jego własny `id()`, jest pomijany. Selektor **Profil kraju** jest wyświetlany tylko wtedy, gdy zarejestrowano profil. |

`CountryProfile` implementuje `id()`, `label()`, `recommended()`, `fields()` i `register()`.

### Dokumenty i protokoły rezerwacji

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` lub `'print'`). Od 6.6.0. | Gdy budowany jest HTML dokumentu. Wynik przechodzi przez `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, typ dokumentu => nazwa. Od 6.6.0. | Gdy potrzebna jest nazwa typu dokumentu. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Od 6.6.0. | Gdy dokument trafia do eksportu danych osobowych. `$payload` to zawartość dokumentu bez personelu i dodatkowych kierowców. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (początkowo puste), `string $type`, `array $payload`, `int $booking_id`. Od 6.6.0. | Przed zapieczętowaniem protokołu wydania lub zwrotu. Dodaj jeden błąd na każdy brakujący element, z komunikatem podającym nazwę elementu; pracownik może kontynuować, podając pisemne uzasadnienie. |
| `mhmrentiva_handover_notice` | `string $text` (zwykły tekst), `string $key`, `int $booking_id`. Od 6.6.0. | Gdy wyświetlana jest notatka z pola **Wydanie i zwrot pojazdu**. `$key` to `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` lub `'found_items'`. |

Typy dokumentów to `rental_agreement`, `agreement_addendum`, `handover_pickup` i `handover_return`.

### Blokada okresu przechowywania

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (domyślnie `false`), `int $booking_id`, `string $until` (pierwszy dzień, w którym rezerwacja nie jest już przechowywana). Od 6.6.0. | Gdy rezerwacja objęta ustawionym przez ciebie okresem przechowywania ma zostać przeniesiona do kosza, usunięta lub zanonimizowana. Zwróć `true`, aby zwolnić ją przed terminem, na przykład z własnego narzędzia do czyszczenia. |

### Powiadomienie o przedpłacie i okno płatności przelewem bankowym

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (zwykły tekst z uzupełnioną kwotą), `array $context`: `surface` (`'checkout'` lub `'order_pay'`), `amount`, `currency` oraz, na stronie order-pay, `order_id`. Od 6.6.0. | Gdy budowany jest tekst powiadomienia o przedpłacie. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, identyfikatory bramek WooCommerce, domyślnie `array( 'bacs' )`. Od 6.6.0. | Gdy ustalane są metody płatności, których dotyczy ustawienie **Czas na płatność przelewem bankowym (minuty)**. |

### Kreator konfiguracji

| Filtr | Wartość i argumenty | Kiedy działa |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps`, z kluczami według id kroku, `int $api_version` (`SetupSteps::API_VERSION`, 1). Od 6.8.0. | Gdy odczytywane są kroki kreatora konfiguracji. Motyw może zastąpić kroki wtyczki własnymi. |

Każdy krok zawiera `label`, `render` (callable), `is_complete` (callable), `capability` oraz opcjonalnie `save` (procedurę obsługi `admin_post_*` formularza kroku) i `enqueue` (zasoby, ładowane tylko wtedy, gdy krok jest otwarty). Id musi mieć postać, jaką pozostawia `sanitize_key()`, i nie może być liczbą. Krok bez etykiety, uprawnienia, wywoływalnego `render` lub wywoływalnego `is_complete` jest pomijany. Jeśli nie pozostanie żaden prawidłowy krok, używane są własne kroki wtyczki.

---

## 🚙 Przykładowe pojazdy (dla pakietów motywów) {#sample-vehicles-api}

Od 6.8.0. Klasy znajdują się w `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** tworzy jeden opublikowany przykładowy pojazd i zwraca jego ID lub `WP_Error`. Klucze `$record`: `token` (ID uruchomienia), `key` i `title` (oba wymagane), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. Pierwszy obraz jest okładką, pozostałe tworzą galerię.

- Drugie wywołanie z tym samym `key` zwraca istniejący pojazd i **nie przyjmuje przekazanych zdjęć**. Sprawdź, czy pojazd istnieje, zanim prześlesz zdjęcia.
- Pojazd jest oznaczany kluczem meta z `SampleVehicles::META` (`_mhmrentiva_sample`). Nie oznaczaj pojazdów w żaden inny sposób.
- `SampleVehicles::is_sample( $vehicle_id )` i `SampleVehicles::count()` informują o tym, co znajduje się w witrynie.

**`SampleGate::refuses( $vehicle_id )`** zwraca true, gdy bieżący użytkownik nie może wynająć pojazdu, ponieważ jest on przykładowy. Mogą to zrobić tylko użytkownicy z `manage_options`. **`SampleGate::message()`** zwraca zdanie wyświetlane odwiedzającym. Sprawdzaj to wszędzie tam, gdzie twój własny kod pozwala odwiedzającemu na wynajem.

**REST** (administratorzy, `manage_options`):

| Metoda i trasa | Co robi |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Zwraca `groups` (`deletable`, `changed`, `booked`), `count` i `own` (pojazdy dodane przez ciebie). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Usuwa nietknięte przykłady oraz zmienione, wymienione w `also` (tablica ID). Maksymalnie 5 na żądanie; wywołuj ponownie, dopóki `remaining` jest większe od 0. Zwraca też `deleted`, `kept`, `failed`, `kept_media` oraz nową listę. |

---

## 📐 Zmiany, o których warto wiedzieć

- **Nadpisania w motywie.** Zmieniły się następujące szablony: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` i `templates/account/booking-detail.php`. Motyw, który nadpisuje jeden z nich, zachowuje swoją starą kopię bez wierszy płatności pozostałej kwoty i nowych hooków: zaktualizuj nadpisanie.
- **Zwroty środków.** `Payment\Refunds\Service::process()` i `processFullRefund()` mogą zwrócić `WP_Error`, gdy rezerwacja jest zajęta.
- **Usunięto.** `RemainingPaymentHandler::is_stamped()`. Podstrony Klienci nie wyświetlają już kontenerów `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` i `rv-cust-detail-page`.
- **Pamięć podręczna stron.** Po aktualizacji wyczyść pamięć podręczną stron, aby strony zapisane w pamięci podręcznej przez 6.4.x otrzymały nową kartę rezerwacji i nowe znaczniki Moje konto.

---

### Podsumowanie sekcji
- Powyższe akcje i filtry to obsługiwane punkty rozszerzeń karty rezerwacji, szczegółów rezerwacji, menu Moje konto, układu e-maili, płatności pozostałej kwoty, dokumentów rezerwacji, blokady okresu przechowywania i powiadomienia o przedpłacie.
- Wyjście wyświetlane przez `mhmrentiva_booking_detail_notice` i treści e-maili są filtrowane; rozszerz listy za pomocą odpowiednich filtrów `*_allowed_html`.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filtr i akcje kreatora konfiguracji; klasy przykładowych pojazdów i trasa REST. |
| 23.12.2026 | 6.7.0 | Nowe filtry `mhmrentiva_pricing_rule_for_date` i `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Nowe akcje `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` i `mhmrentiva_handover_delivered`; nowe filtry `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` i `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Nowe filtry `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` i `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Nowy filtr `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Utworzono stronę z hookami pola rezerwacji, szczegółów rezerwacji, Moje konto, odnośnika odpowiedzi, układu e-maili, płatności pozostałej kwoty i blokady rezerwacji. |
