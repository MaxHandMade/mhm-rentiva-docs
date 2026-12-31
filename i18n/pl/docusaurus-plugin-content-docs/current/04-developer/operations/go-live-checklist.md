---
id: go-live-checklist
title: "Lista kontrolna przed uruchomieniem (protokół wydania)"
sidebar_label: "Lista przed uruchomieniem"
sidebar_position: 3
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Krytyczne ostrzeżenie
Przed uruchomieniem na produkcji wszystkie pozycje muszą mieć status „Zielony” (zaliczone). W szczególności poprawność kluczy finansowych zapobiega nieodwracalnym błędom danych.
:::

# 🚀 Lista kontrolna przed uruchomieniem

Ten protokół ma zagwarantować ciągłość działania systemu i bezpieczeństwo danych podczas przechodzenia między wersjami MHM Rentiva.

---

## 🏗️ 1. Kontrola infrastruktury i licencji

- [ ] **Aktywacja trybu Pro:** Czy klucz licencyjny został zweryfikowany na serwerze produkcyjnym na potrzeby sprawdzeń `Mode::featureEnabled()`?
- [ ] **Migracje SQL:** Czy wymagane skrypty `up()` dla tabel `{$wpdb->prefix}mhmrentiva_*` zostały wykonane bez błędów?
- [ ] **Wymuszenie SSL:** Czy potwierdzono, że ruch wypłat i webhooków odbywa się wyłącznie przez HTTPS?
- [ ] **SMTP / Mailer:** Czy testowy e-mail został pomyślnie dostarczony przez `Mailer::send()`?

---

## 💰 2. Ustawienia bezpieczeństwa finansowego

- [ ] **Sekrety HMAC:** Czy dedykowane zestawy API Secret i Key dla środowiska produkcyjnego zostały wprowadzone poprawnie?
- [ ] **Idempotentność webhooków:** Czy zweryfikowano, że powtórne wywołania zwrotne nie tworzą zduplikowanych wpisów w `Ledger` (przy wyłączonym trybie testowym)?
- [ ] **Kody walut:** Czy potwierdzono, że bieżące ustawienia walut WooCommerce są zgodne z MHM Rentiva `CurrencyHelper`?
- [ ] **Zamrożenie uprawnień:** Czy krytyczne uprawnienia finansowe (Zbiorcze zatwierdzanie) zostały przypisane wyłącznie do autoryzowanych ról `Checker`?

---

## ⚡ 3. Aplikacja i wydajność

- [ ] **Minifikacja zasobów:** Czy pliki CSS i JS zostały zminifikowane dla środowiska produkcyjnego?
- [ ] **Opróżnienie pamięci podręcznej:** Czy dane przejściowe (transients) i pamięć podręczna obiektów pozostałe po poprzedniej wersji zostały wyczyszczone przez `CacheManager`?
- [ ] **Audyt shortcode’ów:** Czy shortcode’y `[rentiva_...]` na kluczowych stronach rezerwacji wyświetlają się poprawnie?
- [ ] **Stan zadań cron:** Czy zadania raportowania finansowego uruchamiane przez `wp-cron` są aktywne?

---

## 🚨 4. Gotowość awaryjna (wycofanie)

- [ ] **Kopia zapasowa bazy danych:** Czy zweryfikowano dostępność aktualnej kopii zapasowej bazy danych?
- [ ] **Wycofanie wersji:** Czy tag `git` lub kopia zapasowa pakietu jest gotowa, aby w razie błędu przywrócić poprzednią stabilną wersję?
- [ ] **Komunikacja:** Czy wszyscy interesariusze (sprzedawcy, zespół operacyjny) zostali poinformowani o oknie wydania?

## Podsumowanie sekcji
- Protokół uruchomienia jest integralną częścią procesu wydawania wersji.
- Pojedyncza luka w pozycjach finansowych nadaje wydaniu status „Zablokowany”.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Rozszerzono stronę o aktywację PRO i pozycje bezpieczeństwa finansowego. |
