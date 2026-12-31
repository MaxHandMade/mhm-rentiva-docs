---
id: vehicle-settings
title: "Ustawienia pojazdów"
sidebar_label: "Ustawienia pojazdów"
sidebar_position: 6
slug: /core-configuration/vehicle-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Strona Ustawienia pojazdów to centrum sterowania, w którym definiujesz zarówno strukturę danych (skrzynia biegów, rodzaj paliwa, numer rejestracyjny itp.), jak i sposób prezentacji pojazdów w Twojej flocie. Zarządzasz nią w dwóch głównych zakładkach w menu **MHM Rentiva > Ustawienia pojazdów**.

---

## 1. Definicje pól

W tej zakładce określasz, które pola danych są aktywne dla każdej karty pojazdu i strony szczegółów, a które są wymagane.

### 🏠 Szczegóły pojazdu
Zarządzaj danymi technicznymi wyświetlanymi na kartach pojazdów i stronach szczegółów:
- **Podstawowe szczegóły:** cena dzienna, numer rejestracyjny, model, rok modelowy, marka, zaliczka i status dostępności.
- **Cechy i własne szczegóły:** przebieg, liczba miejsc, rodzaj skrzyni biegów, pojemność silnika, kolor, liczba drzwi i rodzaj paliwa.

### ⚙️ Cechy pojazdu
Wybierz wyposażenie komfortowe, w które wyposażone są pojazdy (klimatyzacja, ABS, wspomaganie kierownicy, Bluetooth itp.), i dodaj własne cechy.

### 🎒 Wyposażenie pojazdu
Zarządzaj akcesoriami fizycznymi dostępnymi w pojeździe (koło zapasowe, apteczka, urządzenie lokalizacyjne GPS itp.).

### ➕ Dodawanie własnych pól
Chcesz dodać pole, które nie jest wstępnie zdefiniowane w systemie? Wpisz wybraną etykietę w polu „Nazwa własnego szczegółu”, wybierz typ danych (tekst, liczba itp.) i utwórz własne pola techniczne.

---

### 🖼️ OBRAZ: DEFINICJE PÓL POJAZDU
*(Zrzut ekranu zakładki MHM Rentiva > Ustawienia pojazdów > Definicje pól)*

---

## 2. Opcje wyświetlania

Ta zakładka kontroluje układ i widoczność zdefiniowanych pól w interfejsie frontendowym (widocznym dla użytkowników).

### 🔄 Widoczne elementy karty i kolejność
- **Przeciągnij i upuść:** określ, które informacje pojawiają się jako pierwsze na kartach pojazdów (strona z listą), przeciągając i upuszczając elementy.
- **Ukryj:** usuń niechciane elementy z listy „Widoczne elementy”, klikając przycisk `x` obok nich.

### 🌟 Wyróżnione cechy
Na stronach szczegółów pojazdu, niezależnie od tabeli specyfikacji technicznych, zarządzaj kolejnością i obecnością cech wyróżnionych u góry (pola z wyróżnionymi ikonami).

### 📊 Ustawienia tabeli porównawczej
Gdy użytkownik korzysta z funkcji porównywania pojazdów, wybierz indywidualnie, które szczegóły, cechy lub elementy wyposażenia są porównywane w tabeli.

---

### 🖼️ OBRAZ: USTAWIENIA WYŚWIETLANIA I KOLEJNOŚCI
*(Zrzut ekranu zakładki MHM Rentiva > Ustawienia pojazdów > Opcje wyświetlania)*

---

## 💡 Uwagi techniczne i zalecenia

:::important Bezpieczeństwo danych
Jeśli wyłączysz pole w „Definicje pól”, dane wprowadzone wcześniej dla tego pola **nie zostaną usunięte** — zostaną jedynie ukryte przed użytkownikami. Dane pojawią się ponownie po ponownym włączeniu pola.
:::

- **Kolejność:** kolejność ustalona metodą przeciągnij i upuść dotyczy tabel pojazdów, widoków list oraz list na stronie „Moje konto”.
- **Ikony:** system automatycznie przypisuje odpowiednie ikony do standardowych cech i wyposażenia.

### Podsumowanie sekcji
- **Definicje pól:** określają, jakie dane są zbierane.
- **Opcje wyświetlania:** określają, jak i w jakiej kolejności dane są prezentowane.
- **Własne pola:** pozwalają dodać nieograniczoną liczbę szczegółów technicznych.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Szczegółowo dodano definicje pól i opcje wyświetlania. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
