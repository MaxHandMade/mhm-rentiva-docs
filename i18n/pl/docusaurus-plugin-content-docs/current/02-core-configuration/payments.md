---
id: payments
title: "Konfiguracja płatności"
sidebar_label: "Ustawienia płatności"
sidebar_position: 4
slug: /core-configuration/payments
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva opiera swoje operacje finansowe na **WooCommerce**, najpopularniejszej platformie e-commerce na świecie. Dzięki temu możesz korzystać z setek bramek płatności (Stripe, PayPal, iyzico itp.) bez żadnych dodatkowych prac programistycznych.

---

## 💳 Scenariusze przepływu płatności

System obsługuje płatności dwoma głównymi kanałami:

### 1. Płatności na froncie (klient)
Wszystkie transakcje wynajmu dokonywane przez klientów w twojej witrynie przechodzą przez koszyk **WooCommerce**.
- **Proces:** Klient wybiera pojazd > ustawia daty > klika "Wynajmij teraz" > produkt zostaje dodany do koszyka > dane karty są wprowadzane na stronie płatności.
- **Ważna uwaga:** Gdy klient dokona płatności, zamówienie WooCommerce otrzymuje status "Przetwarzanie" lub "Zrealizowano"; w ślad za tym rezerwacja MHM Rentiva automatycznie otrzymuje status "Potwierdzone".
- **Goście:** Odwiedzający, który nie jest zalogowany, może dokonać rezerwacji bez konta. Formularz rezerwacji nie pyta o nic więcej; imię i nazwisko, e-mail i telefon z danych rozliczeniowych na stronie płatności są zapisywane w rezerwacji.

### 2. Wygląd koszyka i strony płatności

Strony koszyka i płatności pokazują nad formularzem WooCommerce kroki rezerwacji oraz podsumowanie wynajmu (pojazd, daty, rozbicie ceny). Kwoty są opisane według tego, co płaci klient:

| Gdzie | Etykieta | Znaczenie |
| :--- | :--- | :--- |
| Koszyk i strona płatności | **Do zapłaty teraz** | Kwota pobierana teraz (zaliczka lub pełna cena; 0 dla [zapytania o wynajem](#pay-at-pickup)). |
| Podsumowanie rezerwacji | **Do zapłaty przy odbiorze** | Pozostała kwota płacona przy wydaniu pojazdu. Gdy pozostała kwota jest płacona online, ten wiersz brzmi zamiast tego na przykład **Online do 24 grudnia 2026 10:00**. |
| Strona podziękowania | **Zaliczka opłacona** / **Zaliczka do wpłaty** | Wiersz zaliczki odzwierciedla stan pieniędzy: płatność otrzymana albo przelew bankowy jeszcze do wysłania. |

Gdy koszyk zawiera wynajem razem z innymi produktami, opcje płatności na stronie płatności używają koloru akcentu karty zaliczki. Dla twórców motywów: w takim przypadku tokeny akcentu `--rvs-*` są deklarowane na `#payment`, więc motyw odczytuje je na `#payment` lub na elemencie poniżej.

### 3. Klasyczna strona koszyka

Gdy koszyk zawiera wynajem, MHM Rentiva pokazuje **klasyczne** strony koszyka i płatności WooCommerce, nawet jeśli twoje strony używają bloku Koszyk lub Zamówienie, tak aby wyświetlić kroki rezerwacji, zaliczkę i pozostałą kwotę. Koszyk zawierający wyłącznie produkty sklepu zachowuje blok Koszyk, a zamówienie bez rezerwacji nadal używa bloku Zamówienie.

- **Ustawienie:** MHM Rentiva > Ustawienia > zakładka Płatność > **Klasyczna strona koszyka** (domyślnie włączone). Wyłącz je tylko wtedy, gdy samodzielnie dostosowałeś blok Koszyk.
- Klasyczny koszyk pozostaje, dopóki ten koszyk nie zostanie opróżniony.
- Jeśli twoja strona koszyka lub zamówienia używa bloku, administrator widzi na ekranach MHM Rentiva i na stronie Wtyczki powiadomienie, które to wyjaśnia. Kliknij **Rozumiem, nie pokazuj tego ponownie**, aby je ukryć; wybór jest zapisywany osobno dla każdego administratora.
- Przy wyłączonym ustawieniu blok Zamówienie może nadal wyświetlać przy wynajmie wszystkie metody płatności, ale metoda niedozwolona dla wynajmu (patrz niżej) zostaje odrzucona po jej wybraniu.

### 4. Płatność za pobraniem nie jest oferowana przy wynajmie

Metoda WooCommerce **Płatność za pobraniem** nigdy nie jest oferowana przy wynajmie: zaliczka zapłacona przy drzwiach nie jest zaliczką, a to, co pozostaje, i tak jest płacone przy odbiorze. Dotyczy to każdego koszyka zawierającego rezerwację, w tym koszyka mieszanego (jedno zamówienie ma jedną metodę płatności). Ustawienie płatności za pobraniem w twoim sklepie nie jest zmieniane, więc zamówienia zawierające wyłącznie produkty sklepu nadal z niej korzystają.

- Jeśli płatność za pobraniem jest jedyną włączoną metodą, klient widzi: "Płatność za pobraniem nie jest oferowana przy wynajmie, a żadna inna metoda płatności nie została jeszcze skonfigurowana. Skontaktuj się z nami, aby dokończyć rezerwację." Włącz inną metodę (karta, przelew bankowy) w WooCommerce > Ustawienia > Płatności.
- Jeśli metoda mimo to zostanie wybrana (na przykład w bloku Zamówienie przy wyłączonym ustawieniu klasycznego koszyka), zostaje odrzucona komunikatem "Płatność za pobraniem nie jest dostępna dla rezerwacji. Wybierz inną metodę płatności." i rezerwacja nie zostaje utworzona.

### 5. Propozycja konta dla gościa

Gdy wynajem znajduje się w koszyku, gość widzi na stronie płatności pole WooCommerce "Utworzyć konto?", nawet jeśli ustawienie twojego sklepu dotyczące tworzenia konta przy składaniu zamówienia jest wyłączone. Samo to ustawienie sklepu nie jest zmieniane, a inne koszyki się do niego stosują. Gość, który utworzy konto, widzi rezerwację w **Moje konto**; gość, który tego nie zrobi, nie ma strony Moje konto, więc rezerwację widzi na stronie podziękowania i w e-mailach.

### 6. Ponowny wybór tego samego pojazdu

Jeśli ten sam pojazd zostanie ponownie wysłany do koszyka z nakładającymi się datami (na przykład klient naciśnie przycisk Wstecz w przeglądarce i ponownie kliknie "Wynajmij teraz"), nowy wybór **zastępuje** wcześniejszą pozycję, zamiast zostać dodany obok niej. Klient widzi: "Twój koszyk zawierał już "Pojazd" na nakładające się daty. Teraz zawiera twój ostatni wybór (data - data)." Kwota nie zostaje podwojona. Inny pojazd lub daty następujące bezpośrednio po sobie (jeden wynajem jest zwracany, gdy następny jest odbierany) pozostają osobnymi pozycjami.

Jeśli koszyk mimo to zawiera ten sam pojazd dwukrotnie na nakładające się daty, strona płatności nie obwinia innego klienta; wyświetla: "Twój koszyk zawiera "Pojazd" więcej niż raz na nakładające się daty. Usuń dodatkową pozycję, aby kontynuować."

Gdy dwóch klientów jednocześnie stara się o te same daty, ten, który przegra, widzi jeden komunikat, że pojazd nie jest już dostępny w tych datach. Na stronie koszyka pozycja zostaje usunięta, a powód jest wyświetlany.

### 7. Płatności w panelu (administrator) i płatności offline
Używane dla rezerwacji tworzonych ręcznie z panelu administracyjnego.
- **Pobranie gotówki:** Jeśli pobierasz gotówkę przy wydaniu pojazdu, możesz oznaczyć ją jako "Płatność offline" w szczegółach rezerwacji.
- **Przelew bankowy:** Działa w integracji z metodą "BACS" (przelew bankowy) w WooCommerce. Po zamówieniu z przelewem strona podziękowania pokazuje kartę **Twój przelew** z numerem zamówienia jako tytułem przelewu, kwotą do wysłania (suma zamówienia naliczona przez WooCommerce, z podatkiem, kuponami i opłatami) oraz kwotą do zapłaty przy odbiorze. Zalogowany klient przesyła potwierdzenie przelewu z poziomu rezerwacji w Moje konto (**Prześlij potwierdzenie**); gość jest proszony o wysłanie potwierdzenia e-mailem, z numerem zamówienia, na adres e-mail sklepu. Rezerwacja zostaje potwierdzona, gdy zatwierdzisz płatność.
  - **Termin płatności:** gdy opcja **Włącz automatyczne anulowanie** jest włączona (Ustawienia > Rezerwacja), karta pokazuje również **Wyślij do dnia** z godziną (czas rezerwacji plus **Termin płatności (minuty)**) oraz zdanie "Jeśli płatność nie zostanie do tego czasu zatwierdzona, rezerwacja zostanie automatycznie anulowana." E-mail z rezerwacją do klienta kończy się tą samą informacją, z datą i godziną ("Wyślij przelew do: …"); jest ona dodawana nawet wtedy, gdy edytowałeś treść e-maila, a także gdy ponownie wysyłasz e-mail z ekranu rezerwacji. Nie jest pokazywana przy przelewie pozostałej kwoty, gdy automatyczne anulowanie jest wyłączone, ani dla rezerwacji, która nie jest anulowana automatycznie (na przykład wprowadzonej ręcznie jako offline lub oczekującej na sprawdzenie zwrotu środków).
  - **Dane Twojego konta (od wersji 6.10.0):** e-mail z potwierdzeniem i rezerwacja w Moje konto pokazują również Twoje konta bankowe, tytuł przelewu i kwotę do wysłania, dla pierwszej płatności i dla pozostałej kwoty.
  - **Plik potwierdzenia:** JPG, PNG lub PDF, do 5 MB (lub do limitu przesyłania serwera, jeśli jest niższy). Większy plik zostaje odrzucony komunikatem "Potwierdzenie jest za duże. Maksymalny rozmiar to 5 MB."
- **Nieopłacone zamówienia:** Zamówienia, za którym nie stoi żadna rezerwacja (na przykład strony płatności, która została przerwana), nie można opłacić, więc żadne pieniądze nie mogą wpłynąć bez rezerwacji.

![Karta przelewu bankowego na stronie podziękowania](/img/docs/screens/thankyou-transfer-send-by.webp)

*Strona podziękowania: dane bankowe i karta przelewu z "Wyślij do dnia"*

### 8. Rezerwacja na jednej stronie {#one-page-booking}

Od wersji 6.10.0. Gdy opcja **Rezerwacja na jednej stronie** w **MHM Rentiva > Ustawienia > zakładka Płatność** jest włączona, przycisk **Zarezerwuj teraz** przy samochodzie z wybranymi datami prowadzi prosto na stronę płatności. Tam klient wybiera daty i dodatki, akceptuje umowę wynajmu, wpisuje swoje dane i płaci. Nie ma osobnego kroku rezerwacji.

- Opcja jest **włączona przy pierwszej instalacji, a wyłączona w witrynie, która już korzysta z MHM Rentiva**, dopóki jej nie włączysz.
- W koszyku jest wtedy jeden wynajem naraz.
- Wynajmy opłacane przy odbiorze, transfery i koszyki z innymi produktami zachowują dwa kroki.

---

## 💰 System zaliczek

MHM Rentiva oferuje zaawansowaną logikę zaliczek (płatności z góry).
- **Konfiguracja:** Ustaw zaliczkę dla każdego pojazdu lub dla całej witryny w MHM Rentiva > Ustawienia > zakładka Płatność: **Rodzaj płatności za wynajem** (*Wymagana pełna płatność*, *Zaliczka (procentowa)* lub [*Płatność przy odbiorze*](#pay-at-pickup)) oraz **Stawka zaliczki (%)**. Pojazd z własną stawką zaliczki używa zamiast tego tej stawki. Domyślna zaliczka dla całej witryny wynosi 10%.
- **Jak to działa:** Jeśli całkowity koszt wynajmu pojazdu wynosi 1000, a zaliczka jest ustawiona na 20%, w koszyku WooCommerce pojawia się tylko 200. Pozostałe 800 jest widoczne jako **Do zapłaty przy odbiorze** lub jako **Online do 24 grudnia 2026 10:00**, gdy pozostała kwota jest płacona online (patrz niżej).
- **Obie części zawsze się sumują.** Pozostała kwota to suma minus zaliczka, więc rezerwacja z zaliczką nigdy nie kosztuje ani grosza więcej niż jej suma.

:::tip Uwaga dla programistów
Do obliczeń zaliczki używana jest klasa `DepositCalculator::calculate_deposit()`. Ta klasa uwzględnia również usługi dodatkowe i podatki.
:::

---

## ⏰ Płatność pozostałej kwoty: przy odbiorze lub online {#remaining-payment}

W przypadku rezerwacji z zaliczką ustawienie **Płatność pozostałej kwoty** decyduje, jak pobierana jest reszta. Ustaw je w **MHM Rentiva > Ustawienia > Zarządzanie rezerwacjami**, w sekcji **Ustawienia zarządzania czasem**.

| Opcja | Co się dzieje |
| :--- | :--- |
| **Przy odbiorze** (domyślnie) | Klient płaci pozostałą kwotę przy wydaniu pojazdu. Tak MHM Rentiva działało zawsze. |
| **Online, przed końcem okresu bezpłatnego anulowania** | Klient płaci pozostałą kwotę przez twoją witrynę, za pomocą odnośnika do płatności, zanim skończy się okres bezpłatnego anulowania. Jeśli do tego czasu nie zostanie zapłacona, rezerwacja zostaje anulowana, a zaliczka nie jest zwracana. |

Okres bezpłatnego anulowania to **Termin anulowania (godziny)** w tej samej sekcji. Termin płatności przypada tyle godzin przed odbiorem.

Gdy zapiszesz ustawienie jako **Online**, powiadomienie wymienia, co ono zmienia: nie możesz już oznaczać pozostałej kwoty jako zapłaconej gotówką dla własnych pojazdów (jest płacona przez odnośnik do płatności), ręczne rezerwacje tych pojazdów są tworzone w pełnej kwocie z odnośnikiem do płatności zamiast płatności offline, a opcja zaliczki nie jest oferowana, gdy do odbioru zostało mniej niż okres anulowania plus 24 godziny.

:::info Istniejące rezerwacje się nie zmieniają
Rezerwacja zapisuje warunki płatności pozostałej kwoty w chwili jej utworzenia: zasadę, liczbę godzin bezpłatnego anulowania i termin. Późniejsza zmiana ustawienia nie wpływa na już istniejące rezerwacje. Rezerwacje utworzone przed wersją 6.5.0 są płacone przy odbiorze, jak dotychczas. Podczas aktualizacji nie jest wykonywany żaden krok w bazie danych.
:::

### Co widzi klient

- **Strona pojazdu:** wiersz zaliczki brzmi "Płatne przy rezerwacji; reszta online przed końcem okresu bezpłatnego anulowania."
- **Koszyk i strona płatności:** wiersz, który wcześniej brzmiał **Do zapłaty przy odbiorze**, brzmi na przykład **Online do 24 grudnia 2026 10:00**, a pod nim znajduje się zdanie: "Jeśli reszta nie zostanie zapłacona do 24 grudnia 2026 10:00, rezerwacja zostanie anulowana, a zaliczka nie zostanie zwrócona." Podsumowanie rezerwacji, karta przelewu bankowego i e-mail z potwierdzeniem używają tego samego sformułowania.
- **Moje konto:** rezerwacja pokazuje termin płatności i przycisk **Zapłać pozostałą kwotę**. Otwiera on zamówienie WooCommerce na zaległą kwotę, płatne dowolną metodą płatności aktywną w twojej witrynie.
- **E-mail:** przypomnienie z kwotą i odnośnikiem do płatności jest wysyłane 24 godziny przed terminem.

Zaliczka jest oferowana tylko wtedy, gdy jest czas na zapłacenie reszty: gdy do odbioru zostało mniej niż liczba godzin bezpłatnego anulowania plus 24 godziny, klient płaci pełną kwotę.

![Karta rezerwacji na stronie pojazdu z resztą płatną online](/img/docs/screens/booking-card-remaining-online.webp)

*Strona pojazdu: karta rezerwacji z zaliczką i "Online do …" dla reszty*

![Zamówienie z resztą płatną online](/img/docs/screens/checkout-remaining-online.webp)

*Zamówienie: podsumowanie rezerwacji z zaliczką, resztą i jej terminem*

![Szczegóły rezerwacji w Moje konto z przyciskiem Zapłać pozostałą kwotę](/img/docs/screens/account-booking-remaining.webp)

*Moje konto > szczegóły rezerwacji: postęp, termin zapłaty reszty i "Zapłać pozostałą kwotę"*

### Co możesz zrobić jako administrator

Na ekranie edycji rezerwacji, w polu **Zarządzanie płatnościami**:

- **Wyślij odnośnik do płatności** wysyła klientowi e-mailem odnośnik do pozostałej kwoty, w dowolnym momencie.
- **Anuluj bez zwrotu środków** pojawia się, gdy czas klienta minął, a pozostała kwota nadal nie jest zapłacona. Wpisz powód (jest wymagany i trafia do historii rezerwacji) i potwierdź. Klient nie otrzymuje zwrotu środków i dostaje ten sam e-mail co przy automatycznym anulowaniu.
- **Oznacz płatność jako otrzymaną**, **Rozlicz pozostałą kwotę** oraz przesyłanie potwierdzenia przez klienta nie są dostępne dla tych rezerwacji, ponieważ każda płatność przechodzi przez zamówienie WooCommerce. Nie jest też dostępne zatwierdzanie potwierdzenia przelewu bankowego.

MHM Rentiva pokazuje także na liście rezerwacji i w kokpicie powiadomienia o przypadkach wymagających twojej uwagi: niezapłacony dług po wydaniu pojazdu, blokada, która wygasła bez zapłaty, płatność, która wpłynęła po anulowaniu, przelew bankowy wciąż oczekujący po terminie oraz ręcznie wprowadzona rezerwacja, za którą nikt nie zapłacił. Każde z nich prowadzi do odpowiednich rezerwacji.

### Co dzieje się w terminie

- Rezerwacja, w której pozostała kwota jest nadal należna, zostaje **anulowana bez zwrotu środków**, i to tylko przed odbiorem. To, co klient zapłacił, zostaje zatrzymane, a klient otrzymuje e-mail o anulowaniu.
- **Wstrzymany przelew bankowy odracza anulowanie.** Zamówienie oczekujące w WooCommerce ze statusem **Wstrzymane** (przelew, którego jeszcze nie potwierdziłeś) nie jest anulowane za ciebie: potwierdź przelew lub użyj **Anuluj bez zwrotu środków**. Zamówienie, które ma tylko status **Oczekuje**, nie odracza anulowania.
- Rezerwacja **nie jest anulowana przez system**, gdy została zmieniona bez prośby klienta (przesunąłeś odbiór, zmieniłeś cenę lub przywróciłeś ją po anulowaniu). Klient otrzymuje e-mail i ma co najmniej 24 godziny na zapłatę lub bezpłatne anulowanie. Potem decyzja należy do ciebie.
- Rezerwacja, której płatności nie da się rozróżnić (zamówienie zawierające również inne pozycje, płatności w więcej niż jednej walucie lub niezgodne zapisy), jest wstrzymywana do twojej decyzji zamiast anulowania, a zwrot środków nie jest wykonywany automatycznie. Rozlicz ją w WooCommerce.
- **Płatność, która wpłynie po anulowaniu, nie jest zaliczana** i nie przywraca rezerwacji. Widzisz w rezerwacji ostrzeżenie z opcjami **Zwróć środki za tę płatność** i **Przywróć rezerwację**, a klient otrzymuje e-mail, że płatność jest sprawdzana.

### Płatność osobno

Rezerwacja, której pozostała kwota jest płacona online, jest opłacana osobno:

- Nie można jej dodać do koszyka zawierającego inne pozycje i nie można niczego dodać obok niej. Klient widzi "Ta rezerwacja jest opłacana osobno. Najpierw dokończ lub usuń pozostałe pozycje w koszyku, a następnie dodaj tę rezerwację ponownie."
- **Na razie nie można z nią używać kuponów:** "Kuponów nie można używać z rezerwacją, której reszta jest płacona online w wyznaczonym terminie."

### E-maile

Do tego procesu należą cztery e-maile do klienta. Każdy ma własny przełącznik **Włączono** w **MHM Rentiva > Ustawienia > Szablony powiadomień** (ich treści nie edytuje się tam): **Przypomnienie o płatności pozostałej kwoty (klient)**, **Anulowano: nie otrzymano pozostałej kwoty (klient)**, **Zmiana rezerwacji: pozostała kwota (klient)** oraz **Płatność otrzymana po anulowaniu (klient)**. E-mail z odnośnikiem do płatności, **Odnośnik do płatności pozostałej kwoty (klient)**, jest wysyłany, gdy naciśniesz **Wyślij odnośnik do płatności**. Zobacz [Szablony powiadomień](./notification-templates.md).

:::info MHM Rentiva Pro
W MHM Rentiva Pro 6.7.0 pojazd sprzedawcy zawsze pobiera pozostałą kwotę online, niezależnie od tego ustawienia. Na stronach dotyczących sprzedawców znajdziesz informacje o tym, co widzą sprzedawcy i ich klienci.
:::

---

## 🤝 Płatność przy odbiorze: bez płatności w witrynie {#pay-at-pickup}

Od wersji 6.9.0. Jeśli pobierasz całą kwotę przy wydaniu pojazdu, wybierz **Płatność przy odbiorze**. Witryna nie prosi wtedy o kartę, przelew bankowy ani zaliczkę. Odwiedzający wysyła **zapytanie o wynajem**, ty je zatwierdzasz lub odrzucasz, a rezerwacja staje się ostateczna, gdy ją zatwierdzisz. Ustawienie jest domyślnie wyłączone.

:::warning Zanim je włączysz
- **Użytkownicy MHM Rentiva Pro: najpierw zaktualizuj Pro do najnowszej wersji**, a następnie włącz tę opcję. Starsza wersja Pro liczy zapytania, za które nikt nie zapłacił, jako przychód.
- Sprawdzaj przychód w **raportach MHM Rentiva**. WooCommerce Analytics liczy również zapytania, które nie zostały jeszcze opłacone.
:::

### Włącz je

1. Przejdź do **MHM Rentiva > Ustawienia > zakładka Płatność** i ustaw **Rodzaj płatności za wynajem** na **Płatność przy odbiorze**.
2. Ustaw **Czas na zatwierdzenie zapytania (godziny)**: domyślnie 24, od 1 do 720. Zapytanie, którego nie zatwierdzisz w tym czasie, zostaje anulowane, pojazd można ponownie wynająć, a klient otrzymuje e-mail. Jeśli odbiór przypada wcześniej, czas kończy się w chwili odbioru.
3. Zapisz. Jeśli ekran informuje, że brakuje strony zamówienia, naciśnij **Utwórz stronę zamówienia**. Jeśli informuje, że strona nie jest opublikowana, otwórz ją przyciskiem **Edytuj stronę** i opublikuj. Bez tej strony odwiedzający nie mogą wysłać zapytania.

Drugie ostrzeżenie pojawia się, gdy któryś z trzech e-maili do klienta dotyczących zapytania jest wyłączony, ponieważ klienci nie otrzymaliby wtedy od ciebie wiadomości.

![Płatność przy odbiorze w ustawieniach płatności](/img/docs/screens/pickup-settings-en.webp)

*Ustawienia > zakładka Płatność z opcją "Płatność przy odbiorze"*

Gdy opcja jest włączona, stawki zaliczki poszczególnych pojazdów, ustawienie **Płatność pozostałej kwoty** oraz **Informacja o przedpłacie** nie są używane dla twoich własnych pojazdów. Nic nie jest usuwane: zaczną działać ponownie, gdy wybierzesz inny rodzaj płatności.

### Czego to dotyczy

Dotyczy to wynajmu **twoich własnych pojazdów**. Poniższe są opłacane jak dotychczas, niezależnie od tego, co tu wybierzesz:

- pojazdy sprzedawców (Pro),
- transfery,
- inne produkty twojego sklepu.

Nie mogą one znajdować się w jednym koszyku z zapytaniem o wynajem. Klient otrzymuje informację, że najpierw musi wysłać lub usunąć zapytanie.

### Co widzi odwiedzający

- **Strona zamówienia:** pojazd, daty i cenę, dane klienta oraz pole **Płatność przy odbiorze** zamiast metod płatności. **Do zapłaty teraz** wynosi 0, a cała kwota jest **Do zapłaty przy odbiorze**. Przycisk brzmi **Wyślij zapytanie o wynajem**.
- **Strona podziękowania:** "Otrzymaliśmy twoje zapytanie", z numerem zapytania, datami i terminem, do którego odpowiesz.
- **Moje konto:** rezerwacja ma status **Oczekuje**, z **Do zapłaty przy odbiorze** pod kwotą. Nie ma przycisku płatności.
- **Kilka pojazdów** można zamówić w jednym zapytaniu. Każdy z nich to osobna rezerwacja: zatwierdzasz, odrzucasz i oznaczasz płatność każdej z nich oddzielnie.

![Zamówienie z zapytaniem o wynajem](/img/docs/screens/pickup-checkout-en.webp)

*Strona zamówienia: zapytanie jest wysyłane bez płatności*

### Odpowiedz na zapytanie

Zapytanie czeka na liście rezerwacji ze statusem **Oczekuje**, a pod statusem widać ostatni termin odpowiedzi. Użyj **Zatwierdź** lub **Odrzuć** w wierszu albo **Zatwierdź zapytanie** i **Odrzuć zapytanie** w polu **Zarządzanie płatnościami** rezerwacji.

- **Zatwierdź** potwierdza rezerwację. Jeśli w międzyczasie daty zostały zajęte, zatwierdzenie zostaje odrzucone z podaniem powodu: najpierw przenieś rezerwację na inne daty lub do innego pojazdu.
- **Odrzuć** anuluje rezerwację. Pojazd można ponownie wynająć.
- **Brak odpowiedzi w terminie:** zapytanie zostaje anulowane samoczynnie. Działa to także wtedy, gdy opcja **Włącz automatyczne anulowanie** jest wyłączona.

Klient otrzymuje po jednym e-mailu w każdym z tych przypadków. Treści znajdziesz w [Szablonach powiadomień](./notification-templates.md).

![Pole Zarządzanie płatnościami dla zapytania](/img/docs/screens/pickup-box-en.webp)

*Ekran edycji rezerwacji: zapytanie czeka na twoją odpowiedź*

### Oznacz płatność

Pobierz kwotę przy wydaniu pojazdu, a następnie naciśnij **Oznacz płatność jako otrzymaną** w polu **Zarządzanie płatnościami**. Od tej chwili rezerwacja jest liczona jako przychód.

- Zatwierdzona rezerwacja **nie jest anulowana z powodu braku płatności**. Po upływie czasu odbioru lista i pole pokazują **Nie oznaczono płatności**, dopóki jej nie oznaczysz.
- **Oznaczone przez pomyłkę?** Naciśnij **Cofnij oznaczenie płatności**. Status rezerwacji się nie zmienia, a rezerwacja przestaje być liczona jako przychód. Jest to możliwe, dopóki nie zarejestrowano zwrotu środków.
- Ceny opłaconej rezerwacji nie można zmienić. Najpierw cofnij oznaczenie.
- **Zwrot środków przekazujesz do rąk własnych.** Rejestrujesz go w rezerwacji; żadne pieniądze nie są przesyłane automatycznie, ponieważ witryna nigdy ich nie pobrała.

### Ochrona przed fałszywymi zapytaniami

Wysłanie zapytania nic nie kosztuje, a blokuje pojazd do czasu twojej odpowiedzi, dlatego istnieje limit zapytań, na które nikt nie odpowiedział:

- 5 dla tego samego adresu e-mail lub konta, 10 dla tego samego adresu internetowego,
- 10 pojazdów w jednym zapytaniu.

Liczą się również zapytania, które wygasły bez odpowiedzi w ciągu ostatnich 7 dni. Jeśli w ciągu ostatnich 7 dni zapytania zostały odrzucone z powodu limitu, ich liczba jest wyświetlana pod ustawieniem.

To spowalnia nadużycia, ale nie jest pełną ochroną. Aby zwiększyć ochronę, wyłącz składanie zamówień przez gości w **WooCommerce > Ustawienia > Konta i prywatność**.

:::note Witryny za serwerem proxy lub CDN
Jeśli twoja witryna działa za serwerem proxy, takim jak Cloudflare, wszyscy odwiedzający mogą wyglądać tak, jakby łączyli się z adresu proxy. Sieć hotelowa lub biurowa również współdzieli jeden adres. Programiści mogą wskazać zaufane nagłówki proxy za pomocą filtra `mhmrentiva_trusted_proxy_ip_headers` i zmienić limity za pomocą `mhmrentiva_pickup_request_limits`; 0 wyłącza limit.
:::

### Zanim wrócisz do starszej wersji

MHM Rentiva 6.8.x nie obsługuje zapytań: liczyłoby je jako przychód i mogłoby anulować te, które nie są opłacone. Zanim wrócisz, wybierz inny rodzaj płatności, zapisz, odpowiedz na oczekujące zapytania i oznacz otrzymane płatności.

---

## 🧾 Informacja o przedpłacie przy składaniu zamówienia

Od wersji 6.6.0 możesz pokazać klientowi kwotę przedpłaty, na którą się zgadza, zanim złoży rezerwację. Funkcja jest domyślnie wyłączona; włącz ją i wybierz tekst lub pole wyboru w sekcji **Informacja o przedpłacie** w [Ustawieniach rezerwacji](./booking-settings.md#-prepayment-notice).

- Informacja znajduje się nad przyciskiem potwierdzającym rezerwację przy składaniu zamówienia oraz na stronie płatności rezerwacji opłacanej później. Kwota to kwota należna teraz: zaliczka w przypadku rezerwacji z zaliczką, w przeciwnym razie pełna cena.
- Nie jest pokazywana, gdy klient płaci pozostałą kwotę.
- Przy opcji **Klient zaznacza pole wyboru** rezerwacji nie można złożyć, dopóki pole nie zostanie zaznaczone.
- Każde wyświetlenie jest zapisywane wraz z rezerwacją i pojawia się w jej polu **Dokumenty** (zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md)). Jeśli twój motyw usuwa informację ze strony, zapis brzmi "niezweryfikowane".
- Gdy w koszyku jest wynajem, zamówienie pozostaje na klasycznej stronie, więc informacja się tam pojawia. Płatność wysłana bezpośrednio do WooCommerce Store API, z pominięciem strony, musi potwierdzić przedpłatę w żądaniu, gdy włączony jest tryb pola wyboru.

---

## 🔎 Anulowane opłacone zamówienia i sprawdzanie zwrotu środków {#-cancelled-paid-orders-and-refund-review}

Gdy anulujesz opłacone zamówienie w WooCommerce, rezerwacja zostaje anulowana razem z nim, a jeśli zamówienie nadal zawiera pieniądze, które można zwrócić, rezerwacja trafia do **sprawdzenia zwrotu środków**. Od wersji 6.6.0.

- Otrzymujesz jeden e-mail, do zamówienia dodawana jest notatka, a historia rezerwacji to rejestruje. Sprawdzenie jest tym samym, które opisano w sekcji **Wymaga sprawdzenia** na stronie [Rezerwacje](../03-features-usage/bookings.md#cancellation-and-refund): zwróć środki za zamówienie (w zamówieniu współdzielonym tylko za pozycję tej rezerwacji) lub zamknij sprawdzanie opcją **Zwrot środków nie przysługuje** z podaniem powodu.
- Sprawdzanie, które już zamknąłeś opcją "Zwrot środków nie przysługuje", nie jest otwierane ponownie; zamiast tego do zamówienia dodawana jest notatka, a do dziennika wpis.
- Jeśli zamówienie zostanie przywrócone, gdy sprawdzanie jest otwarte, sprawdzanie pozostaje otwarte.
- **Sprawdzanie co godzinę.** Raz na godzinę wtyczka szuka anulowanych zamówień, które nadal zawierają opłacone pieniądze, w tym zamówień anulowanych przed tą wersją. Nigdy nie zmienia statusu rezerwacji. Po aktualizacji do 6.6.0 pierwsze sprawdzenia obejmują także starsze anulowane zamówienia, więc możesz otrzymać po jednym e-mailu o sprawdzeniu dla każdego z nich.
- **Powiadomienie.** Gdy rezerwacje czekają, lista rezerwacji i kokpit pokazują stałe powiadomienie, na przykład "1 rezerwacja czeka na sprawdzenie zwrotu środków: zawiera opłacone pieniądze, które wymagają twojej decyzji", z odnośnikiem do przefiltrowanej listy.

### Jedno zamówienie z kilkoma rezerwacjami lub produktami

Od wersji 6.10.0 anulowanie jednej rezerwacji takiego zamówienia **zwraca tylko przypadającą na nią część**, przez metodę płatności zamówienia. Pozostałe rezerwacje i produkty pozostają bez zmian. Gdy tej części nie da się ustalić z całą pewnością, nic nie jest zwracane automatycznie: rezerwacja czeka w **Wymaga sprawdzenia**, a jej pole **Zwrot środków** podaje, co zrobić. Kroki opisano na stronie [Rezerwacje](../03-features-usage/bookings.md#shared-orders).

### Zwrot środków wysłany, ale brakuje go w zamówieniu {#refund-without-record}

Może się zdarzyć, że metoda płatności wyśle zwrot środków, ale WooCommerce nie może go zapisać w zamówieniu. Od wersji 6.10.0 pole **Zwrot środków** rezerwacji pokazuje wtedy **Zwrot środków został wysłany, ale w zamówieniu nie ma jego zapisu**, a MHM Rentiva nie rozpoczyna w tym zamówieniu kolejnego zwrotu.

**Nie zwracaj środków ponownie.** Sprawdź zwrot w swojej metodzie płatności, a następnie zapisz go ręcznie w zamówieniu WooCommerce.

---

## ⏱️ Termin płatności i metoda płatności

- **Termin płatności jest liczony od czasu rezerwacji** i zapisywany wraz z rezerwacją. Automatyczne anulowanie odczytuje ten zapisany czas. Klient, którego karta zostanie odrzucona i który przejdzie na przelew bankowy, otrzymuje dłuższy termin, nigdy krótszy. Przelewy bankowe używają ustawienia **Czas na płatność przelewem bankowym (minuty)**, jeśli je ustawisz (zobacz [Ustawienia rezerwacji](./booking-settings.md)).
- **Przelew bankowy nigdy nie czeka dłużej niż do odbioru** (od wersji 6.10.0). Gdy odbiór następuje przed upływem terminu płatności, czas kończy się w chwili odbioru.
- **Wyświetlana jest rzeczywista metoda płatności.** Pole **Zarządzanie płatnościami** i lista rezerwacji pokazują metodę płatności zamówienia WooCommerce, na przykład nazwę twojej bramki przelewu bankowego, zamiast ogólnego "Online".
- **Ekran zamówienia WooCommerce** nie wyświetla już wewnętrznych kluczy MHM Rentiva wśród pól własnych; odnośnik **Rezerwacja: #N** prowadzi do rezerwacji.

:::note Aktualizacja z wcześniejszej wersji
Rezerwacje otwarte przed aktualizacją mogą jednorazowo zostać anulowane kilka minut wcześniej niż oczekiwano, ponieważ termin jest teraz liczony od czasu rezerwacji.
:::

---

## 🔄 Zmiany cen i ponawiane płatności {#price-changes-and-retries}

Od wersji 6.7.0:

- **Otwarty koszyk podąża za aktualną ceną.** Jeśli zmienisz [kalendarz cen](../03-features-usage/pricing-calendar.md), gdy wynajem czeka w koszyku, koszyk przechodzi na nową cenę. Jeśli suma się zmieniła lub zaliczka nie jest już możliwa, zamówienie zostaje jednorazowo odrzucone komunikatem "Cena twojego wynajmu się zmieniła. Sprawdź nową sumę.", a klient widzi nową sumę przed zapłatą. Pojazd, którego ceny nie da się obliczyć, jest wymieniany z nazwy.
- **Limity dni wynajmu obowiązują także w koszyku i przy składaniu zamówienia.** Jeśli podniesiesz minimum po dodaniu wynajmu, jego pozycja zostaje usunięta z koszyka z komunikatem. Opłacone zamówienie nigdy nie jest odrzucane, a transfery są z tego wyłączone.
- **Po odrzuconej płatności** klient może spróbować ponownie z tą samą zaliczką lub przełączyć się między **Zaliczka** a **Pełna płatność**. Nowe zamówienie otrzymuje własną rezerwację. Nieopłacona pierwsza rezerwacja zostaje anulowana, jej historia odnotowuje numer nowego zamówienia, a klient nie otrzymuje e-maila o anulowaniu.
- **Zaliczka nie jest już pobierana**, gdy do terminu płatności pozostałej kwoty zostało mniej niż godzina, także na stronie płatności zamówienia. Klient płaci wtedy pełną kwotę.
- **Przycisk zamówienia czeka** po przełączeniu przez klienta między zaliczką a pełną płatnością, aż nowa suma pojawi się na stronie. W koszyku z innymi produktami pozostaje wybrana **Zaliczka**.
- **Wynajem opłacony w całości** jest zapisywany bez pozostałości zaliczki, na ekranie rezerwacji i w umowie wynajmu.
- **Gdy zamówienie się nie powiedzie lub zostanie wstrzymane,** trwający wynajem zachowuje swój status, anulowana rezerwacja pozostaje anulowana, a płatność zarejestrowana przez ciebie ręcznie zostaje zachowana. Do zamówienia dodawana jest notatka.

---

## 🔁 Szczegóły płatności, które warto znać

- **Odrzucona karta nie anuluje rezerwacji.** Rezerwacja czeka na płatność, a klient może zapłacić ponownie przez odnośnik WooCommerce **Zapłać**. Zostaje ona automatycznie anulowana tylko wtedy, gdy płatność nie wpłynie w czasie określonym w **Termin płatności (minuty)** (zobacz [Ustawienia rezerwacji](./booking-settings.md)).
- **Transfer zarezerwowany zbyt późno na zaliczkę** (Pro): gdy pozostała kwota za pojazd jest płacona online, transfer, którego początek przypada wcześniej niż liczba godzin bezpłatnego anulowania plus 24 godziny, jest opłacany w całości, tak jak wynajem. Dotyczy to także pojazdu sprzedawcy, który zawsze pobiera pozostałą kwotę online.
- **Przeniesienie rezerwacji do innego pojazdu**, gdy płatność zaliczki jest jeszcze w toku (na przykład wstrzymany przelew bankowy), zachowuje warunki płatności rezerwacji, a pozostała kwota nie przepada. Przeniesienie między twoimi własnymi pojazdami a pojazdami sprzedawców czeka, aż płatność zostanie zakończona lub jej zamówienie anulowane.
- **Zamówienie na pozostałą kwotę rozlicza saldo tylko nowymi pieniędzmi.** Płatność przez aktualny odnośnik rezerwacji, na pełną należną kwotę, zamyka saldo. Nieaktualny odnośnik lub zamówienie opłacone ponownie po wcześniejszej płatności pozostawia saldo bez zmian i dodaje do rezerwacji ostrzeżenie, dopóki nie klikniesz **Sprawdzone**.
- **Sklepy wprowadzające ceny bez podatku:** gdy cena rezerwacji zostanie zmieniona po opłaceniu zaliczki, pozostała kwota uwzględnia podatek od zaliczki, a zwroty środków są liczone bez podatku, gdy MHM Rentiva oblicza, ile pieniędzy zatrzymano.
- **Transfer w koszyku** pokazuje swoją trasę i godzinę odbioru, bez daty zwrotu.
- **Strona podziękowania anulowanego lub zwróconego wynajmu** nie informuje już, że rezerwacja została przyjęta, i nie pokazuje już danych bankowych do zapłaty.

---

## 🛠️ Obsługiwane metody płatności

Wszystkie wtyczki zgodne z WooCommerce działają z MHM Rentiva. Najczęściej używane:
- **Globalne:** Stripe, PayPal, Square.
- **Lokalne (Turcja):** iyzico, PayTR, Param.

---

![Ustawienia > zakładka Ustawienia płatności](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Ustawienia > zakładka Płatność — ekran ustawień zaliczki i innych ustawień*

---

---

### Podsumowanie sekcji
- **WooCommerce jest wymagane** do płatności na froncie.
- Wynajem korzysta z klasycznych stron koszyka i płatności; **płatność za pobraniem** nie jest oferowana przy wynajmie.
- Funkcja **Zaliczka** pozwala pobierać płatności z góry.
- Dla rezerwacji tworzonych ręcznie dostępna jest obsługa płatności **Offline**.
- **Płatność przy odbiorze** przyjmuje zapytania o wynajem bez płatności w witrynie.
- Ustawienie **Płatność pozostałej kwoty** pozwala pobrać resztę po zaliczce online, przed końcem okresu bezpłatnego anulowania.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Rezerwacja na jednej stronie; anulowana rezerwacja zwraca swoją część wspólnego zamówienia; zwroty bez zapisu; dane bankowe w e-mailu i w Moje konto; czas na przelew kończy się w chwili odbioru. |
| 29.12.2026 | 6.9.0 | **Płatność przy odbiorze**: zapytania o wynajem bez płatności w witrynie. |
| 27.12.2026 | 6.8.0 | Kilka rezerwacji lub produktów w jednym zamówieniu: anulowanie jednej nigdy nie powoduje zwrotu środków za zamówienie; zwróć środki za pozycję rezerwacji. |
| 23.12.2026 | 6.7.0 | Zmiany cen w otwartym koszyku, limity dni wynajmu przy składaniu zamówienia, ponawianie odrzuconej płatności, spóźnione zaliczki oraz zamówienia nieudane lub wstrzymane. |
| 14.12.2026 | 6.6.0 | Informacja o przedpłacie, sprawdzanie zwrotu środków za anulowane opłacone zamówienia, sprawdzanie co godzinę i powiadomienie, termin płatności liczony od czasu rezerwacji, rzeczywista metoda płatności i uporządkowany ekran zamówienia WooCommerce. |
| 03.12.2026 | 6.5.2 | Termin płatności na karcie przelewu bankowego i w e-mailu z rezerwacją; limit rozmiaru potwierdzenia. |
| 02.12.2026 | 6.5.1 | Opcje płatności w koszyku mieszanym używają koloru akcentu karty zaliczki. |
| 01.12.2026 | 6.5.0 | Dodano ustawienie płatności pozostałej kwoty (przy odbiorze lub online), opis tego, co dzieje się w terminie, zasadę płatności osobno, odrzuconą kartę, przeniesienie pojazdu i uwagi dotyczące podatku. |
| 18.11.2026 | 6.4.0 | Dodano ustawienie klasycznej strony koszyka, etykiety strony płatności, zasadę dotyczącą płatności za pobraniem, propozycję konta dla gościa i kartę przelewu bankowego. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 18.03.2026 | 4.21.2 | Zaktualizowano treść do modelu hybrydowego. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
