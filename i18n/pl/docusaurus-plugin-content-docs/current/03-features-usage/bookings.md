---
id: bookings
title: "Zarządzanie rezerwacjami"
sidebar_label: "Rezerwacje"
sidebar_position: 6
slug: /features-usage/bookings
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Rezerwacje to operacyjne i finansowe serce systemu MHM Rentiva. Użyj **MHM Rentiva > Rezerwacje**, aby monitorować cały ruch rezerwacji, tworzyć nowe rekordy i zarządzać przepływami finansowymi.

Informacje o stronach koszyka i zamówienia, które widzi klient (etykiety „Zapłać teraz” i zaliczki, konta gości, powody, dla których nieopłaconego zamówienia nie można opłacić), znajdziesz w sekcji [Płatności](../02-core-configuration/payments.md).

---

## 📊 Lista rezerwacji i filtry

U góry strony cztery karty pokazują bieżący stan twojej floty:
- **Łączna liczba rezerwacji:** Każda rezerwacja, która nie znajduje się w koszu, wraz z liczbą rezerwacji utworzonych w tym miesiącu.
- **Oczekuje:** Rezerwacje wciąż oczekujące na zatwierdzenie lub płatność, wraz z liczbą rezerwacji utworzonych w tym tygodniu.
- **Zrealizowano:** Zakończone wynajmy, wraz z ich liczbą w tym miesiącu.
- **Wartość rezerwacji w tym miesiącu:** Zarezerwowana cena (nie pobrana gotówka) potwierdzonych, trwających i zrealizowanych rezerwacji utworzonych w tym miesiącu oraz zmiana w porównaniu z poprzednim miesiącem.

Pod kartami rząd przycisków statusu filtruje listę: **Wszystko**, **Oczekuje**, **Potwierdzone**, **W trakcie**, **Zrealizowano** i **Anulowane** są widoczne zawsze, każdy z liczbą rezerwacji. Inne statusy (na przykład Zwrócono środki) pojawiają się tylko wtedy, gdy ma je co najmniej jedna rezerwacja.

Obok przycisków listy rozwijane **Wszystkie płatności** i **Wszystkie metody płatności** oraz pola **Identyfikator rezerwacji** i **Numer rejestracyjny** pozwalają dodatkowo zawęzić listę.
- Filtr płatności oferuje te same statusy, które pokazuje kolumna **Płatność**: Nieopłacone, Oczekuje, Zapłacono, Częściowo opłacone, Częściowo zwrócono środki, Zwrócono środki, Anulowane i tak dalej. Na liście są tylko statusy, które ma co najmniej jedna rezerwacja.
- **Zapłacono** nie zwraca rezerwacji z zaliczką, w których wciąż pozostaje kwota do zapłaty; są one w **Częściowo opłacone**.
- Filtr płatności zawęża listę razem z przyciskiem statusu i działa także w widoku kosza.

**Kolumny listy:** Klient, Identyfikator rezerwacji, Pojazd, Daty, Suma, Kwota zaliczki, Pozostała kwota, Płatność, Status i Rodzaj rezerwacji. Mała litera **M** obok rodzaju oznacza rezerwację wprowadzoną ręcznie. Kolumna **Płatność** podaje też rzeczywistą metodę płatności zamówienia, na przykład twoją bramkę przelewu bankowego (od wersji 6.6.0). W kolumnie Płatność etykieta pokazuje Nieopłacone lub Oczekuje (żółta), Zapłacono (zielona), Częściowo opłacone (niebieska) albo Zwrócono środki / Niepowodzenie / Anulowane (czerwona). Kolumny **Identyfikator rezerwacji**, **Rodzaj rezerwacji** i **Kwota zaliczki** są domyślnie ukryte; włącz je w **Opcjach ekranu** u góry strony. **Pozostała kwota** anulowanej rezerwacji lub rezerwacji ze zwrotem środków jest przekreślona.

W wierszu rezerwacji o statusie **Oczekuje** znajduje się odnośnik **Zatwierdź**, który potwierdza ją bez otwierania rezerwacji.

Gdy ustawiony jest okres przechowywania, działania zbiorcze **Przenieś do kosza**, **Usuń trwale** i **Opróżnij kosz** pomijają przechowywane rezerwacje, a lista informuje, ile ich zachowano i od kiedy najwcześniej można je usunąć (zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md)).

(Pro) Gdy twoja licencja obejmuje eksport, administratorzy widzą też przycisk **Eksport** na pasku narzędzi listy. Otwiera on ekran Eksport. Redaktorzy oraz witryny bez funkcji eksportu go nie widzą.

### Widok kalendarza

Przełącznik **Lista** / **Kalendarz** nad tabelą pokazuje te same rezerwacje jako kalendarz floty: jeden wiersz na pojazd, jedna kolumna na dzień wybranego miesiąca. Strzałkami miesięcy przechodź między miesiącami; przyciski statusu i filtry działają również w kalendarzu. Pojazdy są uporządkowane według najbliższego nadchodzącego odbioru (rezerwacje oczekujące lub potwierdzone, łącznie z transferami), od najwcześniejszego, na wszystkich stronach; pojazdy bez nadchodzących rezerwacji są wyświetlane dalej, według nazwy.

**Kolory komórek (legenda):**
- <span style={{color: '#f0c33c'}}>●</span> **Oczekuje**
- <span style={{color: '#2f80c4'}}>●</span> **Potwierdzone**
- <span style={{color: '#37a24a'}}>●</span> **W trakcie**
- <span style={{color: '#b8bbc0'}}>●</span> **Zrealizowano** (jasnoszary)
- Czerwone ukośne paski: **Dzień zablokowany** (dzień zamknięty na ekranie edycji pojazdu)
- Biały: **Dostępny**

Anulowane rezerwacje i rezerwacje ze zwrotem środków nie zajmują pojazdu, więc nie są zaznaczane. Jeśli wybierzesz w kalendarzu przycisk **Anulowane**, strona poprosi cię o przełączenie na widok listy.

Kliknij zaznaczoną komórkę, aby otworzyć podsumowanie z klientem, pojazdem, numerem rejestracyjnym, godzinami odbioru i zwrotu pojazdu, łączną ceną oraz przyciskiem **Edytuj rezerwację**. Gdy na ten sam dzień przypada kilka rezerwacji, wyświetlane są wszystkie.

![Rezerwacje > Widok kalendarza, miesięczny kalendarz obłożenia](/img/docs/screens/bookings-calendar.webp)

![Podsumowanie rezerwacji otwarte z zarezerwowanego dnia: klient, pojazd, odbiór i zwrot pojazdu z godzinami, suma i data utworzenia](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Nowa rezerwacja

Użyj **Utwórz rezerwację**, aby wprowadzić prośby otrzymane telefonicznie lub osobiście. Nagłówek strony brzmi „← Rezerwacje · Nowy rekord · dodane przez administratora”. Formularz ma następujące sekcje:

1.  **Pojazd i klient:** Wybierz pojazd, a następnie istniejącego klienta albo wybierz **+ Utwórz klienta** i wpisz imię, nazwisko, adres e-mail i telefon.
2.  **Daty i czas trwania:** Data i godzina odbioru oraz zwrotu pojazdu. Zwrot musi nastąpić po odbiorze.
3.  **Usługi dodatkowe:** Zaznacz usługi dodatkowe, o które prosił klient, i ustaw ich liczbę. Usługa wyceniana za dzień jest pokazywana pomnożona przez liczbę dni wynajmu.
4.  **Płatność i notatki:** Wybierz **Rodzaj płatności** (**Pełna płatność** lub **Zaliczka**; domyślnie wybrana jest Zaliczka), **Metodę płatności** (domyślnie **Offline** lub **Online**), **Status** (**Oczekuje** lub **Potwierdzone**; domyślnie Potwierdzone) i ewentualne notatki. Przy **Online** pojawia się informacja, że odnośnik do płatności jest wysyłany osobno.

Kliknij **Oblicz cenę**. Panel ceny pokazuje sumę za pojazd, usługi dodatkowe i łączną kwotę; przy zaliczce pokazuje też wiersze **Zaliczka** i **Pozostała kwota**. Następnie kliknij **Utwórz rezerwację**. Nie ma pola liczby gości.

**Kraj i województwo nowego klienta.** Karta nowego klienta ma opcjonalne pola **Kraj** i województwo. Lista krajów pochodzi z WooCommerce (kraje, do których sprzedaje twój sklep, z domyślnie wybranym krajem sklepu). Dla kraju z listą regionów wybierasz z niej; dla kraju bez takiej listy wpisujesz region; dla kraju, który nie używa regionów lub którego formularz zamówienia ukrywa to pole (na przykład Cypr, Bośnia i Hercegowina, Botswana), pole nie jest wyświetlane. Wartości są zapisywane jako kraj i województwo rozliczeniowe klienta w WooCommerce.

**Konto klienta.** Gdy tworzysz tutaj nowego klienta, otrzymuje on e-mail z prośbą o ustawienie własnego hasła, o czym informuje komunikat o powodzeniu.

### Rezerwacje opłacane poza witryną

Rezerwacja wprowadzona ręcznie z metodą płatności **Offline** (gotówka lub karta przy odbiorze, przelew, który sprawdzasz samodzielnie) nie ma terminu płatności. Nie jest anulowana automatycznie, gdy upłynie czas na płatność lub minie dzień odbioru, a klient nie otrzymuje e-maila „termin płatności upłynął”. Rezerwacja wprowadzona ręcznie z metodą **Online** oraz każda rezerwacja złożona w witrynie zachowuje swój termin płatności (**Termin płatności (minuty)** w **Ustawienia › Rezerwacja**, używany razem z **Włącz automatyczne anulowanie**).

:::info Zmiana w wersji 6.4.0
Rezerwacje offline wprowadzone ręcznie były wcześniej anulowane przez automatyczne czyszczenie. Po aktualizacji starsze rezerwacje anulowane w ten sposób ponownie blokują swój pojazd. Jeśli w międzyczasie inny klient zajął te daty, rezerwacja pozostaje bez zmian, a w **Dzienniku zdarzeń** pojawia się ostrzeżenie z odnośnikiem do tej rezerwacji.
:::

### Limity dni wynajmu i panel ceny {#rental-day-limits}

Od wersji 6.7.0 minimalna i maksymalna liczba dni wynajmu (**Ustawienia › Zarządzanie pojazdami**, a w MHM Rentiva Pro także **Minimalna liczba dni** okresu w [kalendarzu cen](./pricing-calendar.md)) dotyczy również rezerwacji wprowadzanych przez personel:

- **Oblicz cenę** wyświetla ostrzeżenie, gdy daty wykraczają poza limity, a **Utwórz rezerwację** zostaje odrzucone.
- Jeśli uzgodniłeś to z klientem, zaznacz **Zapisz z pominięciem zasad wynajmu** pod datami i zapisz ponownie. Historia rezerwacji odnotowuje, kto ją zapisał i która zasada nie została spełniona.
- W istniejącej rezerwacji ta sama kontrola jest wykonywana, gdy zmieniasz pojazd, daty lub godziny. Aktualizacja zmieniająca tylko notatkę lub status nie jest objęta kontrolą.

Panel ceny pokazuje wiersz **Różnica dni**, gdy sezon, okres specjalny lub mnożnik dnia tygodnia zmienia cenę dzienną. Zastępuje on dawny wiersz weekendowy.

---

## 📝 Edycja rezerwacji (układ ekranu)

Otwórz rezerwację z listy, aby ją edytować. Nagłówek brzmi „← Rezerwacje · Dane klienta, pojazdu i płatności”. Domyślny układ wygląda następująco:

**Prawa kolumna**
- **Status rezerwacji:** krótkie podsumowanie (pojazd, dni, suma), przycisk **Anuluj rezerwację** z informacją „Anulowanie rozpoczyna zwrot zapłaconej kwoty i wysyła klientowi powiadomienie.” oraz standardowe przyciski **Aktualizuj** i **Przenieś do kosza**. W przypadku zamówienia, które zawiera także inne rezerwacje lub produkty, zwracana jest tylko część przypadająca na tę rezerwację (zobacz [poniżej](#shared-orders)).
- **Konto klienta:** imię i nazwisko klienta, adres e-mail, odnośnik **Zobacz profil klienta** i wiersz **Kraj / województwo** (kraj i województwo rozliczeniowe klienta w WooCommerce). Jeśli żadne konto nie jest powiązane, a rezerwacja ma adres e-mail, **Utwórz konto klienta** tworzy konto, a klient otrzymuje e-mail z prośbą o ustawienie hasła. Pole pokazuje też wiersz **Umowa wynajmu**: **Zaakceptowano** z datą i wersją tekstu albo „Brak akceptacji (rezerwacja utworzona przez administratora)” w przypadku rezerwacji wprowadzonej ręcznie.
- **Potwierdzenie płatności:** wyświetlane tylko wtedy, gdy klient przesłał potwierdzenie przelewu bankowego. Zobacz [Potwierdzenie od klienta](#customer-receipt).
- **Zwrot środków:** stan zwrotu środków i działania związane ze zwrotem. Zobacz [Anulowanie i zwrot środków](#cancellation-and-refund).
- **Wyślij e-mail do klienta:** zobacz [Wyślij e-mail do klienta](#send-email-to-customer).

**Lewa kolumna**
- **Edytuj szczegóły rezerwacji:** numer i rodzaj rezerwacji, pojazd, data i godzina odbioru oraz zwrotu pojazdu, status, usługi dodatkowe z liczbą sztuk i specjalne notatki. Nie ma pola liczby gości (już zapisana wartość zostaje zachowana).
- **Zarządzanie płatnościami:** kwoty, status płatności, terminy, historia płatności, historia rezerwacji i dodawanie notatek (poniżej).
- **Dokumenty** oraz **Wydanie i zwrot pojazdu** (od wersji 6.6.0): umowa wynajmu rezerwacji, zapisy informacji o przedpłacie, zapisy wydania i zwrotu pojazdu oraz blokada przechowywania. Zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md). Nie są dostępne w rezerwacji, która nie została jeszcze zapisana.

Pola można przeciągać, a układ jest zapamiętywany dla każdego użytkownika; powyższa kolejność obowiązuje, dopóki ich nie przestawisz.

**Etykiety statusu płatności** w polu Zarządzanie płatnościami: Zapłacono jest zielona; Częściowo opłacone, Oczekuje i Oczekuje na weryfikację są żółte; Nieopłacone, Niepowodzenie i Anulowane są czerwone; Zwrócono środki i Częściowo zwrócono środki są niebieskie.

### Pojazd jest w koszu

Jeśli pojazd rezerwacji został przeniesiony do kosza lub nie jest już opublikowany, lista pojazdów nadal pokazuje go jako wybrany z dopiskiem „— W koszu” obok nazwy, a informacja poniżej mówi, że klienci nie mogą już otworzyć jego strony i że możesz go przywrócić z listy pojazdów lub wybrać inny pojazd. Wybranie innego pojazdu ukrywa tę informację.

### Zmiana pojazdu

Możesz przenieść rezerwację na inny pojazd przyciskiem **Aktualizuj**. To, co się stanie, zależy od pieniędzy:

- **Nic jeszcze nie zapłacono:** rezerwacja jest traktowana jak złożona na nowy pojazd i przejmuje jego warunki płatności pozostałej kwoty. W przypadku pojazdu, którego pozostała kwota jest płacona online, staje się rezerwacją z pełną płatnością opłacaną przez odnośnik do płatności.
- **Płatność pobrana lub w toku** (na przykład wstrzymany przelew bankowy, niedokończone zamówienie lub płatność kartą, którą można ponowić): rezerwacja zachowuje warunki, na jakich została opłacona, a pozostała kwota nie przepada. Możesz przenieść ją na inny pojazd tego samego rodzaju: własne pojazdy między sobą lub pojazdy sprzedawców między sobą. W MHM Rentiva Pro 6.7.2 rezerwację sprzedawcy można przenieść tylko na pojazdy tego samego sprzedawcy; przeniesienie na pojazd innego sprzedawcy jest odrzucane komunikatem „Opłaconej rezerwacji nie można przenieść na pojazd innego sprzedawcy. Anuluj ją i utwórz nową rezerwację.” (lub, gdy płatność jest w toku, informacją, aby poczekać na płatność albo anulować jej zamówienie).
- **Między własnymi pojazdami a pojazdami sprzedawców** rezerwacja z pobranymi lub nadchodzącymi środkami nie jest przenoszona. Pojazd pozostaje bez zmian, reszta formularza zostaje zapisana, a komunikat informuje, aby poczekać na płatność albo anulować jej zamówienie lub, w przypadku opłaconej rezerwacji, anulować ją i utworzyć nową.

### Daty i dni zamknięte

Data i godzina zwrotu pojazdu muszą być późniejsze niż odbiór. Jeśli nie są, przeglądarka wstrzymuje zapis, a jeśli błędny zakres mimo to dotrze do serwera, nie zostanie zapisany i daty pozostaną bez zmian. Jeśli pojazd ma w tym okresie dni zamknięte, rezerwacja zostaje zapisana, a komunikat je wymienia.

### Potwierdzenie od klienta {#customer-receipt}

Gdy klient przesłał potwierdzenie przelewu bankowego, pole **Potwierdzenie płatności** pokazuje plik (**Zobacz / pobierz**), jego status (Przesłano, Zatwierdzono lub Odrzucono), **Notatkę administratora** oraz przyciski **Zatwierdź potwierdzenie** i **Odrzuć potwierdzenie**.

---

## 🔄 Kiedy cena jest przeliczana

**Aktualizuj** przelicza cenę tylko wtedy, gdy zmieniło się coś, co na nią wpływa: pojazd, data lub godzina odbioru albo zwrotu pojazdu, lub usługi dodatkowe i ich liczba. Jeśli zmieniasz tylko status lub notatkę w opłaconej rezerwacji, jej suma i pozycje usług dodatkowych pozostają bez zmian.

Gdy cena się zmienia:
- **Już pobrana kwota zostaje zachowana.** Jeśli przedłużysz opłaconą rezerwację lub ją podrożysz, staje się ona rezerwacją z zaliczką: to, co zapłacono, jest zaliczką, różnica jest **Pozostałą kwotą**, a pobierasz ją przyciskiem **Rozlicz pozostałą kwotę** lub wysyłając odnośnik do płatności.
- **Nowa suma niższa niż pobrana kwota nie zostanie zapisana.** Pojazd, daty i usługi dodatkowe pozostają takie, jak zapisane (notatki i inne pola są zapisywane), a komunikat informuje, że należy anulować rezerwację, zwrócić płatność i utworzyć nową rezerwację.
- **Sumy nie można zmienić**, gdy dla rezerwacji istnieje odnośnik do płatności pozostałej kwoty, gdy rezerwacja ze zwrotem środków miałaby otrzymać wyższą sumę, gdy rezerwacja została opłacona w więcej niż jednej walucie lub w walucie innej niż waluta sklepu albo gdy została opłacona w zamówieniu zawierającym także inne rezerwacje lub produkty. Komunikat podaje, który przypadek ma zastosowanie; aby zmienić cenę w tych przypadkach, anuluj rezerwację i utwórz nową.

W przypadku rezerwacji z zaliczką, która nie została w ogóle opłacona (brak pobranej płatności, brak zamówienia WooCommerce), zaliczka procentowa podąża za nową sumą według stawki, z jaką złożono rezerwację: zaliczka 10% pozostaje 10% nowej sumy, a pozostała kwota jest odpowiednio aktualizowana. Bieżąca stawka zaliczki z ustawień nie jest stosowana do istniejącej rezerwacji.

**Sklepy wprowadzające ceny bez podatku.** Gdy cena takiej rezerwacji jest przeliczana po opłaceniu zaliczki, pozostała kwota uwzględnia podatek od zaliczki, a ekran edycji akceptuje każdą prawidłową nową sumę. Gdy MHM Rentiva oblicza, ile środków zatrzymano po zwrocie, liczy zwrot środków bez podatku. Zaliczka o stałej kwocie, rezerwacja powiązana z zamówieniem lub rezerwacja z płatnością zachowuje swoją zaliczkę bez zmian; za nową sumą podąża tylko pozostała kwota.

---

## 💰 Zaliczka i płatność pozostałej kwoty

Pole **Zarządzanie płatnościami** pokazuje **Rodzaj płatności** (Zaliczka lub Pełna płatność), **Metodę płatności** (Online lub Offline), **Łączną kwotę**, **Kwotę zaliczki**, **Pozostałą kwotę**, **Dni wynajmu** i **Rodzaj zaliczki**, a następnie status płatności, **Zasady anulowania** (termin i informację, czy rezerwację można jeszcze anulować) oraz **Termin płatności**.

Rezerwacja z zaliczką, której zaliczka została opłacona, ale wciąż pozostaje kwota do zapłaty, ma status **Częściowo opłacone** w polu i na liście. Rezerwacja złożona przed wprowadzeniem systemu zaliczek wyświetla informację, że dane o zaliczce nie są dostępne.

**Przyciski:**
- **Oznacz płatność jako otrzymaną:** dla rezerwacji o statusie Oczekuje lub Potwierdzone, która nie została jeszcze opłacona (na przykład przelew bankowy, który sprawdziłeś). Oznacza płatność jako otrzymaną i potwierdza rezerwację.
- **Rozlicz pozostałą kwotę:** dla rezerwacji z zaliczką, której zaliczka została opłacona, a pozostaje kwota do zapłaty. Zapisuje pozostałą kwotę jako pobraną; rezerwacja otrzymuje status Potwierdzone lub Zrealizowano, jeśli wynajem już się zakończył.
- **Wyślij odnośnik do płatności:** wysyła klientowi e-mailem odnośnik do płatności pozostałej kwoty. Nie jest dostępny, gdy zaliczkę opłacono poza WooCommerce; w takim przypadku użyj **Rozlicz pozostałą kwotę**.
- **Anuluj bez zwrotu środków:** tylko w rezerwacji, której pozostała kwota jest płacona online (zobacz [Płatność pozostałej kwoty](../02-core-configuration/payments.md#remaining-payment)), po upływie czasu klienta na zapłatę. Musisz podać powód do historii rezerwacji; żądanie bez niego zostaje odrzucone („Najpierw wpisz powód do historii rezerwacji.”). To, co zapłacił klient, zostaje zatrzymane, a klient otrzymuje e-mail o anulowaniu.

W rezerwacji, której pozostała kwota jest płacona online, przyciski **Oznacz płatność jako otrzymaną** i **Rozlicz pozostałą kwotę** nie są wyświetlane, a klient nie może przesłać potwierdzenia: każda płatność przechodzi przez zamówienie WooCommerce. Jeśli po wydaniu pojazdu nadal pozostaje kwota do zapłaty, pole pokazuje wiersz **Niezapłacony dług**; wyślij klientowi odnośnik do płatności.

**Anulowane i zamknięte rezerwacje** (od wersji 6.6.1)

- **Rozlicz pozostałą kwotę** i **Oznacz płatność jako otrzymaną** są ukryte w rezerwacji anulowanej, ze zwrotem środków, z niestawieniem się klienta lub przeniesionej do kosza, a mimo to wysłane żądanie zostaje odrzucone. Najpierw ponownie otwórz rezerwację.
- Gdy **Rozlicz pozostałą kwotę** zapisuje pozostałą kwotę, rezerwacja wydana (w trakcie) lub zrealizowana zachowuje swój status; rezerwacja oczekująca lub potwierdzona otrzymuje status Potwierdzone lub Zrealizowano, jeśli jej wynajem już się zakończył. Rezerwacja oczekująca zostaje potwierdzona tylko wtedy, gdy pojazd jest nadal wolny w jej terminie.
- **Oznacz płatność jako otrzymaną** jest wyświetlane także wtedy, gdy rezerwacja oczekuje na płatność i gdy potwierdzenie płatności czeka na weryfikację. Jest ukrywane, gdy rezerwacja zostanie wydana lub zamknięta.

### Zapytania o wynajem: płatność przy odbiorze {#rental-requests}

Przy [Płatności przy odbiorze](../02-core-configuration/payments.md#pay-at-pickup) rezerwacja z witryny przychodzi jako zapytanie i nic nie jest płacone online.

| Na liście | Znaczenie |
| :--- | :--- |
| **Oczekuje**, z „do …” poniżej | Zapytanie czeka na twoją odpowiedź. Wiersz zawiera **Zatwierdź** i **Odrzuć**. |
| **Do zapłaty przy odbiorze** | Nic jeszcze nie zapłacono. Cała kwota znajduje się w **Pozostałej kwocie**. |
| **Nie oznaczono płatności** | Czas odbioru minął i nikt nie oznaczył płatności. |
| **Zapłacono** | Oznaczyłeś płatność jako otrzymaną. |

Pole **Zarządzanie płatnościami** pokazuje tylko to, czego rezerwacja potrzebuje w następnej kolejności: **Zatwierdź zapytanie** i **Odrzuć zapytanie**, następnie **Oznacz płatność jako otrzymaną**, a następnie **Cofnij oznaczenie płatności**.

- **Rezerwacje wprowadzane ręcznie** dla własnych pojazdów podlegają tym samym zasadom, gdy wybrany jest ten rodzaj płatności: cała kwota jest płatna przy odbiorze i nie jest oferowana zaliczka ani odnośnik do płatności. Nie mają limitu czasu; rezerwacja o statusie Oczekuje blokuje pojazd, dopóki jej nie zmienisz.
- **Opłacone zapytanie, którego nie można było zatwierdzić.** Jeśli oznaczysz zamówienie jako opłacone w WooCommerce, gdy daty są już zajęte, rezerwacja pozostaje w statusie Oczekuje, a pole wyjaśnia dlaczego. Zmień daty lub pojazd przy tej samej cenie i zatwierdź ją albo odrzuć i zwróć pieniądze ręcznie.
- **Jeden pojazd z kilku:** odrzucenie lub anulowanie jednej rezerwacji z zapytania nie wpływa na pozostałe.

### Klient płaci pozostałą kwotę

W przypadku rezerwacji z zaliczką klient może kliknąć **Zapłać pozostałą kwotę** w **Moim koncie**, w szczegółach rezerwacji. Tworzone jest małe zamówienie WooCommerce na zaległą kwotę, które klient opłaca dowolną metodą płatności aktywną w twojej witrynie. Jeśli zaliczkę opłacono poza witryną, strona informuje, że skontaktujesz się z klientem w celu pobrania pozostałej kwoty. Jeśli pozostała kwota jest płatna przy odbiorze, a zaliczka nie została jeszcze pobrana (brak zapisanej płatności i brak opłaconego zamówienia WooCommerce), przycisk nie jest wyświetlany, a klient widzi komunikat „Twoja zaliczka nie została jeszcze otrzymana. Skontaktujemy się z Tobą w sprawie płatności.”; nadal możesz wysłać odnośnik do płatności z pola zaliczki.

- Płatność przyjmuje tylko bieżący odnośnik do płatności rezerwacji. Starszy odnośnik informuje, że kwota nie jest już aktualna i klient powinien poprosić o nowy. Odrzuconą płatność kartą można ponowić pod tym samym odnośnikiem.
- Jeśli zamówienie płatności pozostałej kwoty zakończy się niepowodzeniem lub zostanie anulowane, rezerwacja nie zostaje anulowana. Jeśli opłacone zamówienie pozostałej kwoty zostanie później anulowane, pieniądze pozostają w tym zamówieniu; ich zwrot lub przywrócenie zależy od ciebie.
- Płatność przez bieżący odnośnik zamyka pozostałą kwotę tylko wtedy, gdy pokrywa całą należną kwotę. Zamówienie opłacone wcześniej, które następnie wraca do statusu opłaconego (na przykład ze statusu Wstrzymane lub Anulowane), nigdy nie kasuje długu dodanego później; ostrzeżenie informuje, że jego płatność została pobrana przed zmianą statusu. Odnośnik utworzony w wersji 6.3 lub wcześniejszej podlega tej samej zasadzie; w sklepie z podatkiem taki stary odnośnik może wywołać to ostrzeżenie.
- Jeśli wpłynie płatność za kwotę, która nie jest już aktualna, pozostała kwota nie jest zerowana. Na ekranie edycji rezerwacji pozostaje ostrzeżenie z numerem zamówienia, pobraną kwotą i pozostałą kwotą, dopóki nie klikniesz **Sprawdzone**; popraw pozostałą kwotę ręcznie.

:::info Zmiana w wersji 6.4.0
Odnośnik do płatności pozostałej kwoty utworzony przed aktualizacją może zostać odrzucony podczas składania zamówienia z powodu różnic w podatku lub walucie. Klient musi wtedy poprosić o nowy odnośnik.
:::

**Pieniądze z zastąpionego odnośnika do płatności** (od wersji 6.6.1)

- Gdy cena rezerwacji, której pozostała kwota jest płatna przy odbiorze, zostaje przeliczona, tworzony jest nowy odnośnik do płatności, a stary nie jest anulowany. Płatność przez stary odnośnik jest nadal odrzucana, ale jeśli płatność została już rozpoczęta i zakończy się później, te pieniądze są wliczane do kwoty zapłaconej i podlegającej zwrotowi dla rezerwacji.
- Personel widzi ostrzeżenie wskazujące zamówienie („płatność wpłynęła przez zamówienie #N, które nie ma już odnośnika do płatności; sprawdź je”). Takie opłacone zamówienie zastępuje płatność zapisaną ręcznie, więc sprawdź je, gdy zobaczysz ostrzeżenie.
- Dopóki to zamówienie pozostaje opłacone, pieniądze zapisane ręcznie w rezerwacji nie są już liczone, a zwrot środków wykonany w zamówieniu zastępuje zwrot środków zapisany ręcznie. Ostrzeżenie o tym informuje.
- Zwrot środków w obu zamówieniach w WooCommerce zapisuje łączną kwotę w rejestrze zwrotów rezerwacji.
- Nieopłacony, porzucony stary odnośnik nie blokuje już zmiany pojazdu ani sprzedawcy. Stare zamówienie oczekujące na przelew bankowy nadal blokuje: anuluj to zamówienie, jeśli przelew nie wpłynie.
- W **Moim koncie** oś czasu rezerwacji wyświetla zamówienia pozostałej kwoty jako **Zapłacono pozostałą kwotę**, także wtedy, gdy opłacone zostało pierwsze zamówienie.

---

## 🧾 Historia rezerwacji

Pole **Zarządzanie płatnościami** kończy się sekcją **Historia rezerwacji**.

- **Dodaj notatkę:** napisz notatkę, wybierz **Typ** (**Notatka** lub **Kontakt z klientem**) i kliknij **Dodaj notatkę**. Pusta notatka jest odrzucana bez blokowania **Aktualizuj**, a wynik jest wyświetlany w polu. MHM Rentiva samodzielnie zapisuje wiersze statusu, płatności i systemu.
- **Historia:** od najnowszych, każdy wiersz z typem (Notatka, Zmiana statusu, Aktualizacja płatności, Kontakt z klientem, System), datą i nazwą w polu „Przez”. Wiersze zapisane przez zadania automatyczne pokazują **System**. Rozwiniętych jest tylko pięć najnowszych; pozostałe kryją się pod „+ N więcej wpisów”.
- Każda zmiana płatności to jeden wiersz, na przykład „Płatność: Oczekuje → Częściowo opłacone”. Taki wiersz zapisują: zatwierdzenie zaliczki, płatność pozostałej kwoty, zamówienie WooCommerce, zwrot środków, automatyczne anulowanie, przeliczenie ceny przy **Aktualizuj** oraz zmiana rodzaju płatności.
- Inne wiersze: zamknięcie zwrotu środków przekazanego do rąk własnych, powód, dla którego zwrot środków nie przysługuje, e-mail wysłany do klienta oraz utworzenie lub wysłanie e-mailem odnośnika do płatności pozostałej kwoty.
- Notatki są uwzględniane w eksporcie danych osobowych klienta. Oś czasu w Moim koncie klienta nie pokazuje wierszy płatności.

---

## ❌ Anulowanie i zwrot środków {#cancellation-and-refund}

**Anuluj rezerwację** w polu **Status rezerwacji** anuluje rezerwację o statusie Oczekuje lub Potwierdzone. Rozpoczyna zwrot zapłaconych środków (z wyjątkiem [wspólnego zamówienia](#shared-orders)) i wysyła powiadomienie do klienta oraz administratora. Rozpoczętego wynajmu nie można tutaj anulować.

Wybranie **Anulowane** na liście **Status** i kliknięcie **Aktualizuj** działa dokładnie tak samo. Inne zmiany wprowadzone jednocześnie w formularzu nie są zapisywane, o czym informuje ekran („najpierw edytuj rezerwację, a potem ją anuluj”). Użytkownik bez uprawnień do operacji finansowych nie widzi **Anulowane** na liście statusów.

**Termin anulowania.** Termin jest liczony wstecz od odbioru (**Ustawienia › Rezerwacja › Termin anulowania (godziny)**). Po jego upływie klient nie może anulować rezerwacji. Anulowanie przez administratora ignoruje termin i zwraca całe saldo podlegające zwrotowi, z wyjątkiem [wspólnego zamówienia](#shared-orders). W polu Zarządzanie płatnościami zdania „Tę rezerwację można anulować.” i „Termin anulowania upłynął.” pojawiają się tylko w otwartych rezerwacjach; anulowane, zrealizowane i ze zwrotem środków zachowują tylko wiersze z terminem.

**Pole zwrotu środków.** Jego pierwszy wiersz to **Status zwrotu środków:** (na przykład Zwrot środków w toku, Oczekuje na przekazanie do rąk własnych, Potwierdzono przekazanie do rąk własnych, Zwrócono środki przez bramkę płatności, Zwrot środków nie przysługiwał).
- **Przetwórz zwrot środków** pojawia się w anulowanej rezerwacji z saldem podlegającym zwrotowi; kończy zwrot środków lub ponawia go. Jeśli część pieniędzy już wróciła, oferuje zwrot reszty.
- Opłacona rezerwacja WooCommerce, która nie jest anulowana, pokazuje komunikat „Zwrot środków można wykonać na ekranie zamówienia WooCommerce.”
- W przypadku pieniędzy offline pole wyświetla **Kanał**, **Zapłacono**, **Już zwrócono** i **Pozostało do zwrotu**.

**Przekazanie do rąk własnych (gotówka, przelew bankowy).** Gdy zwrot środków jest przekazywany ręcznie, status brzmi **Oczekuje na przekazanie do rąk własnych**. Po przekazaniu pieniędzy wpisz opcjonalny **Numer referencyjny płatności (opcjonalnie)** i kliknij **Potwierdź przekazanie do rąk własnych**. Historia rezerwacji to odnotowuje, a gdy wpisano numer referencyjny, klient otrzymuje e-mail z informacją, że zwrot środków został przekazany, wraz z tym numerem. W przypadku zwrotu środków przekazanego do rąk własnych klient otrzymuje e-mail MHM Rentiva „zwrot środków zostanie przekazany do rąk własnych”, a nie e-mail WooCommerce „zamówienie zwrócone”; gdy e-mail MHM Rentiva jest wyłączony lub brak adresu, pozostaje e-mail WooCommerce. Zwrot środków przez bramkę płatności zachowuje e-mail WooCommerce.

**Wymaga sprawdzenia.** Gdy automatyczne anulowanie znajdzie opłacone zamówienie, a żadne pieniądze nie zostały przekazane, status brzmi **Wymaga sprawdzenia**. **Anuluj i rozpocznij zwrot środków** anuluje rezerwację i rozpoczyna zwrot środków. **Zwrot środków nie przysługuje** zamyka sprawdzanie; musisz wpisać powód w polu **Dlaczego zwrot środków nie przysługuje?**, a zostanie on zapisany w historii. Jeśli rezerwacja jest już anulowana, najpierw zwróć środki za opłacone zamówienie na ekranie zamówienia WooCommerce. W [wspólnym zamówieniu](#shared-orders) zwróć środki tylko za pozycję tej rezerwacji.

Od wersji 6.6.0 rezerwacja trafia do stanu **Wymaga sprawdzenia** także wtedy, gdy anulujesz jej opłacone zamówienie w WooCommerce (zobacz [Anulowane opłacone zamówienia i sprawdzanie zwrotu środków](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Gdy rezerwacje czekają, lista rezerwacji wyświetla stałe powiadomienie z liczbą oczekujących, na przykład „1 rezerwacja czeka na sprawdzenie zwrotu środków: zawiera opłacone środki, które wymagają Twojej decyzji”, oraz odnośnik do listy przefiltrowanej do tych rezerwacji.

### Jedno zamówienie z kilkoma rezerwacjami lub produktami {#shared-orders}

Klient może opłacić dwa wynajmy lub wynajem i produkt ze sklepu w jednym zamówieniu. Od wersji 6.10.0 **anulowanie jednej z tych rezerwacji zwraca tylko przypadającą na nią część**, przez metodę płatności zamówienia, i nie wpływa na pozostałe rezerwacje. Pole **Zwrot środków** pokazuje kwotę, zanim anulujesz. Metoda płatności, która nie potrafi sama odesłać pieniędzy, na przykład przelew bankowy, pozostawia tę część ze statusem **Oczekuje na przekazanie do rąk własnych**.

**Gdy decyduje człowiek.** Jeśli tej części nie da się ustalić z całą pewnością, nic nie jest zwracane automatycznie. W wersji Pro dotyczy to także zamówienia, które zawiera rezerwację innego sprzedawcy. Anulowana rezerwacja czeka wtedy na Ciebie w stanie **Wymaga sprawdzenia**:

1. Otwórz rezerwację. Pole **Zwrot środków** wymienia każde zamówienie i kwotę należącą do tej rezerwacji, na przykład „Zamówienie #123, tylko pozycja tej rezerwacji: …”.
2. Przejdź pod ten odnośnik do ekranu zamówienia WooCommerce i zwróć środki za **pozycję tej rezerwacji**, w tej kwocie. Nie zwracaj środków za całe zamówienie.
3. Wróć do rezerwacji. To, co teraz pokazuje pole, zależy od tego, kto wysłał pieniądze:
   - Metoda płatności je odesłała: **Wymaga sprawdzenia — płatność za tę rezerwację została zwrócona**. Nie pozostało nic do zapłaty.
   - WooCommerce tylko to zapisał (przycisk ręcznego zwrotu środków, przelew bankowy): **Wymaga sprawdzenia — zwrot środków został zarejestrowany; sprawdź, czy pieniądze zostały wysłane**. Sprawdź, czy kwota dotarła do klienta; jeśli nie, przekaż ją ręcznie. Nie zapisuj zwrotu środków ponownie.
4. Napisz krótką notatkę i kliknij **Zamknij sprawdzanie**. Historia rezerwacji to odnotowuje.

**Zawsze zwracaj środki za pozycję.** Kwota wpisana bez wybrania pozycji nie jest przypisywana do żadnej rezerwacji, a rezerwacje z tego zamówienia trafiają do sprawdzania zwrotu środków. Zamówienie otrzymuje notatkę. Jeśli pieniądze były przeznaczone dla jednej rezerwacji, usuń ten zwrot środków i wpisz go ponownie w pozycji tej rezerwacji za pomocą przycisku ręcznego zwrotu środków: nie wysyła on pieniędzy po raz drugi.

Moje konto, e-maile i ekrany rezerwacji pokazują, co zapłacono i zwrócono za tę rezerwację, a nie za całe zamówienie.

**Zwrot środków został wysłany, ale w zamówieniu nie ma jego zapisu.** Widzisz to, gdy metoda płatności wysłała pieniądze, a WooCommerce nie mógł zapisać zwrotu. Nie zwracaj środków ponownie: sprawdź to w metodzie płatności, a następnie zapisz zwrot ręcznie w zamówieniu. Do tego czasu MHM Rentiva nie rozpoczyna w tym zamówieniu kolejnego zwrotu.

**Zwrot środków na ekranie zamówienia WooCommerce.** Jeśli zamówienie zostanie tam w całości zwrócone:
- Rezerwacja, która się nie rozpoczęła (Oczekuje, Oczekuje na płatność, Potwierdzone), zostaje anulowana, a jej daty zwolnione; status płatności zmienia się na Zwrócono środki.
- Zrealizowany wynajem pozostaje ze statusem **Zwrócono środki**.
- Trwający wynajem zachowuje swoje daty, ponieważ pojazd jest u klienta; zamykasz go samodzielnie.
- Klient otrzymuje jeden e-mail o zwrocie środków i żadnego osobnego e-maila „rezerwacja anulowana”.

**Zwrot środków, który powiedzie się tylko częściowo** (od wersji 6.6.1). Gdy zwrot środków w kilku zamówieniach powiedzie się tylko częściowo, ekran zamiast czerwonego błędu pokazuje żółte ostrzeżenie ze zwróconą kwotą, a strona nie odświeża się sama. Sprawdź w polu zwrotu środków, co jeszcze pozostało do zwrotu.

**Zamówienie, które nie zostało jeszcze opłacone.** Od wersji 6.9.0 anulowanie jednej rezerwacji z takiego zamówienia usuwa tylko jej pozycję; klient płaci resztę. Zamówienie otrzymuje notatkę. Jeśli klient w tym momencie rozpoczął już płatność, może ona nadal wpłynąć na poprzednią kwotę: porównaj sumę zamówienia z danymi dostawcy płatności. WooCommerce nie zwraca więcej niż suma zamówienia, więc różnicę zwróć w panelu dostawcy płatności.

---

## ✉️ Wyślij e-mail do klienta {#send-email-to-customer}

Pole **Wyślij e-mail do klienta** pokazuje imię i nazwisko oraz adres e-mail klienta, a następnie:
1.  **Rodzaj e-maila:** **Potwierdzenie rezerwacji**, **Przypomnienie o rezerwacji**, **Anulowanie rezerwacji** lub **Własna wiadomość**.
2.  **Temat** i **Wiadomość:** wybranie typu wypełnia oba pola na podstawie odpowiedniego szablonu z **Ustawienia → Szablony e-maili**; możesz je edytować przed wysłaniem (ponowna zmiana typu wyświetla pytanie przed zastąpieniem twoich zmian). **Własna wiadomość** zaczyna się pusta i wymaga zarówno tematu, jak i wiadomości.
3.  **Wyślij e-mail.**

Typ **Anulowanie rezerwacji** wypełnia temat i wiadomość oraz wysyła e-mail. Jeśli klient wyłączył automatyczne powiadomienia, pole o tym informuje; e-mail wysłany tutaj i tak zostanie dostarczony. Wysłany e-mail jest zapisywany w historii rezerwacji.

---

## 🆔 Wyświetlany identyfikator

Listy i widżety rezerwacji pokazują numer zamówienia WooCommerce, gdy integracja z WooCommerce jest aktywna; w przeciwnym razie pokazują własny numer rezerwacji. Dzięki temu numer widziany przez klienta jest taki sam jak w panelu administracyjnym.

---

### Podsumowanie sekcji
- Filtruj **listę** według statusu, płatności, metody, identyfikatora rezerwacji lub numeru rejestracyjnego albo przełącz się na **Kalendarz**.
- **Nowa rezerwacja** służy do wprowadzania próśb telefonicznych i osobistych; wprowadzone przez ciebie rezerwacje offline nigdy nie są anulowane automatycznie.
- **Aktualizuj** przelicza cenę tylko wtedy, gdy zmienią się dane wpływające na cenę, i nigdy nie obniża pobranej kwoty.
- Śledź zaliczki i pozostałe kwoty w **Zarządzaniu płatnościami**; używaj **Rozlicz pozostałą kwotę** lub **Wyślij odnośnik do płatności**.
- **Anuluj rezerwację** oraz **Anulowane + Aktualizuj** działają tak samo i rozpoczynają zwrot środków, z wyjątkiem zamówienia wspólnego z innymi rezerwacjami lub produktami.
- **Historia rezerwacji** zapisuje każdą zmianę płatności, statusu i e-maili.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Anulowana rezerwacja zwraca swoją część wspólnego zamówienia; zwrot, który został wysłany, ale brakuje go w zamówieniu, jest wskazywany i nie jest wysyłany ponownie. |
| 29.12.2026 | 6.9.0 | Zapytania o wynajem: zatwierdzanie lub odrzucanie, oznaczanie płatności i cofanie oznaczenia. |
| 27.12.2026 | 6.8.0 | Anulowanie jednej rezerwacji ze wspólnego zamówienia nie zwraca już środków za zamówienie: zwróć środki za jej pozycję, a następnie zamknij sprawdzanie. |
| 23.12.2026 | 6.7.0 | Limity dni wynajmu dla rezerwacji wprowadzanych lub zmienianych przez personel, **Zapisz z pominięciem zasad wynajmu** oraz wiersz Różnica dni. |
| 15.12.2026 | 6.6.2 | Ostrzeżenie o płatności przez zastąpiony odnośnik do płatności pozostałej kwoty informuje też, że pieniądze i zwroty środków zapisane ręcznie są zastępowane przez opłacone zamówienie. |
| 15.12.2026 | 6.6.1 | Przyciski płatności ukryte w rezerwacjach anulowanych, ze zwrotem środków, z niestawieniem się klienta i w koszu; zapisanie pozostałej kwoty zachowuje status rezerwacji wydanej lub zrealizowanej; **Oznacz płatność jako otrzymaną** także w rezerwacjach oczekujących na płatność; częściowy zwrot środków wyświetlany jako ostrzeżenie; pieniądze z zastąpionego odnośnika do płatności pozostałej kwoty liczone i zwracane; **Zapłacono pozostałą kwotę** na osi czasu w Moim koncie. |
| 14.12.2026 | 6.6.0 | Powiadomienie o sprawdzaniu zwrotu środków i przefiltrowana lista, rzeczywista metoda płatności na liście, pola Dokumenty oraz Wydanie i zwrot pojazdu, przechowywane rezerwacje pomijane przy zbiorczym przenoszeniu do kosza i usuwaniu. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Anulowanie bez zwrotu środków wymaga powodu także po stronie serwera; brak Zapłać pozostałą kwotę przed pobraniem zaliczki; opłacona rezerwacja pozostaje u swojego sprzedawcy (Pro). |
| 02.12.2026 | 6.5.1 | Kolejność w widoku kalendarza według najbliższego odbioru; kolumny Identyfikator, Rodzaj i Zaliczka domyślnie ukryte; przekreślona pozostała kwota. |
| 01.12.2026 | 6.5.0 | Płatność pozostałej kwoty online na ekranie edycji (Anuluj bez zwrotu środków, ukryte przyciski), zmiana pojazdu w trakcie płatności, przeliczanie cen bez podatku, zasada zamówienia pozostałej kwoty oraz przycisk Eksport (Pro). |
| 18.11.2026 | 6.4.0 | Karty, filtry i kalendarz floty na liście rezerwacji; układ ekranów nowej rezerwacji i edycji; pole Zarządzanie płatnościami z historią; zasady przeliczania cen; anulowanie i zwrot środków z ekranu edycji; potwierdzanie przekazania do rąk własnych; ręczne rezerwacje offline nie są już anulowane automatycznie. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 27.03.2026 | 4.23.0 | Udokumentowano informacje o godzinach w okienku kalendarza, wyświetlany identyfikator i hooki statusów. |
| 19.03.2026 | 4.21.2 | Lista rezerwacji, kalendarz, ręczne wprowadzanie i zarządzanie płatnościami opisane od nowa na podstawie rzeczywistego interfejsu. |
| 18.03.2026 | 4.21.0 | Utworzono pierwszą wersję. |
