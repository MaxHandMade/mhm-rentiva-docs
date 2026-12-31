---
id: vehicle-settings-usage
title: "Globalne ustawienia pojazdów"
sidebar_label: "Ustawienia pojazdów"
sidebar_position: 5
slug: /features-usage/vehicle-settings
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Globalne ustawienia pojazdów pozwalają zarządzać wspólnymi zachowaniami wszystkich pojazdów w systemie, wyświetlanymi polami danych oraz listami wyposażenia. Znajdziesz je w **MHM Rentiva > Ustawienia pojazdów**.

---

## Definicje pól

Ta karta jest centralnym miejscem zarządzania wszystkimi polami danych, które tworzą techniczną tożsamość pojazdu.

### 1. Szczegóły pojazdu
Użyj przycisku „Edytuj nazwy”, aby przetłumaczyć lub zmienić nazwy predefiniowanych pól, takich jak **Cena dzienna, Rok modelowy, Tablica rejestracyjna, Marka, Model, Zaliczka**.
- **Dodaj własny szczegół:** Dodawaj nowe pola danych w formacie tekstowym lub liczbowym poza polami standardowymi (np. „Historia szkód”, „Rodzaj ubezpieczenia”).

### 2. Cechy pojazdu
Wyposażenie komfortowe i bezpieczeństwa, takie jak klimatyzacja, ABS i Bluetooth. Dodawaj nowe wyposażenie do listy w polu „Nazwa własnej cechy”.

### 3. Wyposażenie pojazdu
Tutaj definiuje się wyposażenie fizyczne, takie jak koło zapasowe i apteczka.

---

## Opcje wyświetlania

Na tej karcie określisz, gdzie i w jaki sposób zdefiniowane pola mają się wyświetlać na frontendzie.

### Widoczne elementy karty (przeciągnij i upuść)
Za pomocą przeciągania i upuszczania określ, które dane techniczne są wyświetlane na kartach listy pojazdów (siatka/lista) w wynikach wyszukiwania.
- **Kolejność:** Przeciągaj elementy w górę lub w dół, aby zmienić kolejność priorytetów (np. najpierw rodzaj paliwa, potem skrzynia biegów).
- **Ukrywanie:** Upuść element w prawej kolumnie (Dostępne elementy), aby go dezaktywować i ukryć na karcie.

### Wyróżnione parametry w szczegółach pojazdu
Wybierz 4–5 najważniejszych parametrów (np. liczba miejsc, skrzynia biegów, klimatyzacja), które klient ma zobaczyć na pierwszy rzut oka u góry strony pojazdu.

### Ustawienia tabeli porównania pojazdów
Gdy klienci porównują kilka pojazdów, użyj listy kontrolnej, aby wybrać, które szczegóły, cechy i wyposażenie pojawią się w tabeli porównania.
- **Działania zbiorcze:** Użyj opcji „Wybierz wszystko”, aby uwzględnić całe wyposażenie w tabeli porównania.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>OBRAZ: OPCJE WYŚWIETLANIA I USTAWIENIA KART</strong><br/>
  <em>mhm-rentiva-display-options-drag-drop</em>
</div>

---

### Podsumowanie sekcji
- Uporządkuj strukturę bazy danych za pomocą **Definicji pól**.
- Zoptymalizuj wygląd i doświadczenie użytkownika za pomocą **Opcji wyświetlania**.
- Dostosuj widoki list bez pisania kodu dzięki interfejsowi **przeciągnij i upuść**.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 19.03.2026 | 4.21.2 | Szczegółowo opisano Opcje wyświetlania i ustawienia przeciągnij i upuść na podstawie rzeczywistego interfejsu. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
