---
id: addon-settings
title: "Architektura klasy AddonSettings (UI)"
sidebar_label: "Ustawienia dodatków (techniczne)"
sidebar_position: 1
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona wyjaśnia, jak konfiguruje się w panelu administracyjnym ustawienia „Usługi dodatkowe” (Add-ons) w MHM Rentiva, oraz opisuje architekturę techniczną klasy `AddonSettings`.
:::

# 🛠️ Klasa AddonSettings

`AddonSettings` to grupa ustawień zbudowana na WP Settings API, która zarządza globalnym zachowaniem usług dodatkowych.

---

## 🏗️ Architektura

Klasa integruje się z `SettingsCore` i `SettingsHelper` dzięki modułowej strukturze:
- **Przestrzeń nazw:** `MHMRentiva\Admin\Settings\Groups`
- **Metody:** Rejestracja (`register`), definiowanie wartości domyślnych (`get_default_settings`) oraz dostęp (`show_prices_in_calendar`, `get_display_order`) są obsługiwane wyłącznie przez metody statyczne.

---

## 📝 Rejestracja i definicje pól

Metoda `register()` dodaje do WordPressa nową sekcję i pola ustawień:

```php
public static function register(): void {
    $page_slug = SettingsCore::PAGE;

    add_settings_section(
        self::SECTION_ID,
        __( 'Additional Services Settings', 'mhm-rentiva' ),
        array( self::class, 'render_section_description' ),
        $page_slug
    );

    // Field registration via SettingsHelper
    SettingsHelper::checkbox_field($page_slug, 'mhmrentiva_addon_show_prices_in_calendar', ...);
    SettingsHelper::select_field($page_slug, 'mhmrentiva_addon_display_order', ...);
}
```

---

## 📋 Dostępne pola ustawień

| Klucz opcji | Typ UI | Domyślnie | Opis |
| :--- | :--- | :--- | :--- |
| `show_prices_in_calendar` | **Pole wyboru** | `1` (True) | Czy ceny usług dodatkowych są wyświetlane w kalendarzu. |
| `display_order` | **Wybierz** | `menu_order` | Kryterium sortowania usług dodatkowych (tytuł, cena, data). |

---

## 🛡️ Dostęp do danych (statyczne akcesory)

Zamiast surowego `get_option` programiści powinni używać bezpiecznych typowo metod dostępowych:

```php
// Show add-on prices in the calendar?
if ( AddonSettings::show_prices_in_calendar() ) {
    // Logic
}
```

## Podsumowanie sekcji
- `AddonSettings` to warstwa modernizacyjna nad WP Settings API.
- Wszystkie ustawienia są pobierane atomowo przez `SettingsCore::get()`.
- Wizualne materiały referencyjne znajdziesz w zasobach w `/website/static/img/docs/ui-components/`.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała nowoczesny SettingsHelper i strukturę modułową. |
