---
id: system-performance
title: "Ustawienia systemu i wydajności"
sidebar_label: "System i wydajność"
sidebar_position: 11
slug: /core-configuration/system-performance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Szybkością wtyczki (pamięć podręczna) i bezpieczeństwem (WAF — Web Application Firewall) zarządzasz z tego centrum. Wszystkie zabezpieczenia i optymalizacje szybkości skonfigurujesz w zakładce **MHM Rentiva > Ustawienia > System i wydajność**.

---

## ⚡ System i wydajność (pamięć podręczna)

MHM Rentiva korzysta z zaawansowanej warstwy pamięci podręcznej obiektów, aby zmniejszyć obciążenie bazy danych.

- **Włącz obiektową pamięć podręczną:** Gdy ta opcja jest aktywna, zapytania do bazy danych są przechowywane w pamięci, co znacznie przyspiesza ładowanie stron.
- **Czasy TTL pamięci podręcznej:**
    - **Domyślny:** Czas przechowywania danych ogólnych (godziny).
    - **Listy:** Czas przechowywania w pamięci podręcznej list pojazdów i rezerwacji (minuty).
    - **Raporty i wykresy:** Jak często odświeżane są statystyki (minuty).
- **Limit zapytań meta:** Maksymalna liczba zapytań meta na jedno żądanie. Niska wartość sprawia, że system działa lżej.

---

### 🖼️ OBRAZ: USTAWIENIA SYSTEMU I WYDAJNOŚCI
*(Ustawienia > zakładka System i wydajność, ustawienia pamięci podręcznej i TTL)*

---

## 🛡️ Kontrola IP i zapora sieciowa

Stosuj ograniczenia oparte na adresach IP i krajach, aby trzymać złośliwych użytkowników i boty spamowe z dala od systemu.

- **Biała lista:** Dodaj tutaj adresy IP swojego biura lub zespołu zarządzającego, aby mieć pewność, że nigdy nie zostaną zablokowane.
- **Czarna lista:** Trwale blokuj znane złośliwe adresy IP.
- **Ograniczenie krajów:** Dodaj do listy dozwolonych tylko kraje, które obsługujesz (np. TR, DE), i zablokuj resztę świata jednym kliknięciem.

---

## 🔓 Zaawansowane reguły bezpieczeństwa

Wbudowane reguły ochrony przed najczęstszymi typami ataków, z którymi może zetknąć się system:

- **Ochrona przed atakami brute-force:** Tymczasowo blokuje konta po wielokrotnych próbach podania błędnego hasła.
- **Ochrona przed SQL Injection i XSS:** Oczyszcza dane przesyłane z formularzy, aby zapewnić bezpieczeństwo bazy danych.
- **Ochrona CSRF:** Blokuje sfałszowane żądania i manipulacje formularzami.

---

### 🖼️ OBRAZ: PANEL BEZPIECZEŃSTWA I ZAPORY SIECIOWEJ
*(Zakładka Ustawienia — interfejs ograniczeń IP i reguł bezpieczeństwa)*

---

## 🚥 Limity ruchu i kontrola żądań (Ograniczanie liczby żądań)

Ustaw limity na adres IP i na minutę, aby zapobiec nadużywaniu zasobów systemu.

| Typ limitu | Opis |
| :--- | :--- |
| **Globalny limit żądań** | Łączny limit wywołań funkcji wtyczki, jakie może wykonać użytkownik. |
| **Żądanie rezerwacji** | Ile nowych prób rezerwacji można wykonać z jednego adresu IP na minutę? |
| **Żądanie płatności** | Ogranicza liczbę prób w bramce płatności, aby zapobiegać oszukańczym transakcjom. |

---

## 🩺 Konserwacja i stan systemu

Podstawowe informacje o serwerze możesz przeglądać w czasie rzeczywistym w sekcji **„Stan systemu”** na dole strony:
- Wersje PHP / WordPress
- Typ serwera (Apache, Nginx itp.)
- **Tryb SQL:** Sprawdza, czy działasz w trybie `High Performance` zapewniającym optymalną wydajność.

### Podsumowanie sekcji
- **Pamięć podręczna obiektów** zwiększa szybkość i zmniejsza obciążenie bazy danych.
- **Ograniczanie liczby żądań** powstrzymuje ataki botów i próby brute-force.
- **Reguły WAF** zapewniają programową warstwę ochrony.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Utworzono przewodnik po systemie, wydajności i bezpieczeństwie (WAF). |
