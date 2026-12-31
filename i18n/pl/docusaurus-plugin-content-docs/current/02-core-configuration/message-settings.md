---
id: message-settings
title: "Ustawienia wiadomości"
sidebar_label: "Ustawienia wiadomości"
sidebar_position: 10
slug: /core-configuration/message-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Na karcie Ustawienia wiadomości konfigurujesz wewnętrzny system czatu między klientami a personelem, preferencje powiadomień oraz kategorie przepływu pracy. Przejdziesz do niej przez **MHM Rentiva > Ustawienia > Ustawienia wiadomości**. Ekran **MHM Rentiva > Wiadomości** również zawiera odnośnik **Ustawienia wiadomości**; jego strona ma karty **Adres e-mail**, **Kategorie**, **Statusy** i **Pytania klientów** i zapisuje te same ustawienia.

:::important Funkcja Pro
System wiadomości jest dostępny w ramach pakietu Premium. Aby ustawienia były aktywne, Twoja licencja musi obejmować tę funkcję.
:::

---

## 🛠️ Narzędzia zarządzania

- **Resetuj rozmowy:** Trwale usuwa całą historię wiadomości z bazy danych (używane do porządkowania danych operacyjnych).
- **Zresetuj tę zakładkę:** Przywraca domyślne, fabryczne wartości ustawień wiadomości.

---

## 📂 Karty ustawień

System wiadomości konfiguruje się w czterech głównych sekcjach:

### 1. Powiadomienia
- **E-mail zarządu:** Adres docelowy dla alertów personelu (jeśli zostawisz to pole puste, zostanie użyty globalny adres e-mail administratora).
- **Nazwa nadawcy:** Nazwa nadawcy wyświetlana w e-mailach z powiadomieniami o wiadomościach (jeśli zostawisz to pole puste, zostanie użyta nazwa witryny).
- **Powiadamiaj personel o nowych wiadomościach od klientów:** Wysyła personelowi alert e-mailem, gdy nadejdzie nowa wiadomość od klienta.
- **Powiadamiaj klientów o odpowiedziach personelu:** Wysyła klientowi e-mail, gdy personel odpowie na wiadomość.

### 2. Reguły systemu
- **Widoczność w kokpicie:** Włącza widżet wiadomości w kokpicie WordPress.
- **Pojemność widżetu:** Określa, ile ostatnich wiadomości jest wyświetlanych w kokpicie (domyślnie: 5, od 1 do 20).
- **Automatyczna odpowiedź:** Wysyła klientowi automatyczny e-mail z potwierdzeniem, gdy wyśle on wiadomość (domyślnie wyłączone).

### 3. Kategorie
Pozwala klasyfikować wiadomości według tematu. Domyślne kategorie to:
- Ogólne, Rezerwacja, Płatność, Wsparcie techniczne, Reklamacja, Sugestia.
- *Możesz zmieniać nazwy kategorii, usuwać je i dodawać nowe za pomocą **Dodaj kategorię**.*

### 4. Statusy przepływu pracy
Służą do śledzenia cyklu życia wiadomości:
- Oczekująca, Odpowiedziano, Zamknięta.
- *Te trzy stany są stałe; możesz zmienić sposób wyświetlania każdego z nich. Pilność ustawia się priorytetem wiadomości (Normalny, Wysoki, Pilny), a nie statusem.*

:::note Wiadomości z formularza kontaktowego
Wiadomości wysłane przez formularz kontaktowy witryny tworzą osobną listę (**MHM Rentiva > Wiadomości kontaktowe**) z własną ochroną przed spamem; zobacz [Formularz kontaktowy](../03-features-usage/shortcodes/contact.md).
:::

---

## Pytania klientów {#customer-questions}

To ustawienie decyduje, kto otrzymuje pytanie klienta dotyczące pojazdu lub profilu sprzedawcy. Znajduje się na karcie **Pytania klientów** w **MHM Rentiva > Wiadomości > Ustawienia wiadomości**.

- **Do sprzedawcy pojazdu** (domyślnie): pytanie trafia do tego sprzedawcy; widzisz każdą rozmowę i możesz w niej pisać. Pytania o własne pojazdy witryny oraz pytania ogólne nadal trafiają do Ciebie.
- **Do administracji witryny:** każde pytanie trafia do Ciebie. Rozmowy już otwarte ze sprzedawcą są kontynuowane.

Bez marketplace'u sprzedawców każde pytanie trafia do zarządu witryny, o czym informuje karta. Gdy aktualizowana jest witryna, która już korzystała z wiadomości, jednorazowe powiadomienie informuje Cię, że pytania trafiają teraz do sprzedawcy. Zapisanie tej karty lub wybranie **Odrzuć** usuwa powiadomienie. Odnośnik **Zmień** nad listą na ekranie Wiadomości otwiera tę kartę.

Co dzieje się dalej, opisuje strona [System wiadomości](../03-features-usage/messages.md#who-gets-a-customers-question).

---

### 🖼️ OBRAZ: PANEL USTAWIEŃ WIADOMOŚCI
*(Ustawienia > karta Ustawienia wiadomości, obszar zarządzania kategoriami i powiadomieniami)*

---

### Podsumowanie sekcji
- Używaj **Powiadomień**, aby jak najlepiej wykorzystać możliwość natychmiastowego odpowiadania na zapytania klientów.
- Używaj **Kategorii**, aby kierować przychodzące zapytania do odpowiednich działów (Sprzedaż, Wsparcie itp.).
- Używaj **Przepływu pracy**, aby żadne zapytanie klienta nie pozostało bez odpowiedzi.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Nowe ustawienie **Pytania klientów**: pytania o pojazd sprzedawcy domyślnie trafiają do sprzedawcy. |
| 18.11.2026 | 6.5.0 | Poprawiono nazwy pól, kategorie i stałe statusy przepływu pracy, aby odpowiadały ekranowi; dodano odesłanie do Wiadomości kontaktowych i ochrony przed spamem. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Ustawień wiadomości z 4 podkartami i szczegółami zarządzania kategoriami. |
