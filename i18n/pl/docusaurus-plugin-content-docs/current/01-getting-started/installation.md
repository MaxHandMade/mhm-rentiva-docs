---
id: installation
title: "Instalacja i pierwsze kroki"
sidebar_label: "Instalacja"
sidebar_position: 2
slug: /getting-started/installation
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva to profesjonalna wtyczka, która zamienia twoją witrynę WordPress w rozbudowaną platformę do wynajmu pojazdów. Ten przewodnik przeprowadzi cię przez instalację wtyczki od podstaw i pierwsze kroki konfiguracji.

:::tip Film instruktażowy
Kliknij poniższe okno wideo, aby obejrzeć instalację krok po kroku.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Film instruktażowy już wkrótce</strong></p>
  <small>Pojawi się tutaj, gdy tylko zostanie opublikowany na naszym oficjalnym kanale YouTube.</small>
</div>
:::

---

## 1. Wymagania systemowe

Aby wtyczka działała stabilnie, twój serwer i instalacja WordPressa muszą spełniać następujące minimalne wymagania:

| Wymaganie | Wersja minimalna | Uwagi |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Testowano do WordPressa 7.2. Zalecana jest najnowsza stabilna wersja. |
| **PHP** | 8.2+ | Wymagane ze względów bezpieczeństwa i wydajności. |
| **WooCommerce** | Włączony, aktualna wersja | **Wymagane** dla wszystkich procesów płatności na stronie. Bez niego wtyczki nie da się włączyć. |
| **MHM Rentiva Pro** (opcjonalnie) | MHM Rentiva 6.7.0+ | Pro 6.9.0 wymaga MHM Rentiva 6.7.0 lub nowszej; przy starszej wersji MHM Rentiva Pro samoczynnie się wyłącza i wyświetla komunikat w panelu administracyjnym. |
| **Certyfikat SSL** | HTTPS | Wymagany do działania bramek płatności (Stripe, iyzico itp.). |
| **Struktura bezpośrednich odnośników** | Nazwa wpisu | `%postname%` jest zalecana ze względu na SEO i routing. |

---

## 2. Instalacja krok po kroku

MHM Rentiva jest opublikowana w [katalogu wtyczek WordPress.org](https://wordpress.org/plugins/mhm-rentiva/), więc standardowo instalujesz ją w sposób, który oferuje sam WordPress. Dwie pozostałe metody służą do instalacji **konkretnej kompilacji** zamiast bieżącego wydania.

### Metoda A: Z katalogu WordPress.org (zalecana)
1. W kokpicie WordPressa przejdź do **Wtyczki > Utwórz**.
2. Wyszukaj **MHM Rentiva**.
3. Kliknij **Zainstaluj**, a po zakończeniu procesu kliknij **Włącz**.

Od tej pory WordPress aktualizuje wtyczkę tak samo jak każdą inną wtyczkę z katalogu — nie musisz już niczego pobierać ręcznie.

---

![Wyniki wyszukiwania w Wtyczki > Utwórz z widoczną wtyczką MHM Rentiva](/img/docs/screens/plugin-search.webp)

*Zrzut ekranu przedstawiający wyniki wyszukiwania w Wtyczki > Utwórz z widoczną wtyczką MHM Rentiva*

---

### Metoda B: Wysłanie pliku ZIP
Użyj tej metody, gdy potrzebujesz konkretnej kompilacji — na przykład wersji ze [strony wydań w GitHubie](https://github.com/MaxHandMade/mhm-rentiva/releases) — zamiast tej, która jest obecnie w katalogu.

1. Przejdź do **Wtyczki > Utwórz** i kliknij przycisk **Wyślij wtyczkę na serwer**.
2. Wybierz plik ZIP i kliknij **Zainstaluj**.
3. Po zakończeniu procesu kliknij **Włącz wtyczkę**.

---

![Ekran wtyczek po włączeniu MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*Ekran z przyciskiem „Włącz wtyczkę” po pomyślnym wysłaniu pliku*

---

### Metoda C: Przez FTP/SFTP
1. Rozpakuj plik ZIP wtyczki do folderu na swoim komputerze.
2. Połącz się z serwerem za pomocą klienta FTP (np. FileZilla).
3. Wyślij rozpakowany folder do katalogu `/wp-content/plugins/`.
4. Włącz wtyczkę w kokpicie WordPressa.

---

## 3. Automatyczne działania po instalacji

Po włączeniu wtyczki w tle automatycznie wykonywane są następujące działania:

1. **Tabele bazy danych:** Tworzone są tabele funkcjonalne, takie jak `payment_log`, `sessions` i `transfer_routes`.
2. **Rejestracja CPT:** Rejestrowane są własne typy treści `mhmrentiva_vehicle`, `mhmrentiva_booking` i `mhmrentiva_addon` wraz z powiązanymi taksonomiami.
3. **Rola klienta:** Dodawana jest własna rola użytkownika o nazwie `mhmrentiva_customer`.
4. **Reguły przepisywania:** Bezpośrednie odnośniki stron pojazdów są automatycznie odświeżane.

---

## 4. Początkowy kreator konfiguracji

Przy pierwszym włączeniu wtyczki system automatycznie przekierowuje cię do **Kreatora konfiguracji**. Ten kreator:
- Sprawdza twój serwer (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, wysyłkę e-maili).
- Automatycznie tworzy wymagane strony (Formularz rezerwacji, Wyszukiwanie, Wyniki wyszukiwania, Szczegóły pojazdu, Lista pojazdów, Formularz kontaktowy).
- Ustawia dane nadawcy e-maili oraz podstawowe domyślne ustawienia wyświetlania i dni wynajmu.

:::info Ręczne uruchomienie
Jeśli kreator nie otworzy się automatycznie, możesz uruchomić go ręcznie w menu administracyjnym WordPressa: **MHM Rentiva > Kreator konfiguracji**.
:::

**Języki:** MHM Rentiva jest dostarczana w pełni przetłumaczona na turecki, niemiecki, hiszpański, francuski, włoski, portugalski brazylijski, niderlandzki, polski i rosyjski (interfejs, komunikaty i e-maile). Wtyczka korzysta z **Języka witryny** ustawionego w WordPressie w **Ustawienia > Ogólne**; każdy inny język można przetłumaczyć.

---

## Szczegóły techniczne (dla programistów)

Podczas włączania wtyczka używa `register_activation_hook`, aby wywołać funkcję `mhmrentiva_single_site_activation()`. Funkcja ta utrzymuje aktualny schemat bazy danych za pomocą klasy `DatabaseMigrator`.

Gdy podczas prac programistycznych włączona jest opcja `WP_DEBUG`, błędy instalacji pojawią się w logach PHP lub w polach komunikatów o błędach u góry ekranu.

---

## Aktualizacja

WordPress aktualizuje MHM Rentiva tak jak każdą wtyczkę z katalogu. Jeśli korzystasz także z **MHM Rentiva Pro**, najpierw zaktualizuj MHM Rentiva (Lite), a potem Pro.

:::info Aktualizacja do 6.10.0
Jeśli korzystasz z MHM Rentiva Pro, **najpierw zaktualizuj Pro do 6.10.0**, a potem MHM Rentiva. Przy aktualizacji z 6.7.x lub nowszej sama MHM Rentiva nie wykonuje żadnego kroku w bazie danych; Pro wykonuje dwa i zachowuje Twoje dane. Potem wyczyść pamięć podręczną stron. W istniejącej witrynie opcja **Rezerwacja na jednej stronie** pozostaje wyłączona, a Twoje terminy płatności pozostają bez zmian.
:::

:::info Zmiana w wersji 6.4.0
MHM Rentiva wymaga teraz WordPressa 7.0 lub nowszego (wcześniej 6.7). Po aktualizacji **wyczyść pamięć podręczną stron** (u swojego dostawcy hostingu, w LiteSpeed Cache, WP Rocket itp.): strona zapisana w pamięci podręcznej przez wersję 6.3.x zachowuje stary kod formularza rezerwacji i kalendarza, a nowe skrypty nie będą na niej działać. Własna krótkotrwała pamięć podręczna MHM Rentiva odświeża się sama.
:::

:::info Aktualizacja do 6.7.1
MHM Rentiva wymaga teraz PHP 8.2 lub nowszego (wcześniej 8.1). Na serwerze z PHP 8.1 WordPress pokazuje aktualizację, ale jej nie instaluje, a witryna pozostaje przy obecnej wersji; poproś dostawcę hostingu o przełączenie na nowsze PHP (dobrym wyborem jest 8.3). Przy aktualizacji z 6.7.0 nie jest wykonywany żaden krok w bazie danych, a Pro 6.9.0 działa z tą wersją bez zmian. Przy aktualizacji z 6.6.x lub starszej obowiązuje również poniższa uwaga dotycząca 6.7.0.
:::

:::info Aktualizacja do 6.7.0
Ta aktualizacja wykonuje jeden krok w bazie danych: przenosi twoje ustawienia sezonów i weekendów do nowego [kalendarza cen](../03-features-usage/pricing-calendar.md). Jeśli korzystasz z MHM Rentiva Pro, najpierw zaktualizuj MHM Rentiva do 6.7.0 lub nowszej, a potem Pro do 6.9.0: Pro 6.9.0 wymaga MHM Rentiva 6.7.0 lub nowszej, a przy starszej MHM Rentiva wyłącza swoje funkcje i wyświetla komunikat w panelu administracyjnym.
:::

:::info Aktualizacja do 6.6.1
Przy tej aktualizacji nie jest wykonywany żaden krok w bazie danych. Jeśli korzystasz z MHM Rentiva Pro, zaktualizuj również Pro do 6.8.1: Pro 6.8.1 wymaga MHM Rentiva 6.6.0 lub nowszej, a obie wtyczki należy aktualizować razem.
:::

:::info Aktualizacja do 6.6.0
Przy tej aktualizacji nie jest wykonywany żaden krok w bazie danych. Jeśli korzystasz z MHM Rentiva Pro, najpierw zaktualizuj MHM Rentiva do 6.6.0, a potem Pro do 6.8.0: Pro 6.8.0 wymaga MHM Rentiva 6.6.0 lub nowszej, a przy starszej MHM Rentiva wyłącza swoje funkcje i wyświetla komunikat w panelu administracyjnym. Każde nowe ustawienie jest początkowo puste lub wyłączone, więc witryna działa tak jak wcześniej, dopóki go nie włączysz.
:::

:::info Aktualizacja do 6.5.2
Przy tej aktualizacji nie jest wykonywany żaden krok w bazie danych. Jeśli korzystasz z MHM Rentiva Pro, najpierw zaktualizuj MHM Rentiva do 6.5.2, a potem Pro do 6.7.2: Pro 6.7.2 wymaga MHM Rentiva 6.5.2 lub nowszej, a przy starszej MHM Rentiva wyłącza swoje funkcje i wyświetla komunikat w panelu administracyjnym. Zaktualizuj obie wtyczki tego samego dnia: własne e-maile Pro wyświetlają wartości symboli zastępczych jako zwykły tekst dopiero od wersji Pro 6.7.2.
:::

:::info Aktualizacja do 6.5.1
Przy tej aktualizacji nie jest wykonywany żaden krok w bazie danych. Jeśli korzystasz z MHM Rentiva Pro, najpierw zaktualizuj MHM Rentiva do 6.5.1, a potem Pro do 6.7.1: Pro 6.7.1 wymaga MHM Rentiva 6.5.1 lub nowszej, a przy starszej MHM Rentiva wyłącza swoje funkcje i wyświetla komunikat w panelu administracyjnym.
:::

:::info Aktualizacja do 6.5.0
Przy tej aktualizacji nie jest wykonywany żaden krok w bazie danych. Następnie **wyczyść pamięć podręczną stron**, aby strony zapisane w pamięci podręcznej przez 6.4.x otrzymały nowy kod karty rezerwacji i strony Moje konto. Jeśli korzystasz z MHM Rentiva Pro, po Lite 6.5.0 zaktualizuj Pro do 6.7.0: Pro 6.7.0 wymaga MHM Rentiva 6.5.0 lub nowszej, a przy starszej wersji Lite wyłącza swoje funkcje i wyświetla komunikat „MHM Rentiva Pro requires MHM Rentiva 6.5.0 or newer. Version X is active, so Pro features are switched off until MHM Rentiva is updated.” Pro 6.6.0 działa z Lite 6.5.0, dopóki go nie zaktualizujesz.
:::

---

### Podsumowanie sekcji
- Wymagane są **WordPress 7.0+**, **PHP 8.2+** i **WooCommerce**.
- Po instalacji należy przejść **Kreator konfiguracji**.
- Tabele bazy danych są tworzone automatycznie przy włączaniu wtyczki.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Uwaga dotycząca aktualizacji do 6.10.0; do dołączonych języków dodano niderlandzki, polski i rosyjski. |
| 24.12.2026 | 6.7.1 | Minimalna wersja PHP podniesiona do 8.2; uwagi dotyczące aktualizacji do 6.7.1 i 6.7.0; MHM Rentiva Pro 6.9.0 wymaga MHM Rentiva 6.7.0 lub nowszej. |
| 15.12.2026 | 6.6.1 | Uwaga dotycząca aktualizacji do 6.6.1; MHM Rentiva Pro 6.8.1 wymaga MHM Rentiva 6.6.0 lub nowszej i należy ją aktualizować razem z nią. |
| 14.12.2026 | 6.6.0 | Testowano do WordPressa 7.2; uwaga dotycząca aktualizacji do 6.6.0; MHM Rentiva Pro 6.8.0 wymaga MHM Rentiva 6.6.0 lub nowszej. |
| 03.12.2026 | 6.5.2 | Uwaga dotycząca aktualizacji do 6.5.2; Pro 6.7.2 wymaga MHM Rentiva 6.5.2 lub nowszej. |
| 02.12.2026 | 6.5.1 | Uwaga dotycząca aktualizacji do 6.5.1; Pro 6.7.1 wymaga MHM Rentiva 6.5.1 lub nowszej. |
| 18.11.2026 | 6.4.0 | Minimalna wersja WordPressa podniesiona do 7.0; dodano wymaganie Pro i uwagi dotyczące aktualizacji (pamięć podręczna stron); zaktualizowano opis kreatora. |
| 01.12.2026 | 6.5.0 | Uwagi dotyczące aktualizacji do 6.5.0 i wymagania Pro 6.7.0; dołączone języki. |
| 23.08.2026 | 6.0.7 | Instalacja zaczyna się teraz od katalogu WordPress.org; zaktualizowano identyfikatory po włączeniu zgodnie ze zmianami nazw w 6.0.0. |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z bieżącym wydaniem wtyczki. |
| 18.03.2026 | 4.21.2 | Zmiana wyglądu i rozszerzona treść. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
