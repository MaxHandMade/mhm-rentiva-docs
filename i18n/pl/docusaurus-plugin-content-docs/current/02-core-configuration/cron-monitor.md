---
id: cron-monitor
title: "Monitor zadań cron"
sidebar_label: "Monitor zadań cron"
sidebar_position: 15
slug: /core-configuration/cron-monitor
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Zakładka Monitor zadań cron to obszar administracyjny, w którym w czasie rzeczywistym monitorujesz stan zadań automatycznych (operacji zaplanowanych) wykonywanych przez MHM Rentiva w tle. Otwórz ją przez **MHM Rentiva > Ustawienia > Monitor zadań cron**.

Wtyczka korzysta z systemu WP-Cron do takich operacji jak wysyłka e-maili, anulowanie rezerwacji i czyszczenie danych.

---

## 🕒 Główne monitorowane zadania

W tym panelu możesz zobaczyć wszystkie kolejki i zaplanowane zadania specyficzne dla wtyczki:

- **Automatyczne anulowanie rezerwacji:** Automatycznie usuwa z systemu rezerwacje oczekujące na płatność, których czas minął.
- **Kolejka e-maili:** Ustawia w kolejce i wysyła należne klientom wiadomości z potwierdzeniem, przypomnieniem lub podziękowaniem.
- **Zasady przechowywania danych:** Czyści stare logi i dane tymczasowe zgodnie z okresami przechowywania zdefiniowanymi w Ustawieniach.
- **Sprawdzanie licencji i aktualizacji:** Okresowo weryfikuje licencję i sprawdza dostępność nowych wersji wtyczki.

---

### 🖼️ OBRAZ: PANEL MONITORA ZADAŃ CRON
*(Ustawienia > zakładka Monitor zadań cron — lista aktywnych zadań i przyciski „Uruchom teraz”)*

---

:::tip Ręczna interwencja
Jeśli zadanie ma status „Zaplanowano”, ale wygląda na zablokowane, lub jeśli musisz uruchomić je natychmiast, naciśnij przycisk **„Uruchom teraz”** obok danego zadania, aby wywołać je ręcznie.
:::

---

### Podsumowanie sekcji
- Korzystaj z **przejrzystości działań w tle**, aby sprawdzić, jakie zadania i kiedy system wykona.
- **Ułatw wykrywanie błędów** — niedziałające zadanie cron może wstrzymać wysyłkę e-maili.
- Zachowaj **kontrolę operacyjną**, ręcznie uruchamiając krytyczne zadania (np. anulowanie), gdy tylko zajdzie potrzeba.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Monitora zadań cron jako osobną stronę. |
