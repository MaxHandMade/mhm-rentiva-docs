---
id: vehicle-lifecycle
title: "Zarządzanie cyklem życia pojazdów"
sidebar_label: "Cykl życia"
sidebar_position: 4
slug: /features-usage/vehicle-lifecycle
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Zarządzanie cyklem życia pojazdów kontroluje cały okres istnienia każdego pojazdu na platformie — od aktywacji do wygaśnięcia, od wycofania do ponownego wystawienia — za pomocą maszyny stanów opartej na regułach. **Wymaga licencji Pro.**

---

## Maszyna stanów

Każdy pojazd znajduje się w jednym z 5 następujących stanów:

| Stan | Opis |
|-------|-------------|
| `pending_review` | Pojazd oczekuje na weryfikację, nie jest jeszcze opublikowany |
| `active` | Pojazd jest aktywny; klienci mogą go przeglądać i wynajmować |
| `paused` | Sprzedawca tymczasowo go wstrzymał; pojazd jest ukryty |
| `expired` | Minął 90-dniowy okres wystawienia; pojazd został zdjęty z oferty |
| `withdrawn` | Sprzedawca go wycofał; pojazd opuścił platformę |

### Dozwolone przejścia

```
pending_review → active         (admin approval)
active         → paused         (vendor pause)
active         → withdrawn      (vendor withdraw)
paused         → active         (vendor resume)
paused         → withdrawn      (vendor withdraw)
expired        → active         (vendor renew)
withdrawn      → active         (vendor re-list)
```

Niezdefiniowane przejścia są odrzucane przez `VehicleLifecycleManager`.

---

## 90-dniowy okres wystawienia

- Gdy pojazd przechodzi do stanu `active`, rozpoczyna się **90-dniowe odliczanie**.
- Codzienne zadanie cron wyszukuje pojazdy, których czas minął, i przenosi je do stanu `expired`.
- Do sprzedawcy automatycznie wysyłane są e-maile z ostrzeżeniem:
  - **10 dni** przed wygaśnięciem
  - **3 dni** przed wygaśnięciem

> Sprzedawca może rozpocząć nowy 90-dniowy okres dla wygasłego pojazdu za pomocą akcji **„Odnów”**.

---

## Akcje samoobsługowe sprzedawcy

Sprzedawcy mogą zarządzać swoimi pojazdami bez udziału administratora:

### Wstrzymaj
Aktywny pojazd zostaje tymczasowo zdjęty z oferty. Nie wpływa to na oczekujące rezerwacje — pojazd po prostu nie może przyjmować nowych rezerwacji.

### Wznów
Wstrzymany pojazd zostaje ponownie aktywowany. Pozostały czas wystawienia biegnie dalej (czas nie jest odliczany, gdy pojazd jest wstrzymany).

### Wycofaj
Pojazd zostaje trwale usunięty z platformy. **Może zostać naliczona kara** (patrz niżej).

### Odnów
Wygasły pojazd zostaje ponownie aktywowany i rozpoczyna się nowy 90-dniowy okres.

### Wystaw ponownie
Wycofany pojazd zostaje ponownie dodany do platformy. Historyczny licznik kar zostaje zachowany.

---

## System kar za wycofanie

Aby zniechęcić sprzedawców do arbitralnego wycofywania pojazdów, stosowana jest stopniowana kara:

| Liczba wycofań | Wysokość kary |
|------------------|--------------|
| 1. wycofanie | Bezpłatnie |
| 2. wycofanie | **10%** średniego miesięcznego przychodu |
| 3. i kolejne | **25%** średniego miesięcznego przychodu |

**Kroczące okno 12 miesięcy:** licznik kar uwzględnia wycofania z ostatnich 12 miesięcy. Wycofania starsze niż 12 miesięcy nie są wliczane.

Potrącenia są automatycznie zapisywane w księdze rozliczeń i odejmowane przy obliczaniu następnej wypłaty.

### Rejestrowanie powodu wycofania i odwołanie (v4.35.0)

Od wersji [v4.35.0](/blog/rentiva-v4.35.0-release) sprzedawcy mogą podać powód podczas wycofywania pojazdu. Dotychczasowe okno dialogowe przeglądarki `confirm()` zostało zastąpione wspólnym **oknem modalnym zgłoszeń sprzedawcy**, które prosi o podanie powodu (minimum 20 znaków). Gdy powód zostanie podany:

1. Przed wykonaniem żądania AJAX wycofania zgłoszenie `vehicle_action` jest rejestrowane za pomocą `status=open`.
2. Wewnątrz `VehicleLifecycleManager::withdraw()` nowy filtr `mhmrentiva_before_apply_penalty` sprawdza, czy istnieje otwarte zgłoszenie. Callback `PenaltySuspensionHook` zwraca `false`, **wstrzymując zarówno odjęcie punktów, jak i obciążenie w księdze rozliczeń**.
3. Pojazd nadal przechodzi do stanu `withdrawn` (status wpisu, metadane cyklu życia i data okresu karencji zostają ustawione), ale kara finansowa jest wstrzymana do czasu weryfikacji przez administratora.

Administrator rozpatruje odwołanie w **MHM Rentiva → Bayi Raporları**:

- **Rozwiązane** (powód sprzedawcy zaakceptowany) → brak działania. Wynik i księga rozliczeń nie zostały w ogóle zmienione. Sprzedawca nie stracił ani punktów, ani TL.
- **Odrzucono** (administrator podtrzymuje karę) → uruchamiane jest `apply_deferred_penalty()`: `ReliabilityScoreCalculator::update()` przelicza wynik (wycofanie jest uwzględnione w stanie, więc wynik spada), a `PenaltyRecorder::record_penalty()` zapisuje odroczone obciążenie w księdze rozliczeń. Kara jest naliczana z mocą wsteczną.

Zgłoszenia bez parametru POST `reason` pozostają wstecznie kompatybilne — kara jest naliczana od razu, tak jak wcześniej. Pełną dokumentację systemu znajdziesz na stronie [Zgłoszenia sprzedawców](./vendor-reports).

---

## Ochrona przed nadużyciami: blokada dat

Aby zapobiec manipulowaniu cenami:

- Sprzedawca nie może anulować pojazdu z aktywną rezerwacją i wystawić go ponownie na te same daty po wyższej cenie.
- Daty rezerwacji anulowanych przez sprzedawcę pozostają zamknięte dla nowych rezerwacji przez **30 dni**.
- `AntiGamingBlocker` przechowuje te blokady w kluczu meta `_mhmrentiva_anti_gaming_blocks`.

---

## Wskaźnik wiarygodności sprzedawcy

Dla każdego sprzedawcy obliczany jest wskaźnik wiarygodności w zakresie 0–100:

- Przeliczany codziennie przez `ReliabilityScoreCalculator`.
- **Czynniki uwzględniane we wzorze:**
  - Odsetek zrealizowanych rezerwacji (pozytywnie)
  - Odsetek anulowań (negatywnie)
  - Częstotliwość wycofań (negatywnie)
  - Czas wstrzymania (lekko negatywnie)

| Wynik | Interpretacja |
|-------|----------------|
| 80–100 | Wiarygodny sprzedawca |
| 60–79 | Przeciętny |
| 40–59 | Wymaga uwagi |
| 0–39 | Wysokie ryzyko |

Administrator widzi aktualny wynik każdego sprzedawcy na liście użytkowników.

---

## Powiadomienia e-mail o cyklu życia

Dla wszystkich przejść między stanami istnieją automatyczne szablony e-maili:

| Zdarzenie | Odbiorca |
|-------|-----------|
| Pojazd aktywowany | Sprzedawca |
| Pojazd wstrzymany | Sprzedawca |
| Wstrzymanie zakończone | Sprzedawca |
| Pojazd wycofany | Sprzedawca + administrator |
| Ostrzeżenie 10 dni przed | Sprzedawca |
| Ostrzeżenie 3 dni przed | Sprzedawca |
| Okres wystawienia wygasł | Sprzedawca + administrator |
| Pojazd odnowiony | Sprzedawca |
| Pojazd wystawiony ponownie | Sprzedawca |

---

## Interfejs administratora

### Kolumna na liście pojazdów
Status cyklu życia każdego pojazdu jest wyświetlany jako kolorowa etykieta:
- Zielona — aktywny
- Żółta — wstrzymany
- Czerwona — wygasły
- Czarna — wycofany

### Meta box w edycji pojazdu
Meta box **„Cykl życia”** na ekranie edycji pojazdu pokazuje:
- Wskaźnik bieżącego statusu
- Przycisk zmiany statusu (dozwolone przejścia)
- Datę wygaśnięcia okresu wystawienia
- Licznik kar za wycofanie

### Lista użytkowników
Do wierszy sprzedawców dodano kolumnę ze wskaźnikiem wiarygodności.

---

## Filtr aktywności na frontendzie

6 shortcode'ów frontendowych automatycznie odfiltrowuje teraz pojazdy w serwisie lub w stanie pasywnym:

- `[rentiva_vehicles_grid]`
- `[rentiva_vehicles_list]`
- `[rentiva_featured_vehicles]`
- `[rentiva_vehicle_details]`
- `[rentiva_search_results]`
- `[rentiva_transfer_results]`

Pojazdy w stanie `expired` lub `withdrawn` są automatycznie wykluczane z zapytań za pomocą `MetaQueryHelper`.

---

> **Adnotacja:** Zarządzanie cyklem życia pojazdów wymaga licencji **Pro**. W edycji Lite pojazdami zarządza się wyłącznie za pomocą statusu wpisu WordPress (`publish`/`draft`); maszyna stanów, system kar i wskaźnik wiarygodności nie są dostępne.
