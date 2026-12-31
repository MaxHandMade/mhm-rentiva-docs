---
title: "Główny panel konta (wycofany)"
description: "Shortcode panelu klienta, blok i widżet Elementor zostały wycofane w MHM Rentiva 6.2.0; klienci korzystają ze strony Moje konto."
sidebar_position: 13
---
![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::warning Wycofane w wersji 6.2.0
Osobny panel klienta został wycofany. Stroną główną klienta jest strona **Moje konto** (strona konta WooCommerce), na której wyświetlane są rezerwacje, ulubione i płatności. Usuń `[rentiva_user_dashboard]`, jego blok lub widżet Elementor ze swoich stron.
:::

# 🚗 Główny panel konta (wycofany)

## Spis treści
- Co teraz wyświetla shortcode
- Dokąd zamiast tego trafiają klienci
- Uwagi dla deweloperów

## Co teraz wyświetla shortcode

Shortcode jest nadal zarejestrowany, więc strona, która go zawiera, nie przestaje działać:

```shortcode
[rentiva_user_dashboard]
```

Od wersji MHM Rentiva 6.2.0 shortcode, blok **Master Account Dashboard** i widżet Elementor nie wyświetlają już panelu:

| Kto wyświetla stronę | Co widzi |
| :--- | :--- |
| Zalogowany klient | Jeden wiersz z informacją, że konto zostało przeniesione, oraz link **Przejdź do mojego konta** prowadzący do strony Moje konto. |
| Gość (niezalogowany) | Ten sam wiersz i link **Przejdź do mojego konta** co klient. |
| Administrator | Ten sam wiersz i link oraz dodatkowo powiadomienie, że ten panel jest przestarzały i należy go usunąć ze strony. Tylko administratorzy widzą to powiadomienie. |

- Blok i widżet Elementor są ukryte w edytorach, więc nie można już ich dodawać do nowych stron.
- **MHM Rentiva > Strony z shortcode'ami** nie oferuje już utworzenia tej strony.
- Na stronie o uproszczonej nazwie (slug) `panel` goście i zalogowani użytkownicy niebędący administratorami są przekierowywani na stronę Moje konto; administratorzy nadal mogą ją otworzyć.
- Shortcode nie przyjmuje żadnych parametrów.
- **Niezalogowani goście** widzą teraz ten sam wiersz „Twoje konto zostało przeniesione” i link **Przejdź do mojego konta** co klienci (wcześniej widzieli pustą stronę). Tylko własna strona wtyczki `/panel/` przekierowuje gościa gdzie indziej: prowadzi na stronę Moje konto, na której znajduje się formularz logowania.

## Dokąd zamiast tego trafiają klienci

Korzystaj ze strony **Moje konto**. Jej sekcje są opisane tutaj:

- [Moje rezerwacje](./my-bookings)
- [Moje ulubione](./my-favorites)
- [Historia płatności](./payment-history)

## Uwagi dla deweloperów

- **Struktura HTML:** Powiadomienie jest opakowane w `.mhm-rentiva-retired-dashboard`; powiadomienie dla administratora to `.mhm-rentiva-retired-dashboard__admin`.
- **Filtr:** `mhmrentiva_retired_dashboard_notice` filtruje wyświetlany kod HTML (`$html`, `$role` = `customer` lub `admin`).
- **Usunięte w wersji 6.2.0:** klasy panelu klienta (`CustomerDashboard`, `DashboardConfig`, `DashboardContext`, `DashboardDataProvider`, `DashboardNavigation`) oraz hooki `mhmrentiva_dashboard_*`. Zobacz [wpis o wydaniu 6.2.0](/blog/rentiva-v6.2.0-release).

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 18.11.2026 | 6.4.0 | Goście widzą teraz wiersz „konto zostało przeniesione” zamiast pustej strony. |
| 11.10.2026 | 6.2.0 | Strona napisana od nowa: panel klienta został wycofany; klienci korzystają ze strony Moje konto. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.0-docs | Uporządkowano stronę alfabetycznie i dodano miejsce na obraz. |
