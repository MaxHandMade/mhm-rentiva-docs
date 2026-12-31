---
id: vip-transfer
title: "Moduł VIP Transfer"
sidebar_label: "VIP Transfer"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w artykule [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Moduł VIP Transfer służy do zarządzania usługami przewozu z kierowcą (transfery lotniskowe, podróże międzymiastowe itp.) oddzielnie od standardowego wynajmu pojazdów. Moduł opiera się na cenach zależnych od trasy i kontroli pojemności.

---

## Miejsca i trasy

W **MHM Rentiva > Lokalizacje** określ obsługiwane punkty i ceny między nimi. Ekran ma dwie karty:

1. **Lokalizacje:** Miejsca, w których transfery się zaczynają lub kończą (Lotnisko, Hotel, Centrum miasta itp.), zobacz [Zarządzanie lokalizacjami](./locations.md).
2. **Trasy:** Połączenie między dwoma miejscami ze stałą ceną lub ceną za kilometr, zakresem cen sprzedawcy i opcją dodania drogi powrotnej w jednym kroku, zobacz [Trasy transferów](./transfer-routes.md).

Nie można usunąć lokalizacji, która jest używana, ani trasy oferowanej przez pojazd.

---

## Pojemność i dopasowanie pojazdów

Najważniejszym czynnikiem w rezerwacjach transferów jest liczba pasażerów i bagażu.
- **Liczba pasażerów:** Filtrowanie odbywa się na podstawie liczby miejsc siedzących podanej w danych pojazdu.
- **Pojemność bagażu:** Liczba bagaży podana w formularzu rezerwacji jest porównywana z pojemnością bagażową pojazdu.

:::warning Ważne
Jeśli pojazd to „VIP Minibus” o pojemności 8 osób, nie pojawi się w wynikach, gdy szuka grupa 10 osób.
:::

---

## Wyszukiwanie oparte na trasach

- Pojazdy są filtrowane na podstawie tras pasujących do wybranego miejsca odbioru i miejsca docelowego.
- Jeśli istnieje cena sprzedawcy, jest ona używana; w przeciwnym razie obowiązuje cena trasy.
- Pojemność pasażerska i bagażowa jest weryfikowana automatycznie.

---

## Co widzi klient

1. **Wyszukiwanie:** [Pasek wyszukiwania](./shortcodes/transfer-search.md) zawiera pola **Od** i **Miejsce docelowe** (z przyciskiem do ich zamiany), **Data**, **Godzina** oraz jeden przycisk **Pasażerowie i bagaż**, który otwiera liczniki dorosłych, dzieci, dużych i małych bagaży.
2. **Wyniki:** [Strona wyników](./shortcodes/transfer-results.md) pokazuje trasę i wyszukiwanie, przycisk **Zmień wyszukiwanie**, filtr typu pojazdu, sortowanie według ceny lub pojemności oraz widok listy lub siatki. Każdy pojazd ma własną kartę z ceną całkowitą, a przy kilku pasażerach także z ceną za osobę. Pojazd od sprzedawcy ma etykietę **Dealer** z nazwą sprzedawcy (odnośnikiem do jego profilu) i oceną.
3. **Usługi dodatkowe i lot:** **Wybierz** otwiera okno **Dokończ swoją podróż**. Przy odbiorze z lotniska najpierw pyta o numer lotu; poniżej wyświetlane są usługi dodatkowe dla transferów wraz z cenami i bieżącą sumą. **Kontynuuj bez usług dodatkowych** pomija usługi opcjonalne; usługi wymagane są nadal dodawane.
4. **Płatność:** Pojazd i jego usługi dodatkowe trafiają do koszyka WooCommerce. Zaliczka jest widoczna w koszyku i przy składaniu zamówienia.
5. **Potwierdzenie:** W panelu administracyjnym pojawia się rezerwacja typu „Transfer”.

Karty [popularnych tras](./shortcodes/popular-routes.md) na stronie głównej prowadzą do tego wyszukiwania z już wybraną trasą.

### Usługi dodatkowe do transferów

Usługa dodatkowa do transferu to zwykła usługa dodatkowa, której typ to **Tylko transfer** lub **Oba**.

- **Maksymalna ilość:** Gdy **Maksymalna ilość** usługi jest większa niż 1, okno pokazuje przełącznik ilości, a cena jest przez nią mnożona. W koszyku i pozycji zamówienia widnieje na przykład „Fotelik dziecięcy × 2”.
- **Fotelik dziecięcy:** Na ekranie edycji usługi zaznacz **Fotelik dziecięcy: przy transferze z dziećmi jest zaznaczony domyślnie**. Gdy wyszukiwanie obejmuje dzieci, ta usługa jest już zaznaczona, z jednym fotelikiem na dziecko do maksymalnej ilości, nawet jeśli jest wymagana. Klient może ją odznaczyć. **Informacja dla klienta** pod tą opcją jest wyświetlana razem z usługą; jeśli zostawisz ją pustą, wyświetlana jest informacja o przepisach (dzieci poniżej 150 cm i 36 kg potrzebują fotelika, a dzieci powyżej 135 cm mogą na tylnym siedzeniu używać pasów bezpieczeństwa).

---

## ✈️ Odbiór z lotniska {#airport-pickup}

Gdy transfer zaczyna się w lokalizacji typu **Lotnisko**, rezerwacja może zawierać numer lotu i bezpłatny czas oczekiwania, a zgłoszone opóźnienie lotu przesuwa odbiór.

### Ustawienia

W **MHM Rentiva > Ustawienia > Ustawienia transferów** sekcja **Odbiór z lotniska** zawiera:

- **Bezpłatny czas oczekiwania (minuty):** Jak długo kierowca czeka bez opłat po godzinie lądowania. 0 oznacza brak bezpłatnego oczekiwania. Maksymalna wartość to 240.
- **Opłata za oczekiwanie po bezpłatnym czasie:** Kwota za każde 15 minut w walucie witryny. Jest wyświetlana wyłącznie informacyjnie i płacona kierowcy; witryna jej nie pobiera. Zostaw pole puste, aby ukryć wiersz z opłatą.
- **Pytaj o numer lotu:** Wyświetla opcjonalne pole numeru lotu.

Zmiany dotyczą tylko nowych rezerwacji. Rezerwacja zachowuje warunki oczekiwania, które zostały pokazane klientowi.

### Co widzi klient

W oknie **Dokończ swoją podróż** przy odbiorze z lotniska wyświetla się **Twój lot** z opcjonalnym polem **Numer lotu** (kod linii lotniczej i numer, na przykład TK 1984). Pod nim klient czyta, że opóźniony lot przesuwa odbiór bez opłat, ile bezpłatnych minut jest wliczonych oraz jaka jest opłata za dalsze oczekiwanie. Numer lotu jest zapisywany w rezerwacji. Jeśli wyłączysz **Pytaj o numer lotu**, numer nie jest ani pobierany, ani przechowywany.

Czas oczekiwania jest blokowany w kalendarzu pojazdu, ale klientowi pokazywana jest godzina zakończenia rezerwacji bez niego.

### Zgłaszanie opóźnienia

Administrator zgłasza opóźnienie w polu **Zgłoś opóźnienie** na ekranie rezerwacji. Pole pojawia się przy odbiorach z lotniska oczekujących lub potwierdzonych, dopóki nie minie planowany czas odbioru powiększony o bezpłatne oczekiwanie. Sprzedawca pojazdu może zrobić to samo za pomocą **Zgłoś opóźnienie** na stronie rezerwacji w panelu sprzedawcy; sprzedawca, którego konto nie jest aktywne, nie może tego zrobić.

1. Wpisz **Nowe przewidywane lądowanie** (datę i godzinę). Data zaczyna się od planowanego dnia; zmień ją, jeśli lądowanie nastąpi po północy. Nie może być wcześniejsza niż planowana.
2. Opcjonalnie dodaj notatkę.
3. Pole pokazuje podgląd nowej godziny odbioru oraz informację, czy **nakłada się** ona na następną rezerwację pojazdu, z uwzględnieniem bufora.
4. **Zapisz opóźnienie.** Rezerwacja jest zapisywana nawet wtedy, gdy się nakłada. **Usuń opóźnienie** przywraca poprzedni stan rezerwacji.

Odbiór i zwrot pojazdu przesuwają się razem w ramach rezerwacji. Do klienta nie jest wysyłany e-mail; **Moje konto** pokazuje planowaną i nową godzinę odbioru. Ręczna zmiana dat rezerwacji lub przypisanie jej innego pojazdu usuwa zapis o opóźnieniu.

### Nakładanie się na następną rezerwację

Gdy opóźnienie nachodzi na następną rezerwację tego samego pojazdu:

- administrator i sprzedawca otrzymują e-mail („Opóźnienie lotu nachodzi na rezerwację #…”),
- na liście rezerwacji pojawia się komunikat, a przy pozycji menu **Rezerwacje** licznik,
- pole **Operacje transferowe** w kokpicie WordPress wyświetla nakładające się rezerwacje i odbiory z lotniska z najbliższych 24 godzin.

Nowe nakładanie się jest zgłaszane również wtedy, gdy powoduje je zmiana bufora.

:::tip Użyj systemowego crona
Sprawdzanie nakładania się i opisane niżej przypomnienia działają na WP-Cron, który uruchamia się tylko wtedy, gdy witrynę odwiedzają użytkownicy. W witrynie o małym ruchu skonfiguruj prawdziwy systemowy cron (na przykład `wp cron event run --due-now` co minutę).
:::

### Przypisanie następnej rezerwacji innego pojazdu

Nakładanie się można rozwiązać, przenosząc następną rezerwację na inny pojazd. Otwórz nakładającą się rezerwację (z ekranu rezerwacji, z listy lub z pola w kokpicie) i wybierz **Przypisz pojazd**. Może to zrobić administrator lub aktywny sprzedawca będący właścicielem pojazdu, w przypadku rezerwacji oczekującej lub potwierdzonej, która jeszcze się nie rozpoczęła.

- Okno wyświetla pasujące pojazdy oznaczone jako **Ta sama klasa** lub **Wyższa klasa**. Pojazdy, które nie pasują, są wymienione w sekcji **Niewyświetlone** wraz z powodem. Pojazd pasuje, gdy należy do tej samej floty (tego samego sprzedawcy lub floty witryny), jest w tym samym mieście, ma taką samą skrzynię biegów i co najmniej tyle samo miejsc, jest tej samej lub wyższej klasy (żaden pojazd o niższej cenie dziennej) i jest wolny w terminie rezerwacji, z uwzględnieniem bufora.
- Płatność klienta i zarobek sprzedawcy nie zmieniają się.
- Klient otrzymuje e-mail z przyciskami **Akceptuję** i **Nie akceptuję**. Przyciski otwierają stronę zatwierdzenia (bez logowania), na której klient udziela odpowiedzi; tę samą odpowiedź można podać w Moim koncie. Odnośnik działa do godziny odbioru.
- Rezerwacja pozostaje **Potwierdzone**, z odznaką obok: **Zmiana pojazdu oczekuje na zatwierdzenie**, **Klient zatwierdził**, **Klient nie zatwierdził** lub **Brak odpowiedzi, nowy pojazd pozostaje**.
- Jeśli klient odmówi, nakładanie się pozostaje otwarte: przypisz inny pojazd lub anuluj rezerwację z pełnym zwrotem środków wykonanym ręcznie. Nic nie jest anulowane ani zwracane automatycznie. Jeśli klient nie odpowie do godziny odbioru, nowy pojazd pozostaje.
- Dwie godziny przed odbiorem, jeśli klient odmówił lub nie udało się wysłać e-maila, zespół otrzymuje e-mail „Zadzwoń do klienta”.
- Jeśli klient nie ma adresu e-mail, potwierdź, że rozmawiałeś z nim telefonicznie, i zaznacz to pole; rezerwacja zostanie oznaczona jako „Potwierdzono telefonicznie (wg oświadczenia)”.

Trzy e-maile (do klienta, do sprzedawcy i administratora oraz przypomnienie o telefonie) można edytować na ekranie szablonów e-mail.

Jeśli dodatek obsługujący odnośnik zatwierdzenia nie jest aktywny (Pro wyłączony lub jego licencja wygasła), odnośnik otwiera zwykłą stronę „Ten odnośnik jest już nieważny.”.

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>OBRAZ WKRÓTCE: Formularz wyszukiwania transferu</strong><br/>
  <em>Widok frontendowy wyszukiwarki transferów.</em>
</div>

---

### Podsumowanie sekcji
- **Transfer** to moduł skupiony na trasach i pojemności.
- **Ceny** mogą być stałe lub zależne od odległości.
- **Limity pojemności** (pasażerowie/bagaż) są automatycznie egzekwowane przez system.
- **Odbiory z lotniska** obsługują numer lotu, bezpłatny czas oczekiwania i zgłoszone opóźnienie lotu; nakładanie się można rozwiązać, przypisując następnej rezerwacji inny pojazd.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Przeprojektowane wyszukiwanie, wyniki i okno usług dodatkowych; ilość usług dodatkowych i ustawienie fotelika dziecięcego; odbiór z lotniska z numerem lotu, czasem oczekiwania, zgłaszaniem opóźnień, ostrzeżeniami o nakładaniu się i zmianą pojazdu; Lokalizacje i Trasy na jednym ekranie. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 26.03.2026 | 4.23.0 | Dodano wyszukiwarkę opartą na trasach, ceny sprzedawców, max_price oraz hierarchię Miasto–Punkt. |
| 18.03.2026 | 4.21.2 | Treść zaktualizowana do modelu hybrydowego. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
