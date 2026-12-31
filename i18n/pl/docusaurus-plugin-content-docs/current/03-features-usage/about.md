---
id: about
title: "O MHM Rentiva"
sidebar_label: "Informacje"
sidebar_position: 16
slug: /features-usage/about
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Strona **O MHM Rentiva** to centralne miejsce pomocy i informacji, w którym możesz monitorować infrastrukturę techniczną wtyczki, informacje o wersjach i statystyki, a także bezpośrednio skontaktować się z zespołem twórców (MaxHandMade). Otworzysz ją z menu administracyjnego WordPress, wybierając **MHM Rentiva > Informacje**.

---

## ℹ️ 1. Informacje ogólne

Zawiera ogólne podsumowanie bieżącego stanu wtyczki i skali Twojej platformy:

- **Informacje o wtyczce:** nazwa wtyczki, zainstalowana wersja (np. *v4.21.2*), dane twórcy i rozmiar plików.
- **Zgodność:** porównuje Twoją wersję WordPress (np. 6.9.4), wersję PHP i wersję MySQL z wersjami, z którymi wtyczka została przetestowana.
- **Statystyki:** wyświetla w tabeli podsumowania bieżące wartości **Łączna liczba pojazdów**, **Łączna liczba rezerwacji** i **Łączna liczba klientów**.

---

## 💎 2. Lite i Pro

Strona informacji nie ma już karty **Wyposażenie**. Jej karty to **Informacje ogólne**, **Informacje o systemie**, **Pomoc** i **Twórca**.

Wersja Lite **nie ma limitów pojazdów, rezerwacji, klientów ani usług dodatkowych**, nie ma liczników czasu dla funkcji ani zablokowanych ekranów. MHM Rentiva Pro to osobna wtyczka rozszerzająca, która dodaje własne moduły (marketplace sprzedawców i wypłaty, transfer VIP, wiadomości, raporty, rozszerzony eksport, narzędzia RODO). Pełną listę tego, co zawiera wersja Lite i co dodaje wersja Pro, znajdziesz w sekcji [Zarządzanie licencją](../02-core-configuration/license.md).

---

## ⚙️ 3. Informacje o systemie

Panel diagnostyczny na poziomie deweloperskim do sprawdzania konfiguracji serwera i witryny. Zdecydowanie zalecamy udostępnienie tych danych przy zgłaszaniu prośby o pomoc do zespołu twórców:

- **Informacje o WordPressie:** ustawienie języka (`tr_TR`), strefa czasowa (`+03:00`), adres URL witryny, status Multisite.
- **Informacje o PHP:** wersja (`8.2.30`), limit pamięci (`128M`), maksymalny czas wykonywania (`30s`), maksymalny rozmiar przesyłanego pliku (`2M`), maksymalny rozmiar danych POST.
- **Informacje o wtyczce:** wersja, rozmiar plików, data instalacji i data ostatniej aktualizacji.
- **Informacje o bazie danych:** wersja MySQL (`10.6.25`), zestaw znaków (`utf8mb4`) i metoda porównywania (`utf8mb4_unicode_520_ci`).

---

## 🆘 4. Pomoc (pomoc i dziennik zmian)

Zapewnia szybki dostęp do kanałów pomocy dla użytkowników i dokumentacji:

- **Dokumentacja:** bezpośrednie linki do podręcznika użytkownika, dokumentacji API i samouczków wideo.
- **Kanały pomocy technicznej:** **Formularz kontaktowy** oraz adres e-mail i numer telefonu pomocy technicznej twórców.
- **Społeczność:** integracja z forum pomocy WordPress, gdzie możesz dzielić się doświadczeniami lub szukać rozwiązań.
- **Historia wersji (dziennik zmian):** szczegółowo opisuje wszystkie aktualizacje wydane od początku do dziś (np. wzmocnienie zabezpieczeń, ulepszenia REST API i inne informacje o poprawkach w wersji v4.21.2).

---

## 👨‍💻 5. Informacje o twórcy

Cyfrowe portfolio **MHM (MaxHandMade)**, zespołu, który stoi za MHM Rentiva:

- **O nas:** misja naszego zespołu, który ma ponad 10 lat doświadczenia w WordPress, e-commerce, renowacji i tworzeniu oprogramowania na zamówienie i działa zgodnie z zasadą `100% Customer Satisfaction`.
- **Obszary specjalizacji:** tworzenie rozwiązań dla WordPress (wydajność i optymalizacja), rozwiązania e-commerce (dostosowania WooCommerce) oraz infrastruktura złożonych systemów rezerwacji.
- **Kontakt i inne projekty:** firmowa witryna (`maxhandmade.com`), oficjalny adres biura w Kocaeli / Turcja oraz linki do innych udanych komercyjnych projektów WordPress (`MHM E-commerce Package` itd.).

---

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 09.11.2026 | 6.3.1 | Poprawka: usunięto tabelę „Lite (limit) / Pro (bez limitu)”. Strona informacji nie ma już karty Wyposażenie, a wersja Lite nie ma limitów pojazdów, rezerwacji, klientów ani usług dodatkowych. Usunięto status licencji oraz wiersz „Priorytetowe wsparcie” wersji Pro, ponieważ strona ich nie wyświetla. |
