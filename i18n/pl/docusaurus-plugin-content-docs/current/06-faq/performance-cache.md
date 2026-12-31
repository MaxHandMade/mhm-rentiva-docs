---
id: performance-cache
title: "Wydajność i zarządzanie pamięcią podręczną"
sidebar_label: "Wydajność i cache"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Wyjaśnia architekturę pamięci podręcznej, z której korzysta MHM Rentiva, aby działać wydajnie w serwisach wynajmu pojazdów o dużym ruchu, oraz sposób rozwiązywania typowych problemów z wydajnością.
:::

# ⚡ Wydajność i zarządzanie pamięcią podręczną

System zapewnia optymalizację na trzech głównych warstwach: Object Cache, Transients i Page Cache.

---

## 🛠️ 1. Warstwy pamięci podręcznej

### WordPress Transients (poziom bazy danych)
- **Zastosowanie:** obliczenia cen, złożone zapytania listujące pojazdy oraz analityka sprzedawców.
- **TTL (czas życia):** zazwyczaj 15 minut (`900 seconds`) dla danych krytycznych.
- **Ważne:** jeśli transienty gromadzą się w bazie danych bez czyszczenia, mogą spowalniać całą witrynę. Do ręcznego czyszczenia użyj `mhmrentiva_flush_cache`.

### Object Cache (poziom pamięci)
- **Zastosowanie:** jeśli aktywny jest Redis lub Memcached, system pobiera wszystkie dane obiektów z pamięci.
- **Zaleta:** zmniejsza liczbę zapytań SQL nawet o 80%.
- **Uwaga:** jeśli występują niespójności danych, tymczasowo wyłącz Redis i sprawdź, czy problem nadal występuje.

---

## 🐢 2. Typowe problemy z wydajnością

### Wolne wyniki wyszukiwania pojazdów
- **Powód:** wyszukiwanie w zbyt wielu kluczach meta `WP_Query`.
- **Rozwiązanie:** włącz funkcję „Meta Optimizer” w MHM Rentiva. Rozważ przechowywanie często używanych metadanych (marka, model, rok itp.) w osobnej tabeli lub w zoptymalizowanej strukturze indeksów.

### Wolne strony zarządzania w panelu administracyjnym
- **Powód:** jednoczesne wyświetlanie dużej ilości danych rezerwacji (ponad 10 tys.).
- **Rozwiązanie:** zmniejsz liczbę elementów na stronie (domyślnie: 20). Wyłącz niepotrzebne kolumny w menu „Opcje ekranu”.

---

## 🕒 3. Problemy z nieaktualnymi danymi

### Zmieniono ustawienie, ale nie widać go na front-endzie?
- **Możliwe przyczyny:**
    1. **Page Cache:** pamięć podręczna stron wtyczek takich jak WP Rocket lub LiteSpeed jest nieaktualna.
    2. **Fragment Cache:** obszary takie jak tabela cen lub FAQ mogą mieć niezależną pamięć podręczną.
- **Rozwiązanie:** kliknij przycisk resetowania pamięci podręcznej w MHM Rentiva > Szybkie akcje > Resetuj pamięć podręczną.

---

### Po aktualizacji MHM Rentiva (6.4.0)
Po aktualizacji jednorazowo wyczyść pamięć podręczną stron (pamięć podręczną hostingu, LiteSpeed Cache, WP Rocket itd.). Strona zapisana w pamięci podręcznej w wersji 6.3.x zachowuje stary kod formularza rezerwacji i kalendarza, a nowe skrypty nie mogą na niej działać. Krótka pamięć podręczna samej wtyczki MHM Rentiva odświeża się automatycznie. To samo dotyczy zmiany koloru akcentu front-endu w **Ustawienia > Front-end i wyświetlanie > Kolory**.

---

## 📈 4. Monitorowanie i pomiary

Aby śledzić wydajność witryny, monitoruj następujące elementy:
- **TTFB (Time to First Byte):** szybkość serwera i czas wykonywania PHP.
- **Liczba zapytań (zapytania SQL):** użyj wtyczki „Query Monitor”, aby zobaczyć, jaką część wszystkich zapytań stanowią zapytania MHM Rentiva.
- **Zadania cron:** sprawdź, czy aktualizacje finansowe lub zadania czyszczące są uruchamiane zgodnie z harmonogramem.

## Lista kontrolna
1. Sprawdź stan Redis/Memcached.
2. Zweryfikuj wykluczenia z pamięci podręcznej stron (strona zamówienia musi być wykluczona).
3. Zoptymalizuj niepotrzebne zapytania meta.
4. Regularnie wykonuj „Czyszczenie bazy danych”.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 18.11.2026 | 6.4.0 | Uwaga o pamięci podręcznej stron przy aktualizacjach i zmianach kolorów. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Dodano scenariusze Object Cache, Transients i nieaktualnych danych. |
