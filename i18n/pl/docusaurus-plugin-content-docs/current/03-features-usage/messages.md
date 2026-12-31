---
id: messages
title: "System wiadomości"
sidebar_position: 12
slug: /features-usage/messages
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Wersje — Lite i Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Wiadomości to rozmowy między twoimi klientami, twoimi sprzedawcami i tobą. Klient pisze z **Moje konto > Wiadomości**, sprzedawca z karty **Wiadomości** w panelu sprzedawcy, a ty czytasz wszystko i odpowiadasz w **MHM Rentiva > Wiadomości**. Liczba przy pozycji menu pokazuje, ile rozmów jest nieprzeczytanych.

:::note Wiadomości z formularza kontaktowego
Wiadomości, które odwiedzający wysyłają przez [formularz kontaktowy](./shortcodes/contact.md) witryny, trafiają na osobną listę: **MHM Rentiva > Wiadomości kontaktowe**. Tam przy wiadomości widać wybraną rezerwację, filtr typu odpowiada typom z formularza, a także działa ochrona formularza przed spamem i filtr **Spam**. Ta strona dotyczy rozmów zalogowanych klientów i sprzedawców.
:::

---

## Kto otrzymuje pytanie klienta {#who-gets-a-customers-question}

Klient nigdy nie wybiera osoby, do której pisze. Decyduje witryna:

- Pytanie o **pojazd sprzedawcy** lub **profil sprzedawcy** trafia do tego sprzedawcy. Nadal widzisz rozmowę i możesz w niej pisać.
- Pytanie o **własny pojazd witryny** oraz **pytanie ogólne** trafiają do ciebie.
- Pytanie o **rezerwację** trafia do sprzedawcy zarezerwowanego pojazdu albo do ciebie, gdy pojazd należy do witryny.

Możesz zamiast tego kierować wszystkie pytania do siebie: otwórz **MHM Rentiva > Wiadomości**, wybierz **Ustawienia wiadomości** i na karcie **Pytania klientów** wybierz **Do administracji witryny**. Zobacz [Ustawienia wiadomości](../02-core-configuration/message-settings.md#customer-questions). Bez marketplace'u sprzedawców wszystkie pytania trafiają do ciebie.

Gdy witryna, która już korzystała z wiadomości, zostanie zaktualizowana, jednorazowe powiadomienie poinformuje cię, że pytania klientów trafiają teraz do sprzedawcy; **Skonfiguruj** otwiera ustawienie, a **Odrzuć** zamyka powiadomienie.

---

## Ekran Wiadomości

U góry trzy liczby pokazują **Oczekujące na odpowiedź**, **Nieprzeczytane** i **Łączna liczba rozmów**. Pod nimi listę można zawęzić na dwa sposoby.

**Skrzynki** (widoczne, gdy marketplace sprzedawców jest włączony) porządkują rozmowy według tego, z kim są prowadzone:

| Skrzynka | Co zawiera |
| :--- | :--- |
| **Wszystko** | Wszystkie rozmowy. |
| **Własne pojazdy** | Pytania o twoje własne pojazdy i rezerwacje. |
| **Pytania ogólne** | Pytania, które nie dotyczą pojazdu. |
| **Rozmowy ze sprzedawcami** | Rozmowy między klientem a sprzedawcą. |
| **Zgłoszone** | Rozmowy, które klient lub sprzedawca zgłosił tobie. |
| **24 godziny bez odpowiedzi** | Rozmowy ze sprzedawcami, na które nikt nie odpowiedział przez 24 godziny. |

Wiersz nad listą informuje, dokąd obecnie trafiają pytania klientów, wraz z odnośnikiem **Zmień** prowadzącym do ustawienia.

**Karty statusu** (**Wszystko**, **Oczekuje**, **Odpowiedziano**, **Zamknięty**) dodatkowo zawężają listę, a pole wyszukiwania oraz filtry kategorii i priorytetu działają na obu tych poziomach. Kolumny to **Temat**, **Klient**, kolumna zależna od skrzynki (do kogo trafiła rozmowa, pojazd, rezerwacja, kategoria lub sprzedawca), **Status**, **Priorytet** i **Ostatnia aktywność**. Zaznacz kilka wierszy, aby jednocześnie zmienić ich status lub przenieść je do kosza za pomocą **Działania zbiorcze**.

Na ekranie o szerokości 782 px lub mniejszej każdy wiersz staje się kartą.

---

## Czytanie rozmowy i odpowiadanie

Otwórz rozmowę, aby zobaczyć cały wątek, dane klienta i powiązaną rezerwację. Na dole piszesz odpowiedź; **Odpowiedz i zamknij** wysyła odpowiedź i zamyka rozmowę w jednym kroku. W kolumnie bocznej możesz zmienić **Status**, **Priorytet** i **Kategoria**; zmiany są zapisywane od razu. Zamkniętą rozmowę można ponownie otworzyć przyciskiem **Otwórz rozmowę ponownie**.

To, co napiszesz w rozmowie ze sprzedawcą, widzą obie strony.

### O rozmowie ze sprzedawcą

Rozmowa między klientem a sprzedawcą ma pole **O tej rozmowie**, które wskazuje klienta, sprzedawcę, pojazd i rezerwację.

- **Dane kontaktowe są ukryte.** Dopóki klient nie ma u tego sprzedawcy potwierdzonej, trwającej lub zakończonej rezerwacji, numery telefonów, adresy e-mail i odnośniki są usuwane z ich wiadomości dla drugiej strony. Ty zawsze widzisz oryginał: **Pokaż ukryte** wyróżnia to, co zostało usunięte, a temat jest wyświetlany tak, jak został napisany.
- **Zgłoszenia.** Każda ze stron może zgłosić ci rozmowę. Pole pokazuje, co zgłosiła każda ze stron; **Zamknij zgłoszenie** oznacza, że zgłoszenie zostało przez ciebie sprawdzone. Sama rozmowa pozostaje bez zmian.

### Ostrzeganie sprzedawcy

Jeśli sprzedawca łamie zasady w rozmowie, wybierz **Ostrzeż sprzedawcę** w tym samym polu. Okno dialogowe prosi o podanie **Powód** (odciąganie klienta od witryny, udostępnianie danych kontaktowych, niegrzeczny lub lekceważący język, wprowadzające w błąd informacje lub inny) oraz **Notatka dla sprzedawcy** o długości do 500 znaków, a także pokazuje, ile ostrzeżeń sprzedawca już ma i przy której liczbie sugerowane jest zawieszenie sprzedawcy. W tym samym kroku możesz zamknąć zgłoszenie klienta. Ostrzeżenie widzi tylko sprzedawca, w panelu sprzedawcy i w wiadomości e-mail; klient go nie widzi. Przycisk jest nieaktywny dla sprzedawcy, który nie jest aktywny.

Ostrzeżenia, ocena zaufania i zawieszanie sprzedawcy są opisane w [Zarządzanie sprzedawcami](../05-vendor/vendor-management.md).

---

## Przypomnienie po 24 godzinach

Gdy wiadomość klienta do sprzedawcy pozostaje bez odpowiedzi przez 24 godziny, witryna wysyła jedną wiadomość e-mail w sprawie tej rozmowy do sprzedawcy (jeśli nadal można do niego pisać) i jedną do ciebie. Oczekiwanie kończy się po dowolnej odpowiedzi, także twojej, lub po zamknięciu rozmowy. Te same rozmowy wypełniają skrzynkę **24 godziny bez odpowiedzi**.

---

## Rozmowy dotyczące rezerwacji a ustawiony okres przechowywania {#retention}

Od MHM Rentiva Pro 6.8.0 (wymaga MHM Rentiva 6.6.0 lub nowszej). Jeśli ustawisz okres przechowywania dokumentów rezerwacji (zobacz [Ustawienia rezerwacji](../02-core-configuration/booking-settings.md) i [Dokumenty wynajmu](./rental-documents.md)), rezerwacja przechowywana przez ten okres zachowuje również swoje rozmowy. Rozmowa jest uznawana za powiązaną z rezerwacją, gdy jej pierwsza wiadomość lub którakolwiek odpowiedź dotyczy tej rezerwacji.

- **Usuwanie danych osobowych.** Rozmowa nie jest usuwana. Wynik usuwania zawiera komunikat "N wątków wiadomości jest przechowywanych do końca okresu przechowywania ich rezerwacji." Nie jest to błąd, więc nie trzeba niczego ponawiać za kwadrans. Gdy okres się zakończy lub administrator zdejmie blokadę z rezerwacji, nowe żądanie usunięcia usunie rozmowę.
- **Jeśli nie można sprawdzić rezerwacji** (na przykład rezerwacji nie udało się w danym momencie odczytać), rozmowa również nie jest usuwana, a wynik podaje powód "nie można było sprawdzić jego rezerwacji". Uruchom usuwanie ponownie później.
- **Automatyczne opróżnianie kosza w WordPressie.** Rozmowa (lub jedna z jej odpowiedzi) znajdująca się w koszu pozostaje w nim, dopóki jej rezerwacja jest przechowywana, zamiast zostać usunięta po 30 dniach. Zostaje usunięta, gdy okres się zakończy lub blokada zostanie zdjęta.
- **Usuń trwale.** Ręczne usunięcie rozmowy za pomocą **Usuń trwale** jest działaniem celowym i nie jest blokowane.
- **W starszej wersji MHM Rentiva** (przed 6.6.0) nie ma blokady przechowywania, więc rozmowy są usuwane jak dotychczas.

---

## Co widzą klienci i sprzedawcy

- **Klienci:** **Moje konto > Wiadomości** pokazuje listę rozmów i otwartą rozmowę obok siebie (na telefonie pojedynczo), przycisk **Nowa wiadomość** oraz filtry **Wszystko**, **Sprzedawcy** i **Administracja witryny**. W rozmowie klient może odpowiedzieć, użyć opcji **Zgłoś administracji witryny** i zamknąć rozmowę. Zobacz [Wiadomości na koncie](./shortcodes/messages.md).
- **Sprzedawcy:** panel sprzedawcy ma kartę **Wiadomości** z filtrami **Oczekuje na odpowiedź**, **Wszystko** i **Administracja witryny** oraz przycisk **Napisz do administracji witryny**. Po co najmniej trzech odpowiedziach pokazuje, jak szybko sprzedawca zwykle odpowiada.
- **Zapytaj o ten pojazd:** pod polem rezerwacji na stronie pojazdu wiersz informuje, kto odpowiada (nazwa sprzedawcy, ocena i zwykły czas odpowiedzi albo "Odpowiada administracja witryny"), a **Zapytaj o ten pojazd** otwiera formularz pytania w Moim koncie. Niezalogowany odwiedzający jest proszony o zalogowanie się i wraca do formularza. Jeśli klient ma już otwartą rozmowę o tym pojeździe, otwiera się ona zamiast nowego formularza.

### Limity

| Reguła | Wartość |
| :--- | :--- |
| Nowe rozmowy na klienta | 5 na godzinę |
| Wiadomości na klienta (łącznie z odpowiedziami) | 30 na godzinę |
| Długość wiadomości | 2000 znaków |
| Długość zgłoszenia | 500 znaków |

Drugie pytanie o ten sam pojazd lub tę samą rezerwację dołącza do otwartej rozmowy. Odpowiedzi sprzedawcy nie są wliczane do limitu.

---

## Wiadomości e-mail

- Nowa wiadomość w rozmowie jest wysyłana e-mailem do drugiej strony, sprzedawcy lub klienta. Wysyłana jest jedna wiadomość e-mail, dopóki ta strona nie przeczyta rozmowy lub nie minie doba. Wiadomość e-mail zawiera treść, ale bez adresu, a odpowiedź pisze się w witrynie, a nie przez odpowiedź na e-mail.
- Zgłoszenie trafia do ciebie za każdym razem.
- Przypomnienie po 24 godzinach trafia do sprzedawcy i do ciebie.

Treść tych wiadomości e-mail możesz edytować w **MHM Rentiva > Ustawienia > Szablony powiadomień**; zobacz [Szablony powiadomień](../02-core-configuration/notification-templates.md).

---

### Podsumowanie sekcji
- Klienci i sprzedawcy piszą z Mojego konta i panelu sprzedawcy; ty czytasz wszystko w **MHM Rentiva > Wiadomości**.
- Wybierz, dokąd trafiają pytania klientów, w **Ustawienia wiadomości > Pytania klientów**.
- Dane kontaktowe pozostają ukryte do potwierdzenia rezerwacji; z poziomu rozmowy możesz ostrzec sprzedawcę.
- Klient może otworzyć 5 nowych rozmów i wysłać 30 wiadomości na godzinę.
- Rozmowa dotycząca rezerwacji przechowywanej przez ustawiony okres przechowywania jest przechowywana razem z nią, także przy usuwaniu danych osobowych i w koszu (Pro 6.8.0).

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Rozmowy dotyczące rezerwacji przechowywanej przez ustawiony okres przechowywania są zachowywane przy usuwaniu danych osobowych i automatycznym opróżnianiu kosza. |
| 01.12.2026 | Pro 6.7.0 | Ekrany wiadomości dla klientów i sprzedawców, sześć skrzynek administratora, kierowanie pytań, zgłoszenia, ostrzeżenia, limity i przypomnienie po 24 godzinach. |
| 11.05.2026 | 4.48.0 | Mobilny układ kart dla tabeli wiadomości (≤782px). |
| 11.05.2026 | 4.40.0 | Pełna migracja ekranu Wiadomości do React SPA. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 19.03.2026 | 4.21.2 | Dokumentacja wiadomości zaktualizowana o przepływ odpowiedzi i powiązanie z rezerwacją na podstawie rzeczywistego interfejsu. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
