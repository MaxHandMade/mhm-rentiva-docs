---
id: locations
title: "Zarządzanie lokalizacjami"
sidebar_label: "Zarządzanie lokalizacjami"
sidebar_position: 7
slug: /features-usage/locations
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w artykule [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na stronie [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Ekran Lokalizacje to miejsce, w którym definiujesz miejsca (lotnisko, hotel, centrum miasta itd.), z których działa Twoja usługa wynajmu pojazdów i transferów, oraz trasy transferu między nimi. Otwórz go z menu **MHM Rentiva > Lokalizacje**.

Ekran ma dwie zakładki: **Lokalizacje** i **Trasy**. Ta strona opisuje zakładkę Lokalizacje. Zakładka Trasy jest opisana w artykule [Trasy transferu](./transfer-routes.md).

:::note Aktualizacja
Oddzielna pozycja menu **Trasy transferu** została usunięta. Stara zakładka przeglądarki lub link do niej otwiera zakładkę **Trasy** tego ekranu.
:::

---

## 📍 Zakładka Lokalizacje

Nad listą znajdują się trzy karty: liczba lokalizacji (wraz z liczbą lokalizacji dostępnych dla wynajmu i dla transferów), liczba tras oraz data ostatniej rezerwacji transferu.

Listę można przeszukiwać według nazwy i filtrować według rodzaju, miasta i usługi (Wynajem lub Transfer). Każdy wiersz pokazuje miasto lokalizacji, jej rodzaj, usługi, dla których jest dostępna, liczbę tras, które się w niej zaczynają lub kończą, oraz jej kolejność. Wybierz liczbę tras, aby otworzyć zakładkę Trasy przefiltrowaną do tej lokalizacji.

---

## ➕ Dodawanie lub edycja lokalizacji

Użyj formularza obok listy (na telefonie jest on wyświetlany nad listą). Zawiera on następujące pola:

- **Nazwa:** To, co widzi klient, na przykład „Lotnisko Dalaman”.
- **Miejscowość:** Wybierz miasto z listy. Sprzedawcy widzą tylko lokalizacje i trasy swojego miasta.
- **Rodzaj:** Lotnisko, Hotel, Port / Terminal wycieczkowy, Dworzec kolejowy / autobusowy, Centrum miasta, Szpital / Klinika lub jeden z Twoich własnych rodzajów (zobacz [Ustawienia transferu](../02-core-configuration/transfer-settings.md)). Transfer rozpoczynający się w lokalizacji typu **Lotnisko** otrzymuje funkcje [odbioru z lotniska](./vip-transfer.md#airport-pickup).
- **Kolejność:** Niższe liczby są wyświetlane na listach jako pierwsze.
- **Gdzie jest wyświetlana:** Zaznacz **Wyszukiwanie samochodów do wynajęcia**, jeśli miejsce może być punktem odbioru i zwrotu pojazdu przy wynajmie, oraz **Wyszukiwanie transferów**, jeśli może być punktem wyjazdu lub przyjazdu trasy transferu. Lokalizacji z wyłączonym transferem nie można użyć w nowej trasie. Trasa, która już jej używa, pozostaje, jest oznaczona jako „Lokalizacja niedostępna dla transferów” i nie jest już wyświetlana w wynikach wyszukiwania.
- **Informacje dla odwiedzających (opcjonalnie)** (od wersji Pro 6.10.0): **Ulica i numer**, **Numer telefonu**, **Godziny otwarcia** i **Położenie na mapie**. Aby podać położenie, kliknij miejsce na mapie prawym przyciskiem myszy, skopiuj dwie liczby i wklej je. Motyw, który to obsługuje, pokazuje te informacje odwiedzającym.

Nowa lokalizacja nie jest wyświetlana w wyszukiwaniu transferów, dopóki nie połączysz jej z trasą.

---

![Zakładka Lokalizacje](/img/docs/screens/locations-tab.webp)

*Lokalizacje > zakładka Lokalizacje: karty, filtry, lista lokalizacji i formularz*

---

## 🗑️ Usuwanie lokalizacji

Lokalizacji, która jest nadal używana, nie można usunąć: jej przycisk **Usuń** jest nieaktywny, a serwer również odrzuca takie żądanie. Lokalizacja jest używana, gdy wskazuje na nią którykolwiek z poniższych elementów:

- trasa (jako punkt wyjazdu lub przyjazdu),
- lokalizacja wynajmu pojazdu,
- lokalizacje transferowe pojazdu,
- lokalizacja sprzedawcy,
- rezerwacja transferu, w tym rezerwacje z przeszłości,
- ustawienie domyślnej lokalizacji wynajmu.

Jeśli usunięcie zostanie odrzucone, komunikat wskazuje, co używa tej lokalizacji. Jeśli to miejsce nie jest Ci już potrzebne, zamiast tego wyłącz dla niego opcje **Wyszukiwanie samochodów do wynajęcia** i **Wyszukiwanie transferów**.

---

## 🚘 Przypisanie pojazdów

Pojazd jest powiązany z lokalizacją poprzez swoją lokalizację wynajmu. Gdy klient wybiera lokalizację, wyświetlane są tylko pojazdy, które ją obsługują.

---

## 🗺️ Powiązanie z transferami

Lokalizacje są punktami wyjazdu i przyjazdu tras transferu VIP. Trasy nie można utworzyć, dopóki jej miejsca nie istnieją tutaj i nie są dostępne dla transferów.

### Hierarchia miasto → punkt

Każda lokalizacja ma przypisane **miasto**. Dzięki temu sprzedawcy pozostają w obrębie swojego obszaru:
- **Administrator:** Widzi i edytuje wszystkie lokalizacje i trasy.
- **Sprzedawca:** Widzi tylko lokalizacje w swoim mieście. Formularz zgłaszania pojazdu zawiera tylko lokalizacje i trasy tego miasta.
- **Wyszukiwanie:** Wyszukiwanie według trasy pokazuje klientowi tylko aktywne pojazdy z danego miasta.

---

### Podsumowanie sekcji
- **Zdefiniuj swoje punkty** w zakładce Lokalizacje, a następnie połącz je trasami w zakładce Trasy.
- **Gdzie jest wyświetlana** decyduje, czy miejsce jest używane przy wynajmie, transferach, czy w obu przypadkach.
- **Używanej lokalizacji nie można usunąć;** zamiast tego ją wyłącz.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Adres, numer telefonu, godziny otwarcia i położenie na mapie dla odwiedzających. |
| 01.12.2026 | Pro 6.7.0 | Lokalizacje i Trasy są jednym ekranem z dwiema zakładkami; używanej lokalizacji nie można usunąć; usunięto z tej strony pola, których nie ma w formularzu. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 26.03.2026 | 4.23.0 | Dodano dokumentację pola Miasto i hierarchii Miasto→Punkt. |
| 19.03.2026 | 4.21.2 | Utworzono przewodnik po zarządzaniu lokalizacjami. |
