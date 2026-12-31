---
id: addon-settings
title: "Architectuur van de AddonSettings-klasse (UI)"
sidebar_label: "Instellingen extra diensten (technisch)"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina legt uit hoe de instellingen voor "Extra diensten" (extra diensten) van MHM Rentiva in het beheerpaneel worden geconfigureerd en beschrijft de technische architectuur van de `AddonSettings`-klasse.
:::

# 🛠️ AddonSettings-klasse

`AddonSettings` is een instellingengroep, gebouwd bovenop de WP Settings API, die het globale gedrag van extra diensten beheert.

---

## 🏗️ Architectuur

De klasse integreert met `SettingsCore` en `SettingsHelper` via een modulaire structuur:
- **Namespace:** `MHMRentiva\Admin\Settings\Groups`
- **Methoden:** Registratie (`register`), het definiëren van standaardwaarden (`get_default_settings`) en toegang (`show_prices_in_calendar`, `get_display_order`) worden allemaal afgehandeld via statische methoden.

---

## 📝 Registratie en velddefinities

De methode `register()` voegt een nieuwe sectie en instellingsvelden toe aan WordPress:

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

## 📋 Beschikbare instellingsvelden

| Optiesleutel | UI-type | Standaard | Beschrijving |
| :--- | :--- | :--- | :--- |
| `show_prices_in_calendar` | **Selectievakje** | `1` (True) | Of de prijzen van extra diensten in de kalender worden getoond. |
| `display_order` | **Selecteren** | `menu_order` | Sorteercriterium voor extra diensten (titel, prijs, datum). |

---

## 🛡️ Gegevenstoegang (statische accessors)

Ontwikkelaars moeten de typeveilige accessormethoden gebruiken in plaats van rechtstreeks `get_option`:

```php
// Show add-on prices in the calendar?
if ( AddonSettings::show_prices_in_calendar() ) {
    // Logic
}
```

## Samenvatting van de sectie
- `AddonSettings` is een moderniseringslaag bovenop de WP Settings API.
- Alle instellingen worden atomair opgehaald via `SettingsCore::get()`.
- Zie de assets onder `/website/static/img/docs/ui-components/` voor referenties voor het visuele ontwerp.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt naar de moderne SettingsHelper- en modulaire structuur. |
