---
id: setup-wizard
title: "Kreator konfiguracji"
sidebar_label: "Kreator konfiguracji"
sidebar_position: 15
slug: /features-usage/setup-wizard
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

**Kreator konfiguracji** prowadzi cię przez przygotowanie MHM Rentiva w nowej instalacji WordPress i konfigurację jej ustawień. Możesz w każdej chwili ponownie otworzyć kreator, wybierając **MHM Rentiva > Kreator konfiguracji**. Składa się z pięciu numerowanych kroków, z których każdy jest wyświetlany jako karta: Sprawdzenie systemu, Wymagane strony, Ustawienia e-mail, Front-end i wyświetlanie oraz Podsumowanie i testy.

Na wąskim ekranie (w telefonie lub w małym oknie) pasek kroków jest zastępowany jednym wierszem, na przykład **Krok 2 z 5: Wymagane strony**.

---

## Krok 1: Wymagania systemowe (Sprawdzenie systemu)

Skanuje środowisko WordPress, aby potwierdzić, że MHM Rentiva może działać niezawodnie. Każdy wiersz pokazuje bieżącą wartość, wartość zalecaną i status. Przed przejściem dalej rozwiąż wszystkie elementy oznaczone jako wymagane:

- **WooCommerce:** Sprawdzany jest status „Zainstalowany” i „Aktywny” (wymagane).
- **Wersja PHP:** Porównywana z minimalną wersją wymaganą przez wtyczkę (PHP 8.2+).
- **Wersja WordPressa:** Porównywana z minimalną wersją wymaganą przez wtyczkę (WordPress 7.0+).
- **Wersja bazy danych:** Zalecany jest MySQL 5.7+ lub MariaDB 10.3+.
- **Limit pamięci PHP:** Zalecane jest 256 MB. Poniżej tej wartości krok wyświetla uwagę z wierszem, który należy dodać do `wp-config.php`.
- **PHP `max_execution_time`:** *Ostrzeżenie* poniżej 60 sekund; zwiększ tę wartość przy dużych importach.
- **HTTPS / SSL:** *Ostrzeżenie*, jeśli nie wykryto ważnego certyfikatu SSL.
- **WP-Cron:** *Ostrzeżenie*, jeśli WP-Cron jest wyłączony; zaplanowane e-maile i przypomnienia wymagają go albo prawdziwego zadania cron na serwerze.
- **Dostarczanie e-maili:** *Ostrzeżenie*, jeśli nie wykryto dostawcy SMTP.

Minimalne wersje PHP i WordPress są odczytywane z samej wtyczki, dzięki czemu ten krok zawsze odpowiada rzeczywistym wymaganiom wtyczki.

**Dopóki sprawdzenie oznaczone jako Wymagane kończy się niepowodzeniem, nie możesz przejść dalej.** Przycisk jest wyszarzony, a wiersz obok niego brzmi „Rozwiąż elementy oznaczone jako „Wymagane”, aby kontynuować.” Popraw te wiersze i odśwież stronę. Opcja **Pomiń kreator** nadal działa.

---

## Krok 2: Wymagane strony

MHM Rentiva korzysta z niestandardowych stron WordPress do wyszukiwania, szczegółów pojazdu, rezerwacji i kontaktu (strony z shortcode'ami). Możesz utworzyć te strony przyciskiem **Utwórz brakujące strony** lub otworzyć **Otwórz strony shortcodów**, aby powiązać istniejące. Strony konfigurowane przez kreator (wraz z zalecanymi adresami URL) to:

1. **Formularz rezerwacji** (`[rentiva_booking_form]`) -> `/booking-form/`
2. **Ujednolicone wyszukiwanie** (`[rentiva_unified_search]`) -> `/unified-search/`
3. **Wyniki wyszukiwania** (`[rentiva_search_results]`) -> `/search-results/`
4. **Szczegóły pojazdu** (`[rentiva_vehicle_details]`) -> `/vehicle-details/`
5. **Lista pojazdów** (`[rentiva_vehicles_list]`) -> `/vehicles-list/`
6. **Formularz kontaktowy** (`[rentiva_contact]`) -> `/contact-form/`

Tabela stron pokazuje rzeczywisty adres strony, która już istnieje; dla brakującej strony pokazuje adres, który utworzy **Utwórz brakujące strony**, czyli nazwę strony w języku witryny (jeśli adres jest zajęty, dodawany jest numer). W witrynie z prostymi bezpośrednimi odnośnikami (Plain) tabela pokazuje zamiast tego odnośniki `?page_id=`. Tworzone strony używają szerokiego układu strony.

:::info Strony opcjonalne
Strony **Siatka pojazdów** (`[rentiva_vehicles_grid]`) i **Porównanie pojazdów** (`[rentiva_vehicle_comparison]`) są opcjonalne i kreator ich nie wymaga. W razie potrzeby możesz utworzyć je ręcznie.
:::

Obok każdej strony wyświetlany jest status „Istnieje” lub „Brak”, a przy istniejących stronach również odnośnik „Edytuj”.

---

## Krok 3: Ustawienia e-mail i powiadomienia

Ekran, na którym konfigurujesz dane nadawcy i automatyczne powiadomienia e-mail dotyczące rezerwacji.
*Kreator na początku ostrzega, że domyślny system poczty WordPress może być zawodny, i zaleca wtyczkę SMTP, taką jak WP Mail SMTP lub Fluent SMTP.*

**Pola konfiguracji:**
- **Nazwa nadawcy** i **E-mail nadawcy:** Nazwa i adres używane w e-mailach wysyłanych do klientów.
- **Adres do odpowiedzi:** Adres, na który trafia wiadomość, gdy klient kliknie „Odpowiedz”.
- **Tryb testowy** i **Testowy adres e-mail:** Gdy tryb testowy jest włączony, każdy e-mail trafia wyłącznie na adres testowy. Wyłącz go przed uruchomieniem witryny.

**Opcje automatyzacji:**
- **Wysyłanie e-maili włączone**
- **Automatyczne wysyłanie e-maili włączone** (na przykład przy zmianie statusu rezerwacji)
- **Zapisuj e-maile w typie treści dziennika e-maili:** przechowuje zapis wysłanych e-maili.

---

## Krok 4: Front-end i wyświetlanie

Podstawowe ustawienia finansowe, czasu trwania i kolorów widoczne po stronie klienta, w formularzach rezerwacji i na kartach pojazdów:

- **Waluta i pozycja waluty:** *MHM Rentiva integruje się z WooCommerce.* Gdy WooCommerce jest aktywny, kreator wyświetla „Zarządzane przez WooCommerce: …” i nie zmienia waluty; jeśli potrzebujesz zmiany, odnośnik przeniesie cię do ustawień WooCommerce.
- **Domyślna liczba dni wynajmu:** Domyślny czas trwania wynajmu wstępnie wypełniany w formularzach (1–30).
- **Minimalna liczba dni wynajmu:** Minimalna liczba dni, którą system zaakceptuje.
- **Maksymalna liczba dni wynajmu:** Limit zapobiegający zbyt długim wynajmom.
- **Kolor akcentu:** To samo ustawienie co **Ustawienia > Front-end i wyświetlanie > Kolory** (Automatyczny lub Własny, z podglądem).

:::info Zmiana w 6.4.0
Przełączniki „Pokazuj odznaki funkcji” i „Pokazuj odznakę dostępności” dla kart pojazdów zostały usunięte; te elementy kontroluje się za pomocą parametrów shortcode'ów (`show_features`, `show_badges` itd.).
:::

---

## Krok 5: Podsumowanie i testy

Wyświetla listę wszystkich kroków wraz z ich statusem. Jeśli struktura bezpośrednich odnośników jest ustawiona na „Prosta” (Plain), ostrzeżenie prosi o jej zmianę (na przykład na „Nazwa wpisu”), aby strony front-endu działały. Użyj przycisków **Otwórz ustawienia**, **Przejrzyj strony z shortcode'ami** lub **Wyślij testowy e-mail**, aby wszystko sprawdzić, a następnie naciśnij **Zakończ konfigurację**.

## Przykładowe pojazdy {#sample-vehicles}

Od wersji 6.8.0 pakiet motywu może dodawać przykładowe pojazdy, aby nowa witryna nie wyglądała na pustą. Sama wtyczka MHM Rentiva nie dodaje żadnych.

**Co widzą odwiedzający.** Przykłady pojawiają się na listach pojazdów i mają własne strony, ale odwiedzający nie mogą ich wynająć. Na stronie pojazdu karta rezerwacji jest zastępowana zdaniem **To jest przykładowy pojazd i nie można go wynająć.** Karty nie mają przycisku rezerwacji, a w porównaniu nie ma dla nich odnośnika wyboru.

**Twoja testowa rezerwacja.** Administrator witryny nadal może zarezerwować przykładowy pojazd, aby wypróbować witrynę. Przykładowego pojazdu z rezerwacją lub zamówieniem nie można usunąć, dopóki nie usuniesz tej rezerwacji.

**Zmiana przykładowego pojazdu nie czyni go twoim.** Pozostaje on przykładem i odwiedzający nadal nie mogą go wynająć. Aby wynajmować własny samochód, dodaj nowy pojazd.

### Usuń przykładowe pojazdy

Dopóki przykłady znajdują się w witrynie, powiadomienie nad **MHM Rentiva > Pojazdy** informuje, ile ich jest. Kliknij w nim **Usuń przykłady**. Ekran **Usuń przykładowe pojazdy** dzieli je na trzy grupy:

| Grupa | Co się dzieje |
| :--- | :--- |
| **… przykładowych pojazdów zostanie usuniętych** | Przykłady, których nie zmieniałeś. **Pokaż listę** wyświetla ich nazwy. |
| **Zmieniono … pojazdów** | Zmieniłeś nazwę, cenę, zdjęcia lub szczegóły. Pozostają, chyba że zaznaczysz **Usuń także ten** obok pojazdu. |
| **… pojazdów nie można usunąć** | Mają rezerwację lub znajdują się w zamówieniu. Ekran zawiera do niej odnośnik. Jeśli to twoja własna testowa rezerwacja, najpierw ją usuń (również z kosza), a następnie wróć. |

Naciśnij przycisk usuwania i potwierdź, wybierając **Tak, usuń**. **Tej operacji nie można cofnąć:** pojazdy i ich zdjęcia zostaną usunięte na zawsze.

Co zostaje zachowane:
- dodane przez ciebie pojazdy, twoje strony i twoje menu,
- przykładowy pojazd z rezerwacją lub zamówieniem,
- zdjęcie, którego używa coś innego lub którego tekst zmieniłeś,
- kategoria pojazdów, która nadal zawiera pojazd lub inną kategorię albo którą zmieniłeś.

---

### Podsumowanie sekcji
- Kreator konfiguracji zaczyna od sprawdzenia systemu i korzysta z WooCommerce w zakresie waluty, co daje ci solidne podstawy.
- Po ukończeniu kreatora wymagane strony, shortcode'y i automatyzacja e-maili są gotowe.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Przycisk Kontynuuj jest zablokowany, dopóki wymagane sprawdzenie kończy się niepowodzeniem; jednowierszowa etykieta kroku na wąskich ekranach; przykładowe pojazdy i sposób ich usuwania. |
| 24.12.2026 | 6.7.1 | Minimalna wersja PHP to 8.2. |
| 02.12.2026 | 6.5.1 | Zalecane adresy stron są rzeczywistymi adresami; tworzone strony używają szerokiego układu. |
| 18.11.2026 | 6.4.0 | Kreator odzwierciedla rzeczywiste pięć kroków (krok licencji nie jest częścią kreatora); dodano kolor akcentu; zaktualizowano kroki e-mail i wyświetlania; wartości minimalne odczytywane z wtyczki. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 27.03.2026 | 4.22.1 | Zaktualizowano listę wymaganych stron: dodano `rentiva_vehicle_details`, usunięto `rentiva_vehicles_grid` i `rentiva_vehicle_comparison` (teraz opcjonalne). 7 -> 6 stron. |
| 19.03.2026 | 4.21.2 | Utworzono przewodnik użytkowania. |
