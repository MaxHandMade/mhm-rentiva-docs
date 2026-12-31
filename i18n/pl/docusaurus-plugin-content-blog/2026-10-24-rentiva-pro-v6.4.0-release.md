---
slug: rentiva-pro-v6.4.0-release
title: "MHM Rentiva Pro 6.4.0 — transfery pobierają ustawioną zaliczkę, koszyk transferów wyceniany na serwerze i bezpieczne podglądy w edytorach"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, payments, elementor, security]
date: 2026-10-24T06:30
---

6.4.0 sprawia, że transfery pobierają kwotę zgodną z ustawieniami. Koszyk transferów wycenia teraz każdy transfer na serwerze i pobiera zaliczkę ustawioną w Ustawienia > Transfer; wcześniej przyjmował cenę z przeglądarki i zawsze pobierał pełną kwotę. Widżety Pro pokazują w edytorach bezpieczne podglądy, a e-maile Pro otrzymują przetłumaczone nazwy i język witryny. Podczas aktualizacji nie jest wykonywany żaden krok bazy danych. **Najpierw zaktualizuj MHM Rentiva (Lite) do 6.3.0, a dopiero potem Pro.** Obok MHM Rentiva 6.2.1 lub starszej Pro 6.4.0 wyłącza swoje funkcje do czasu aktualizacji MHM Rentiva, więc wykonaj obie aktualizacje jedna po drugiej.

<!--truncate-->

:::caution Sprawdź zaliczki za transfery
Transfery pobierają teraz zaliczkę ustawioną w **Ustawienia > Transfer** zamiast pełnej kwoty. **Własna stawka zaliczki pojazdu ma pierwszeństwo:** pojazd, który ma zapisaną własną stawkę (dawna wartość domyślna zapisywała 10), pobiera tę zaliczkę także przy transferach, nawet gdy ustawienie transferu to „Wymagana pełna płatność”. Opróżnij pole zaliczki pojazdu, aby stosował się do ustawienia transferu. **Prowizja sprzedawcy jest obliczana od kwoty pobranej online**, więc przy takim transferze jest liczona od zaliczki; pozostała kwota pobrana poza systemem nie tworzy żadnego wpisu prowizji.
:::

## Transfery pobierają kwotę zgodną z ustawieniami

- **Obowiązuje ustawienie zaliczki dla transferów.** Niezależnie od wyboru w Ustawienia > Transfer („Rodzaj płatności” / „Stawka zaliczki (%)”) transfery były dotąd opłacane w całości. Koszyk pobiera teraz ustawioną przez ciebie zaliczkę.
- **Własna stawka zaliczki pojazdu zastępuje ustawienie transferu**, tak jak w przypadku wynajmu — zobacz ramkę powyżej.
- **Pojazdy sprzedawców** nie dostają już stałej zaliczki 20%; stosują się do ustawienia obowiązującego w całej witrynie.
- W Ustawienia > Transfer pole stawki zaliczki zaczyna się od 1 (wybierz „Wymagana pełna płatność”, jeśli nie chcesz zaliczki), a ekran wyjaśnia, że własna stawka pojazdu ma pierwszeństwo.
- Niestandardowe typy lokalizacji zapisane na karcie Transfer zaczynają teraz działać; starsza zapisana wartość już ich nie ukrywa.

## Koszyk transferów wyceniany na serwerze

- **Każdy transfer jest wyceniany na serwerze.** Cena wysłana przez przeglądarkę jest ignorowana.
- **Nie można dodać pojazdu, którego wyszukiwarka transferów nie oferuje dla danej trasy** — nieoferowanego do transferów, zajętego, bez przypisanej trasy lub za małego.
- **Formularz pojazdu sprzedawcy nie przyjmuje już wartości zaliczki, której nie wyświetla.** Sprzedawca mógł ją wysłać ręcznie i obniżyć zarówno zaliczkę, jak i podstawę prowizji.
- **Pozycje koszyka i zamówienia brzmią „Transfer VIP: A ➝ B”** w koszyku blokowym, mini koszyku i zapisanym zamówieniu zamiast ogólnej nazwy rezerwacji. Każda usługa dodatkowa jest wymieniona raz wraz z ceną, dodatkowy wiersz „Suma usług dodatkowych” zniknął, wiersz daty zwrotu jest ukryty w każdym języku witryny, a wiersz „Czas trwania” w zamówieniach to teraz „Szacowany czas trwania”, tak jak w koszyku.

## Elementor i edytory

- **Widżety Elementora Wyniki transferu (11 ustawień) i Moje wiadomości (1 ustawienie)** mają sekcję „Dodatkowe ustawienia” z tymi samymi ustawieniami co ich bloki. Wartości domyślne odpowiadają obecnemu wyglądowi, więc zapisane strony wyglądają tak samo.
- **Bezpieczne podglądy.** W edytorze Elementora i edytorze blokowym Wyniki transferu, Profil sprzedawcy, Moje wiadomości, Wyszukiwarka transferów, Popularne trasy i Katalog sprzedawców renderują się w tej samej ramce podglądu co widżety MHM Rentiva. Dopóki nie wybierzesz lokalizacji wyszukiwania lub sprzedawcy, pokazują przykładowe transfery, przykładowego sprzedawcę i przykładowe wątki wiadomości wraz z adnotacją; wybrane lokalizacje uruchamiają prawdziwe wyszukiwanie, a wybrany sprzedawca pokazuje swój profil. Twoje własne wiadomości nigdy się nie pojawiają, a formularze są nieaktywne. Profil sprzedawcy wyjaśnia, gdy nie znaleziono sprzedawcy, zamiast pokazywać puste pole.
- **Bloki Pro są przetłumaczone** i znajdują się w kategorii „MHM Rentiva” razem z blokami MHM Rentiva. Z nazw widżetów i bloków Pro usunięto przedrostek „MHM ”, a dwa tytuły bloków się zmieniły: „Wiadomości” to teraz „Moje wiadomości”, a „Popularne trasy transferów” to teraz „Popularne trasy”.

## E-maile

- **Podgląd e-maili wyświetla wszystkie 31 szablonów Pro pod przetłumaczonymi nazwami** (wcześniej pokazywały „Vendor approved”, „Payout approved” itd. po angielsku), każdy wypełniony przykładowymi danymi sprzedawcy, wypłaty, prowizji, raportu i wiadomości zamiast pustych miejsc.
- **E-maile Pro używają języka witryny**, razem z e-mailami MHM Rentiva, nawet gdy pracuje administrator z innym językiem profilu.

## Poprawki

- Eksport danych osobowych ponownie zawiera ulubione pojazdy klienta.
- Komunikaty o błędach na ekranie Moje wiadomości wyświetlają swoją treść; cztery z nich były puste.
- Wyniki transferu nie podają już nieaktualnego wyniku z pamięci podręcznej, gdy ustawienia zmienią się dwa razy w tej samej sekundzie, a ustawienie `columns` ma minimum 1, więc 0 lub wartość nieliczbowa nie powoduje już pustej siatki.
- Jednostka czasu trwania transferu („min”) jest przetłumaczona.
- **Turecki:** „Deposit Rate (%)” brzmi teraz „Kapora oranı”, „Full Payment Required” brzmi „Tam ödeme gerekli”, ciągi e-maili używają „etkin”, a sformułowania dotyczące odbioru / zwrotu pojazdu zmieniono w kierunku „Teslim alma / Dönüş”.

:::caution Znane ograniczenie (bez zmian od 6.3.0)
Sprzedawca, którego numeru IBAN nie udało się odczytać po aktualizacji do 6.3.0, nie może zażądać wypłaty, dopóki IBAN nie zostanie wprowadzony ponownie, a 6.4.0 nadal nie ma formularza do jego wprowadzenia. Powiadomienie administratora wymienia każdego takiego sprzedawcę.
:::

## Dla programistów

Wymaga MHM Rentiva 6.3.0 (podniesiono z 6.2.0). Usunięto: starą stronę ustawień transferu, do której nie prowadziło żadne menu ani link, jej obsługę zapisu oraz akcję `admin_post_mhmrentiva_save_transfer_settings`. Koszyk transferów odczytuje wyłącznie klucze `mhmrentiva_transfer_deposit_*` z karty Transfer, a nie już `rentiva_transfer_deposit_*`. Pro podpina się pod `mhmrentiva_cart_item_name`, `mhmrentiva_email_template_labels`, `mhmrentiva_email_preview_context` i `mhmrentiva_parity_labels` z MHM Rentiva. Filtry `_html` Katalogu sprzedawców, Profilu sprzedawcy i Popularnych tras otrzymują teraz także wczesne puste wyniki, ze znormalizowanymi atrybutami.

---

**Skąd go pobrać.** Pro 6.4.0 jest opublikowany na GitHubie jako `v6.4.0` i udostępniany przez pobieranie MHM Rentiva Pro na wpalemi.com. Najpierw zaktualizuj [MHM Rentiva do 6.3.0](/blog/rentiva-v6.3.0-release). Pełny dziennik zmian jest dołączony do wtyczki w obu językach.
