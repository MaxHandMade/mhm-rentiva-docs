---
id: transfer-routes
title: "Trasy transferów i zarządzanie trasami"
sidebar_label: "Trasy transferów"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Trasy to połączenia między dwoma miejscami wraz z ceną przejazdu. Zarządzasz nimi na karcie **Trasy** ekranu Lokalizacje: **MHM Rentiva > Lokalizacje**, a następnie **Trasy**.

Nie ma już osobnej pozycji menu Trasy transferów. Stara zakładka w przeglądarce prowadząca do niej otwiera kartę Trasy. Miejsca łączone przez trasę definiuje się na drugiej karcie, zobacz [Zarządzanie lokalizacjami](./locations.md).

---

## Karta Trasy

Nad listą znajdują się trzy karty: liczba tras (i ile z nich jest wyróżnionych), liczba tras, do których przypisano pojazdy (i ile jest tych pojazdów), oraz liczba tras wycenianych za kilometr (i ile ma stałą cenę).

Listę możesz przeszukiwać i filtrować według lokalizacji lub wyróżnienia. Filtr lokalizacji wybrany na karcie Lokalizacje jest wyświetlany jako „Lokalizacja: …” z odnośnikiem do jego usunięcia. Każdy wiersz pokazuje trasę, jej odległość i czas, cenę, maksymalną cenę sprzedawcy oraz liczbę pojazdów. Kliknij liczbę pojazdów, aby wyświetlić listę pojazdów oferujących tę trasę.

Trasa, której lokalizacja wyjazdu lub przyjazdu została później zamknięta dla transferów, pozostaje na liście z oznaczeniem „Lokalizacja niedostępna dla transferów” i nie pojawia się w wynikach wyszukiwania.

---

## Dodawanie lub edycja trasy

Użyj formularza obok listy. Trasa ma następujące pola:

- **Wyjazd** i **Przyjazd:** Wyświetlane są tylko lokalizacje otwarte dla transferów.
- **Odległość (km)** i **Czas trwania (min):** Obie wartości muszą być większe od zera.
- **Wycena:** **Stała cena** lub **Za kilometr**.
- **Cena:** Stała cena lub cena za km.
- **Minimalna cena sprzedawcy** (stała cena) lub **Cena minimalna** (za kilometr): Najniższa cena, jaką może ustalić sprzedawca. Pozostaw puste, aby nie ustalać minimum. Na trasie wycenianej za kilometr jest to również najmniejsza kwota, jaką płaci klient.
- **Maksymalna cena sprzedawcy:** Najwyższa cena, jaką sprzedawca może ustalić na tej trasie. Pozostaw puste, aby nie ustalać limitu. Nie może być niższa niż cena ani minimum.
- **Wyróżnienie:** Wyświetla trasę na początku sekcji [popularnych tras](./shortcodes/popular-routes.md).
- **Dodaj także trasę powrotną** (tylko nowe trasy): Tworzy również trasę z miejsca przyjazdu do miejsca wyjazdu z tą samą odległością, czasem trwania i cenami. Opcja jest niedostępna, gdy trasa powrotna już istnieje. Jeśli nie można dodać trasy powrotnej, żadna z tras nie zostanie zapisana.

Na trasie wycenianej za kilometr formularz wyświetla podgląd, np. „12 km × 1.50 = 18.00. Klient widzi 18.00.”, i informuje, kiedy zamiast tego obowiązuje cena minimalna.

Trasa musi mieć cenę. Pusta cena jest odrzucana, więc trasa nie może już przypadkiem stać się darmowa. Cena 0 wpisana przez ciebie samodzielnie zostaje zachowana.

### Reguły wymuszane przez formularz

- Miejsce wyjazdu i przyjazdu muszą być różne.
- Druga trasa między tymi samymi dwoma miejscami w tym samym kierunku jest odrzucana. Trasa powrotna jest osobną trasą.
- Maksymalna cena sprzedawcy nie może być niższa niż cena ani cena minimalna.

---

![Karta Trasy](/img/docs/screens/routes-tab.webp)

*Karta Trasy: formularz trasy wycenianej za kilometr, z podglądem i opcją „Dodaj także trasę powrotną”*

![Karta Trasy z otwartą listą pojazdów](/img/docs/screens/routes-vehicle-list.webp)

*Karta Trasy: lista pojazdów trasy otwarta z kolumny Pojazdy*

---

## Usuwanie trasy

Nie można usunąć trasy, którą pojazdy nadal oferują lub dla której mają ustaloną cenę. Przycisk **Usuń** jest nieaktywny, a serwer odrzuca żądanie. Najpierw usuń trasę z tras transferowych pojazdu; liczba pojazdów w wierszu wyświetla listę tych pojazdów.

---

## Ceny sprzedawców

W konfiguracji z wieloma sprzedawcami każdy sprzedawca ustala własną cenę dla obsługiwanych tras w zakresie, który zdefiniowałeś:

- Podczas tworzenia trasy ustalasz cenę, **Minimalna cena sprzedawcy** oraz **Maksymalna cena sprzedawcy**.
- Sprzedawca wpisuje cenę z tego zakresu w formularzu zgłoszenia pojazdu.
- Wyszukiwanie transferów używa ceny sprzedawcy. Jeśli sprzedawca jej nie ustalił, używana jest cena trasy.

---

## Wyszukiwanie transferów

Gdy klient wyszukuje transfer, wyszukiwane są trasy pasujące do wybranego miejsca wyjazdu i przyjazdu, a pojazdy przypisane do tych tras są filtrowane według liczby pasażerów i pojemności bagażu. Można porównywać ceny różnych sprzedawców dla tej samej trasy. Samo wyszukiwanie opisano w artykule [Transfer VIP](./vip-transfer.md).

---

### Podsumowanie sekcji
- Definiuj **trasy** między miejscami otwartymi dla transferów.
- Wybierz **stałą cenę** lub **cenę za kilometr** oraz zakres cen sprzedawcy.
- Użyj opcji **Dodaj także trasę powrotną**, aby utworzyć oba kierunki naraz.
- Nie można usunąć trasy oferowanej przez pojazd.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Trasy przeniesiono na kartę Trasy ekranu Lokalizacje; dodano trasę powrotną, podgląd ceny za kilometr i listę pojazdów; nie można usunąć używanej trasy; trasy w obrębie tego samego miejsca i zduplikowane są odrzucane; pusta cena jest odrzucana. |
| 23.04.2026 | 4.27.2 | Dokumentację zsynchronizowano z bieżącym wydaniem wtyczki. |
| 26.03.2026 | 4.23.0 | Dodano model cen sprzedawców, max_price, silnik wyszukiwania oparty na trasach oraz hierarchię Miasto–Punkt. |
| 19.03.2026 | 4.21.2 | Utworzono przewodnik po trasach transferów (zarządzanie trasami). |
