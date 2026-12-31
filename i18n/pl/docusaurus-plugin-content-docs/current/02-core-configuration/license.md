---
id: license-management
title: "Zarządzanie licencją"
sidebar_label: "Zarządzanie licencją"
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) jest bezpłatna i nie wymaga klucza licencyjnego. **MHM Rentiva Pro** to osobna wtyczka-dodatek, a jej funkcje (VIP Transfer, wiadomości, zaawansowane raporty, marketplace sprzedawców i inne) wymagają ważnego klucza licencyjnego. Po zainstalowaniu Pro zarządzaj kluczem w menu **MHM Rentiva > Licencja**.

---

## 💻 Środowiska lokalne i testowe (staging)

**Ważny klucz licencyjny jest wymagany w każdym środowisku**, także w witrynach lokalnych i testowych.

Wcześniejsze wersje automatycznie odblokowywały Pro na hostach kończących się na `.dev`, `.local`, `.test`, `.staging` lub `.localhost` („Tryb deweloperski”). Usunięto to w wersji **5.0.0**: `.dev` to prawdziwa, publicznie rejestrowalna domena, więc witryna produkcyjna mogłaby przypadkowo uzyskać odblokowane płatne funkcje. Funkcja jest teraz udostępniana wyłącznie na podstawie podpisanego tokenu licencji, który przejdzie weryfikację — nie istnieje stała, opcja ani filtr, które odblokowałyby ją bez niego.

Aby pracować na kopii lokalnej lub testowej, aktywuj tam licencję tak samo jak w każdej innej witrynie. Jeśli potrzebujesz klucza w więcej niż jednej witrynie naraz, najpierw dezaktywuj go w witrynie, w której zakończyłeś pracę (zobacz poniżej).

---

## 🔁 Sprawdzanie witryny podczas aktywacji

Gdy aktywujesz klucz, serwer licencji łączy się zwrotnie z Twoją witryną, aby potwierdzić, że żądanie rzeczywiście z niej pochodzi. Witryna odpowiada wyłącznie swoim hashem witryny. Stała `MHM_RENTIVA_LICENSE_PING_SECRET` nie jest już odczytywana, więc możesz usunąć ją z `wp-config.php`; pozostawienie jej nie ma żadnego wpływu.

---

## 🟢 Status licencji i aktywacja

**MHM Rentiva > Licencja** to jeden ekran, który zawsze pokazuje stan Twojej licencji — od pierwszej aktywacji aż po wygaśnięcie klucza. Nigdy nie wyświetla pełnego klucza: klucz jest pokazywany w postaci zamaskowanej i po aktywacji nie jest już ponownie wyświetlany w całości.

Ekran pokazuje jeden z następujących stanów:

1. **Aktywuj swoją licencję** (brak klucza): wklej klucz z wiadomości e-mail potwierdzającej zakup w pole **Klucz licencyjny** i naciśnij **Aktywuj licencję**. Klucz zostaje zapisany w tej witrynie.
2. **Licencja aktywna:** na etykiecie widnieje **Aktualizacje włączone**, a karta pokazuje, co jest włączone dla tej witryny, zamaskowany **Klucz**, **Ostatnie sprawdzenie** oraz — w sekcji **Subskrypcja** — przycisk **Zarządzaj subskrypcją**.
3. **Licencja wkrótce wygaśnie:** wyświetlane, gdy zostało 30 dni lub mniej. Podaje datę zakończenia i liczbę pozostałych dni (etykieta zmienia kolor na czerwony przy 7 dniach lub mniej) oraz oferuje przycisk **Zarządzaj subskrypcją** i wyjaśnienie, jak działa odnawianie. Pro działa do samego końca.
4. **Okres karencji offline:** nie można połączyć się z serwerem licencji, ale ostatnie sprawdzenie odbyło się mniej niż siedem dni temu. Funkcje Pro pozostają włączone przez pozostałe dni i nic się nie zmienia, jeśli połączenie wróci na czas.
5. **Brak połączenia z serwerem licencji od 7 dni:** po upływie okresu karencji karta informuje, że z serwerem nie było połączenia od 7 dni, dlatego funkcje Pro są wstrzymane, a wynajem nadal działa. Sprawdź połączenie witryny i naciśnij **Sprawdź teraz**. Aktywacja zostaje zachowana; funkcje wracają przy następnym udanym sprawdzeniu.
6. **Nie udało się zweryfikować:** klucz jest zapisany, ale nie można go zweryfikować w tej witrynie. Funkcje Pro i aktualizacje są na razie wyłączone. Karta podaje kolejne kroki: naciśnij **Sprawdź teraz**; jeśli zmieniłeś adres witryny lub ją skopiowałeś, dezaktywuj licencję w tej witrynie i aktywuj ją ponownie; jeśli problem się powtarza, wybierz **Skontaktuj się z pomocą techniczną**.
7. **Licencja wygasła** lub **Licencja nieaktywna:** data zakończenia minęła (lub klucz został odrzucony). Dostępne są przycisk **Odnów licencję** i pole **Nowy klucz licencyjny**. Wynajem nadal działa; zatrzymują się tylko funkcje Pro, aktualizacje i pomoc techniczna. Prowizje sprzedawców są nadal rejestrowane, dopóki Pro jest aktywne, więc po odnowieniu zarobki sprzedawcy są kompletne; wypłaty czekają na licencję (zobacz [Zarządzanie sprzedawcami](/docs/vendor/vendor-management#commission-and-the-remainder)).

Gdy pasują dwa stany, ekran wybiera pierwszy pasujący w tej kolejności: karencja offline, offline po okresie karencji, nie udało się zweryfikować, wygasła, nieaktywna, wkrótce wygaśnie, aktywna. **Sprawdź teraz** natychmiast ponownie odpytuje serwer licencji.

**Przenieś licencję do innej witryny:** licencja działa w jednej witrynie. **Dezaktywuj w tej witrynie** (po potwierdzeniu przyciskiem **Tak, dezaktywuj**) zwalnia ją, dzięki czemu możesz aktywować klucz w innej witrynie. W przeciwnym razie nowa witryna może otrzymać odpowiedź, że licencja ma zbyt wiele aktywacji. Potwierdzenie otwiera się pod tekstem karty.

---
## 💎 Co zawiera Lite, a co dodaje Pro

Lite **nie ma limitów pojazdów, rezerwacji, klientów ani usług dodatkowych, żadnych liczników czasu dla funkcji ani zablokowanych ekranów**. Pro nie podnosi żadnego limitu w Lite; dodaje własne moduły. Każdy moduł Pro otwiera się tylko wtedy, gdy Twoja licencja go obejmuje.

| Obszar | W zestawie Lite | Dodaje Pro |
| :--- | :--- | :--- |
| **Pojazdy, rezerwacje, klienci, usługi dodatkowe** | Tyle, ile potrzebujesz, bez limitów | Nic dodatkowego (nie ma limitu do zniesienia) |
| **Galeria pojazdu** | Do liczby zdjęć ustawionej w ustawieniach (domyślnie 50 na pojazd) | Nic dodatkowego |
| **Kokpit** | Karty statystyk, wykres przychodów, ostatnie rezerwacje, nadchodzące operacje, podsumowania statusów i płatności | Nic dodatkowego |
| **Raporty** | Tylko wskaźniki w kokpicie | Ekran **Raporty**: raporty przychodów, rezerwacji i klientów |
| **Eksport** | Lista klientów jako CSV | **Rozszerzony eksport**: rezerwacje, pojazdy i logi jako CSV lub JSON, z filtrami |
| **Adres e-mail** | 14 edytowalnych szablonów (rezerwacja, status, anulowanie, przypomnienie, zwrot środków, powitanie, potwierdzenie płatności offline, pozostała płatność) | Dodatkowe szablony dla własnych modułów Pro (sprzedawcy, ogłoszenia, wypłaty, wiadomości) |
| **Wiadomości** | Formularz kontaktowy i ekran wiadomości kontaktowych | **Wiadomości**: rozmowy klientów z administratorem, także w sekcji Moje konto klienta |
| **Marketplace sprzedawców i wypłaty** | — | Wnioski sprzedawców, panel sprzedawcy, prowizje, wypłaty i raporty sprzedawców |
| **VIP Transfer** | — | Lokalizacje, trasy, wyszukiwanie i rezerwacja transferów (otwiera się przy każdej aktywnej licencji Pro) |
| **Prywatność / RODO** | Eksport i usuwanie danych osobowych w narzędziach prywatności WordPress (rezerwacje, wiadomości kontaktowe, log e-maili, dane konta, log zgłoszeń) oraz tekst przewodnika do polityki prywatności | Karta zgód w Moje konto i wnioski dotyczące danych, eksport i usuwanie wiadomości Pro, danych sprzedawców i rejestrów zgód, czyszczenie danych zgodnie z okresem przechowywania (zobacz [Prywatność i dane osobowe](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Przypomnienie o odnowieniu i problemy z połączeniem (Pro)

- **Przypomnienie o odnowieniu:** W ciągu ostatnich 14 dni przed wygaśnięciem licencji wyświetlany jest komunikat z **datą wygaśnięcia** i przyciskiem **Zarządzaj licencją**, który otwiera stronę licencji. Pojawia się tylko na ekranach MHM Rentiva, na ekranie **Wtyczki** i w kokpicie WordPress, a nie na każdej stronie panelu administracyjnego. **Przypomnij mi za 3 dni** ukrywa go dla Ciebie na trzy dni; przycisk jest dostępny tylko wtedy, gdy zostały co najmniej cztery dni, a w ostatnim dniu przypomnienie wyświetla się zawsze.
- **Problemy z serwerem licencji:** Jeśli nie można połączyć się z serwerem licencji, odpowiada on tymczasowym błędem (HTTP 5xx) lub limitem żądań (HTTP 429) albo odpowiedź nie pochodzi od samego serwera (na przykład strona captive portalu), Pro się nie wyłącza: działa nadal przez maksymalnie **siedem dni** od ostatniego udanego sprawdzenia licencji i wyświetla komunikat **Ostrzeżenie o połączeniu**.
- **Dłużej niż siedem dni:** Jeśli po siedmiu dniach licencji nadal nie można zweryfikować, Pro **wstrzymuje** swoje funkcje i wyświetla komunikat z przyciskiem **Sprawdź teraz**; ekran licencji informuje, że z serwerem nie było połączenia od 7 dni. Aktywacja zostaje zachowana: funkcje wracają samoczynnie przy następnym udanym sprawdzeniu (zaplanowane sprawdzenie odbywa się co sześć godzin; **Sprawdź teraz** sprawdza natychmiast), więc nie musisz aktywować licencji ponownie.
- **Rzeczywiste odrzucenie:** Każde odrzucenie przez serwer licencji (na przykład licencja nieprawidłowa, unieważniona lub nieznana) nadal dezaktywuje Pro.

:::info Zmieniono w Pro 6.5.0
Przypomnienie o odnowieniu podaje datę wygaśnięcia, zawiera link do strony licencji i nie pojawia się już na każdej stronie panelu administracyjnego.
:::

:::info Zmieniono w Pro 6.5.1
Gdy licencji nie można zweryfikować przez ponad siedem dni, Pro wstrzymuje działanie zamiast usuwać aktywację witryny i samo wraca przy następnym udanym sprawdzeniu.
:::

---

### Podsumowanie sekcji
- Lite działa bez licencji i nie ma limitów; klucz licencyjny odblokowuje wyłącznie moduły MHM Rentiva Pro.
- Licencję aktywujesz lub dezaktywujesz w jednym kroku z menu **MHM Rentiva > Licencja**.
- Ważna licencja jest wymagana wszędzie, także w witrynach lokalnych i testowych — od wersji 5.0.0 nie ma środowiska, które odblokowuje Pro bez niej.
- Przed przeniesieniem domeny zawsze zwolnij starą licencję przyciskiem **Wyłącz**.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Prowizje sprzedawców rejestrowane w czasie, gdy licencja wygasła; potwierdzenie dezaktywacji pod tekstem karty przenoszenia. |
| 02.12.2026 | Pro 6.7.1 | Sprawdzanie witryny przy aktywacji odpowiada wyłącznie hashem witryny; stała PING_SECRET nie jest już odczytywana. |
| 01.12.2026 | Pro 6.7.0 | Przeprojektowany ekran licencji: zamaskowany klucz, jedna karta na stan w stałej kolejności, jasny komunikat po okresie karencji offline oraz układ dopasowany do telefonu. |
| 19.11.2026 | Pro 6.5.1 | Opisano wstrzymanie po siedmiu dniach bez zweryfikowanej licencji oraz przywrócenie bez ponownej aktywacji. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Opisano przypomnienie o odnowieniu, siedmiodniowy margines podczas problemów z serwerem licencji oraz podział funkcji Prywatność / RODO między Lite i Pro. |
| 09.11.2026 | 6.3.1 | Korekta: od wersji 5.2.0 Lite nie ma limitów pojazdów, rezerwacji, klientów ani usług dodatkowych. Starą tabelę „Lite (limit) / Pro (bez limitu)” zastąpiono zestawieniem tego, co zawiera Lite, a co dodaje Pro, sprawdzonym z kodem wtyczki. Usunięto „Pełne REST API” i „Powiadomienia e-mail” jako pozycje dostępne tylko w Pro. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.23.0 | Zaktualizowano limity Lite (pojazdy: 3→5, klienci: 3→10, galeria: 3→5). Wydzielono funkcje dostępne tylko w Pro: sprzedawcy i wypłaty, RODO, powiadomienia e-mail. |
| 19.03.2026 | 4.21.2 | Zmodernizowano przewodnik zarządzania licencją, dodając ilustracje i uwagi techniczne. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
