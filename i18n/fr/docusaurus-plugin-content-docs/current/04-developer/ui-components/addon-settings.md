---
id: addon-settings
title: "Architecture de la classe AddonSettings (interface)"
sidebar_label: "Réglages des services (technique)"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page explique comment les réglages « Services supplémentaires » (add-ons) de MHM Rentiva sont configurés dans le panneau d’administration, et décrit l’architecture technique de la classe `AddonSettings`.
:::

# 🛠️ Classe AddonSettings

`AddonSettings` est un groupe de réglages construit sur la WP Settings API qui gère le comportement global des services supplémentaires.

---

## 🏗️ Architecture

La classe s’intègre à `SettingsCore` et `SettingsHelper` grâce à une structure modulaire :
- **Espace de noms :** `MHMRentiva\Admin\Settings\Groups`
- **Méthodes :** l’enregistrement (`register`), la définition des valeurs par défaut (`get_default_settings`) et l’accès (`show_prices_in_calendar`, `get_display_order`) sont tous gérés par des méthodes statiques.

---

## 📝 Enregistrement et définition des champs

La méthode `register()` ajoute une nouvelle section et des champs de réglages à WordPress :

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

## 📋 Champs de réglages disponibles

| Clé d’option | Type d’interface | Par défaut | Description |
| :--- | :--- | :--- | :--- |
| `show_prices_in_calendar` | **Case à cocher** | `1` (vrai) | Indique si les prix des services supplémentaires sont affichés dans le calendrier. |
| `display_order` | **Sélectionner** | `menu_order` | Critère de tri des services supplémentaires (titre, prix, date). |

---

## 🛡️ Accès aux données (accesseurs statiques)

Les développeurs doivent utiliser les méthodes d’accès à typage sûr plutôt que `get_option` brut :

```php
// Show add-on prices in the calendar?
if ( AddonSettings::show_prices_in_calendar() ) {
    // Logic
}
```

## Résumé de la section
- `AddonSettings` est une couche de modernisation au-dessus de la WP Settings API.
- Tous les réglages sont récupérés de manière atomique via `SettingsCore::get()`.
- Pour les références de conception visuelle, consultez les ressources sous `/website/static/img/docs/ui-components/`.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter la structure moderne de SettingsHelper et la modularité. |
