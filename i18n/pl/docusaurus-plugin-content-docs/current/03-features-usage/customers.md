---
id: customers
title: "Zarządzanie klientami"
sidebar_label: "Klienci"
sidebar_position: 10
slug: /features-usage/customers
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info React SPA (od v4.39.0)
Strona Klienci została w wersji v4.39.0 w całości przeniesiona do **React SPA** opartego na REST API. Starsze pliki `CustomersListTable.php`, `CustomersListPage.php`, `customers.js` oraz powiązane pliki CSS zostały usunięte. Strona ładuje się teraz natychmiast i oferuje wyszukiwanie na żywo, sortowane kolumny, wysuwany panel szczegółów oraz zbiorcze usuwanie — wszystko bez przeładowywania strony.
:::

Zarządzanie klientami to centralna sekcja do budowania lojalnej bazy klientów i śledzenia historii rezerwacji. Pełną bazę klientów znajdziesz w **MHM Rentiva > Klienci**.

---

## 📊 Analityka klientów (główne wskaźniki)

U góry strony cztery karty pokazują wzrost i aktywność Twojej bazy klientów:

:::info Brak limitu klientów
Wersja Lite nie ma limitu liczby klientów, dlatego na tym ekranie nie jest wyświetlane powiadomienie o limicie.
:::

- **Łączna liczba klientów:** Liczba wszystkich klientów w systemie.
- **Nowi w tym miesiącu:** Liczba klientów, którzy zarejestrowali się w ciągu ostatnich 30 dni.
- **Aktywni klienci:** Klienci z rezerwacją w ciągu ostatnich 90 dni.
- **Śr. wydatki:** Średnia kwota wydana przez jednego klienta.

---

![Lista klientów z kartami podsumowania](/img/docs/screens/customers.webp)

---

## 👥 Lista klientów i podsumowanie finansowe

Tabela klientów pozwala zmierzyć wartość (LTV – Lifetime Value), jaką każdy użytkownik wnosi do Twojej firmy:

Kolumny to **Klient** (imię i nazwisko oraz adres e-mail), **Numer telefonu**, **Rezerwacje**, **Suma wydatków** i **Status** (VIP, Nowy lub Aktywny). Użyj filtra **Wszyscy / Aktywni / Nowi / VIP** nad tabelą, aby zawęzić listę.

Na telefonie strona dopasowuje się do ekranu, a tabela przewija się w poziomie we własnym polu, dzięki czemu każda kolumna jest dostępna.

- **Rezerwacje:** Łączna liczba transakcji wynajmu/transferu zrealizowanych przez klienta.
- **Suma wydatków:** Łączny przychód wygenerowany ze wszystkich transakcji klienta (z symbolem waluty).

---

## ➕ Dodawanie nowego klienta

Ekran ręcznej rejestracji klienta jest uproszczony z myślą o szybkości pracy. Kliknij **„Dodaj klienta”**, aby otworzyć ekran **Utwórz klienta** (link **Wszyscy klienci** u góry przenosi z powrotem do listy), i wprowadź następujące dane:

- **Nazwa klienta:** (wymagane)
- **Adres e-mail:** (wymagane) — unikalny identyfikator w systemie.
- **Telefon:** Do celów kontaktowych.
- **Adres:** Podstawowe dane adresowe do rozliczeń lub określenia miejsca dostawy.

---

## 🖱️ Wysuwany panel szczegółów klienta (v4.39.0+)

Kliknij dowolny wiersz w tabeli klientów, aby otworzyć **wysuwany panel szczegółów** bez przeładowania strony:

- **Imię i nazwisko, adres e-mail, telefon, adres**
- **Data rejestracji**
- **Łączna liczba rezerwacji** i **Suma wydatków**
- Daty **pierwszej / ostatniej rezerwacji**
- Szybkie linki: **Edytuj klienta**, **Zobacz rezerwacje**

Pełne ekrany klienta (**Szczegóły klienta**, **Edytuj klienta** i **Utwórz klienta**) zaczynają się od linku powrotu: **Wszyscy klienci** na ekranie szczegółów i dodawania, **Wróć do szczegółów klienta** na ekranie edycji.

Naciśnij **Escape** lub kliknij poza panelem, aby go zamknąć.

Imię i nazwisko klienta w wierszu otwiera ten sam panel z klawiatury: ustaw na nim fokus klawiszem **Tab** i naciśnij **Enter** (od wersji 6.6.1).

---

## 🔍 Wyszukiwanie na żywo i sortowanie kolumn (v4.39.0+)

- **Wyszukiwanie na żywo:** opóźnienie (debounce) 300 ms — bez przeładowania strony.
- **Sortowane kolumny:** **Klient**, **Rezerwacje** i **Suma wydatków**. Użyj przycisku w nagłówku kolumny: pierwsze kliknięcie sortuje od największych (malejąco), drugie kliknięcie tej samej kolumny odwraca kolejność. Posortowana kolumna jest ogłaszana czytnikom ekranu.
- **Wybierz wszystko:** Pole wyboru „zaznacz wszystko” pokazuje znacznik w postaci kreski (stan mieszany), gdy zaznaczona jest tylko część wierszy, a zaznaczone wiersze są podświetlone na jasnoniebiesko. Zmiana sortowania czyści zaznaczenie.
- **Zbiorcze usuwanie:** Zaznacz wiersze za pomocą pól wyboru i kliknij „Usuń zaznaczone”. Okno potwierdzenia przeglądarki chroni przed przypadkowym usunięciem.
- **Eksport CSV:** Pobiera wszystkich klientów (stronicowo) lub tylko zaznaczone identyfikatory. Akcja jest przetwarzana po stronie serwera przez admin-post.php. **Rezerwacje** i **Suma wydatków** są zapisywane jako liczby, więc arkusz kalkulacyjny może je zsumować. Każdy tekst, który arkusz kalkulacyjny mógłby wykonać jako formułę (zaczyna się od =, +, - lub @, także po niewidocznych znakach, znakach pełnej szerokości albo po ;, ,, tabulatorze, | lub podziale wiersza wewnątrz komórki), otrzymuje na początku znak ', dzięki czemu otwiera się jako zwykły tekst. Dlatego w komórce może pojawić się apostrof, na przykład na liście numerów telefonów.


---

## Komponenty React (v4.39.0+)

| Komponent | Przeznaczenie |
| :--- | :--- |
| `StatsCards` | Cztery karty KPI z gradientem u góry strony |
| `SearchBar` | Pole wyszukiwania na żywo z opóźnieniem (debounce) |
| `FilterBar` | Kontrolki filtra statusu / segmentu |
| `CustomerTable` | Sortowana tabela ze stronicowaniem |
| `CustomerPanel` | Wysuwany panel szczegółów |
| `Pagination` | Kontrolki nawigacji między stronami |

**Punkty końcowe REST:**
- `GET /wp-json/mhm-rentiva/v1/customers` — stronicowanie, wyszukiwanie, sortowanie
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — szczegóły
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — zbiorcze usuwanie

Wszystkie punkty końcowe wymagają uprawnienia `manage_options`.

---

### Podsumowanie sekcji
- Monitoruj wzrost liczby klientów za pomocą **kart analitycznych**.
- Rozpoznawaj klientów VIP dzięki kolumnie **Suma wydatków**.
- Przeglądaj szczegóły klienta natychmiast w **wysuwanym panelu** (bez przeładowania strony).
- Powiązuj wszystkie rezerwacje z klientami poprzez **centralną bazę danych**.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Wiersze klientów otwierają panel szczegółów z klawiatury. |
| 01.12.2026 | 6.5.0 | Plik CSV klientów zabezpiecza formuły po separatorach i podziałach wiersza, z niewidocznymi znakami na początku i znakami pełnej szerokości; Rezerwacje i Suma wydatków pozostają liczbami. Ekrany szczegółów, edycji i dodawania mają link powrotu. Na telefonie tabela Klienci przewija się we własnym polu. |
| 18.11.2026 | 6.4.0 | Opisano sortowanie tabeli klientów z nagłówka kolumny wraz z komunikatem dla czytników ekranu, mieszany znacznik „zaznacz wszystko” i podświetlanie zaznaczonych wierszy; karty, kolumny i filtr poprawiono zgodnie z aktualnym ekranem. |
| 09.11.2026 | 6.3.1 | Poprawka: usunięto ramkę „Powiadomienie o limicie Lite”. Wersja Lite nie ma limitu klientów i nie wyświetla powiadomienia o limicie. |
| 11.05.2026 | 4.39.0 | Pełna migracja do React SPA. Wyszukiwanie na żywo, sortowane kolumny, wysuwany panel, zbiorcze usuwanie, eksport CSV. Usunięto starszą tabelę listy PHP i jQuery. |
| 23.04.2026 | 4.27.2 | Dokumentację zsynchronizowano z bieżącym wydaniem wtyczki. |
| 27.03.2026 | 4.23.0 | Opisano położenie powiadomienia Lite (pod kartami KPI). |
| 19.03.2026 | 4.21.2 | Listę klientów, karty analityczne i formularz rejestracji zaktualizowano zgodnie z rzeczywistym interfejsem. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
