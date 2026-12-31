---
id: vendor-management
title: "Ekosystem sprzedawców (zarządzanie sprzedawcami)"
sidebar_label: "Zarządzanie sprzedawcami"
sidebar_position: 1
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite w WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
MHM Rentiva może zmienić pojedynczą witrynę wynajmu w platformę z wieloma sprzedawcami. Ta strona opisuje platformę z obu stron: co sprzedawca widzi w **panelu sprzedawcy** i co ty jako administrator robisz na ekranie **Zarządzanie sprzedawcami**.
:::

# 🤝 Zarządzanie sprzedawcami

Zarządzanie sprzedawcami znajduje się w **MHM Rentiva > Zarządzanie sprzedawcami**. Strona jest aplikacją jednostronicową (React): poniższe karty ładują się bez pełnego przeładowania strony.

---

## 🏗️ 1. Rola i uprawnienia sprzedawcy

### Rola `rentiva_vendor`
Każdy zatwierdzony sprzedawca otrzymuje tę rolę, która daje następujące uprawnienia:
- `edit_posts`: Może dodawać własne pojazdy.
- `upload_files`: Może przesyłać zdjęcia pojazdów.
- `read`: Może otwierać panel sprzedawcy.

### Stany sprzedawcy
Konto sprzedawcy jest w jednym z tych stanów:

| Stan | Co oznacza |
| :--- | :--- |
| **Aktywna** | Normalny stan. Panel jest otwarty, a ogłoszenia są dostępne online. |
| **Zawieszony** | Ustawiany przez ciebie. Ogłoszenia są ukryte, klienci nie mogą pisać do sprzedawcy, a panel zamiast swoich sekcji pokazuje krótki komunikat. |
| **Anulowano i zablokowano** | Ustawiany przez ciebie przyciskiem **Anuluj i zablokuj**. Rola sprzedawcy zostaje odebrana, a konto nie może ponownie złożyć wniosku. Konto pozostaje kontem klienta. |
| **Anulowani, blokada zdjęta** | Zablokowane konto, z którego zdjęto blokadę. Może ponownie złożyć wniosek; rola nie wraca sama. |

### 🛡️ Egzekwowanie własności (`VendorOwnershipEnforcer`)
Sprzedawcy nie mają dostępu do pojazdów ani rezerwacji innych sprzedawców:
- Sprzedawca może edytować tylko pojazdy, których jest właścicielem.
- Lista pojazdów w wp-admin jest filtrowana do własnych rekordów sprzedawcy.
- W bibliotece mediów sprzedawca widzi tylko przesłane przez siebie pliki.

---

## 📋 2. Wnioski

Dane wnioskodawców są przechowywane jako rekordy `mhmrentiva_vendor_app`: `Pending` → `Approved` / `Rejected`. Formularz, dokumenty i umowa są opisane w [Rejestracja sprzedawcy](/docs/vendor/onboarding).

Karta **Oczekujące wnioski**: otwórz wniosek, aby go przeczytać, wyświetlić dokumenty (każde otwarcie jest rejestrowane) oraz go zatwierdzić lub odrzucić. Po zatwierdzeniu użytkownik otrzymuje rolę `rentiva_vendor`, dane wniosku są kopiowane do profilu użytkownika i wysyłany jest e-mail powitalny. Zatwierdzenie nadaje też sprzedawcy adres profilu publicznego, dzięki czemu karta w katalogu prowadzi do jego strony. Sprzedawca zatwierdzony lub ponownie aktywowany przez ciebie zachowuje rolę sprzedawcy, gdy administrator zapisze jego profil użytkownika.

---

## 🖥️ Panel sprzedawcy (co widzi sprzedawca) {#vendor-panel}

Panel sprzedawcy to strona o nazwie **Panel sprzedawcy**. MHM Rentiva tworzy ją samodzielnie; jej domyślny adres to `/satici-panel/`. Sprzedawca przechodzi do niej z karty **Panel sprzedawcy** w sekcji Moje konto. Niezalogowani odwiedzający są przekierowywani na stronę logowania, a zalogowany klient, który nie jest sprzedawcą, trafia do formularza wniosku (lub do sekcji Moje konto, gdy przyjmowanie wniosków jest zamknięte). Sprzedawca, którego wniosek wciąż czeka lub którego konto jest zawieszone, widzi zamiast sekcji krótki komunikat. Ty jako administrator również możesz otworzyć panel; nie pokazuje on żadnych danych sprzedawcy i informuje o tym.

### Układ
- **Górny wiersz:** nazwa sprzedawcy i podsumowanie, np. `★ 4.8 · 214 reviews · 38 listings · 31 active` (lub *Brak recenzji*).
- **Przyciski:** **+ Nowe ogłoszenie** i **Wyloguj się**.
- **Menu:** wiersz kart nad treścią, jak w sekcji Moje konto. Karty, które się nie mieszczą, trafiają pod **Więcej**; na telefonie wiersz przewija się w bok.
- **Tytuł strony:** nazwa wyświetlanej sekcji.

### Sekcje

| Karta | Co pokazuje |
| :--- | :--- |
| **Panel** (tytuł **Przegląd**) | Najnowsze nieprzeczytane **ostrzeżenie witryny**, a następnie karty: **Aktywne ogłoszenia**, **Rezerwacje, ostatnie 30 dni**, **Zarobki, ostatnie 30 dni**, **Dostępne saldo** (z przyciskiem **Poproś o wypłatę**) i **Wskaźnik zaufania** (z linkiem **Co wpływa na wynik?**). Poniżej: lista **Do zrobienia** (ukryta, gdy jest pusta) oraz **Ostatnie rezerwacje** z linkiem **Wszystkie rezerwacje**. |
| **Moje ogłoszenia** | Jeden wiersz na ogłoszenie, 50 na stronę. |
| **Rezerwacje** | Wszystkie rezerwacje pojazdów sprzedawcy. |
| **Zarobki i wypłaty** | Karty salda, wniosek o wypłatę, historia wypłat i operacje na koncie. |
| **Opinie** | Średnia ocena i wszystkie recenzje, które otrzymały pojazdy sprzedawcy. |
| **Wskaźnik zaufania** | Sposób obliczania wyniku, odznaka zweryfikowanego sprzedawcy, ostrzeżenia witryny, zasady i historia. |
| **Wiadomości** | Rozmowy z klientami i z witryną (widoczne tylko, gdy wiadomości są objęte licencją). |
| **Mój profil** | Dane profilu publicznego i konto do wypłat. |

Liczby obok nazwy karty to liczba ogłoszeń (**Moje ogłoszenia**), wskaźnik zaufania (**Wskaźnik zaufania**) oraz liczba rozmów czekających na sprzedawcę (**Wiadomości**).

#### Przegląd: do zrobienia
Lista **Do zrobienia** zawiera do pięciu pozycji, od najpilniejszych: ogłoszenie, które wygasło i nadal można je odnowić (**Odnów**), ogłoszenie, które **Wkrótce wygasa**, **Opłata za ogłoszenie do zapłaty** (**Dokończ płatność**), powód kary **W trakcie sprawdzania**, klient, który **Czeka na twoją odpowiedź** (**Odpowiedz**), oraz nowa odpowiedź od administracji witryny.

![Panel sprzedawcy, Przegląd](/img/docs/screens/vendor-panel-overview.webp)

*Panel sprzedawcy > Przegląd: karty, lista zadań i ostatnie rezerwacje*

#### Moje ogłoszenia
Kolumny: **Pojazd** (nazwa, numer rejestracyjny i rok), **Kategoria**, **Cena za dzień**, **Okres**, **Status**, **Działania**. Kolumna **Okres** pokazuje, jak długo ogłoszenie jeszcze trwa, w kolorze odpowiadającym pilności.

| Stan ogłoszenia | Przyciski |
| :--- | :--- |
| Aktywne | **Wstrzymaj**, **Wycofaj**, **Zgłoś problem** |
| Wstrzymane | **Wznów**, **Wycofaj** |
| Wygasłe | **Odnów** (w okresie odnowienia; potem ogłoszenie jest automatycznie wycofywane) |
| Wycofane | **Wystaw ponownie** (po okresie oczekiwania; ponownie wystawione ogłoszenie jest ponownie sprawdzane) |
| Oczekuje na płatność | **Dokończ płatność** (opłata za ogłoszenie nie została jeszcze uiszczona) |
| Odrzucone | Podany przez ciebie powód |

Kategorii, ceny ani zdjęć ogłoszenia nie można edytować z panelu; sprzedawca prosi cię o zmianę za pomocą **Zgłoś problem**.

**Wycofaj** i **Wstrzymaj** otwierają okno, które najpierw pokazuje koszt: liczbę wycofań w ostatnich 12 miesiącach, karę, wskaźnik zaufania przed i po oraz okres oczekiwania przed ponownym wystawieniem. Podanie powodu jest opcjonalne. Pozostaw pole puste, aby kontynuować i zaakceptować karę, albo wpisz co najmniej 20 znaków, aby się odwołać: kara czeka wtedy na twoją decyzję. Wstrzymanie kosztuje punkty zaufania, ale nie pieniądze; okno i wiersz ogłoszenia pokazują, ile wstrzymań pozostało w tym miesiącu.

![Panel sprzedawcy, Moje ogłoszenia](/img/docs/screens/vendor-panel-listings.webp)

*Panel sprzedawcy > Moje ogłoszenia: tabela ogłoszeń z przyciskami Wstrzymaj, Wycofaj i Zgłoś problem*

![Okno wycofania pojazdu](/img/docs/screens/vendor-panel-withdraw.webp)

*Okno wycofania pojazdu: wycofania w ostatnich 12 miesiącach, kara, wskaźnik zaufania i ponowne wystawienie*

#### Nowe ogłoszenie
**+ Nowe ogłoszenie** otwiera formularz ogłoszenia wewnątrz panelu (karta **Moje ogłoszenia** pozostaje podświetlona). Ten sam formularz jest dostępny także na osobnej stronie dzięki shortcode'owi `[rentiva_vehicle_submit]`: zobacz [Dodawanie pojazdów przez sprzedawców](../03-features-usage/shortcodes/vehicle-submit.md). Na telefonie formularz otwiera się bez górnego wiersza i menu, z linkiem **Moje ogłoszenia** do powrotu.

#### Rezerwacje
Karty **Wszystko**, **Nadchodzący**, **Miniony** i **Anulowane**, każda z licznikiem, 20 rezerwacji na stronę. Kolumny: **Nr**, **Pojazd**, **Klient**, **Daty**, **Łącznie**, **Status**, **Działania** (**Szczegóły** i **Zgłoś problem**). Opłacone zamówienie samo potwierdza rezerwację, więc sprzedawca nie musi niczego zatwierdzać. Sprzedawca nie może anulować rezerwacji klienta; jeśli rezerwacji nie da się zrealizować, sprzedawca pisze do ciebie za pomocą **Zgłoś problem**.

Strona **Szczegóły** pokazuje numer rezerwacji, rodzaj usługi, pojazd, odbiór i zwrot pojazdu, kwotę łączną, **Status płatności** i klienta. Blok klienta zawsze pokazuje imię i nazwisko. Telefon oraz miasto i kraj pojawiają się po potwierdzeniu rezerwacji (do tego czasu widnieje *Widoczne po potwierdzeniu rezerwacji*); adres e-mail nigdy nie jest pokazywany. Rezerwacje transferów zawierają dodatkowo trasę, pasażerów i bagaż.

Gdy pozostała kwota rezerwacji jest płacona online (zawsze w przypadku pojazdu sprzedawcy, zobacz [Prowizja i pozostała kwota](#commission-and-the-remainder)), wiersz **Pozostała kwota** pokazuje jej stan:

| Wiersz | Znaczenie |
| :--- | :--- |
| *Pozostała kwota do zapłaty do (data i godzina)* | Klient ma czas do tego momentu. |
| *Przelew bankowy pozostałej kwoty w toku — termin minął (decyduje witryna)* | Oczekiwany jest przelew bankowy, a termin minął; decyzja należy do ciebie. |
| *Wstrzymane — decyduje witryna* | Rezerwacja została przez ciebie wstrzymana lub jej rekordów nie da się odczytać automatycznie. |
| *Niezapłacony dług* | Wynajem się rozpoczął lub zakończył, a pozostała kwota nadal nie jest zapłacona. |
| *Zapłacono* | Nie pozostało nic do zapłaty. |

W przypadku rezerwacji, której pozostała kwota jest płacona przy odbiorze, strona pokazuje zamiast tego **Do zapłaty przy odbiorze**.

#### Zarobki i wypłaty
- **Karty salda:** **Dostępne saldo**, **Oczekujące (w rozliczeniu)** i **Łącznie wypłacono**. Oczekująca prowizja jest zwalniana 7 dni po płatności („Zwalniane 7 dni po płatności.”), a nie po zakończeniu wynajmu. Ujemne saldo jest wyjaśnione na karcie: zwroty środków lub kary przekroczyły rozliczone zarobki, a kolejne zarobki pokrywają różnicę, zanim będzie można poprosić o wypłatę. Kwoty w innej walucie są wymienione osobno i nie wchodzą do wniosków o wypłatę.
- **Poproś o wypłatę:** sprzedawca wpisuje kwotę. Formularz pokazuje minimalną kwotę wypłaty, zamaskowany IBAN, na który trafi płatność, oraz link **Zmień IBAN**. Gdy nie ma użytecznego IBAN-u lub saldo jest poniżej minimum, zamiast formularza wyświetlany jest powód. Gdy wniosek jest otwarty, formularz zastępuje karta **Oczekujący wniosek o wypłatę**: sprzedawca może mieć jednocześnie tylko jeden otwarty wniosek.
- **Twoje wnioski o wypłatę:** wniosek, ostatnia zmiana, kwota, status i **Pokwitowanie**, wraz z twoim powodem odrzucenia, jeśli wniosek został odrzucony. Pokwitowanie nie jest fakturą.
- **Operacje na koncie:** 20 na stronę, z datą, opisem (zamówienie, pojazd, rodzaj), kwotą **Brutto**, **Prowizja**, **Netto** i statusem. Uznanie, którego zamówienie nie jest już opłacone, jest pokazywane jako **Wstrzymane** (zobacz [Prowizja i pozostała kwota](#commission-and-the-remainder)). Kolumna **Status** jest wyświetlana w języku witryny.

#### Wskaźnik zaufania
Wynik wynosi od 0 do 100 i jest przeliczany codziennie. Strona pokazuje sekcję **Odznaka zweryfikowanego sprzedawcy** (z każdym warunkiem oznaczonym jako *spełniony* lub *jeszcze niespełniony*), tabelę, która objaśnia wynik wiersz po wierszu, **Ostrzeżenia witryny** wliczane do wyniku, zasady wstrzymywania, wycofywania i anulowania oraz sekcję **Historia wyniku i kar**. W historii naliczona kara ma przycisk **Odwołaj się od kary**; otwarte odwołanie pokazuje swój stan. **Napisz do administratora** otwiera wiadomość do ciebie o dowolnej treści.

#### Mój profil
- **Wyświetlane w katalogu i w twoim profilu:** zdjęcie profilowe (JPG lub PNG, do 2 MB), adres profilu publicznego (stary adres przekierowuje na nowy; adresu porzuconego przez innego sprzedawcę nie można zająć), telefon (niewidoczny na profilu publicznym), miasto (nowe ogłoszenia pobierają miasto stąd) oraz **Informacje**. **Zobacz mój profil** otwiera stronę publiczną.
- **Konto do wypłat:** zamaskowany IBAN. Aby go zmienić, sprzedawca wpisuje nowy IBAN, otrzymuje e-mailem 6-cyfrowy kod (ważny 15 minut, jednorazowy) i wysyła wniosek; zatwierdzasz go w **Wnioski o IBAN**. Do tego czasu wypłaty trafiają na zapisany IBAN. Sprzedawca bez zapisanego IBAN-u wpisuje pierwszy w ten sam sposób. Jeśli adres e-mail konta został zmieniony w ciągu ostatnich 72 godzin, żaden wniosek o zmianę nie jest przyjmowany.

#### Ostrzeżenia witryny w panelu
Gdy ostrzegasz sprzedawcę (zobacz niżej), **Przegląd** pokazuje na samej górze ramkę: powód, datę, link do rozmowy, twoją notatkę, odjęte punkty zaufania oraz to, jak blisko konto jest zawieszenia. **Przeczytano** zamyka ramkę, a **Napisz do administracji witryny** otwiera wiadomość do ciebie; kolejne nieprzeczytane ostrzeżenia są zliczane. Strona **Wskaźnik zaufania** wymienia każde wliczane ostrzeżenie w sekcji **Ostrzeżenia witryny**. Twoje imię i nazwisko nigdy nie jest pokazywane. Cofnięte lub wygasłe ostrzeżenie nie jest pokazywane sprzedawcy.

#### Wiadomości
Karta **Wiadomości** wyświetla rozmowy sprzedawcy w dwóch kolumnach na szerokim ekranie (lista i rozmowa), a na telefonie pojedynczo. Filtry: **Oczekuje na odpowiedź**, **Wszystko** i **Administracja witryny**. Liczba obok karty oraz pozycje **Do zrobienia** zliczają rozmowy czekające na sprzedawcę. Po co najmniej 3 odpowiedziach strona wyświetla *Zwykle odpowiadasz w ciągu (czas)* i przypomina sprzedawcy, że pytanie pozostawione bez odpowiedzi przez 24 godziny jest zgłaszane administracji witryny. **Napisz do administracji witryny** rozpoczyna rozmowę z tobą. Zanim rezerwacja zostanie potwierdzona, numery telefonów, adresy e-mail i linki w wiadomości klienta są ukrywane. Strona klienta i twój własny ekran Wiadomości są opisane w [Wiadomości](../03-features-usage/messages.md).

![Panel sprzedawcy, Wiadomości](/img/docs/screens/vendor-panel-messages.webp)

*Panel sprzedawcy > Wiadomości: pytanie klienta czekające na odpowiedź, z polem odpowiedzi*

#### E-maile do sprzedawcy dotyczące rezerwacji
Sprzedawca otrzymuje e-mail, gdy zostanie dokonana rezerwacja jednego z jego pojazdów oraz gdy zmieni się jej status (szablony **Nowa rezerwacja (sprzedawca)** i **Zmiana statusu rezerwacji (sprzedawca)**). E-mail zawiera imię i nazwisko klienta, numer rezerwacji, daty, kwotę łączną w walucie sklepu oraz **Status płatności** w takim brzmieniu, jak na liście rezerwacji. Nigdy nie zawiera adresu e-mail klienta, numeru telefonu ani powodu anulowania. Nic nie jest wysyłane w przypadku własnych pojazdów witryny ani do zawieszonego lub zablokowanego sprzedawcy. Przycisk otwiera kartę **Rezerwacje**.

---

## 🛠️ Ekran Zarządzanie sprzedawcami (co robisz ty) {#vendor-management-screen}

Karty: **Aktywni sprzedawcy**, **Oczekujące wnioski**, **Wnioski o IBAN**, **Prowizja** i **Zablokowani**, z licznikami na tych, które czekają na ciebie. Linki **Wnioski o wypłatę** i **Ustawienia sprzedawców** znajdują się w nagłówku strony.

### Aktywni sprzedawcy
Tabela z wyszukiwaniem (filtr statusu: **Aktywna**, **Zawieszony**, **Anulowani, blokada zdjęta** lub wszyscy) z miastem, liczbą pojazdów, stawką prowizji i oceną. **Szczegóły** otwiera stronę sprzedawcy.

Strona sprzedawcy pokazuje:
- **Kluczowe wskaźniki:** dostępne saldo, opłacone rezerwacje, zwroty środków i wskaźnik wiarygodności.
- **Prowizja:** obowiązująca stawka i jej źródło oraz pole **Stawka sprzedawcy** (zobacz [Stawki prowizji](/docs/vendor/commission-rates)).
- **Status:** stan, **Zawieś sprzedawcę** / **Aktywuj ponownie sprzedawcę** i **Ostrzeż sprzedawcę**.
- **Kontakt** i **Miasto świadczenia usług** (możesz zmienić miasto), **Dane płatności i dane podatkowe** (IBAN jest zamaskowany; **Pokaż** go odsłania, a wyświetlenie jest rejestrowane; **Zresetuj IBAN** usuwa go, aby sprzedawca wpisał nowy).
- **Wniosek:** daty, kto zatwierdził, akceptacja umowy i **Dokumenty** (każde otwarcie jest rejestrowane). **Zaakceptowano umowę** pokazuje czas w strefie czasowej witryny.
- **Ostrzeżenia**, **Historia wiarygodności i kar**, **Historia wypłat** i lista **Pojazdy**.

### Zawieszanie i ponowna aktywacja
**Zawieś sprzedawcę** działa tylko dla aktywnego sprzedawcy, a **Aktywuj ponownie sprzedawcę** tylko dla zawieszonego; każde inne żądanie jest odrzucane. Zawieszenie odbiera rolę sprzedawcy, przenosi opublikowane i oczekujące pojazdy sprzedawcy do szkiców (dzięki czemu znikają z witryny), uniemożliwia klientom pisanie do sprzedawcy i wysyła sprzedawcy e-mail. **Aktywuj ponownie sprzedawcę** przywraca rolę i przekazuje pojazdy do sprawdzenia: wracają na witrynę, gdy je zatwierdzisz.

### Ostrzeganie sprzedawcy
**Ostrzeż sprzedawcę** znajduje się na stronie sprzedawcy oraz, w przypadku rozmowy ze sprzedawcą, na ekranie **Wiadomości**. Okno pozwala wybrać powód (*Odciąganie klienta poza witrynę*, *Udostępnianie danych kontaktowych*, *Niegrzeczny lub obraźliwy język*, *Wprowadzające w błąd informacje* lub *Inne*), dodać notatkę dla sprzedawcy (do 500 znaków) oraz, z poziomu rozmowy, zaznaczyć **Zamknij również zgłoszenie klienta**. Ostrzeżenie widzi tylko sprzedawca: w panelu i e-mailem (szablon **Ostrzeżenie od witryny (sprzedawca)**).

Ostrzeżenie wpływa na wskaźnik wiarygodności i liczy się do zawieszenia przez określoną liczbę miesięcy, a potem pozostaje w rejestrze jako wyszarzony wiersz. Ostrzeżenie wydane przez pomyłkę możesz wycofać przyciskiem **Cofnij**; jego punkty wracają. Gdy liczba wliczanych ostrzeżeń osiągnie próg, strona proponuje zawieszenie sprzedawcy; nic nie dzieje się samo. Te trzy wartości znajdziesz w **Ustawienia > Platforma sprzedawców > Wagi wskaźnika wiarygodności**:

| Ustawienie | Domyślnie |
| :--- | :--- |
| Punkty odejmowane za ostrzeżenie witryny | 10 |
| Liczba miesięcy, przez które liczy się ostrzeżenie | 12 |
| Ostrzeżenia przed propozycją zawieszenia | 3 |

### Dla deweloperów: ostrzeżenia
- REST (przestrzeń nazw `mhm-rentiva/v1`, tylko administratorzy): `GET` i `POST /vendors/vendors/{id}/warnings` wyświetlają listę ostrzeżeń i nadają ostrzeżenie; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` cofa ostrzeżenie.
- Akcja `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` jest wywoływana po zapisaniu ostrzeżenia (nasłuchuje jej e-mail do sprzedawcy).

### Anuluj i zablokuj
Na dole strony sprzedawcy **Anuluj i zablokuj…** kończy współpracę ze sprzedawcą. Podajesz powód (przechowywany w rejestrze i wysyłany sprzedawcy e-mailem) i zaznaczasz *Rozumiem, że tej operacji nie można cofnąć*. Następnie:
- rola sprzedawcy jest usuwana, a panel zamykany;
- ogłoszenia znikają z witryny;
- otwarte rozmowy są zamykane i pozostają w rejestrze;
- całe pozostałe saldo trafia do jednego wniosku o wypłatę (bez minimalnej kwoty);
- sprzedawca otrzymuje jeden e-mail (**Anulowano status sprzedawcy (sprzedawca)**);
- konto i jego adres e-mail nie mogą już nigdy złożyć wniosku, dopóki nie zdejmiesz blokady.

Dokonane już rezerwacje są kontynuowane; obsługujesz je z klientami. Konto pozostaje kontem klienta i nadal może wynajmować. Strona zablokowanego konta pokazuje kartę **Pozostałe saldo** (**Poproś o wypłatę pozostałego salda**, jeśli wniosek nie został otwarty) oraz kartę **Dane bankowe**: anulowane konto nie może samo wpisać IBAN-u, więc to ty wpisujesz tam IBAN i posiadacza rachunku (przechowywane w postaci zaszyfrowanej; sprzedawca otrzymuje e-mail z czterema ostatnimi cyframi).

### Zablokowani
Karta **Zablokowani** wymienia zablokowane konta: konto, e-mail, datę, powód, liczbę ostrzeżeń i saldo. **Zdejmij blokadę** pozwala kontu ponownie złożyć wniosek; nie przywraca roli sprzedawcy, ogłoszeń ani rozmów, a zdjęcie blokady pozostaje w rejestrze.

### Wnioski o IBAN i prowizja
**Wnioski o IBAN** wymienia zmiany IBAN-u, o które poprosili sprzedawcy (bieżący IBAN zamaskowany, wnioskowany IBAN); zatwierdź lub odrzuć każdą z nich. Wiersz pokazuje datę ostatniej zmiany adresu e-mail sprzedawcy; jeśli wniosek zmienił się w trakcie podejmowania przez ciebie decyzji, decyzja jest odrzucana i decydujesz ponownie. Karta **Prowizja** zawiera globalną stawkę i progi wolumenowe: zobacz [Stawki prowizji](/docs/vendor/commission-rates).

### Pojazdy sprzedawców w dokumentach rezerwacji {#vendor-documents}

Od MHM Rentiva Pro 6.8.0 (wymaga MHM Rentiva 6.6.0 lub nowszej). Dane firmy w dokumentach rezerwacji to dane samej witryny (**Ustawienia > Zarządzanie rezerwacjami**). W przypadku pojazdu należącego do sprzedawcy to tylko połowa prawdy: witryna pośredniczyła w wynajmie, a pojazd wynajmuje sprzedawca. Dlatego w przypadku rezerwacji pojazdu sprzedawcy:

- **Informacja dla personelu.** W polu **Dokumenty** rezerwacji widzisz komunikat „Ten pojazd należy do sprzedawcy. Dane firmy w jego dokumentach to dane witryny.”
- **Nagłówek.** Umowa wynajmu oraz protokoły wydania i zwrotu pojazdu opatrują twój blok nagłówkiem „Platforma pośrednicząca”.
- **Właściciel pojazdu.** Dokumenty zawierają dodatkowy wiersz **Właściciel pojazdu** z danymi sprzedawcy, pobieranymi w chwili zapieczętowania dokumentu, dzięki czemu zawiera je każda kopia (e-mail, wydruk, eksport danych osobowych): imię i nazwisko posiadacza rachunku (lub nazwa wyświetlana, jeśli go brak), miasto oraz urząd skarbowy z 10-cyfrowym numerem podatkowym. Numer 11-cyfrowy jest osobistym numerem identyfikacyjnym i nigdy nie jest drukowany. Każda pozycja to jeden wiersz zwykłego tekstu, maksymalnie 120 znaków.

Dane pochodzą z profilu sprzedawcy i są jego własnym oświadczeniem; witryna ich nie weryfikuje. Imię i nazwisko posiadacza rachunku to pole wypłat, więc jeśli sprzedawca wpisał tam cudze dane, zostaną one wydrukowane. Sprawdź dane w profilu sprzedawcy, zanim przekażesz dokumenty nowego sprzedawcy. Działa to nawet po wygaśnięciu licencji Pro, więc pojazd sprzedawcy nigdy nie wygląda na wynajmowany przez samą witrynę. Witryna bez sprzedawców nie zauważy żadnej zmiany. Zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md).

### Powiązane ekrany
- **MHM Rentiva > Wnioski o wypłatę**: zatwierdzanie i odrzucanie wypłat, zobacz [Wnioski o wypłatę](/docs/vendor/payout-requests).
- **MHM Rentiva > Zgłoszenia sprzedawców**: zgłoszenia i odwołania sprzedawców, zobacz [Zgłoszenia sprzedawców](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Ustawienia > Platforma sprzedawców**: wypłaty (**Wstrzymaj wszystkie wypłaty dla sprzedawców**, **Minimalna kwota wypłaty**), zasady wystawiania i wycofywania ogłoszeń, wagi wskaźnika wiarygodności, **Opłata za wystawienie**, **Umowa sprzedawcy** i **Zestawienie wypłaty**.

:::note Klucz szyfrowania dla IBAN-ów i dokumentów tożsamości
IBAN-y i dokumenty tożsamości są przechowywane w postaci zaszyfrowanej. Aby uzyskać najsilniejszą ochronę, dodaj własny klucz do `wp-config.php`. Dopóki żaden nie jest ustawiony, strona Zarządzanie sprzedawcami wyświetla komunikat z gotowym wierszem; skopiuj ten wiersz jednorazowo do `wp-config.php` nad linią „That's all, stop editing!”. Nie usuwaj go później: danych zapisanych z jego użyciem nie da się bez niego odczytać, a inny lub brakujący klucz czyni je nieczytelnymi. Przenosząc witrynę, przenieś ten wiersz razem z kluczami WordPress. **Rozumiem, nie pokazuj tego ponownie** ukrywa komunikat dla ciebie; zalecenie pozostaje w **Narzędzia > Zdrowie witryny**. Zobacz [Bezpieczeństwo i prywatność](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Zarządzanie lokalizacjami i trasami transferów sprzedawców (v4.23.0)

Sprzedawcy mogą wybierać lokalizacje i trasy dla usług transferowych.

### Filtrowanie według miasta
W formularzu pojazdu sprzedawcy (`[rentiva_vehicle_submit]`) wyświetlane są tylko **lokalizacje** i **trasy** w mieście z profilu sprzedawcy. Miasto sprzedawcy pochodzi z **Mój profil**, a serwer również ogranicza do niego miasto, lokalizację i trasę ogłoszenia.

### Ceny dla poszczególnych tras
- Sprzedawca wybiera trasy, które chce obsługiwać.
- Dla każdej trasy wpisuje własną cenę w granicach minimum i maksimum ustalonych przez ciebie.
- Dane dotyczące pojemności (pasażerowie, bagaż) są definiowane na poziomie pojazdu.

### Widok administratora
Na ekranie edycji pojazdu wyświetlane są miasto sprzedawcy oraz wybrane przez niego lokalizacje i trasy.

---

## 🔄 Zarządzanie cyklem życia pojazdu (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Funkcja | Szczegóły |
|---------|-------|
| **Statusy** | Aktywny / Wstrzymany / Wycofany / Wygasły / Oczekuje na sprawdzenie |
| **Okres wystawienia** | Ustawiany w **Ustawienia > Platforma sprzedawców > Ustawienia ofert i czasu ich trwania**, sprzedawca może go odnowić |
| **Kara za wycofanie** | Stopniowana: 1., 2. oraz 3. i kolejne wycofanie w kroczącym okresie, jako procent średniego miesięcznego przychodu sprzedawcy (domyślnie 10%, 25%, 50%), w **Ustawienia kar za wycofanie** |
| **Wskaźnik wiarygodności** | Ocena wyników w skali 0–100 |
| **Wstrzymywanie** | Ograniczone w skali miesiąca i pojedynczego wstrzymania; kosztuje punkty zaufania, nie pieniądze |
| **Okres oczekiwania** | Po wycofaniu sprzedawca czeka przed ponownym wystawieniem; ponownie wystawione ogłoszenie jest ponownie sprawdzane |

Sprzedawca widzi to wszystko w **Moje ogłoszenia** i **Wskaźnik zaufania**, jak opisano powyżej.

---

## 💰 System płatnych ogłoszeń (v4.24.1) {#-paid-listing-system-v4241}

Sprzedawcy mogą być zobowiązani do zapłaty przez WooCommerce za opublikowanie ogłoszenia pojazdu. Możesz to włączyć lub wyłączyć.

### Ustawienia administratora (Ustawienia → Platforma sprzedawców → Opłata za wystawienie)

| Ustawienie | Typ | Domyślnie | Opis |
|------|-----|-----------|----------|
| Włącz opłatę za wystawienie | Pole wyboru | Wyłączone | Włącza/wyłącza system płatnych ogłoszeń |
| Model opłaty | Lista wyboru | Jednorazowa | `one_time` lub `per_period` (za każdy okres wystawienia) |
| Kwota opłaty za wystawienie | Liczba | 0 | Kwota opłaty w walucie sklepu |

### Przebieg płatności

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

W panelu nieopłacone ogłoszenie ma status **Oczekuje na płatność** z przyciskiem **Dokończ płatność**, a lista **Do zrobienia** w Przeglądzie przypomina o tym sprzedawcy.

### Punkty wyzwalania

| Działanie | Przebieg bezpłatny | Przebieg płatny |
|-------|---------------|-------------|
| **Nowy pojazd** | Formularz → Oczekuje na sprawdzenie | Formularz → Szkic → Płatność WC → Oczekuje na sprawdzenie |
| **Odnowienie** (wygasłe) | AJAX → Odnowienie w cyklu życia | AJAX → Płatność WC → Odnowienie w cyklu życia |
| **Wystaw ponownie** (wycofane) | AJAX → Ponowne wystawienie w cyklu życia | AJAX → Płatność WC → Ponowne wystawienie w cyklu życia |

### Produkt WooCommerce

- **Rodzaj:** `WC_Product_Simple` (wirtualny, ukryty)
- **SKU:** `mhm-rentiva-listing-fee`
- **Widoczność:** Ukryty w sklepie (niewidoczny w sklepie ani w wynikach wyszukiwania)
- **Cena:** Odczytywana dynamicznie z ustawień administratora
- **Meta koszyka:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Automatyczne tworzenie:** Tworzony automatycznie przy pierwszym włączeniu funkcji

### Zasada praw nabytych

- Włączenie funkcji nie wpływa na istniejące aktywne pojazdy
- Po wygaśnięciu okresu wystawienia wymagana jest opłata za odnowienie
- Opłaty nie są naliczane wstecz

### Relacja z prowizją

Opłata za wystawienie i prowizja są **od siebie niezależne:**
- Sprzedawca płaci opłatę za wystawienie (z góry, za każde ogłoszenie)
- Sprzedawca płaci prowizję (procentową, od każdej rezerwacji)
- Nie ma między nimi żadnych rabatów ani potrąceń

### Klasa techniczna

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Sprawdza, czy funkcja jest aktywna
- `requires_payment(string $action)` — Określa, czy dla danego działania wymagana jest płatność
- `get_or_create_product()` — Tworzy produkt WC lub zwraca istniejący
- `add_to_cart(int $vehicle_id, string $action)` — Dodaje do koszyka i zwraca adres URL płatności
- `on_order_completed()` — Publikuje pojazd po zrealizowaniu zamówienia

---

## 💵 Prowizja i pozostała kwota {#commission-and-the-remainder}

Te zasady dotyczą pojazdów należących do sprzedawcy. Własne pojazdy witryny podlegają ustawieniu Lite **Płatność pozostałej kwoty** i nie generują prowizji.

- **Pozostała kwota jest zawsze płacona online.** W przypadku pojazdu sprzedawcy klient płaci resztę rezerwacji z zaliczką za pomocą linku do płatności przed końcem okresu bezpłatnego anulowania. Ustawienie Lite **Ustawienia > Rezerwacja > Płatność pozostałej kwoty** dotyczy wyłącznie własnych pojazdów witryny. Transfer sprzedawcy zarezerwowany zbyt późno, by pobrać zaliczkę, jest opłacany w całości. Niezapłacona w terminie pozostała kwota powoduje anulowanie rezerwacji bez zwrotu środków, jak opisano w Lite.
- **Prowizja jest naliczana dla każdego opłaconego zamówienia rezerwacji:** zaliczki, pozostałej kwoty i każdej zmiany ceny, każde jako osobne uznanie, w momencie, gdy zamówienie ma status **Przetwarzanie**. Płatność przy dostawie jest naliczana, gdy zamówienie ma status **Zrealizowano**; jeśli cofniesz takie zamówienie ze statusu Zrealizowano do **Przetwarzanie**, jego prowizja zostaje wstrzymana (płatność uznaje się za jeszcze nieotrzymaną), a notatka do zamówienia informuje, że należy ją zwolnić dopiero po otrzymaniu płatności. Ponowne zrealizowanie zamówienia ją zwalnia.
- **Jeśli zamówienie przestaje być opłacone** (anulowane, wstrzymane, oczekujące lub nieudane) bez pełnego zwrotu środków, jego prowizja zostaje **wstrzymana**: znika z salda sprzedawcy, kwot oczekujących i wypłat oraz pojawia się jako **Wstrzymane** w operacjach na koncie sprzedawcy. Komunikat dla administratora wskazuje zamówienie i oferuje **Zwolnij prowizję**, **Zwróć środki za zamówienie** (w WooCommerce) lub **Otwórz zamówienie**. Pełny zwrot środków sam znosi wstrzymanie. Rezerwacji opłaconej online razem z innymi pozycjami w jednym zamówieniu nie można zaksięgować; komunikat oferuje wtedy **Zamknij bez prowizji**.
- **Rezerwacji z zaangażowanymi środkami nie można przenieść między pojazdami witryny a pojazdami sprzedawcy ani na pojazd innego sprzedawcy.** Można ją przenieść na inne pojazdy tego samego sprzedawcy i zachowuje wtedy swoje warunki.
- **Prowizja jest rejestrowana, gdy licencja wygasła.** Dopóki Pro jest aktywny, uznania, zwroty środków i wstrzymania są zapisywane nawet wtedy, gdy licencja wygasła lub jest odnawiana, więc zarobki sprzedawcy są kompletne, gdy licencja wróci. Wypłaty (wnioski o wypłatę, zestawienia, rozliczanie salda, panel sprzedawcy) nadal wymagają licencji. Pojazd sprzedawcy nadal pobiera pozostałą kwotę online. Zamówienia opłacone, gdy Pro jest dezaktywowany, nie są rejestrowane.

Kwoty znajdziesz w [Wypłaty i księga](/docs/vendor/payouts-ledger) oraz [Stawki prowizji](/docs/vendor/commission-rates).

---

## 🔗 WooCommerce Moje konto — karta Panel sprzedawcy {#my-account-vendor-panel-tab}

Sprzedawca widzi w sekcji Moje konto kartę **Panel sprzedawcy**; otwiera ona stronę panelu sprzedawcy. Wszyscy pozostali widzą **Zostań sprzedawcą** (wniosek), a wnioskodawca widzi **Mój wniosek sprzedawcy**. Stary adres panelu sprzedawcy w sekcji Moje konto przekierowuje na stronę panelu.

---

## Podsumowanie sekcji
- Wnioskami, sprzedawcami, zmianami IBAN-u, prowizją i blokadami zarządzasz na jednym ekranie, **MHM Rentiva > Zarządzanie sprzedawcami**.
- Sprzedawcy pracują w panelu sprzedawcy: przegląd, ogłoszenia, rezerwacje, zarobki i wypłaty, recenzje, wskaźnik zaufania, wiadomości i profil.
- Ostrzeżenia, zawieszenie i **Anuluj i zablokuj** to twoje narzędzia przeciwko łamaniu zasad; sprzedawca widzi ostrzeżenia w panelu.
- Prowizja jest naliczana dla każdego opłaconego zamówienia i wstrzymywana, gdy zamówienie przestaje być opłacone.
- Dokumenty pojazdu sprzedawcy wskazują witrynę jako platformę pośredniczącą i wymieniają sprzedawcę jako właściciela pojazdu.

## Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Dokumenty rezerwacji pojazdu sprzedawcy wskazują witrynę jako platformę pośredniczącą i drukują dane sprzedawcy jako właściciela pojazdu. |
| 03.12.2026 | Pro 6.7.2 | Prowizja rejestrowana po wygaśnięciu licencji; płatność przy dostawie cofnięta do statusu Przetwarzanie jest wstrzymywana; opłacona rezerwacja pozostaje przy swoim sprzedawcy; oczekująca prowizja zwalniana 7 dni po płatności. |
| 02.12.2026 | Pro 6.7.1 | Zatwierdzenie nadaje adres profilu; rola sprzedawcy jest zachowywana po zapisaniu profilu; zlokalizowano kolumnę Status i czas akceptacji umowy. |
| 01.12.2026 | Pro 6.7.0 | Przebudowany panel sprzedawcy (przegląd, ogłoszenia, rezerwacje, zarobki i wypłaty, wskaźnik zaufania, wiadomości, profil), ostrzeżenia witryny, Anuluj i zablokuj oraz karta Zablokowani, zasady zawieszania i ponownej aktywacji, pozostała kwota zawsze płacona online za pojazdy sprzedawców, wstrzymana prowizja. |
| 07.05.2026 | 4.43.0 | Akcja cofnięcia zawieszenia. |
| 06.05.2026 | 4.40.0 | Jednostronicowy ekran Zarządzanie sprzedawcami w React. |
| 01.04.2026 | 4.24.1 | System płatnych ogłoszeń, wyświetlanie pozostałego czasu, link w menu Moje konto. |
| 29.03.2026 | 4.24.0 | System cyklu życia pojazdu. |
| 26.03.2026 | 4.23.0 | Zarządzanie lokalizacjami/trasami transferów sprzedawców i ceny dla poszczególnych tras. |
| 19.03.2026 | 4.21.2 | Role, egzekwowanie własności i szczegóły rejestracji sprzedawców. |
