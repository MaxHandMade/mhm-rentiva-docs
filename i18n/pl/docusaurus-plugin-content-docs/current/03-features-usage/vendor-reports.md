---
id: vendor-reports
title: "Zgłoszenia i odwołania sprzedawców"
sidebar_label: "Zgłoszenia sprzedawców"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info React SPA (od v4.40.0)
Strona administracyjna Zgłoszenia sprzedawców została w v4.40.0 (Faz 6) przeniesiona do **React SPA**. Dane są pobierane przez punkty końcowe REST `/wp-json/mhm-rentiva/v1/vendor-reports/*`. Komponenty: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Komunikaty flash korzystają ze wzorca `window.mhmRentivaVendorReports.flash` (PHP `enqueue_assets()` odczytuje `$_GET['updated']`/`$_GET['error']`, zanim `history.replaceState` usunie parametry).
:::

System zgłoszeń sprzedawców daje sprzedawcom uporządkowany kanał do przekazywania problemów administratorowi platformy i odwoływania się od automatycznych działań (takich jak kary za wycofanie). Jedna własna tabela, jedno wspólne okno modalne, jedna strona administracyjna — uruchamia je pięć różnych kontekstów. **Wymaga licencji Pro.**

Wprowadzono w [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## Czym jest zgłoszenie sprzedawcy?

Zgłoszenie sprzedawcy to uporządkowana wiadomość od sprzedawcy do ciebie, administratora. **Nie** jest to wiadomość widoczna dla klienta ani **nie** jest to publiczna opinia. System obsługuje pięć kontekstów:

| Kontekst | Zastosowanie | Gdzie sprzedawca je rozpoczyna (panel sprzedawcy) |
| :--- | :--- | :--- |
| `booking` | Problemy z klientem (niestawienie się, uszkodzenie, spór) lub rezerwacja, której sprzedawca nie może zrealizować | **Zgłoś problem** w wierszu rezerwacji i na stronie **Szczegóły** rezerwacji |
| `mhmrentiva_vehicle` | Zmiana w ogłoszeniu, której panel nie pozwala edytować (kategoria, cena, zdjęcia), lub problem ze wstrzymanym ogłoszeniem | **Zgłoś problem** w wierszu ogłoszenia oraz we wstrzymanym wierszu w historii **Wskaźnik zaufania** |
| `vehicle_action` | Powód podany przy wycofywaniu lub wstrzymywaniu: zawiesza karę | Okno, które otwiera się po kliknięciu przez sprzedawcę **Wycofaj** lub **Wstrzymaj** |
| `penalty` | Odwołanie od już naliczonej kary | **Odwołaj się od kary** w historii **Wskaźnik zaufania** |
| `general` | Dowolna wiadomość do ciebie | **Napisz do administratora** na stronach **Wskaźnik zaufania** i **Mój profil** |

Wszystkie pięć korzysta z jednej struktury danych (jeden wiersz w `wp_mhmrentiva_vendor_reports`) i tego samego ekranu administracyjnego. Sprzedawca może zgłosić tylko własne ogłoszenie, rezerwację własnego pojazdu lub karę nałożoną na niego.

---

## Przepływ sprzedawcy — wysyłanie zgłoszenia

### Z poziomu rezerwacji
1. Sprzedawca otwiera **Rezerwacje** w panelu sprzedawcy.
2. Każdy wiersz ma przycisk **Zgłoś problem** (strona **Szczegóły** rezerwacji również go zawiera).
3. Otwiera się okno z tytułem i opisem (co najmniej 20 znaków).
4. Wysłanie zapisuje zgłoszenie jako `open` i wysyła ci e-mail.

### Wycofywanie lub wstrzymywanie ogłoszenia
Domyślnie wycofanie ogłoszenia kosztuje punkty zaufania i zapisuje karę w rejestrze: część średniego miesięcznego przychodu sprzedawcy, która rośnie wraz z liczbą wycofań w ostatnich 12 miesiącach (domyślnie 10%, 25% i 50%, w **Ustawienia > Platforma sprzedawców > Ustawienia kar za wycofanie**). Sprzedawca może wyjaśnić powód:

1. W **Moje ogłoszenia** sprzedawca klika **Wycofaj** (lub **Wstrzymaj**).
2. Okno pokazuje koszt: dotychczasowe wycofania, karę, wskaźnik zaufania przed i po oraz okres oczekiwania przed ponownym wystawieniem.
3. Powód jest opcjonalny. **Pusty:** sprzedawca akceptuje karę. **Co najmniej 20 znaków:** jest to odwołanie, zapisywane jako zgłoszenie `vehicle_action`, a kara czeka na twoją decyzję.
4. W obu przypadkach ogłoszenie zostaje natychmiast wycofane (lub wstrzymane).
5. Dopóki odwołanie jest otwarte lub w trakcie przeglądu, kara jest wstrzymana. Jeśli je odrzucisz, kara zostaje naliczona; jeśli je zaakceptujesz, kara zostaje cofnięta, a wycofanie nie jest liczone.

Jeśli sprzedawca ponownie wycofa ogłoszenie, gdy odwołanie jest otwarte, nowy powód zostaje dodany do tego samego zgłoszenia; kwoty się sumują, a twoja decyzja obejmuje je wszystkie. Decyzję podejmuje się raz: zamkniętego zgłoszenia nie można ponownie otworzyć. Ogłoszenie, którego sprzedawca nie może wycofać, nie daje możliwości odwołania. **Wstrzymaj** kosztuje punkty zaufania, ale nie pieniądze, więc nie ma kary, od której można by się odwołać.

### Odwołanie od naliczonej kary
W **Wskaźnik zaufania > Historia wyniku i kar** naliczona kara ma przycisk **Odwołaj się od kary**. Sprzedawca wpisuje powód, a zgłoszenie zostaje zapisane jako `penalty`. Wiersz pokazuje następnie stan odwołania (**Otwórz**, **W trakcie przeglądu**, **Rozwiązane**, **Odrzucono**). Zaakceptowane odwołanie zwraca karę, a historia pokazuje *Odwołanie uwzględnione*.

### Kontakt z administratorem
**Napisz do administratora** (na stronach **Wskaźnik zaufania** i **Mój profil**) otwiera okno z kontekstem `general` dla dowolnej wiadomości: sugestii, pytań dotyczących konta lub czegokolwiek, co nie pasuje do pozostałych czterech. Do rozmów z witryną sprzedawca może też użyć **Wiadomości > Napisz do administracji witryny**.

---

## Przepływ administratora — rozpatrywanie zgłoszenia

### Strona listy

**MHM Rentiva > Zgłoszenia sprzedawców** otwiera stronicowaną listę filtrowaną według statusu (domyślnie: `open`) i kontekstu. Kolumny:

- ID zgłoszenia
- Nazwa sprzedawcy + ID
- Etykieta kontekstu (Rezerwacja / Pojazd / Działanie na pojeździe / Odwołanie od kary / Ogólne)
- Tytuł (link do szczegółów)
- Plakietka statusu
- Data utworzenia
- Przycisk akcji (Otwórz szczegóły)

### Strona szczegółów

Kliknięcie zgłoszenia otwiera widok szczegółów zawierający:

- Tytuł zgłoszenia (nagłówek)
- Status, sprzedawcę, kontekst (z linkiem context_id, jeśli dotyczy)
- Znacznik czasu wysłania
- Pełny opis w sformatowanym bloku
- Istniejącą notatkę administratora (jeśli jest)
- Formularz akcji (tylko dla zgłoszeń niebędących w stanie końcowym):
  - Opcjonalne pole tekstowe na notatkę administratora
  - Trzy przyciski wysyłania: **Oznacz jako rozwiązane**, **Odrzuć**, **Oznacz jako w trakcie sprawdzania**

### Skutki rozstrzygnięcia

| Kontekst | „Oznacz jako rozwiązane” | „Odrzuć” |
| :--- | :--- | :--- |
| `booking` | Aktualizacja statusu + e-mail do sprzedawcy | Tak samo |
| `mhmrentiva_vehicle` | Tak samo | Tak samo |
| `vehicle_action` | Wycofanie nie jest liczone, a wstrzymana kara zostaje cofnięta | Wstrzymana kara zostaje naliczona: wynik spada, a obciążenie zostaje zapisane w rejestrze |
| `penalty` | Kara zostaje cofnięta (wpis kompensujący w rejestrze), a historia pokazuje *Odwołanie uwzględnione* | Kara pozostaje; odwołanie zostaje zamknięte |
| `general` | Aktualizacja statusu + e-mail | Tak samo |

Oba rozstrzygnięcia wysyłają sprzedawcy e-mail (szablon `vendor_report_resolved`) z notatką administratora i nowym statusem.

### Oznacz jako w trakcie sprawdzania

Ustawia `status=in_review`. Zawieszenie kary pozostaje aktywne (in_review jest traktowane jako „otwarte” przez funkcję zwrotną filtra). Sprzedawca nie otrzymuje e-maila — to wewnętrzna flaga do selekcji.

---

## Filtr kar — `mhmrentiva_before_apply_penalty`

Dwa punkty zaczepienia filtra otaczają odjęcie punktów i wpis w rejestrze. Wtyczki lub motywy mogą podpiąć się pod ten filtr, aby wprowadzić dodatkowe powody zawieszenia poza zgłoszeniami sprzedawców:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

Własna funkcja `PenaltySuspensionHook` wtyczki jest rejestrowana z priorytetem 10. Każda funkcja zwrotna filtra, która zwraca `false`, blokuje karę przy danym wywołaniu hooka; otwarte zgłoszenie vendor_action to tylko jeden z wielu możliwych powodów.

---

## Baza danych

Nowa własna tabela `{prefix}mhmrentiva_vendor_reports`:

| Kolumna | Typ | Uwagi |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Klucz główny |
| `vendor_id` | BIGINT UNSIGNED | Indeksowana |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | ID liczbowe, UUID z rejestru lub NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Minimum 20 znaków wymuszane w warstwie usług |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL do pierwszej akcji administratora |
| `admin_user_id` | BIGINT UNSIGNED | NULL do pierwszej akcji administratora |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Ustawiana, gdy status przechodzi w stan końcowy (resolved/rejected) |

Indeksy: `vendor_id`, `context_type`, `context_id`, `status`, złożony `(vendor_id, status)`, złożony `(context_type, context_id, status)` (najczęściej używana ścieżka wyszukiwania otwartych zgłoszeń), `created_at`.

Klasa migracji: `src/Core/Database/Migrations/VendorReportsMigration.php`. Zarejestrowana w `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` podniesiono z 3.5.0 do 3.6.0, aby uruchomić migrację w istniejących instalacjach.

---

## Lite a Pro

Cały system zgłoszeń sprzedawców jest zależny od `Mode::canUseVendorMarketplace()`. W planach Lite:

- Podmenu administracyjne **Zgłoszenia sprzedawców** nie jest rejestrowane.
- Procedura obsługi AJAX zwraca 403.
- Wspólne okno modalne nie jest ładowane.
- Funkcja zwrotna filtra kar jest nadal rejestrowana, ale zawsze zwraca `apply` bez zmian (nie ma otwartych zgłoszeń, ponieważ sprzedawcy nie mogą ich składać).

W praktyce sprzedawcy w Lite wycofują pojazdy po staremu — bezpośrednia kara, bez podawania powodu, bez możliwości odwołania. Przejście na Pro odblokowuje pełny system.

Aby przetestować to lokalnie, aktywuj prawdziwą licencję na lokalnej witrynie — od wersji 5.0.0 nie ma stałej ani ustawienia, które odblokowuje Pro bez zweryfikowanego tokena licencji.

---

## Punkty rozszerzeń dla programistów

| Hook / klasa | Przeznaczenie |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filtr — kontroluje odjęcie punktów i wpis w rejestrze. Sygnatura z 5 argumentami. |
| `mhmrentiva_vendor_report_created` | Akcja — wywoływana po zapisaniu zgłoszenia. Nasłuchuje jej podsystem e-mail. 3 argumenty. |
| `mhmrentiva_vendor_report_resolved` | Akcja — wywoływana po zmianie statusu na końcowy. 3 argumenty (report_id, vendor_id, new_status). |
| `VendorReportRepository` | Publiczne API: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | Publiczne API: `create_report()`, `resolve_report()`, `reject_report()` |

---

## Komponenty React (v4.40.0+)

| Komponent | Przeznaczenie |
| :--- | :--- |
| `VendorReportsPage` | Główny — koordynacja widoku listy i widoku szczegółów |
| `FilterBar` | Kontrolki filtrowania według statusu i kontekstu |
| `ReportTable` | Stronicowana lista zgłoszeń z filtrowaniem |
| `DetailView` | Pełne szczegóły zgłoszenia z informacjami o sprzedawcy i opisem |
| `ActionForm` | Formularz Rozwiąż / Odrzuć / Oznacz jako w trakcie sprawdzania z notatką administratora |
| `StatusBadge` | Kolorowa plakietka statusu (open / in_review / resolved / rejected) |

**Punkty końcowe REST:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — stronicowana lista, filtrowana według statusu i kontekstu
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — szczegóły pojedynczego zgłoszenia

Wszystkie punkty końcowe wymagają uprawnienia `manage_options`.

---

### Dziennik zmian

| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Liczby przed rzeczownikiem (dni, rezerwacje, pojazdy) oraz komunikat o minimalnej długości używają form liczby pojedynczej i mnogiej we wszystkich dołączonych językach. |
| 01.12.2026 | Pro 6.7.0 | Strona sprzedawcy przepisana dla przebudowanego panelu sprzedawcy: gdzie rozpoczyna się każde zgłoszenie, okno wycofania i wstrzymania, odwołania, decyzje akceptujące i odrzucające. |
| 06.05.2026 | 4.40.0 | Pełna migracja do React SPA. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Wzorzec flagi flash przez `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 05.04.2026 | 4.35.0 | Wersja początkowa — wprowadzono system zgłoszeń sprzedawców. 5 kontekstów (booking, vehicle, vehicle_action, penalty, general), filtr zawieszania kar, własna tabela w bazie danych. |

---

## Zobacz też

- [Informacje o wydaniu v4.35.0](/blog/rentiva-v4.35.0-release) — wprowadzenie funkcji
- [Cykl życia pojazdu](./vehicle-lifecycle) — przepływ wstrzymania/wycofania/wygaśnięcia, z którym integruje się kontekst `vehicle_action`
- [Zgłoszenie sprzedawcy do platformy](./shortcodes/vendor-apply) — jak sprzedawcy w ogóle dołączają do platformy
