---
id: maintenance
title: "Konserwacja i czyszczenie bazy danych"
sidebar_label: "Czyszczenie bazy danych"
sidebar_position: 14
slug: /core-configuration/maintenance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Regularne usuwanie zbędnych danych i optymalizacja tabel bazy danych mają kluczowe znaczenie dla długoterminowej wydajności systemu. Tymi operacjami zarządzasz na karcie **MHM Rentiva > Ustawienia > Czyszczenie bazy danych**.

---

## 🧹 Narzędzia czyszczenia bazy danych

Panel zawiera sześć przycisków, które uruchomisz jednym kliknięciem:

1.  **Przeanalizuj bazę danych:** Skanuje bazę danych i wypełnia znajdujący się poniżej **Raport czyszczenia bazy danych** (przycisk zmienia potem etykietę na *Analizuj integralność*).
2.  **Wyczyść osierocone metadane:** Usuwa metadane pozostawione przez usunięte pojazdy lub rezerwacje.
3.  **Wyczyść wygasłe dane przejściowe:** Usuwa wygasłe tymczasowe dane systemowe (transienty).
4.  **Optymalizuj wczytywanie automatyczne:** Optymalizuje opcje `autoload`, które WordPress wczytuje przy każdym żądaniu, co zwiększa szybkość.
5.  **Optymalizuj tabele:** Odzyskuje nadmiarowe miejsce w tabelach MySQL i odświeża indeksy.
6.  **Usuń stare dzienniki:** Trwale usuwa logi i wpisy kolejki starsze niż 30 dni.

**Nieprawidłowe klucze meta** czyścisz bezpośrednio z raportu: po analizie wiersz *Nieprawidłowe klucze meta* wyświetla przycisk **Wyczyść**, gdy jest coś do usunięcia. Od wersji 6.1.5 to czyszczenie pomija klucze w `_mhmcs_` — należą one do MHM Currency Switcher (stałe ceny poszczególnych produktów oraz, gdy zamówienia są przechowywane jako wpisy, waluta i kurs wymiany zapisane przy każdym zamówieniu), a nie do MHM Rentiva.

:::info Brak kopii zapasowej — brak usuwania (6.1.5)
Czyszczenie nieprawidłowych metadanych, osieroconych metadanych i starych logów najpierw kopiuje dane przeznaczone do usunięcia do tabeli kopii zapasowej. Jeśli tej tabeli nie da się utworzyć lub wypełnić, czyszczenie **niczego nie usuwa**, informuje cię o przyczynie i usuwa tabelę kopii zapasowej, której nie udało się wypełnić. Kopie zapasowe tworzone przy każdym uruchomieniu są wymienione w sekcji **Przyrostowe kopie zapasowe czyszczenia**.
:::

---

### 🖼️ OBRAZ: PANEL CZYSZCZENIA BAZY DANYCH
*(Karta Ustawienia > Czyszczenie bazy danych i tabela raportu czyszczenia)*

---

## 💾 Migawka systemu (kopia zapasowa)

Przed wykonaniem jakiejkolwiek krytycznej operacji możesz utworzyć pełną kopię zapasową wszystkich danych wynajmu (pojazdy, definicje, rezerwacje).

- **Bezpieczne przechowywanie:** Kopie zapasowe są przechowywane w chronionym katalogu bez publicznego dostępu przez sieć.
- **Przywracanie (rollback):** Jeśli wystąpi błąd, możesz jednym kliknięciem przywrócić poprzedni stan z listy „Przyrostowe kopie zapasowe czyszczenia”.

:::caution Ważne ostrzeżenie
Operacji czyszczenia nie można cofnąć. Zanim przejdziesz dalej, zawsze utwórz kopię systemu za pomocą przycisku **„Utwórz migawkę”**.
:::

---

## 📊 Raport czyszczenia bazy danych

Po wykonaniu operacji system wyświetla szczegółowy raport pokazujący, ile danych (liczbowo i według rozmiaru) wyczyszczono w każdej kategorii.

### Śledzenie tabel niestandardowych
Na tym ekranie możesz w czasie rzeczywistym monitorować liczbę wierszy i rozmiar na dysku tabel specyficznych dla wtyczki, takich jak `payment_log`, `transfer_routes` i `message_logs`.

---

## Odinstalowanie i czyszczenie tabel

Gdy wtyczka zostanie całkowicie usunięta, deinstalator usuwa jej treści i własne tabele.

**Usuwane treści.** Pojazdy, rezerwacje, usługi dodatkowe, wiadomości kontaktowe oraz dwa typy logów to wpisy WordPressa, a nie tabele, i są usuwane jako wpisy: `mhmrentiva_vehicle`, `mhmrentiva_booking`, `mhmrentiva_addon`, `mhmrentiva_contact`, `mhmrentiva_app_log`, `mhmrentiva_email_log`. Razem z nimi usuwane są rekordy, które nadal mają typy wpisów sprzed wersji 6.0.0: `vehicle` i `vehicle_booking`.

**Usuwane tabele.**

- Kolejka i raporty: `mhmrentiva_queue`, `mhmrentiva_report_queue`, `mhmrentiva_notification_queue`
- Oceny: `mhmrentiva_ratings`
- Rekordy płatności: `mhmrentiva_payment_log`
- Sesje: `mhmrentiva_sessions`
- Logi wiadomości: `mhmrentiva_message_logs`
- Ewidencja wielu witryn: `mhmrentiva_tenants`, `mhmrentiva_usage_metrics`
- Kopie do odzyskiwania: `mhmrentiva_backup_records`
- Lokalizacje transferów: `rentiva_transfer_locations` (+ starsza `mhm_rentiva_transfer_locations`)
- Trasy transferów: `rentiva_transfer_routes` (+ starsza `mhm_rentiva_transfer_routes`)

Usuwane są również warianty tych nazw sprzed wersji 6.0.0, a następnie wszystko, co jeszcze pozostało z własnym prefiksem tabel wtyczki `mhmrentiva_`.

:::info Sześć tabel dodatku NIE jest usuwanych
Rejestr prowizji, zasady prowizji, raporty sprzedawców, zadania w tle, dziennik audytu wypłat i rejestr kluczy należą do płatnego dodatku, a usunięcie wersji Lite ich nie narusza. Zawierają one historię finansową, do której dane są tylko dopisywane, a witryna usuwająca wersję Lite może zamierzać ją ponownie zainstalować. Każda wtyczka usuwa własne dane; aby je usunąć, odinstaluj dodatek.
:::

:::caution
Odinstalowania nie można cofnąć. Dane pojazdów, rezerwacji i transferów zostają trwale usunięte. Wyjątkiem jest rezerwacja objęta ustawionym przez ciebie okresem przechowywania (zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md)): jest zachowywana wraz ze swoimi rekordami, a raport z odinstalowania informuje, ile ich zachowano.

**Konta klientów pozostają.** Klienci są użytkownikami WordPressa, a deinstalator nie usuwa użytkowników ani danych ich profili — tylko rezerwacje, które się do nich odnosiły.
:::

---

## Zarządzanie pamięcią podręczną

Pamięcią podręczną systemu zarządzasz w akordeonie **Pamięć podręczna** na karcie **Serwis**. Ta sekcja jest renderowana przez `MaintenanceSettings::render_group_cache()` i stanowi jedyny punkt kontroli (problem podwójnego renderowania rozwiązano w wersji 4.22.1).

---

### Podsumowanie sekcji
- Wykonuj **regularne czyszczenie**, aby zapobiec rozrostowi bazy danych.
- System **migawek** zapewnia zabezpieczenie przed każdą operacją.
- Logi można skonfigurować tak, aby były automatycznie czyszczone po 30 dniach.

### Dziennik zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 17.09.2026 | 6.1.5 | Etykiety narzędzi zgodne z ekranem; opisano czyszczenie nieprawidłowych metadanych, klucze Currency Switcher oraz zasadę „brak kopii zapasowej — brak usuwania”. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 27.03.2026 | 4.22.1 | Do deinstalatora dodano 5 brakujących tabel. Sekcję pamięci podręcznej opisano jako jedyny punkt renderowania. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły czyszczenia bazy danych i kopii zapasowych. |
