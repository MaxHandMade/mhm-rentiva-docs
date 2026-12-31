---
id: rental-documents
title: "Dokumenty wynajmu"
sidebar_label: "Dokumenty wynajmu"
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Od wersji 6.6.0
Dokumenty wynajmu są nowością w wersji 6.6.0. Domyślnie wszystko tutaj jest wyłączone lub puste; aktualizacja niczego nie zmienia, dopóki tego nie włączysz.
:::

:::caution Zastrzeżenie
MHM Rentiva to oprogramowanie. Zapisuje i wystawia dokumenty, ale Twoje obowiązki prawne pozostają po Twojej stronie. Poproś prawnika o sprawdzenie treści umowy i informacji, których używasz.
:::

MHM Rentiva może przechowywać zapieczętowany zapis tego, o czym klient został poinformowany i co zaakceptował, a także stanu, w jakim pojazd został wydany i zwrócony. Z tymi zapisami pracujesz na ekranie rezerwacji, w dwóch polach: **Dokumenty** oraz **Wydanie i zwrot pojazdu**.

Najpierw skonfiguruj dane firmy i okres przechowywania: zobacz [Ustawienia rezerwacji](../02-core-configuration/booking-settings.md), sekcja **Dane firmy i dokumentacja rezerwacji**. Dokumenty identyfikują Twoją firmę za pomocą tych danych. Informacje o tureckich przepisach dotyczących wynajmu z 2027 roku znajdziesz w [Tureckie przepisy dotyczące wynajmu 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Co jest przechowywane

Dokument jest **zapieczętowany** w chwili utworzenia: jego treść zostaje utrwalona i otrzymuje odcisk cyfrowy, więc nie można jej później zmienić. Korekta nigdy nie nadpisuje dokumentu; otwiera nową wersję, a wcześniejsza wersja pozostaje w dokumentacji.

| Dokument | Kiedy jest tworzony |
| :--- | :--- |
| **Informacja o przedpłacie** | Za każdym razem, gdy informacja jest wyświetlana przy składaniu zamówienia (gdy informacja o przedpłacie jest włączona). Zapis zawiera wersję tekstu, kwotę, tryb, informację, czy klient zaznaczył pole wyboru, oraz czy strona rzeczywiście ją wyświetliła. |
| **Umowa wynajmu** | Gdy klient akceptuje treść umowy przy składaniu zamówienia (włączona opcja **Wymagaj umowy wynajmu**). Zaakceptowany przez klienta tekst zostaje zapieczętowany wraz z danymi firmy, najemcy, pojazdu, datami, miejscami odbioru i zwrotu, usługami dodatkowymi, sumami oraz warunkami anulowania. |
| **Protokół wydania pojazdu** | Gdy wystawisz go z pola **Wydanie i zwrot pojazdu**. |
| **Protokół zwrotu pojazdu** | Gdy wystawisz go z pola **Wydanie i zwrot pojazdu**. |

:::note Niezapisane rezerwacje
Rezerwacja, która nie została jeszcze zapisana, nie ma dokumentów. Pole **Dokumenty** wyświetla komunikat „Najpierw zapisz rezerwację: dokumenty są wystawiane dla zapisanej rezerwacji”. Zapisz rezerwację, a następnie wystaw dokumenty.
:::

## Pole Dokumenty

![Pole Dokumenty w rezerwacji: informacja o przedpłacie, umowa wynajmu, protokół wydania pojazdu i wiersz Okres przechowywania](/img/docs/screens/booking-documents-box.webp)

Pole **Dokumenty** znajduje się w kolumnie bocznej ekranu rezerwacji. Wyświetla:

- **Informacja o przedpłacie:** każde wyświetlenie, z wersją tekstu i informacją, czy została pokazana na stronie płatności („Wyświetlane na stronie płatności”), czy potwierdzona bez weryfikacji strony („Potwierdzono; nie zweryfikowano wyświetlenia na stronie”). Strona nie jest weryfikowana, gdy Twój motyw usuwa hook informacji na stronie zamówienia.
- **Umowa wynajmu:** wersja, moment akceptacji przez klienta, informacja, czy została zaakceptowana online („Zaakceptowano online”), czy podpisana na papierze, stan przekazania, odcisk cyfrowy oraz wiersz **Okres przechowywania**.
- **Protokoły wydania i zwrotu** wraz z ich wersjami i stanem przekazania.

### Pieczętowanie umowy

Zaakceptowany tekst umowy jest pieczętowany automatycznie w chwili utworzenia rezerwacji. Jeśli pieczętowanie się nie powiedzie, płatność i tak zostanie zrealizowana, a pole wyświetli przycisk **Zapieczętuj**; naciśnij go, aby zapieczętować tekst zaakceptowany przez klienta. Rezerwacja bez zapisu akceptacji (umowa była wyłączona lub rezerwację wprowadził personel) nie ma kopii do przekazania, a pole wyjaśnia dlaczego.

### Przekazanie kopii najemcy

- **Przekaż kopię** wysyła zapieczętowaną umowę do najemcy e-mailem (szablon e-maila **Kopia umowy wynajmu (klient)**).
- **Drukuj** otwiera widok do druku. Po przekazaniu dokumentu naciśnij **Oznacz jako przekazane**, aby to zapisać.
- Rezerwację bez adresu e-mail można przekazać wyłącznie w formie papierowej.
- Jeśli pojazd, daty lub suma zmieniły się po akceptacji przez najemcę, kopia zawiera aneks **Zmiany po akceptacji**, pokazujący obie wartości. Ta sama zmiana jest dodawana tylko raz.

Każde przekazanie jest zapisywane: „Wysłano e-mailem”, „Przekazano w formie papierowej” lub informacja, że e-maila nie udało się wysłać.

- Jeśli pojazd, daty lub suma zmieniły się po akceptacji przez najemcę, a lista zmian nie została jeszcze zapisana, otwarcie widoku **Drukuj** nie zapisuje jej już automatycznie. Strona ostrzega „Nie przekazuj tej kopii” i oferuje przycisk **Zapisz i drukuj**, który zapisuje listę i ponownie otwiera umowę wraz z nią.
- Kopia papierowa jest potwierdzana (**Oznacz wydrukowaną umowę i protokół jako przekazane** w polu **Wydanie i zwrot pojazdu**, **Oznacz jako przekazane** w polu **Dokumenty**) tylko wtedy, gdy lista zmian jest zapisana, a kopia została wydrukowana po ostatniej zmianie. W przeciwnym razie zobaczysz polecenie, aby otworzyć widok druku, wybrać **Zapisz i drukuj**, przekazać tę kopię, a następnie potwierdzić; jeśli kopia została wydrukowana przed zmianą, wydrukuj ją ponownie. Kopia wysłana e-mailem sama zapisuje listę, tak jak wcześniej.
- Rezerwacja w koszu nie otrzymuje protokołu odbioru ani zwrotu, kopii umowy ani zapisu przekazania. Najpierw ją przywróć; potem można ją ponownie edytować.

### Tryb testowy

Gdy tryb testowy e-maili jest włączony (zobacz [Konfiguracja e-maili](../02-core-configuration/email-configuration.md)), kopia wysłana z pola trafia wyłącznie na Twój adres testowy. Pole wyświetla „Wysłano w trybie testowym — nie dotarło do najemcy”. Kopia wysłana w trybie testowym nie jest liczona jako przekazana: gdy wyłączysz tryb testowy, najemca nadal otrzyma prawdziwą kopię. Wydanie wykonane w trybie testowym pozostawia notatkę w historii rezerwacji.

## Pole Wydanie i zwrot pojazdu

![Zakładka Wydanie w polu Wydanie i zwrot pojazdu, przed wystawieniem protokołu](/img/docs/screens/booking-handover-form.webp)

![Zakładka Zwrot, z wartościami z wydania obok wartości przy zwrocie](/img/docs/screens/booking-return-tab.webp)

Pole **Wydanie i zwrot pojazdu** ma zakładki **Wydanie** i **Zwrot**. Działa bez ponownego zapisywania rezerwacji, a każda zakładka pokazuje, w jaki sposób najemca otrzyma protokół.

**Protokół wydania.** Wprowadź godzinę i miejsce, przebieg, poziom paliwa lub naładowania, istniejące uszkodzenia i usterki pojazdu, kontrolę wyposażenia (niezaznaczony element jest zapisywany jako brakujący), kierowców (imię i nazwisko oraz informację, czy prawo jazdy zostało okazane i uprawnia do prowadzenia pojazdu; numery praw jazdy nie są zapisywane), pracownika oraz notatkę. Jedna czynność przekazuje najemcy najpierw kopię umowy, a następnie protokół. Jeśli rezerwacja nie ma zapisu akceptacji, aby kontynuować, podajesz powód, który zostaje wpisany do protokołu. Przy wystawianiu możesz też ustawić status rezerwacji na „w trakcie”. Notatki o uszkodzeniach i usterkach są wielowierszowe: podziały wierszy są zachowywane w protokole i na wydrukowanej kopii („Miejsce na pojeździe” pozostaje jednym wierszem).

**Protokół zwrotu.** Pokazuje wartości z wydania obok wartości przy zwrocie. Uszkodzenia z wydania są oznaczone jako „przy wydaniu”, a nowe uszkodzenia są dodawane. **Zwrot bezkontaktowy (najemca zostawił pojazd)** zapisuje, kiedy najemca zostawił pojazd; jeśli protokół nie zostanie wysłany e-mailem, pole Cię ostrzeże. Możesz zapisać przedmioty znalezione w pojeździe i ustawić rezerwację jako zakończoną. Protokół zwrotu wymaga protokołu wydania, który najemca otrzymał; bez niego podajesz powód, który zostaje wpisany do protokołu.

**Przekazanie.** Wybierz e-mail, kopię drukowaną lub oba sposoby. W przypadku wydruku umowa, aneks i protokół drukują się na jednej stronie, a **Oznacz wydrukowaną umowę i protokół jako przekazane** zapisuje je razem. Do czasu potwierdzenia przekazania pole wyświetla „Zamknięty, jeszcze nieprzekazany najemcy” wraz z przyciskami **Wyślij e-mailem** i **Drukuj**.

**Korekty.** Przekazanego protokołu nie można edytować. **Wprowadź korektę (otwiera wersję N)** otwiera nową wersję; powody z wcześniejszej wersji są przenoszone, a wcześniejsza wersja pozostaje ważna do czasu wystawienia nowej. Anulowana rezerwacja lub rezerwacja ze zwrotem środków nie może otrzymać nowego protokołu.

Szablony e-maili to **Protokół wydania pojazdu (klient)** i **Protokół zwrotu pojazdu (klient)**; zawierają kanał zgłaszania zastrzeżeń, który ustawisz jako kontakt w razie awarii i wypadku.

Na wąskich ekranach skróty poziomu paliwa (ćwierć, połowa, trzy czwarte i pełny) przenoszą się razem do następnego wiersza (od wersji 6.6.1).

## Pojazdy sprzedawców (Pro)

Gdy pojazd należy do sprzedawcy w **MHM Rentiva Pro**, dane firmy w jego dokumentach nadal są danymi witryny. Dokumenty opatrują blok witryny nagłówkiem **Platforma pośrednicząca** i dodają wiersz **Właściciel pojazdu** z danymi sprzedawcy: imieniem i nazwiskiem właściciela konta (lub nazwą wyświetlaną), miastem oraz urzędem skarbowym i 10-cyfrowym numerem podatkowym. Numer 11-cyfrowy jest osobistym numerem identyfikacyjnym i nigdy nie trafia do dokumentu najemcy. Dane są oświadczeniem samego sprzedawcy i nie są weryfikowane; właściciel konta to pole płatności, więc wyświetlane imię i nazwisko to te, które wprowadził sprzedawca. Wiersz zostaje utrwalony w chwili zapieczętowania dokumentu.

W polu **Dokumenty** personel widzi komunikat: „Ten pojazd należy do sprzedawcy. Dane firmy w jego dokumentach są danymi witryny”. Witryny bez sprzedawców nie zauważą żadnej zmiany. Działa to nadal po wygaśnięciu licencji.

## Blokada przechowywania

Gdy wartość **Przechowuj dokumenty rezerwacji (lata)** jest większa od 0, rezerwacja, która doszła do skutku, jest przechowywana w całości do końca ustawionego przez Ciebie okresu przechowywania. Rezerwacja dochodzi do skutku, gdy najemca otrzymał dokument albo gdy została opłacona, a następnie potwierdzona, jest w trakcie lub zakończona.

**Co robi blokada:**

- Rezerwacji nie można przenieść do kosza ani usunąć; odnośniki do kosza i usuwania nie są wyświetlane.
- Żądanie usunięcia danych osobowych jej nie anonimizuje. Żądanie zostaje zamknięte z informacją, że rezerwacja jest przechowywana do określonej daty; ponów żądanie po tej dacie.
- Działania masowe **Przenieś do kosza**, **Usuń trwale** i **Opróżnij kosz** pomijają zablokowane rezerwacje, a komunikat podaje, ile z nich zachowano: „N rezerwacji przechowywanych do końca ustawionego okresu przechowywania (najwcześniej: data)”.
- Wpisy dziennika e-maili dotyczące rezerwacji również są zachowywane (zobacz [Prywatność i dane osobowe](./privacy-personal-data.md)).

**Kiedy się zaczyna i kończy.** Okres jest liczony od ostatniego dokumentu lub od momentu, w którym rezerwacja po raz pierwszy spełniła warunki (w przypadku rezerwacji istniejących przed aktualizacją — od końca wynajmu). Zmniejszenie liczby lat nie skraca istniejącej daty; zwiększenie wydłuża ją, licząc od ostatniego dokumentu. Raz rozpoczęta blokada pozostaje, nawet jeśli status lub płatność zostaną później cofnięte.

**Wiersz Okres przechowywania.** Pole **Dokumenty** wyświetla datę: „przechowywana do” danej daty. Jest ona widoczna tylko wtedy, gdy rezerwacja jest zablokowana; niezablokowana rezerwacja nie pokazuje daty przechowywania.

### Odblokowanie z podaniem powodu

Administrator może nacisnąć **Zdejmij blokadę przechowywania**, wpisać **Powód** i potwierdzić przyciskiem **Zdejmij blokadę**. Używaj tego tylko wtedy, gdy dokumentów nie trzeba już przechowywać, na przykład na podstawie decyzji sądu lub urzędu, albo gdy rezerwację omyłkowo oznaczono jako opłaconą. Zdjęcie blokady jest zapisywane wraz z Twoim nazwiskiem, czasem i powodem, a do historii rezerwacji dodawana jest notatka. Nie można tego zrobić, gdy wynajem jest w trakcie; zrób to po zwrocie pojazdu. Jeśli później zostanie zapieczętowany nowy dokument, blokada wraca.

:::caution Usuwanie wtyczki
Jeśli usuniesz MHM Rentiva z włączoną opcją **USUŃ WSZYSTKIE DANE PRZY ODINSTALOWANIU**, rezerwacje objęte jeszcze ustawionym okresem przechowywania zostaną zachowane wraz z ich zapisami. Raport z odinstalowania poda ich liczbę. Pozostałe dane zostaną usunięte jak zwykle. Zobacz [Konserwacja](../02-core-configuration/maintenance.md).
:::

Otwarcie strony druku umowy nie przywraca zdjętej blokady; robi to tylko zapisanie. Gdy zapisanie listy zmian przywróciłoby blokadę, informuje o tym tekst nad przyciskiem **Zapisz i drukuj** (od wersji 6.6.1).

## Rezerwacje, których dane osobowe zostały usunięte

Gdy dane osobowe rezerwacji zostały usunięte, jej pola nie mają przycisków i wyświetlają komunikat: „Dane osobowe tej rezerwacji zostały usunięte; nie można wystawić nowego dokumentu”. Jeśli w tym momencie wysyłana była kopia, a usunięcie nastąpiło wcześniej, e-mail zostaje wysłany, ale przekazanie nie jest zapisywane, o czym informuje komunikat. Żądanie usunięcia danych, które nadejdzie podczas wysyłania dokumentu, wstrzymuje rezerwację na około dwie minuty („To żądanie jest nadal przetwarzane. Spróbuj ponownie za kilka sekund”), a następnie jest wykonywane ponownie.

### Podsumowanie sekcji
- Dokumenty tworzy się na ekranie rezerwacji (**Dokumenty**, **Wydanie i zwrot pojazdu**); zapieczętowanego dokumentu nigdy się nie edytuje, można go jedynie skorygować nową wersją.
- Przekaż każdy protokół e-mailem lub w formie papierowej; tryb testowy nigdy nie jest liczony jako przekazanie.
- Gdy wartość **Przechowuj dokumenty rezerwacji (lata)** jest większa od 0, rezerwacji, które doszły do skutku, nie można usunąć ani zanonimizować do końca ustawionego okresu przechowywania. W razie konieczności zdejmij blokadę, podając powód.
- Niezapisane rezerwacje i rezerwacje, których dane osobowe zostały usunięte, nie otrzymują nowych dokumentów.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Notatki o uszkodzeniach i usterkach w protokołach wydania i zwrotu są wielowierszowe. |
| 15.12.2026 | 6.6.1 | Strona druku umowy niczego nie zapisuje i nie przywraca zdjętej blokady przechowywania; **Zapisz i drukuj** zapisuje listę zmian; kopia papierowa jest potwierdzana tylko z aktualnymi zmianami; rezerwacja w koszu nie otrzymuje dokumentu ani zapisu przekazania; skróty paliwa przenoszą się razem na wąskich ekranach. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Utworzono stronę: pole dokumentów, protokoły wydania i zwrotu, pojazdy sprzedawców, blokada przechowywania. |
