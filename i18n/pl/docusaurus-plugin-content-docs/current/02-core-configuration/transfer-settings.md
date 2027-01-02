---
id: transfer-settings
title: "Ustawienia transferów"
sidebar_label: "Ustawienia transferów"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełne porównanie znajdziesz w artykule [Wersje — Lite i Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Zakładka Ustawienia transferów służy do konfigurowania płatności, stawek zaliczki, własnych rodzajów lokalizacji oraz zasad odbioru z lotniska dla usług transferów VIP. Przejdziesz do niej przez zakładkę **MHM Rentiva > Ustawienia > Ustawienia transferów**.

---

## 🛠️ Narzędzia szybkiego dostępu

W prawym górnym rogu strony znajdują się dwa przyciski skrótów:

- **Zarządzaj lokalizacjami:** Otwiera zakładkę **Lokalizacje** na ekranie Lokalizacje, na której definiujesz lotniska, hotele lub własne strefy.
- **Zarządzaj trasami:** Otwiera zakładkę **Trasy** na tym samym ekranie, na której definiujesz ceny transferów i połączenia między lokalizacjami.

---

## 💳 Konfiguracja transferów

Zasady określające, jak klienci płacą za rezerwacje transferów:

- **Rodzaj płatności:**
    - **Wymagana pełna płatność:** Cała kwota jest pobierana w momencie rezerwacji.
    - **Zaliczka (procentowa):** Online pobierany jest tylko określony procent; reszta jest opłacana później. Pojazd z własną stawką zaliczki używa tej stawki zamiast tego ustawienia.
    - **Płatność w pojeździe** (od wersji Pro 6.10.0): w witrynie nic nie jest płacone. Odwiedzający wysyła zapytanie, Ty je zatwierdzasz, a pasażer płaci w pojeździe. Dotyczy to Twoich własnych pojazdów; transfery pojazdem sprzedawcy są opłacane tak jak wcześniej. Wymaga MHM Rentiva 6.10.0.
- **Stawka zaliczki (%):** Jeśli rodzajem płatności jest zaliczka, jest to procent pobierany online, gdy pojazd nie ma własnej stawki zaliczki (od 1 do 100, domyślnie 20).
- **Własne rodzaje lokalizacji:** Wpisz nazwy własnych kategorii wykraczających poza standardowe typy (Lotnisko, Hotel, Port / Rejs, Dworzec kolejowy / autobusowy, Centrum miasta, Szpital / Klinika), na przykład Stadion lub Centrum wystawiennicze. Wpisz po jednej w każdym wierszu. Zostaną one dodane do listy **Typ** podczas tworzenia lokalizacji w **MHM Rentiva > Lokalizacje**.
- **Pytaj o adres** (od wersji Pro 6.10.0): Pokazuje opcjonalne pole adresu dla każdego końca transferu, który nie jest lotniskiem, na przykład dla hotelu lub domu, z którego pasażer jest odbierany albo do którego jest dowożony. Domyślnie włączone. Adres jest widoczny na ekranie rezerwacji i na liście transferów.
- **Podpowiedzi adresów (klucz API Geoapify)** (od wersji Pro 6.10.0): Podpowiada adresy, gdy pasażer pisze. Wpisz własny klucz z Geoapify, usługi mapowej z darmowym planem. Wpisywany tekst trafia do Geoapify przez Twoją witrynę: przeglądarka odwiedzającego nigdy nie dostaje klucza, a Geoapify nigdy nie dostaje adresu IP odwiedzającego. Zostaw pole puste, aby nie było podpowiedzi.

---

## ✈️ Odbiór z lotniska

Te ustawienia dotyczą transferów rozpoczynających się w lokalizacji typu **Lotnisko**. Sposób ich działania opisano w artykule [Transfer VIP](../03-features-usage/vip-transfer.md#airport-pickup).

- **Bezpłatny czas oczekiwania (minuty):** Jak długo kierowca czeka bez opłat po godzinie lądowania. 0 oznacza brak bezpłatnego oczekiwania (domyślnie 60, maksymalnie 240).
- **Opłata za oczekiwanie po bezpłatnym czasie:** Kwota za każde 15 minut w walucie witryny, wyświetlana wyłącznie informacyjnie i płacona kierowcy; witryna jej nie pobiera. Pozostaw pole puste, aby ukryć wiersz z opłatą. Jako separatora dziesiętnego możesz użyć przecinka („12,5”).
- **Pytaj o numer lotu:** Wyświetla klientowi opcjonalne pole numeru lotu (domyślnie włączone).

Zmiany dotyczą tylko nowych rezerwacji.

---

### 🖼️ OBRAZ: PANEL USTAWIEŃ TRANSFERÓW
*(Zakładka Ustawienia > Ustawienia transferów: pola płatności, własnych rodzajów lokalizacji i odbioru z lotniska)*

---

## 💡 Powiązane linki
Aby w pełni korzystać z systemu transferów, zapoznaj się z następującą dokumentacją:
- [Zarządzanie lokalizacjami](../03-features-usage/locations.md)
- [Trasy transferów i ceny](../03-features-usage/transfer-routes.md)
- [Transfer VIP](../03-features-usage/vip-transfer.md)

---

### Podsumowanie sekcji
- Użyj ustawienia **Rodzaj płatności**, aby określić strategię pobierania płatności (pełna/częściowa).
- Użyj pola **Własne rodzaje lokalizacji**, aby rozszerzyć listę rodzajów lokalizacji.
- Użyj sekcji **Odbiór z lotniska**, aby ustawić bezpłatny czas oczekiwania i pytanie o numer lotu.
- Użyj przycisków **szybkiego dostępu**, aby przejść do zakładek Lokalizacje i Trasy.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Dodano opcje Płatność w pojeździe, Pytaj o adres i Podpowiedzi adresów. |
| 01.12.2026 | Pro 6.7.0 | Dodano sekcję Odbiór z lotniska; przyciski szybkiego dostępu otwierają zakładki ekranu Lokalizacje; rodzaje płatności są zgodne z wtyczką. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano dokumentację Ustawień transferów na podstawie zrzutu ekranu panelu i analizy kodu. |
