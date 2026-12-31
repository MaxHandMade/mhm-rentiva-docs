---
id: commission-rates
title: "Konfiguracja stawek prowizji"
sidebar_label: "Stawki prowizji"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ten dokument wyjaśnia, w jaki sposób MHM Rentiva ustala, **która stawka prowizji** ma zastosowanie do danej rezerwacji, oraz gdzie w wp-admin znajduje się każdy z czterech ekranów konfiguracji. Informacje o tym, jak powstaje, jest rozliczany i wypłacany wynikowy wpis `commission_credit` w rejestrze, znajdziesz w [Wypłaty i rejestr](/docs/vendor/payouts-ledger).
:::

# 💰 Konfiguracja stawek prowizji

Prowizja jest zapisywana dla każdego opłaconego zamówienia rezerwacji (zaliczka, pozostała kwota, zmiana ceny), gdy zamówienie ma status **Przetwarzanie**; płatność za pobraniem jest zapisywana, gdy zamówienie ma status **Zrealizowano**. Zobacz [Zarządzanie sprzedawcami](/docs/vendor/vendor-management#commission-and-the-remainder).

Każda opłacona rezerwacja pojazdu sprzedawcy generuje uznanie prowizji dla sprzedawcy, który jest właścicielem tego pojazdu, niezależnie od tego, kto utworzył rezerwację. Pojazdy należące do samej witryny, a nie do sprzedawcy, nie generują prowizji. **Stawka** używana w tym obliczeniu jest ustalana według 4-poziomowej hierarchii — wygrywa najbardziej szczegółowy poziom, który ma wartość, a każdy pusty poziom po prostu przekazuje decyzję do następnego.

---

## 🏗️ 1. Hierarchia stawek

| Priorytet | Poziom | Gdzie się ją ustawia | Dotyczy |
|---|---|---|---|
| 1 (najwyższy) | **Nadpisanie dla pojazdu** | Brak ekranu; tylko stawka zapisana wcześniej w pojeździe | Pojedynczego pojazdu |
| 2 | **Nadpisanie dla sprzedawcy** | Zarządzanie sprzedawcami → strona sprzedawcy → karta Prowizja → pole **Stawka sprzedawcy** | Wszystkich rezerwacji jednego sprzedawcy (chyba że obowiązuje nadpisanie dla pojazdu) |
| 3 | **Próg rabatu wolumenowego** | Zarządzanie sprzedawcami → zakładka Prowizja → „Progi rabatu wolumenowego” | Sprzedawców, których rozliczony przychód z ostatnich 30 dni przekracza próg |
| 4 (najniższy) | **Stawka globalna** | Zarządzanie sprzedawcami → zakładka Prowizja → bieżąca stawka | Domyślnej stawki dla całej platformy; zawsze zdefiniowana |

:::tip Jak działa „puste”
Pozostawienie pustego pola nadpisania dla pojazdu lub dla sprzedawcy **nie** oznacza „0% prowizji” — oznacza „brak nadpisania na tym poziomie, sprawdź następny poziom niżej”. Dosłowne `0` to rzeczywiste, celowe nadpisanie (0% prowizji dla tego pojazdu/sprzedawcy).

Ostrzeżenie „Prowizje sprzedawców nie są rejestrowane: nie ustawiono stawki prowizji platformy.” jest ukryte w witrynie, która nie ma sprzedawców.
:::

---

## 🚗 2. Nadpisanie na poziomie pojazdu

W tej wersji żaden ekran nie pozwala ustawić stawki dla pojedynczego pojazdu. Stawka zapisana wcześniej w pojeździe jest nadal respektowana i ma pierwszeństwo przed wszystkimi innymi poziomami; pojazd bez takiej stawki przechodzi do stawki na poziomie sprzedawcy. Aby wynegocjować stawkę dla jednego sprzedawcy, użyj opisanego poniżej nadpisania na poziomie sprzedawcy.

---

## 🧑‍💼 3. Nadpisanie na poziomie sprzedawcy

**Lokalizacja:** Zarządzanie sprzedawcami → **Aktywni sprzedawcy** → **Szczegóły** → karta **Prowizja** → pole **Stawka sprzedawcy**.

Ustaw wartość procentową, aby zastosować stałą stawkę prowizji do wszystkich rezerwacji tego sprzedawcy (każdego pojazdu bez własnego nadpisania). Pozostaw puste, aby użyć progu rabatu wolumenowego sprzedawcy lub stawki globalnej.

Używaj tego przy indywidualnie negocjowanych umowach ze sprzedawcami, bez konieczności zmieniania każdego wystawianego przez nich pojazdu.

---

## 📉 4. Progi rabatu wolumenowego

**Lokalizacja:** Zarządzanie sprzedawcami → zakładka **Prowizja** → sekcja **Progi rabatu wolumenowego**.

Sprzedawcy bez ręcznego nadpisania automatycznie otrzymują rabat od stawki globalnej, gdy ich **rozliczony przychód netto** z ostatnich 30 dni przekroczy próg. Zawsze istnieją dokładnie **3 progi** — wartości progów i wysokości rabatów (w punktach procentowych) można edytować, ale nie można dodawać ani usuwać progów.

| Domyślny próg | Próg przychodu z 30 dni | Rabat |
|---|---|---|
| 1 | 30 000 | −6 punktów |
| 2 | 15 000 | −4 punkty |
| 3 | 5 000 | −2 punkty |

Przykład: przy powyższych wartościach domyślnych sprzedawca, którego rozliczony przychód z ostatnich 30 dni wynosi 18 000, otrzymuje rabat progu 2 (−4 punkty) od stawki globalnej.

---

## 🌐 5. Stawka globalna

**Lokalizacja:** Zarządzanie sprzedawcami → zakładka **Prowizja** → górna sekcja.

Domyślna stawka dla całej platformy. To jedyny poziom, który zawsze ma wartość — jest to podstawa, do której wraca każda rezerwacja, gdy nie obowiązuje ani nadpisanie dla pojazdu, ani nadpisanie dla sprzedawcy, ani rabat progowy. Jej zmiana tworzy nową wersję polityki stawek; istniejące, już uznane rezerwacje zachowują stawkę, według której zostały pierwotnie obliczone (zobacz [Wypłaty i rejestr](/docs/vendor/payouts-ledger), aby dowiedzieć się, jak migawki stawek chronią wcześniejsze transakcje przed późniejszymi zmianami stawek).

---

## 📐 6. Przykład krok po kroku

Rezerwacja zostaje zarejestrowana dla pojazdu, którego sprzedawca nie ma nadpisania na poziomie sprzedawcy, ale sam pojazd ma ustawione nadpisanie `4%`:

1. **Nadpisanie dla pojazdu** → `4%` jest obecne → **używana jest ta stawka**, żaden niższy poziom nie jest sprawdzany.

Gdyby ten sam pojazd nie miał nadpisania, ale sprzedawca miał nadpisanie `10%`:

2. **Nadpisanie dla pojazdu** → puste → przejście dalej.
3. **Nadpisanie dla sprzedawcy** → `10%` jest obecne → **używana jest ta stawka**.

Gdyby ani pojazd, ani sprzedawca nie mieli nadpisania, a rozliczony przychód sprzedawcy z 30 dni wynosiłby 20 000 (przekraczając próg 15 000):

4. **Nadpisanie dla pojazdu** → puste → przejście dalej.
5. **Nadpisanie dla sprzedawcy** → puste → przejście dalej.
6. **Próg rabatu wolumenowego** → pasuje próg 2 → używana jest stawka globalna pomniejszona o 4 punkty.

---

## Podsumowanie sekcji
- Hierarchia zawsze daje wartość — puste pole oznacza „sprawdź następny poziom”, nigdy „0%”.
- Nadpisania dla **pojazdu** i **sprzedawcy** służą do jednorazowych, negocjowanych ustaleń.
- **Progi** automatycznie nagradzają sprzedawców o dużym wolumenie, bez ręcznej pracy dla każdego sprzedawcy.
- **Stawka globalna** to stała wartość zapasowa i jedyny poziom, który nigdy nie może być pusty.

## Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Ostrzeżenie o niezarejestrowanych prowizjach sprzedawców jest ukryte w witrynie bez sprzedawców. |
| 01.12.2026 | Pro 6.7.0 | Prowizja jest zapisywana dla każdego opłaconego zamówienia, gdy zamówienie ma status Przetwarzanie (płatność za pobraniem: Zrealizowano). Pole stawki sprzedawcy znajduje się na karcie Prowizja sprzedawcy; żaden ekran nie ustawia stawki dla pojedynczego pojazdu. |
| 18.11.2026 | Pro 6.5.0 | Uznanie trafia do sprzedawcy, który jest właścicielem zarezerwowanego pojazdu; własne pojazdy witryny nie zapisują prowizji. |
| 07.07.2026 | Niewydana | Wersja początkowa — opisuje ekrany administracyjne nadpisania dla pojazdu, nadpisania dla sprzedawcy i progów rabatu wolumenowego. |
