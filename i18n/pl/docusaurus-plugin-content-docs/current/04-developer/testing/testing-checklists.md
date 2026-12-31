---
id: testing-checklists
title: "Listy kontrolne testów"
sidebar_label: "Listy kontrolne testów"
sidebar_position: 3
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona zawiera kluczowe listy kontrolne, które trzeba wykonać po opracowaniu nowej funkcji lub przed opublikowaniem wydania.
:::

# ✅ Listy kontrolne testów

Oprócz testów automatycznych poniższe listy kontrolne trzeba wykonać ręcznie lub półautomatycznie, aby zachować integralność systemu.

---

## 🛠️ Proces programistyczny (kontrole lokalne)

To ostatnia warstwa przed wysłaniem kodu do środowiska testowego (staging):
- [ ] **Ścisłe typowanie:** Czy wszystkie nowe pliki PHP zawierają `declare(strict_types=1);`?
- [ ] **Sanityzacja:** Czy wszystkie wartości `$_POST` i `$_GET` zostały oczyszczone?
- [ ] **Escapowanie:** Czy wszystkie dane wyjściowe HTML zostały przefiltrowane za pomocą `esc_html` lub `wp_kses`?
- [ ] **i18n:** Czy wszystkie ciągi widoczne dla użytkownika zostały oznaczone domeną tekstową `mhm-rentiva`?

---

## 💰 Testy finansowe i scenariuszowe

W przypadku zmian wpływających na warstwę finansową trzeba zweryfikować następujące scenariusze:
- [ ] **Integralność księgi:** Czy saldo jest poprawnie odzwierciedlone w `Ledger` po transakcji?
- [ ] **Podwójne zatwierdzanie:** Czy działa zasada Maker-Checker? (Blokada samozatwierdzenia).
- [ ] **Eksport CSV:** Czy listę płatności można wyeksportować w formacie zgodnym z Excelem (UTF-8 BOM)?
- [ ] **Scenariusze negatywne:** Czy błędy niewystarczającego salda lub nieprawidłowej daty są wychwytywane?

---

## 🚀 Lista kontrolna przed wydaniem

Kroki, które trzeba wykonać przed wydaniami minor/major:
- [ ] **Kontrola migracji:** Czy migracje SQL (up/down) są gotowe dla nowych tabel lub kolumn?
- [ ] **Opróżnienie pamięci podręcznej:** Czy stare transienty zostały wyczyszczone za pomocą `CacheManager`?
- [ ] **Audyt shortcode'ów:** Czy wszystkie shortcode'y frontendu (`[rentiva_...]`) renderują się poprawnie?
- [ ] **Limit żądań:** Czy ograniczanie liczby żądań jest aktywne na endpointach API?

---

## 📱 Kontrola jakości UI/UX

- [ ] **Responsywność:** Czy widżety Elementor wyświetlają się poprawnie na telefonach i tabletach?
- [ ] **Wybór daty:** Czy kalendarz wyboru daty działa we wszystkich przeglądarkach (Chrome, Safari, Firefox)?
- [ ] **Interfejs błędów:** Czy komunikaty o błędach formularzy poprawnie prowadzą użytkownika?

## Podsumowanie sekcji
- Listy kontrolne gwarantują jakość operacyjną systemu.
- Wykonanie punktów finansowych **nie jest opcjonalne**.
- Każda ukończona lista kontrolna jest dokumentowana w `Sprint Report`.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o punkty dotyczące długu technicznego i finansowych testów obciążeniowych. |
