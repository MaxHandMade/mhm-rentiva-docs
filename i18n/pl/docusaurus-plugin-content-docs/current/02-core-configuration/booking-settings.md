---
id: booking-settings
title: "Zarządzanie rezerwacjami (ustawienia)"
sidebar_label: "Zarządzanie rezerwacjami"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Karta Zarządzanie rezerwacjami to miejsce, w którym konfigurujesz zasady czasowe procesu wynajmu, mechanizmy automatycznego anulowania oraz preferencje powiadomień e-mail. Otwórz ją, przechodząc do **MHM Rentiva > Ustawienia > Zarządzanie rezerwacjami**.

---

## 📋 Podstawowe ustawienia rezerwacji

- **Domyślna liczba dni wynajmu:** Domyślny czas wynajmu wstępnie wybrany w formularzu rezerwacji na stronie, zanim zostanie wybrana data (np. 1 dzień). Pasek wyszukiwania również otwiera się z tą wartością (nigdy poniżej minimalnego okresu wynajmu); wcześniej otwierał się ze stałą wartością 3 dni. Karta rezerwacji na stronie pojazdu działa tak samo. Wartość mieści się w zakresie od minimalnej do maksymalnej liczby dni wynajmu.

---

## ⏳ Ustawienia zarządzania czasem

Tutaj zarządzasz cyklem życia rezerwacji oraz czasami wyprzedzenia operacyjnego.

- **Termin anulowania (godziny):** Określa, na ile godzin przed rozpoczęciem rezerwacji klient zachowuje prawo do jej anulowania (np. 24 godziny).
- **Termin płatności (minuty):** Czas na dokończenie płatności po utworzeniu rezerwacji, liczony od chwili jej złożenia. Co najmniej 5 minut. Aby rezerwacje nie były anulowane z powodu spóźnionej płatności, wyłącz **Włącz automatyczne anulowanie** zamiast wpisywać liczbę.
- **Czas na płatność przelewem bankowym (minuty):** Czas, jaki klient płacący przelewem bankowym ma na potwierdzenie płatności (od 5 do 10080 minut). Jeśli zostawisz to pole puste, obowiązuje termin płatności. W tym czasie pojazd jest zablokowany, a rezerwacja zostaje automatycznie anulowana, jeśli płatność nie zostanie potwierdzona (gdy automatyczne anulowanie jest włączone). Jeśli potwierdzasz przelewy w godzinach pracy, wydłuż ten czas (na przykład 1440 = 24 godziny), w przeciwnym razie płatności, które wpłyną w nocy, zostaną anulowane; dłuższe okno oznacza jednak również, że ktoś, kto nie zapłaci, może dłużej blokować pojazd. Od wersji 6.6.0. Zobacz [Płatności](./payments.md).
    - Od wersji 6.10.0 **pierwsza instalacja** zaczyna z wartością 1440 minut (24 godziny). Witryna, która już korzysta z MHM Rentiva, zachowuje swoją wartość; dopóki jest ona krótsza niż doba, kokpit pyta o to jeden raz, z przyciskami **Daj przelewom 24 godziny** i **Pozostaw … minut**.
    - Gdy odbiór następuje wcześniej, czas kończy się w chwili odbioru.
- **Włącz automatyczne anulowanie:** Automatycznie zmienia status rezerwacji, których czas na płatność upłynął, na „Anulowane”. Gdy ta opcja jest włączona, klient płacący przelewem bankowym widzi na stronie z podziękowaniem oraz na końcu e-maila z rezerwacją termin, do którego musi wysłać przelew (czas rezerwacji plus **Termin płatności (minuty)**). Zobacz [Płatności](./payments.md).
- **Płatność pozostałej kwoty:** Sposób pobrania reszty należności za rezerwację z zaliczką. **Przy odbiorze** (domyślnie) działa tak jak dotychczas. **Online, przed końcem okresu bezpłatnego anulowania** wymaga od klienta zapłaty reszty przez link do płatności przed końcem okresu bezpłatnego anulowania; rezerwacja, która w tym terminie nadal nie jest opłacona, zostaje anulowana, a zaliczka nie jest zwracana. Zapisanie ustawienia z wartością Online wyświetla komunikat wyjaśniający, co się zmienia. Istniejące rezerwacje zachowują warunki, na jakich zostały złożone. Zobacz [Pozostała płatność](./payments.md#remaining-payment).
- **Czas buforowy (minuty):** Przerwa na „przygotowanie i sprzątanie” wstawiana między dwie rezerwacje. W tym czasie pojazd jest widoczny w kalendarzu jako zajęty.

---

![Settings > Booking Management tab](/img/docs/screens/settings-booking.webp)

*Ustawienia > karta Zarządzanie rezerwacjami, terminy oraz pole Pozostała płatność ustawione na Online*

---

## 🔔 Ustawienia powiadomień

Steruje automatycznymi powiadomieniami e-mail wysyłanymi na kluczowych etapach procesu.

- **Wysyłaj e-maile z potwierdzeniem:** Wysyła klientowi automatyczne powiadomienie po potwierdzeniu rezerwacji.
- **Wysyłaj e-maile z przypomnieniem:** Wysyła klientowi e-mail z przypomnieniem przed rozpoczęciem rezerwacji.
- **Powiadomienia administratora:** Wysyła administratorowi witryny powiadomienie e-mail po utworzeniu nowej rezerwacji.
- **Wysyłaj e-mail o automatycznym anulowaniu:** Powiadamia klienta, gdy rezerwacja zostanie automatycznie anulowana z powodu przekroczenia czasu na płatność.

Cztery e-maile procesu pozostałej płatności online mają własne przełączniki **Włączono** na stronie [Szablony powiadomień](./notification-templates.md).

---

## 📜 Umowa wynajmu

Umowa, którą klient czyta i akceptuje w formularzu rezerwacji przed dokonaniem rezerwacji.

- **Wymagaj umowy wynajmu:** Gdy ta opcja jest włączona, klienci muszą zaakceptować umowę przed dokonaniem rezerwacji. Czas akceptacji oraz wersja zaakceptowanego tekstu są zapisywane razem z rezerwacją. Domyślnie wyłączona, dzięki czemu po aktualizacji formularz rezerwacji na witrynie pozostaje bez zmian.
- **Treść umowy:** Pozostaw puste, aby użyć wbudowanego szablonu (siedem sekcji, przetłumaczony dla witryn w języku tureckim). Szablon jest punktem wyjścia, a nie poradą prawną: przejrzyj go i dostosuj do swojej działalności oraz lokalnych przepisów. Formatowanie: `# Heading`, `**bold**`, `- list item`, linia `---`.

Co się dzieje, gdy opcja jest włączona:

- Formularz rezerwacji wyświetla pod usługami dodatkowymi przewijane pole **Umowa wynajmu** z polem wyboru „Przeczytałem/am i akceptuję umowę wynajmu.”. Rezerwacja bez zaznaczenia tego pola zostaje odrzucona, zarówno w przeglądarce, jak i na serwerze. Zobacz [Formularz rezerwacji](../03-features-usage/shortcodes/booking-form.md).
- Jeśli zmienisz treść, klient, którego strona była otwarta lub zapisana w pamięci podręcznej przed zmianą, zostanie poproszony o przeładowanie strony i zapoznanie się z nową treścią.
- Na ekranie edycji rezerwacji pole **Konto klienta** wyświetla „Umowa wynajmu: Zaakceptowana” wraz z datą i wersją. Rezerwacja wprowadzona przez ciebie ręcznie wyświetla „Brak akceptacji (rezerwacja utworzona przez administratora)”.
- Akceptacja jest uwzględniana w eksporcie danych osobowych (jako „Zaakceptowano umowę wynajmu”).
- Umowa nie jest wyświetlana przy rezerwacjach transferu.
- Od wersji 6.6.0 tekst zaakceptowany przez klienta jest zapieczętowywany jako dokument w chwili złożenia rezerwacji, dzięki czemu możesz później przekazać najemcy jego dokładną kopię. Jeśli zapieczętowanie się nie powiedzie, rezerwacja i jej płatność i tak zostaną zrealizowane, a pole **Dokumenty** rezerwacji udostępni przycisk umożliwiający późniejsze zapieczętowanie. Zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md).

---

## 🧾 Informacja o przedpłacie {#-prepayment-notice}

![Settings > Booking Management: Prepayment notice](/img/docs/screens/settings-prepayment-notice.webp)

Informuje klienta, zanim złoży rezerwację, o kwocie, którą zgadza się zapłacić z góry. Każde potwierdzenie jest zapisywane razem z rezerwacją. Domyślnie wyłączona, dzięki czemu po aktualizacji proces zamówienia na witrynie pozostaje bez zmian. Od wersji 6.6.0.

- **Pokazuj informację o przedpłacie:** Wyświetla informację nad przyciskiem potwierdzającym rezerwację na stronie zamówienia oraz na stronie płatności, gdy rezerwacja jest opłacana później. Nie jest wyświetlana przy płatności pozostałej kwoty.
- **Sposób potwierdzenia:** **Wyświetlana jako tekst** (klient tylko ją czyta) lub **Klient zaznacza pole wyboru** (rezerwacji nie można złożyć, dopóki pole nie zostanie zaznaczone).
- **Treść informacji:** Pozostaw puste, aby użyć domyślnego zdania. `{prepayment_amount}` jest zastępowane kwotą należną w chwili złożenia rezerwacji (zaliczką, jeśli pobierana jest zaliczka).

Każde wyświetlenie jest zapisywane razem z rezerwacją: gdzie zostało wyświetlone, treść, kwota, potwierdzenie oraz to, czy strona rzeczywiście wyświetliła informację. Jeśli twój motyw usuwa informację ze strony zamówienia lub płatności, w zapisie widnieje „niezweryfikowane”. Zobacz [Płatności](./payments.md) oraz pole **Dokumenty** w rezerwacji w sekcji [Dokumenty wynajmu](../03-features-usage/rental-documents.md).

---

## 🏢 Dane firmy i rejestr rezerwacji

![Ustawienia > Zarządzanie rezerwacjami: dane firmy i dokumentacja rezerwacji](/img/docs/screens/settings-business-details.webp)

Firma wynajmująca w postaci, w jakiej wskazują ją dokumenty rezerwacji, oraz okres przechowywania tych dokumentów. Od wersji 6.6.0. Wszystkie te ustawienia są początkowo puste lub wyłączone, więc aktualizacja niczego nie zmienia, dopóki ich nie uzupełnisz.

- **Nazwa prawna firmy:** Zarejestrowana nazwa firmy, która wynajmuje pojazdy.
- **Adres firmy:** Dozwolonych jest kilka wierszy.
- **Numer podatkowy**, **Numer w rejestrze handlowym**, **Telefon firmy**, **E-mail firmy**.
- **Kontakt w razie awarii lub wypadku:** Z kim najemca ma się skontaktować po awarii lub wypadku, na przykład numer telefonu dostępny o każdej porze.
- **Przechowuj dokumenty rezerwacji (lata):** Od 0 do 10. Wartość domyślna, **0**, wyłącza blokadę przechowywania. Przy wartości powyżej 0 rezerwacji, która zawiera dokumenty, nie można usunąć ani zanonimizować przez podaną liczbę lat. Zmniejszenie tej liczby nie skraca terminu już ustawionego dla istniejących dokumentów. Działanie blokady oraz sposób jej zdjęcia przez administratora opisano w sekcji [Dokumenty wynajmu](../03-features-usage/rental-documents.md).
- **Profil kraju:** Pojawia się tylko wtedy, gdy wtyczka zarejestruje profil. Dodaje pola dokumentów właściwe dla danego kraju i wyświetla sugerowane ustawienia; nic się nie zmienia, dopóki ich nie zastosujesz. Jeśli wtyczka wybranego profilu zostanie wyłączona, wybór pozostaje i wyświetla się jako „(wtyczka nieaktywna)”.

---

## 💡 Uwagi techniczne

:::important Zależność od crona
Funkcje „Automatyczne anulowanie” i „E-maile z przypomnieniem” wymagają aktywnego systemu WordPress Cron. Możesz monitorować te zadania na karcie **Ustawienia > Monitor zadań cron**.
:::

---

### Podsumowanie sekcji
- Używaj **Zarządzania czasem**, aby jasno określić zasady płatności i anulowania.
- Używaj **Czasu buforowego**, aby zapewnić czas na przygotowanie operacyjne.
- Używaj **Automatycznych powiadomień**, aby zautomatyzować komunikację między klientami a administratorami.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Przelewy bankowe mają 24 godziny przy pierwszej instalacji; czas kończy się najpóźniej w chwili odbioru. |
| 14.12.2026 | 6.6.0 | Dodano informację o przedpłacie, dane firmy i rejestr rezerwacji (z okresem przechowywania) oraz okno płatności przelewem bankowym; zaakceptowana umowa jest zapieczętowywana; termin płatności nie przyjmuje już wartości 0. |
| 03.12.2026 | 6.5.2 | Domyślna liczba dni wynajmu mieści się w zakresie od minimum do maksimum; klienci płacący przelewem bankowym widzą termin płatności, gdy automatyczne anulowanie jest włączone. |
| 02.12.2026 | 6.5.1 | Domyślna liczba dni wynajmu ustawia również pasek wyszukiwania i kartę rezerwacji na stronie pojazdu. |
| 01.12.2026 | 6.5.0 | Dodano ustawienie pozostałej płatności. |
| 18.11.2026 | 6.4.0 | Dodano sekcję Umowa wynajmu. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano dokumentację Zarządzania rezerwacjami na podstawie zrzutu ekranu panelu i analizy kodu. |
