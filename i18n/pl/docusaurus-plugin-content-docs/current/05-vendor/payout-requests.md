---
id: payout-requests
title: "Wnioski o wypłatę"
sidebar_label: "Wnioski o wypłatę"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełne porównanie znajdziesz w [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Gdy platforma sprzedawców jest aktywna, wypłacaniem sprzedawcom zarobionych przez nich kwot zarządzasz na ekranie **MHM Rentiva > Wnioski o wypłatę**.

:::info MHM Rentiva nie przesyła pieniędzy
Płatność wysyłasz z własnego banku na numer IBAN widoczny we wniosku. Zatwierdzenie wniosku w MHM Rentiva jedynie odnotowuje, że zapłaciłeś: sprzedawca otrzymuje potwierdzenie e-mailem, a kwota zostaje odjęta od jego salda.
:::

---

## 📅 Przebieg wniosku o wypłatę

1. **Wniosek:** sprzedawca prosi o wypłatę w panelu sprzedawcy (**Zarobki i wypłaty > Poproś o wypłatę**). Kwota musi osiągnąć minimalną kwotę wypłaty, a sprzedawca musi mieć zapisany numer IBAN. Sprzedawca może mieć jednocześnie tylko jeden otwarty wniosek. Wniosek może też otworzyć administrator: gdy sprzedawca zostaje anulowany i zablokowany, całe pozostałe saldo trafia do jednego wniosku, bez minimum (jest on oznaczony jako **Wniosek zamykający**).
2. **Weryfikacja:** oczekujące wnioski widzisz na ekranie.
3. **Płatność:** wysyłasz kwotę ze swojego banku.
4. **Zatwierdzenie:** zatwierdzasz wniosek i wpisujesz numer przelewu nadany przez bank. Zostaje wystawione potwierdzenie, a wniosek otrzymuje status **Zapłacono**.

### Ekran
- **Karty:** **Oczekujące wnioski**, **Suma oczekujących**, **Wypłacono w tym miesiącu** i **Najdłużej oczekujące**.
- **Zakładki:** **Oczekuje**, **Zapłacono**, **Odrzucono**, **Niepowodzenie** i **Wszystko**, z wyszukiwaniem sprzedawców i przyciskiem **Pobierz jako CSV**.
- **Tabela:** wniosek, sprzedawca, kwota, dostępne saldo, IBAN, data, status oraz przyciski **Zatwierdź** i **Odrzuć**. Wniosek bez numeru IBAN wyświetla *Brak IBAN* i zawiera link do strony sprzedawcy, gdzie możesz uzyskać dane bankowe.
- **Zatwierdzanie:** okno pokazuje sprzedawcę, kwotę i IBAN (wyświetlenie numeru IBAN jest rejestrowane). Zaznaczasz *Wysłałem kwotę na ten IBAN z własnego banku* i możesz dodać **Numer referencyjny przelewu**, który zostanie wydrukowany na potwierdzeniu. Przycisk **Zatwierdź i wyślij potwierdzenie** kończy operację. Zaznacz kilka wierszy i użyj **Zatwierdź zaznaczone**, aby zatwierdzić je razem.
- **Odrzucanie:** wymagany jest **Powód odrzucenia**. Kwota pozostaje na saldzie sprzedawcy; sprzedawca otrzymuje powód e-mailem i widzi go w panelu.
- **Wstrzymane wypłaty:** dopóki opcja **Ustawienia > Platforma sprzedawców > Wypłaty dla sprzedawców > Wstrzymaj wszystkie wypłaty dla sprzedawców** jest włączona, nie można niczego zatwierdzić, o czym informuje ekran. **Minimalna kwota wypłaty** znajduje się w tej samej sekcji.

## 🏧 Parametry obliczania zarobków

System uwzględnia następujące pozycje:
- **Całkowita opłata za wynajem:** kwota netto za wynajem pojazdu.
- **Prowizja platformy:** część zatrzymywana przez administratora.
- **Dodatkowe przychody:** dodatkowy dochód z usług takich jak ubezpieczenie, fotelik dziecięcy itp.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Obraz wkrótce: lista wniosków o wypłatę</strong><br/>
  <em>Tutaj pojawi się ekran zarządzania wypłatami MHM Rentiva.</em>
</div>

---

## 📄 Zestawienia wypłat (v4.61.0)

Gdy zatwierdzasz wypłatę, system automatycznie generuje **zestawienie wypłaty** (_hakediş makbuzu_) za okres, którego dotyczy ta wypłata. Zestawienie ma **kolejny numer** (np. `MKB-2026-0001`) i w momencie zatwierdzenia zostaje zamrożone jako **niezmienny zapis** — nigdy nie jest później nadpisywane, więc zawsze odzwierciedla kwoty z chwili wypłaty dla sprzedawcy.

Zestawienie zawiera każdy ruch w księdze w danym okresie — zarobki i ewentualne kary — wraz z sumami za okres i wypłaconą kwotą. Sprzedawca automatycznie otrzymuje **e-mail** z linkiem, dzięki któremu może je wyświetlić i wydrukować w swoim panelu.

### Gdzie je znaleźć

- **Administrator:** numer zestawienia i link **Zobacz** pojawiają się na ekranie **Wnioski o wypłatę** obok zatwierdzonej wypłaty.
- **Sprzedawca:** zestawienie pojawia się we wnioskach o wypłatę sprzedawcy (**Pokwitowanie**), a e-mail prowadzi bezpośrednio do niego (otwierane w ramach własnej sesji sprzedawcy w panelu).

### Rozbicie prowizji

Każda pozycja zarobku w zestawieniu pokazuje pełny podział, dzięki czemu sprzedawca widzi dokładnie, jak obliczono jego kwotę netto:

| Kolumna | Znaczenie |
| :--- | :--- |
| **Brutto** | Całkowita kwota rezerwacji przed potrąceniem prowizji. |
| **Prowizja** | Stawka platformy i potrącona kwota (np. `%20 · 400.00`). |
| **Netto** | Kwota faktycznie zarobiona przez sprzedawcę (Brutto − Prowizja). |

Wiersz okresu **„Łącznie potrącona prowizja”** sumuje prowizję ze wszystkich zarobków w zestawieniu. Pozycje kar i zwrotów środków wyświetlają „—” w kolumnach Brutto/Prowizja (nie naliczana jest od nich prowizja). Zestawienia wystawione **przed v4.61.0** nie zawierały tych szczegółów i pokazują tylko kwotę netto.

**Zwroty środków w okresie.** Zwroty środków dla klientów są osobną pozycją, **Zwroty środków w okresie**, i nie są liczone jako kary. Wcześniejsze zestawienie pokazuje każdy zwrot środków jeden raz. Sumy pozostają bez zmian.

### Oznakowanie zestawienia

Zestawienie zawiera dane identyfikacyjne Twojej firmy. W **Ustawienia → Platforma sprzedawców → Zestawienie wypłaty** możesz ustawić:

- Nazwę firmy, adres, urząd skarbowy i numer podatkowy, telefon oraz e-mail
- **Logo** firmy
- Własną **notę w stopce** (np. zastrzeżenie prawne)

Oznakowanie jest stosowane **w momencie wyświetlania zestawienia**, więc zmiana tych ustawień od razu odzwierciedla się na każdym zestawieniu — również na tych już wystawionych.

---

## 🛠️ Infrastruktura techniczna

Wszystkie zapisy zarobków są przechowywane atomowo w tabeli `mhmrentiva_ledger`. Zwrot środków jest zapisywany jako obciążenie sprzedawcy, którego uznanie odwraca. Zestawienia są przechowywane jako niezmienna migawka w rekordzie zatwierdzonej wypłaty i renderowane na żądanie.

---

### Podsumowanie sekcji
- **Wypłata** to system zarządzający zarobkami sprzedawców.
- **Śledzenie salda** jest automatycznie aktualizowane po każdej rezerwacji.
- **Wnioski** są finalizowane po zatwierdzeniu przez administratora.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Zwroty środków dla klientów są osobną pozycją Zwroty środków w okresie w zestawieniu wypłaty. |
| 01.12.2026 | Pro 6.7.0 | Udokumentowano ekran Wnioski o wypłatę: wysyłasz płatność, zatwierdzasz z numerem referencyjnym przelewu lub odrzucasz z podaniem powodu, zatwierdzanie zbiorcze, CSV, wnioski zamykające, jeden otwarty wniosek na sprzedawcę. |
| 29.06.2026 | 4.61.0 | Udokumentowano zestawienia wypłat (numerowane, do druku), rozbicie prowizji i oznakowanie zestawień. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 18.03.2026 | 4.21.2 | Utworzono nowy dokument. |
